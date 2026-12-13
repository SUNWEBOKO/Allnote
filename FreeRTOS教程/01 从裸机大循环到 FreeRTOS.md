# 01 从裸机大循环到 FreeRTOS

下一篇：[[02 第一个 FreeRTOS 工程]]

![FreeRTOS 教程学习路线](img/freertos-01-roadmap.svg)

图上把 13 章分成基础、任务、通信、进阶四段，每段末尾标一句这段结束时该具备的能力。读这张图要拿到的是：自己现在落在哪一段、这一段学完要能做到什么，以及后面两段各自解决什么问题；章节编号本身不必记。

## 1. 两个小灯的裸机实现

LED1 接 `PB0`，LED2 接 `PB1`，阳极经 `1 kΩ` 电阻接 `3.3 V`，阴极接 GPIO，低电平点亮。目标分别是每 500 ms、1000 ms 翻转一次。CubeMX 中把 `PB0`、`PB1` 配成 `GPIO_Output`、初始高电平，`SYS → Timebase Source` 保持 `SysTick`，`HAL_GetTick()` 就每 1 ms 加一。生成 CMake 工程后用 VS Code 编译、ST-LINK 下载。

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

`(uint32_t)(now - last1)` 写成无符号减法是有意的：`HAL_GetTick()` 累加到 `2^32` ms（约 49.7 天）会回到 0，此时 `now < last1`，无符号减法仍给出正确的间隔，写成有符号比较则会判成"还没到"。下载后，LED1 每 500 ms 翻转，LED2 每 1 s 翻转。

手上没有示波器时，用秒表就能核对周期：LED1 亮 500 ms、灭 500 ms，10 秒内应点亮 10 次；LED2 是 5 次。两个数字同时成立，说明两次判断互不拖累。

这种写法没有调度器，所有时序都写在 `while (1)` 里。任务增加到五个、十个后，每个任务都要增加时间戳、状态变量和条件分支。更明显的问题是 `HAL_Delay(100)`：它只是原地等 SysTick，100 ms 内两个 LED 的判断也全部停止。

## 2. 全局变量为什么不够

按键任务记录按下次数，数据处理任务每次处理一个事件，处理耗时 1 秒。若只用一个 `buttonPressed` 标志传递状态：

- 1 秒内快速按 3 次，标志只被置位一次，后两次覆盖前一次，三次按键被合并成一次处理。
- 按住不放，标志一直为 1，消费者每秒处理一次，同一次按键被重复处理。
- 消费者正在 `Process()` 时又来按键，本次事件没有被记录。

`volatile` 只保证编译器每次都读内存，不保证“读—改—写”完整，也不保存事件。继续补边沿检测、计数器和状态变量，代码会越来越像手写调度器。FreeRTOS 的任务负责拆分执行流，队列和信号量负责明确数据与事件的交接规则。

## 3. 抢占、时间片与阻塞

单核 CPU 同一时刻只执行一条指令。FreeRTOS 的“同时运行”来自调度器切换：

- 原生优先级数值越大，任务优先级越高；高优先级任务就绪时可以抢占低优先级任务。
- 只有同优先级的就绪任务之间才按时间片轮转。CubeMX 默认 `configTICK_RATE_HZ = 1000`，一个 tick 为 1 ms。
- `osDelay` 让任务进入阻塞态，不参与调度；`HAL_Delay` 占着 CPU 原地等待。

任务从阻塞回到就绪有三条常见路径：`osDelay` 的延时到期、队列或信号量收到数据、别的任务把它恢复。就绪之后它才重新参与优先级比较和时间片轮转。

两个 LED 可以写成两个互不依赖的任务：

```c
void StartLED1Task(void *argument)
{
    for (;;)
    {
        HAL_GPIO_TogglePin(GPIOB, GPIO_PIN_0);
        osDelay(pdMS_TO_TICKS(500U));
    }
}

void StartLED2Task(void *argument)
{
    for (;;)
    {
        HAL_GPIO_TogglePin(GPIOB, GPIO_PIN_1);
        osDelay(pdMS_TO_TICKS(1000U));
    }
}
```

每个函数只表达自己的周期。任务何时拿到 CPU，由调度器决定。这里的“实时”指满足事件响应的时间要求，不是 CPU 主频更高。

两个任务都用 `osDelay` 后，LED 的翻转周期由各自参数决定；若其中一个任务出现死循环且不调用任何阻塞函数，同优先级任务只能靠时间片轮转，低优先级任务则可能一直得不到 CPU。

| 场景 | 调度器行为 |
| --- | --- |
| 高优先级任务就绪 | 立即抢占低优先级任务 |
| 同优先级任务都就绪 | 每个 tick 轮转，默认 1 ms |
| 当前任务调用 `osDelay` | 进入阻塞态，让出 CPU |
| 高优先级任务阻塞 | 低优先级任务继续运行 |

FreeRTOS 是运行在 MCU 上的实时内核，不提供桌面系统那样的完整用户界面和文件系统。C8T6 只有 20 KB SRAM，每个任务栈、每个队列和信号量都要占 RAM；任务越多，越需要同时控制栈大小、堆余量和任务优先级。创建任务或队列失败时，函数会返回 `NULL` 或 `pdFAIL`，先把失败暴露在启动阶段，比运行后出现 HardFault 更容易定位。

## 4. 工程分层与 CubeMX 改动

![FreeRTOS 工程分层](img/freertos-01-layers.svg)

从下到上是硬件、HAL、FreeRTOS 内核、系统初始化和任务业务。换 LED 引脚只改硬件接口，换显示方式只改显示任务，任务划分和队列结构不必跟着动。

从裸机工程引入 FreeRTOS，CubeMX 至少改这几项：

| 位置 | 设置 | 作用 |
| --- | --- | --- |
| `Middleware → FREERTOS` | `Interface = CMSIS_V2` | 使用 CMSIS-OS 2 接口 |
| `System Core → SYS → Timebase Source` | `TIM2` | 把 HAL 时基从 SysTick 让出来 |
| `Tasks and Queues` | 两个任务，栈 128 字，优先级 `Normal` | 创建 LED1、LED2 任务 |
| `Advanced settings` | `USE_NEWLIB_REENTRANT = Enabled` | 任务调用标准库时使用独立重入结构 |
| `Config parameters` | `TOTAL_HEAP_SIZE = 10240` | 给任务栈和内核对象预留 10 KB 堆 |
| `Project Manager` | `Toolchain/IDE = CMake` | 沿用 HAL 教程的 VS Code 工具链 |

FreeRTOS 用 SysTick 产生系统节拍，HAL 的 `HAL_Delay`、`HAL_GetTick` 也需要时基。两者共用 SysTick 时，HAL 在临界区屏蔽 SysTick 的后果会直接反映到计时上，因此把 HAL 时基移到 `TIM2`。`TIM1` 留给后续按键的 1 ms 扫描。

`TOTAL_HEAP_SIZE` 是起始值，不是固定值。C8T6 只有 20 KB SRAM，增加 OLED 显存、任务栈和队列后，要同时看 CubeMX 堆提示、创建返回值和链接后的 RAM 余量。下一章从空工程逐步配置并下载。

CubeMX 会生成 FreeRTOS 内核源码、Cortex-M3 移植和 CMSIS-OS 适配层。初学阶段不需要手工改内核移植，把任务、队列和配置项设对即可；出现 API 行为差异时，再进入生成代码核对版本与配置。
