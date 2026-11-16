# 01 从裸机大循环到 FreeRTOS

## 本章问题

两个 LED 周期不同，裸机程序用一个 `while (1)` 加两个时间戳就能实现。任务增加到五个、十个，每个都有自己的周期和状态，循环体会变成什么样？按键和数据处理拆成两个任务后，为什么用全局变量传状态会丢事件、又会重复处理？FreeRTOS 把这些问题接过去以后，CPU 到底按什么规则在任务之间切换？

## 学习目标

- 用时间戳大循环实现两个不同周期的 LED，并指出任务增多后的代码变化。
- 用按键计数例子说明全局变量传递状态的丢事件和重复处理。
- 说明 FreeRTOS 的实时含义、资源约束和抢占式调度规则。
- 画出 FreeRTOS 工程的分层结构。
- 列出 CubeMX 中为引入 FreeRTOS 实际改动的配置项。

## 1. 两个小灯的裸机实现

先接两个 LED：LED1 接 `PB0`，LED2 接 `PB1`，阳极经 `1 kΩ` 电阻接 `3.3 V`，阴极接 GPIO，低电平点亮。板载 `PC13` LED 不参与，避免抢引脚。

目标：LED1 每 500 ms 翻转一次，LED2 每 1000 ms 翻转一次。裸机写法用 `HAL_GetTick()` 记录每个 LED 上次翻转的时刻：

```c
uint32_t last1 = 0U;
uint32_t last2 = 0U;

while (1)
{
    uint32_t now = HAL_GetTick();

    if ((uint32_t)(now - last1) >= 500U)
    {
        last1 = now;
        HAL_GPIO_TogglePin(GPIOB, GPIO_PIN_0);
    }

    if ((uint32_t)(now - last2) >= 1000U)
    {
        last2 = now;
        HAL_GPIO_TogglePin(GPIOB, GPIO_PIN_1);
    }
}
```

两个 `if` 每圈都执行一次，LED 的翻转时刻由时间戳决定，不受另一个 LED 影响。下载后 LED1 每 500 ms 翻转，LED2 每 1 s 翻转。

代价在 CPU 和阻塞。主循环一直在跑，功耗下不来；如果某个任务需要 `HAL_Delay(100)`，这 100 ms 里两个 LED 的判断也全部停住。`HAL_Delay` 不会把 CPU 让给别的逻辑，它只是原地等 SysTick 计数。

这种写法就是裸机的 `while (1)` 大循环。它没有任务调度器，所有任务的先后顺序都由程序员在循环里安排。两个任务时还能读；任务一多，每个任务都要加时间戳、状态变量和条件分支，循环体迅速膨胀。

## 2. 任务增多后的耦合

按键计数的例子更能说明问题。按键任务记录按下次数，数据处理任务每收到一次按键就处理一次，处理耗时 1 秒。用全局变量传递按键状态：

```c
volatile uint8_t  buttonPressed = 0U;
volatile uint32_t buttonCount   = 0U;

void KeyTask(void)
{
    if (Key_GetNum() == 1U)
    {
        buttonPressed = 1U;
        buttonCount++;
    }
}

void ProcessTask(void)
{
    if (buttonPressed != 0U)
    {
        buttonPressed = 0U;
        Process(buttonCount);
    }
}
```

数据处理任务每 10 ms 检查一次 `buttonPressed`。1 秒内快速按 3 次，标志只被置位一次，3 次按键被合并成 1 次处理，这是事件丢失；按住按键不放，标志一直为 1，消费者每秒处理一次，同一次按键被重复处理，这是事件重复。

| 操作 | 全局变量方案的现象 | 原因 |
| --- | --- | --- |
| 1 秒内快速按 3 次 | 只处理 1 次 | 标志只有 0/1，后两次覆盖前一次 |
| 按住不放 | 每秒处理 1 次 | 标志一直为 1，消费者无法区分同一次按下 |
| 在消费者处理期间再按 | 本次按键丢失 | 消费者正在 `Process()`，没有读标志 |

要同时解决这两个问题，得再加状态变量、边沿检测、计数器快照，代码越补越复杂。根子在于裸机循环没有调度器，任务之间的数据传递和时序安排全靠程序员手工维护。FreeRTOS 的任务、队列、信号量，就是为了把这部分工作从应用代码里拿走。

## 3. RTOS 的定义与适用边界

FreeRTOS 是一个开源的实时操作系统内核，专为嵌入式系统和微控制器设计，核心目标是提供轻量级、可移植、高效的多任务管理，适用于资源有限的硬件系统。

“实时”指任务对事件的响应要满足时间要求，不是指 CPU 跑得快。导弹制导、工业现场这类场景里，某些任务晚几毫秒就可能出错。对大多数普通嵌入式项目，选 FreeRTOS 的直接收益是任务解耦：每个任务按自己的节奏写，共享数据通过队列或信号量传递，时序问题从“所有任务挤在一个循环里互相牵扯”变成“任务之间的接口约定”。

FreeRTOS 运行在像 STM32F103C8T6 这样的 MCU 上，SRAM 和 Flash 都有限。C8T6 只有 20 KB SRAM、64 KB Flash；每个任务要有自己的栈，每个队列、信号量要有控制块和数据区，这些都要从有限的 RAM 里分。资源有限是 FreeRTOS 的前提，也是任务栈、队列长度必须精打细算的原因。后面的案例把 LED、按键、OLED、光敏和串口都放进来，堆和栈的余量会变得很具体。

FreeRTOS 和桌面操作系统的运行环境不同：Windows、Linux、macOS 运行在资源丰富的 PC 和服务器上，FreeRTOS 运行在资源受限的 MCU 上。两者不要混为一谈，学习时应该把 FreeRTOS 和已经熟悉的裸机 `while (1)` 建立联系，而不是和 PC 操作系统建立联系。

## 4. 时间片、优先级与“同时运行”

单核 CPU 同一时刻只能执行一条指令，任务“同时运行”是调度器快速轮换制造的假象。默认一个时间片是一个系统节拍，CubeMX 默认 `configTICK_RATE_HZ = 1000`，也就是 1 ms。FreeRTOS 把 CPU 时间切成很多小片，任务 A 运行一个时间片，切换到任务 B 运行一个时间片，再切回任务 A。任务 A 即使没执行完，时间片到了也会被换下去。

这里有一个常见的简化说法：“高优先级任务一次多跑几个时间片，低优先级少跑几个。” FreeRTOS 不是这样调度的。优先级决定谁先运行：高优先级任务一旦就绪，可以立即抢占低优先级任务；只有同优先级的就绪任务之间，才按时间片轮转。一个任务不会因为优先级高就一次拿到两个时间片，时间片的长度对所有同优先级任务相同。

| 场景 | FreeRTOS 的行为 |
| --- | --- |
| 高优先级任务就绪 | 立即抢占正在运行的低优先级任务 |
| 同优先级任务都就绪 | 每个 tick 轮换一次，默认 1 ms |
| 任务调用 `osDelay` | 进入阻塞态，不参与调度 |
| 任务被挂起 | 不参与调度，必须显式恢复 |
| 低优先级任务运行中，高优先级任务阻塞 | 低优先级继续运行，直到高优先级就绪 |

FreeRTOS 原生优先级的数值越大，优先级越高。CMSIS-OS 的 `osPriorityLow`、`osPriorityNormal`、`osPriorityHigh` 会映射到这套数值，写代码时用枚举，不要直接猜数值。第 03 章会结合任务切换的寄存器过程展开，第 12 章会讲优先级反转。

两个 LED 的例子能看出解耦的效果。裸机版本要在一个循环里同时维护两个时间戳；用了 FreeRTOS 后，两个任务各自写一个循环：

```c
void StartLED1Task(void *argument)
{
    for (;;)
    {
        HAL_GPIO_TogglePin(GPIOB, GPIO_PIN_0);
        osDelay(500U);
    }
}

void StartLED2Task(void *argument)
{
    for (;;)
    {
        HAL_GPIO_TogglePin(GPIOB, GPIO_PIN_1);
        osDelay(1000U);
    }
}
```

两个函数各自表达自己的时序，不需要知道对方存在。谁在什么时候拿到 CPU，由调度器安排。`osDelay` 把任务从就绪列表移到延时列表，任务进入阻塞态，CPU 让给其他任务；这比 `HAL_Delay` 原地空等更适合多任务。

## 5. FreeRTOS 工程的分层

一个 FreeRTOS 应用可以分成五层：

![FreeRTOS 工程分层](image/freertos-layers.svg)

最底层是硬件；往上是 HAL 库，负责操作引脚和外设；中间是 FreeRTOS 内核，提供任务调度、队列、信号量和内存管理；再往上是系统初始化层，调用 HAL 和 FreeRTOS 的接口把硬件和内核准备好；最上面是任务层和任务里的业务逻辑。

学习重点是中间两层：FreeRTOS 内核和任务层。HAL 库和硬件层在 HAL 教程里已经熟悉，业务逻辑是具体项目的内容，FreeRTOS 要解决的是任务怎么组织、任务之间怎么协作。分层的目的不是画图好看，而是改一层时不牵动其他层：换 LED 引脚只改 BSP，换显示方式只改显示任务，任务划分和队列结构不动。

## 6. 从裸机工程到 FreeRTOS 工程的改动

CubeMX 里为引入 FreeRTOS 实际改动的是下面几项：

| 配置位置 | 设置 | 作用 |
| --- | --- | --- |
| `Middleware and Software Packs → FREERTOS` | `Interface = CMSIS_V2` | 使用 CMSIS-OS 通用接口 |
| `System Core → SYS → Timebase Source` | `TIM2` | 把 HAL 时基从 SysTick 让出来 |
| `Tasks and Queues` | 两个任务，栈 128，优先级 Normal | 创建 LED1、LED2 任务 |
| `Advanced settings` | `USE_NEWLIB_REENTRANT = Enabled` | 让每个任务有独立的标准 C 库重入结构 |
| `Config parameters` | `TOTAL_HEAP_SIZE = 10240` | 任务栈和内核对象的内存来源 |
| `Project Manager → Toolchain/IDE` | `CMake` | 与 HAL 教程的 VS Code 工程一致 |

`TIM2` 的选择有讲究。FreeRTOS 用 SysTick 产生系统节拍；HAL 的 `HAL_Delay`、`HAL_GetTick` 也需要一个时基，默认也用 SysTick。两套代码抢同一个定时器，HAL 的计时就会错乱。把 HAL 时基改到通用定时器 `TIM2`，SysTick 留给 FreeRTOS。`TIM1` 留给后面的按键 1 ms 节拍，因此这里不选 `TIM1`。

`TOTAL_HEAP_SIZE = 10240` 是起始值，不是固定值。C8T6 只有 20 KB SRAM，10 KB 堆之外还要放全局变量、OLED 显存、主栈和 HAL 缓冲区；后面的案例增加任务或队列后，按 CubeMX 的堆使用量提示调整。堆不够时，`osThreadNew` 返回 `NULL`，`xTaskCreate` 返回 `pdFAIL`，这些返回值要检查。

这几项在下一章创建工程时会逐项操作。CubeMX 会自动生成 FreeRTOS 的移植代码和 CMSIS-OS 封装，初学者不需要手工移植内核，把任务和队列配置好就能跑。

下一篇：[[02 第一个 FreeRTOS 工程]]
