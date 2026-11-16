# FreeRTOS 学习教程

## 学习目标

- 说明 FreeRTOS 解决什么问题，以及它与裸机 `while (1)` 在任务组织上的差别。
- 在 STM32CubeMX 中配置 FreeRTOS 与两个任务，生成并运行双灯闪烁工程。
- 解释任务状态、优先级、时间片和上下文切换，并用 API 控制任务状态。
- 按数据传递、事件同步、资源互斥三类需求选择队列、信号量、互斥锁或消息缓冲区。
- 在中断中安全调用 FreeRTOS 接口，并识别优先级反转、死锁和内存泄漏的边界。

## 目录

1. 从裸机大循环到 RTOS
2. 创建第一个 FreeRTOS 工程
3. 任务与调度器
4. 任务状态
5. 任务间通信总览
6. 队列
7. 信号量
8. 互斥锁
9. 消息缓冲区
10. 其他机制与内存管理
11. 工程落点
12. 综合案例：环境光监测

## 1 从裸机大循环到 RTOS

### 1.1 两个小灯暴露的问题

开发板上有两个 LED，要求 LED1 每 500 ms 翻转一次，LED2 每 1000 ms 翻转一次。裸机程序把两件事塞进同一个 `while (1)`，用两个时间戳分别记录上次翻转的时刻：

```c
uint32_t t1 = 0, t2 = 0;

while (1)
{
    uint32_t now = HAL_GetTick();
    if (now - t1 >= 500)
    {
        t1 = now;
        HAL_GPIO_TogglePin(GPIOB, GPIO_PIN_1);
    }
    if (now - t2 >= 1000)
    {
        t2 = now;
        HAL_GPIO_TogglePin(GPIOB, GPIO_PIN_5);
    }
}
```

两个任务时，这段代码还能读。任务增加到五个、八个，每个任务都有自己的周期、状态和先后依赖，标志位会迅速堆成一张网：改一个任务的时序，可能牵动另一个任务的判断；某个任务里多等一会儿，其他任务的响应就一起变慢。代码的复杂度不再是各任务复杂度之和，而是它们耦合出来的乘积。

RTOS 的做法是把每个任务写成独立的循环：

```c
void LED1Task(void *argument)
{
    for (;;)
    {
        HAL_GPIO_TogglePin(GPIOB, GPIO_PIN_1);
        osDelay(500);
    }
}

void LED2Task(void *argument)
{
    for (;;)
    {
        HAL_GPIO_TogglePin(GPIOB, GPIO_PIN_5);
        osDelay(1000);
    }
}
```

两个函数各自表达自己的时序，不需要知道对方存在。谁在什么时候拿到 CPU，由调度器安排。

### 1.2 RTOS 是什么

**定义**：FreeRTOS 是一个为微控制器设计的开源实时操作系统内核。它管理 CPU 时间和内存，并提供任务、队列、信号量、互斥锁等任务间协作机制。

“实时”指任务从事件发生到得到响应的时间有确定上界，而不是指 CPU 跑得快。导弹制导晚几毫秒可能偏离目标，工业控制错过采样窗口可能输出错误，这类场景要求最坏响应时间可计算。普通的桌面操作系统追求吞吐和公平，不承诺这一点。

FreeRTOS 运行在资源受限的 MCU 上。STM32F103VET6 只有 64 KB SRAM，内核本身、每个任务的任务栈、每个队列的缓冲区都要从这块内存里分。内核因此保持精简：调度器、就绪列表、延时列表和少量 IPC 对象，没有文件系统、网络协议栈和内存保护。

对大多数嵌入式项目，选 FreeRTOS 的直接收益不是“实时”，而是任务解耦：每个任务按自己的节奏写，共享数据通过队列或信号量传递，时序问题从“所有任务挤在一个循环里互相牵扯”变成“任务之间的接口约定”。

### 1.3 FreeRTOS 的分层

一个由 CubeMX 生成的 FreeRTOS 工程，从上到下可以分成五层：

```mermaid
flowchart TB
    A["业务逻辑：采样、判断、显示、控制"] --> B["应用任务层：任务入口函数"]
    B --> C["FreeRTOS 内核：调度器、队列、信号量、内存管理"]
    C --> D["系统初始化层：HAL_Init、时钟、GPIO、内核对象创建"]
    D --> E["硬件抽象层 HAL：GPIO、ADC、I2C、UART 驱动"]
    E --> F["STM32F103 硬件"]
```

最下面的硬件和 HAL 层负责引脚、外设和时钟；中间的内核层负责任务切换和 IPC；上面的应用任务层把业务拆成若干个入口函数。学习 FreeRTOS 的重点在中间两层：任务如何被调度，任务之间如何安全地交换数据。

## 2 创建第一个 FreeRTOS 工程

### 2.1 CubeMX 配置

以 STM32CubeIDE 为例，新建 STM32 工程，选择 STM32F103VET6。按下面的顺序配置：

1. **Debug**：`SYS → Debug` 选 `Serial Wire`。不打开 SWD，ST-Link 无法下载和调试。
2. **GPIO**：把 PB1、PB5 设为 `GPIO_Output`，分别加用户标签 `LED1`、`LED2`。初始电平高低不影响闪烁，因为程序会不断翻转。
3. **时钟**：`RCC → HSE` 选晶体/陶瓷谐振器，在 `Clock Configuration` 中把 SYSCLK 配到 72 MHz。只点灯可以不配，但后续串口、ADC 的时序都依赖系统时钟。
4. **HAL 时基**：`SYS → Timebase Source` 从 `SysTick` 改为 `TIM2`。
5. **FreeRTOS**：`Middleware and Software Packs → FREERTOS`，`Interface` 选 `CMSIS_V2`。
6. **任务**：在 `Tasks and Queues` 中把默认任务改名为 `LED1_Task`，入口函数改为 `StartLED1Task`；再 `Add` 一个 `LED2_Task`，入口函数 `StartLED2Task`。优先级都先用 `osPriorityNormal`，栈大小先用 128。
7. **代码生成**：`Project Manager → Code Generator` 勾选“为每个外设生成独立的 .c/.h 文件”，工程结构更清楚。
8. **高级设置**：`FREERTOS → Advanced settings` 中把 `USE_NEWLIB_REENTRANT` 设为 `Enabled`，消除标准 C 库不可重入的警告。

第 4 步的原因要单独说明。FreeRTOS 用 SysTick 产生系统节拍，节拍中断里要做任务切换和延时管理，因此 SysTick 的中断优先级会被设得很低，甚至在某些临界区被关闭。HAL 库的 `HAL_Delay`、`HAL_GetTick` 也依赖 SysTick，两者抢同一个定时器，HAL 的计时就会错乱。把 HAL 时基改到 TIM2，FreeRTOS 独占 SysTick，HAL 用 TIM2，互不干扰。CubeMX 在生成代码时会就此给出警告，警告消失说明配置正确。

### 2.2 生成代码的结构

生成后的 `main.c` 大致如下：

```c
int main(void)
{
  HAL_Init();
  SystemClock_Config();
  MX_GPIO_Init();

  osKernelInitialize();     /* 初始化内核对象和调度器数据结构 */
  MX_FREERTOS_Init();       /* 创建任务、队列、信号量 */
  osKernelStart();          /* 启动调度器，正常情况下不返回 */

  while (1)
  {
  }
}
```

`MX_FREERTOS_Init()` 位于 `Core/Src/freertos.c`，里面依次创建任务：

```c
void MX_FREERTOS_Init(void)
{
  const osThreadAttr_t led1_attributes = {
      .name = "LED1_Task",
      .stack_size = 128 * 4,   /* 128 字，1 字 4 字节 */
      .priority = (osPriority_t)osPriorityNormal,
  };
  led1Handle = osThreadNew(StartLED1Task, NULL, &led1_attributes);

  const osThreadAttr_t led2_attributes = {
      .name = "LED2_Task",
      .stack_size = 128 * 4,
      .priority = (osPriority_t)osPriorityNormal,
  };
  led2Handle = osThreadNew(StartLED2Task, NULL, &led2_attributes);
}
```

CubeMX 界面上的栈大小单位是“字”，生成的 `osThreadAttr_t.stack_size` 单位是“字节”，所以 128 会写成 `128 * 4`。这个换算在后面估算内存时要一直记住。

### 2.3 两个任务的代码

在 `freertos.c` 的两个入口函数里写入：

```c
void StartLED1Task(void *argument)
{
  for (;;)
  {
    HAL_GPIO_TogglePin(GPIOB, GPIO_PIN_1);
    osDelay(500);
  }
}

void StartLED2Task(void *argument)
{
  for (;;)
  {
    HAL_GPIO_TogglePin(GPIOB, GPIO_PIN_5);
    osDelay(1000);
  }
}
```

编译下载后，两个 LED 以不同频率闪烁，互不影响。任务函数写成无限循环，是因为调度器只会在“任务主动让出 CPU”或“被更高优先级任务抢占”时切换。函数返回意味着这个任务再也回不到自己的循环，后续调度会失去上下文，通常触发断言或直接删除任务。确实需要结束任务时，用 `osThreadTerminate` 或 `osThreadExit`。

### 2.4 osDelay 与 HAL_Delay

两个延时函数名字相近，行为差别很大。

`HAL_Delay(500)` 在任务里是忙等：CPU 反复查询毫秒计数，直到时间到。这 500 ms 里任务一直处于运行态，同优先级或更低优先级的任务拿不到 CPU，低功耗也无从谈起。

`osDelay(500)` 把当前任务从就绪列表移到延时列表，任务进入阻塞态，调度器立刻切换到其他任务；500 个节拍后，内核再把任务移回就绪列表。延时期间 CPU 完全让给别人。

在 FreeRTOS 任务中，所有“等待一段时间”的场合都应使用 `osDelay`。`HAL_Delay` 只适合在调度器启动前的初始化阶段使用。

## 3 任务与调度器

### 3.1 任务的组成

一个 FreeRTOS 任务由三部分组成：

- **任务函数**：任务要执行的代码，形式为 `void func(void *argument)`，内部是一个不返回的循环。
- **任务栈**：保存局部变量、函数调用链和切换时的寄存器现场。每个任务有独立的栈。
- **任务控制块（TCB）**：记录任务状态、优先级、栈顶指针、事件列表项等内核信息。

`osThreadNew` 在 CMSIS-OS 里叫“线程”，在 FreeRTOS 内核里就是任务，两者是同一个东西。CMSIS-OS 只是对 FreeRTOS 原生 API 的一层封装，`osThreadNew` 最终调用 `xTaskCreate`。

创建任务时需要给出优先级和栈大小。优先级决定谁先运行，栈大小决定这个任务能嵌套多深的函数调用、放多大的局部数组。栈给少了会溢出，给多了浪费 SRAM。

### 3.2 上下文切换

CPU 只有一个核，同一时刻只能执行一条指令。两个任务“同时运行”，实际是调度器让 CPU 在两者之间快速轮换。轮换的关键是保存和恢复寄存器。

Cortex-M3 的寄存器里，有三个与切换直接相关：

- **PC（Program Counter）**：指向下一条要执行的指令。保存了 PC，就知道任务执行到了哪里。
- **SP（Stack Pointer）**：指向当前任务栈顶。每个任务有自己的栈，切换时 SP 也要换。
- **LR（Link Register）**：保存函数返回地址。

切换过程可以用下面的顺序表示：

```mermaid
sequenceDiagram
    participant A as 任务A
    participant K as 调度器
    participant B as 任务B
    A->>K: 时间片用完或被抢占
    K->>K: 把 A 的寄存器压入 A 的任务栈
    K->>B: 从 B 的任务栈恢复寄存器
    Note over B: PC 指向 B 上次停下的指令，SP 换成 B 的栈顶
    B->>K: 运行到阻塞或时间片用完
    K->>K: 把 B 的寄存器压入 B 的任务栈
    K->>A: 恢复 A 的寄存器，继续执行
```

对 CPU 来说，每次恢复现场都像什么都没发生过：PC 接着上次的指令，SP 回到自己的栈，通用寄存器恢复原值。任务不知道自己中途被换下去过。FreeRTOS 的任务切换，本质就是这套“保存现场—恢复现场”的反复执行。

### 3.3 优先级与时间片

FreeRTOS 的优先级数值越大，优先级越高。CMSIS-OS 用 `osPriorityLow`、`osPriorityNormal`、`osPriorityHigh` 这类枚举，底层会映射成 FreeRTOS 的数值优先级。

调度规则有两条：

- **抢占式**：更高优先级的任务进入就绪态时，如果当前任务优先级更低，调度器立即切换。高优先级任务不必等低优先级任务让出 CPU。
- **同优先级轮转**：优先级相同的任务按时间片轮流运行。每个时间片默认 1 个系统节拍，节拍频率 1000 Hz 时就是 1 ms。时间片用完，当前任务被移到同优先级就绪列表的末尾，下一个任务上 CPU。

时间片轮转让两个同优先级任务看起来在并行推进，但任何时刻只有一个任务真正执行。如果某个任务在时间片内主动阻塞（例如 `osDelay`），它会立刻让出 CPU，不必等时间片耗尽。

优先级不是越高越好。高优先级任务如果长期不让出 CPU，低优先级任务会饿死；所有任务都设成高优先级，等于没有优先级。工程上的常见分配是：按键、串口命令等输入处理任务优先级较高，控制运算任务次之，显示和日志任务最低。

### 3.4 任务栈

任务栈里放三类东西：函数调用的返回地址和局部变量、中断嵌套时的现场、任务切换时保存的寄存器。栈溢出不会报警，它会悄悄覆盖相邻内存，表现出来可能是某个变量莫名其妙变了值，或者程序跑飞。

CubeMX 中任务栈大小以字为单位。128 字等于 512 字节，对一个只做 GPIO 翻转和延时的任务足够；如果任务里有 `printf`、浮点运算、大数组或深层递归，512 字节很快就不够。`printf` 本身会占用较多栈空间，串口打印任务建议从 256 字起步。

FreeRTOS 提供栈水位查询：

```c
UBaseType_t free_words = uxTaskGetStackHighWaterMark(led1Handle);
```

返回值是任务运行以来栈剩余的最小值，单位是字。这个值接近 0，说明栈快要溢出，应增大栈或减少局部变量。

## 4 任务状态

### 4.1 四种状态

一个任务在生命周期里只会处于四种状态之一：

- **运行 Running**：正在占用 CPU。
- **就绪 Ready**：条件已满足，等待调度器分配 CPU。
- **阻塞 Blocked**：在等待某个事件或延时，事件未到之前不参与调度。
- **挂起 Suspended**：被显式挂起，不参与调度，也不会因为超时自动恢复。

状态转换关系如下：

```mermaid
stateDiagram-v2
    state "就绪 Ready" as Ready
    state "运行 Running" as Running
    state "阻塞 Blocked" as Blocked
    state "挂起 Suspended" as Suspended
    state "删除 Deleted" as Deleted

    [*] --> Ready: 创建任务
    Ready --> Running: 调度器选中
    Running --> Ready: 时间片用完或被更高优先级抢占
    Running --> Blocked: osDelay 或等待队列、信号量
    Blocked --> Ready: 超时或等待的事件到达
    Running --> Suspended: osThreadSuspend
    Ready --> Suspended: osThreadSuspend
    Blocked --> Suspended: osThreadSuspend
    Suspended --> Ready: osThreadResume
    Running --> Deleted: osThreadTerminate
    Ready --> Deleted: osThreadTerminate
    Blocked --> Deleted: osThreadTerminate
    Suspended --> Deleted: osThreadTerminate
```

两个容易混淆的地方：

阻塞是任务主动让出 CPU 的正常方式。`osDelay(500)` 让任务阻塞 500 ms，队列为空时 `osMessageQueueGet` 让任务阻塞等待数据，信号量不可用时 `osSemaphoreAcquire` 让任务阻塞等待释放。阻塞有超时，超时后任务回到就绪态。

挂起是外部强制。`osThreadSuspend` 把一个任务从任何状态拉到挂起态，它不再参与调度，也不响应超时；只有 `osThreadResume` 能把它拉回就绪态。挂起常用于调试、暂停某个功能或低功耗管理。

### 4.2 状态查询与控制 API

CMSIS-OS 与 FreeRTOS 原生 API 的对应关系：

| 操作 | CMSIS-OS V2 | FreeRTOS 原生 |
| --- | --- | --- |
| 延时 | `osDelay(ms)` | `vTaskDelay(pdMS_TO_TICKS(ms))` |
| 挂起任务 | `osThreadSuspend(handle)` | `vTaskSuspend(handle)` |
| 恢复任务 | `osThreadResume(handle)` | `vTaskResume(handle)` |
| 删除任务 | `osThreadTerminate(handle)` | `vTaskDelete(handle)` |
| 查询状态 | `osThreadGetState(handle)` | `eTaskGetState(handle)` |
| 主动让出 CPU | `osThreadYield()` | `taskYIELD()` |

`eTaskGetState` 的返回值是枚举：

```c
typedef enum
{
    eRunning = 0,
    eReady,
    eBlocked,
    eSuspended,
    eDeleted,
    eInvalid
} eTaskState;
```

把状态转成字符串，便于在 OLED 或串口上观察：

```c
const char *StateName(TaskHandle_t handle)
{
    switch (eTaskGetState(handle))
    {
    case eRunning:   return "Running";
    case eReady:     return "Ready";
    case eBlocked:   return "Blocked";
    case eSuspended: return "Suspended";
    case eDeleted:   return "Deleted";
    default:         return "Invalid";
    }
}
```

`eTaskGetState` 要包含 `task.h`。传入的句柄必须是有效任务；任务被删除后句柄失效，再查询会得到未定义结果，所以动态创建的任务在查询前要先判断句柄是否为空。

CubeMX 的 CMSIS_V2 封装把 FreeRTOS 原生任务句柄直接作为 `osThreadId_t` 返回，查询状态时可以强制转换：

```c
eTaskState s = eTaskGetState((TaskHandle_t)led1Handle);
```

也可以使用 CMSIS 的 `osThreadGetState`，但它返回的状态枚举没有单独的 Suspended，挂起的任务会并入 Blocked，无法区分“延时等待”和“被挂起”。需要精确显示四种状态时，用原生 `eTaskGetState`。

### 4.3 案例：OLED 显示任务状态

开发板上有 OLED、LED1、LED2、按键 A、按键 B。设计四个任务：

- **显示任务**：每 200 ms 查询 LED1、LED2 的状态，在 OLED 上显示状态字符串。
- **LED1 任务**：每 500 ms 翻转 PB1。
- **LED2 任务**：每 1000 ms 翻转 PB5，初始不创建。
- **按键任务**：按键 A 挂起/恢复 LED1 任务；按键 B 动态创建/删除 LED2 任务。

按键任务的核心逻辑：

```c
static const osThreadAttr_t led2Attr = {
    .name = "LED2_Task",
    .stack_size = 128 * 4,
    .priority = (osPriority_t)osPriorityNormal,
};

void StartKeyTask(void *argument)
{
    for (;;)
    {
        if (KeyA_Pressed())
        {
            if (eTaskGetState((TaskHandle_t)led1Handle) == eSuspended)
                osThreadResume(led1Handle);
            else
                osThreadSuspend(led1Handle);
        }

        if (KeyB_Pressed())
        {
            if (led2Handle == NULL)
            {
                led2Handle = osThreadNew(StartLED2Task, NULL, &led2Attr);
            }
            else
            {
                osThreadTerminate(led2Handle);
                led2Handle = NULL;
            }
        }

        osDelay(20);
    }
}
```

显示任务查询：

```c
void StartDisplayTask(void *argument)
{
    char line[32];
    for (;;)
    {
        snprintf(line, sizeof(line), "LED1: %s", StateName((TaskHandle_t)led1Handle));
        OLED_ShowString(0, 0, line, 16);

        if (led2Handle == NULL)
            snprintf(line, sizeof(line), "LED2: NotCreated");
        else
            snprintf(line, sizeof(line), "LED2: %s", StateName((TaskHandle_t)led2Handle));
        OLED_ShowString(0, 16, line, 16);

        OLED_Refresh();
        osDelay(200);
    }
}
```

运行后会看到：LED1 大部分时间显示 `Blocked`，因为它每 500 ms 才运行一次，其余时间卡在 `osDelay`；按下按键 A 后变成 `Suspended`，LED 停止闪烁；再按一次恢复 `Blocked`。LED2 初始显示 `NotCreated`，按下按键 B 后创建并显示 `Blocked`，再按一次删除，回到 `NotCreated`。

这个案例说明了两件事：阻塞是任务运行的常态，不是故障；任务句柄在删除后必须置空，否则后续查询和删除都作用在野指针上。

## 5 任务间通信总览

### 5.1 三类需求

任务之间需要协作，动机可以归成三类。

**数据传递**：采样任务把 ADC 值交给处理任务，处理任务把显示内容交给显示任务。数据有方向，有生产者，有消费者。

**事件同步**：任务 A 必须等任务 B 完成初始化后才能上传数据；中断检测到按键后通知按键任务去消抖。传递的不是数据，而是“某件事发生了”。

**资源竞争**：两个任务都要用同一个串口发送数据，一个任务发到一半被另一个任务抢走，输出就会交错。资源同一时刻只能服务一个任务，需要一种机制让任务排队使用。

资源竞争可以看作同步的子集：用互斥或信号量让任务按顺序访问，竞争就解决了。故任务间通信的机制可以分成两大类：同步机制和通信机制，同步关注“何时执行”，通信关注“传递什么”。

### 5.2 机制地图

FreeRTOS 提供的机制及适用场景：

| 机制 | 传递内容 | 典型用途 | 备注 |
| --- | --- | --- | --- |
| 队列 Queue | 定长数据项的副本 | 任务间传数据、串口缓冲 | 多生产者多消费者 |
| 二值信号量 Binary Semaphore | 一个事件或一个资源的状态 | 中断通知任务、单资源互斥 | 无优先级继承 |
| 计数信号量 Counting Semaphore | 计数值 | 多资源池、事件累计 | 可记录多次事件 |
| 互斥锁 Mutex | 所有权 | 保护共享资源 | 带优先级继承，不能在中断用 |
| 事件组 Event Group | 多个事件位 | 等待多个事件组合 | 一个任务可等多个位 |
| 任务通知 Task Notification | 32 位值或计数 | 轻量级通知 | 一对一，速度最快 |
| 消息缓冲区 Message Buffer | 变长数据块 | 协议包、图像、配置包 | 自动维护消息边界 |
| 流缓冲区 Stream Buffer | 字节流 | 串口/DMA 连续数据 | 单生产者单消费者 |
| 队列集 Queue Set | 多个队列/信号量 | 同时等待多个来源 | 使用较少 |

### 5.3 选择方法

先给问题归类，再选机制。判断顺序可以写成决策树：

```mermaid
flowchart TD
    Q[要解决什么问题] --> D{需要传递数据吗}
    D -- 是 --> L{数据长度固定吗}
    L -- 是 --> Q1[队列]
    L -- 否 --> A{要求整包原子性吗}
    A -- 是 --> MB[消息缓冲区]
    A -- 否 --> SB[流缓冲区]
    D -- 否 --> S{需要计数多次事件或多个资源吗}
    S -- 是 --> CS[计数信号量]
    S -- 否 --> M{是保护共享资源吗}
    M -- 是 --> MUT[互斥锁]
    M -- 否 --> BS[二值信号量或任务通知]
```

四个步骤：描述问题（谁产生、谁消费、传什么、何时触发）、归类（数据、事件、资源）、选机制、编码实现。机制选错，代码往往也能跑，只是把简单问题做复杂，或者把该保护的资源漏在保护之外。

## 6 队列

### 6.1 队列的模型

**定义**：队列是一组固定大小的存储单元，按先进先出顺序排队。创建时指定单元个数和每个单元的字节数，任务把数据复制进队尾，从队头取出。

队列不绑定任务。一个队列可以有多个生产者，也可以有多个消费者；数据项里如果需要区分来源，由生产者自己在数据中加 ID 字段。

数据进入队列是复制，不是传地址。生产者把值复制进队列的存储单元，消费者再从队列复制出来。生产者在入队后修改自己的变量，不影响队列中已保存的副本。代价是每次收发都有一次内存拷贝，数据项越大，开销越大。

### 6.2 创建、发送、接收

CMSIS-OS V2 的接口：

```c
osMessageQueueId_t buttonQ;

buttonQ = osMessageQueueNew(10, sizeof(uint32_t), NULL);

uint32_t count = 1;
osMessageQueuePut(buttonQ, &count, 0, osWaitForever);

uint32_t rx;
osMessageQueueGet(buttonQ, &rx, NULL, osWaitForever);
```

`osMessageQueueNew(10, sizeof(uint32_t), NULL)` 创建 10 个单元、每单元 4 字节的队列，占用约 40 字节数据区，另加队列控制块。

FreeRTOS 原生接口：

```c
QueueHandle_t q = xQueueCreate(10, sizeof(uint32_t));
xQueueSend(q, &value, portMAX_DELAY);
xQueueReceive(q, &value, portMAX_DELAY);
```

`xQueueSend` 等价于 `xQueueSendToBack`，把数据放到队尾；`xQueueSendToFront` 把数据插到队头，用于紧急消息插队。`xQueuePeek` 读取队头数据但不移除，适合先看再决定是否处理。

FreeRTOS 还提供 `xQueueCreateStatic`，由调用者提供存储区和控制块，不在堆上分配。队列创建后长期存在、又不想让堆管理器参与的场景可以用它。

### 6.3 阻塞时间与返回值

发送和接收的最后一个参数是阻塞时间，单位是系统节拍。

- **0**：不等待。队列满时发送失败，队列空时接收失败，函数立刻返回。
- **有限的节拍数**：等待指定时间。超时仍不成功就返回失败。
- **`osWaitForever` / `portMAX_DELAY`**：无限等待，直到成功。任务在等待期间处于阻塞态，不占 CPU。

发送的返回值：

- `osOK` / `pdPASS`：写入成功。
- `osErrorResource` / `errQUEUE_FULL`：队列满且超时。
- `osErrorTimeout`：等待超时。

接收的返回值：

- `osOK` / `pdPASS`：取到数据。
- `osErrorResource` / `errQUEUE_EMPTY`：队列空且超时。
- `osErrorTimeout`：等待超时。

无限等待适合“没有数据就不该运行”的消费者。如果任务在等不到数据时还有别的事要做，就设一个有限超时，超时后返回，做完其他事再来取。

### 6.4 中断中的队列操作

中断服务程序不能阻塞，也不能调用可能引起阻塞的普通队列函数。FreeRTOS 为中断提供带 `FromISR` 后缀的版本：

```c
BaseType_t woken = pdFALSE;
uint8_t byte = rx_byte;

xQueueSendFromISR(commandQ, &byte, &woken);
portYIELD_FROM_ISR(woken);
```

`xQueueSendFromISR` 没有超时参数。如果发送导致更高优先级任务就绪，它把 `woken` 置为 `pdTRUE`，退出中断前调用 `portYIELD_FROM_ISR` 触发一次切换，让高优先级任务尽快运行。

CMSIS-OS 的 `osMessageQueuePut` 在任务和中断中都能调用，但中断中最后一个参数必须填 0：

```c
osMessageQueuePut(commandQ, &byte, 0, 0);
```

填 `osWaitForever` 或其他非零值，函数内部的断言会阻止调用，或者直接返回错误。中断不是任务，不能让中断进入阻塞态等队列空位。

### 6.5 案例：按键计数

需求：按键任务统计按下次数，数据处理任务每次按键处理一次，处理耗时 1 秒，完成后串口输出当前次数。

用全局变量实现，会出现两个典型错误。消费者每 10 ms 检查一次全局标志：如果 1 秒内快速按 3 次，标志只置位一次，3 次按键被合并成 1 次处理；如果按住不放，标志一直为 1，消费者每秒处理一次，同一次按键被重复处理。事件丢失和事件重复同时出现。

队列把“按下”变成一条排队的数据：

```c
osMessageQueueId_t buttonQ;

void StartKeyTask(void *argument)
{
    uint32_t count = 0;
    for (;;)
    {
        if (Key_Pressed())
        {
            count++;
            osMessageQueuePut(buttonQ, &count, 0, osWaitForever);
        }
        osDelay(10);
    }
}

void StartProcessTask(void *argument)
{
    uint32_t count;
    for (;;)
    {
        if (osMessageQueueGet(buttonQ, &count, NULL, osWaitForever) == osOK)
        {
            osDelay(1000);
            printf("count=%lu\r\n", count);
        }
    }
}
```

按 3 次，队列里排 3 条数据，消费者依次处理 3 次；按住不放，只在按下沿入队一次；消费者处理慢时，数据在队列里排队，不会丢。消费者在队列空时阻塞，不再每 10 ms 轮询。

队列长度是有限的。生产速度长期高于消费速度，队列会满，发送按阻塞时间策略失败或等待。长度要按最坏情况下的积压量估算，同时考虑 SRAM 预算。

### 6.6 传递结构体与指针

队列的单元可以是结构体。把小灯颜色和开关状态打包：

```c
typedef enum { LED_RED, LED_GREEN, LED_BLUE } LedColor;
typedef enum { LED_OFF, LED_ON } LedState;

typedef struct
{
    LedColor color;
    LedState state;
} LedMessage;

osMessageQueueId_t ledQ;   /* 单元类型：LedMessage */
```

发送时直接把结构体变量的地址交给队列，队列会复制整个结构体：

```c
LedMessage msg = { LED_RED, LED_ON };
osMessageQueuePut(ledQ, &msg, 0, osWaitForever);
```

结构体较大时，复制开销随之增大。工程上常改为传递指针，此时队列的单元类型是 `LedMessage *`：

```c
osMessageQueueId_t ledQ;   /* 单元类型：LedMessage * */

LedMessage *msg = pvPortMalloc(sizeof(LedMessage));
if (msg != NULL)
{
    msg->color = LED_RED;
    msg->state = LED_ON;
    osMessageQueuePut(ledQ, &msg, 0, osWaitForever);
}
```

第二个参数是 `&msg`，即指针变量自身的地址。队列复制的是 `msg` 的值，也就是它指向哪块内存，而不是结构体的内容。写成 `msg` 会把 `LedMessage *` 当成数据源，类型不匹配；写成 `&(*msg)` 则把结构体内容当成指针数据，同样错误。

指针入队后，生产者不能再修改或释放这块内存，消费者用完才释放。下面几种写法破坏了这条约定：

```c
/* 错误一：队列单元是 LedMessage *，这里却传了结构体的地址 */
LedMessage local = { LED_RED, LED_ON };
osMessageQueuePut(ledQ, &local, 0, osWaitForever);

/* 错误二：指针指向局部变量，函数返回后地址失效 */
LedMessage local;
LedMessage *p = &local;
osMessageQueuePut(ledQ, &p, 0, osWaitForever);

/* 错误三：反复复用同一块内存，队列里的数据被下一次发送覆盖 */
static LedMessage shared;
LedMessage *p = &shared;
p->color = LED_RED;
osMessageQueuePut(ledQ, &p, 0, osWaitForever);
```

错误一是类型错误，编译器的警告能拦住；错误二和错误三能编译通过，运行时才出问题。正确做法是每次动态申请一块内存，消费者用完释放：

```c
void StartLedTask(void *argument)
{
    LedMessage *msg;
    for (;;)
    {
        if (osMessageQueueGet(ledQ, &msg, NULL, osWaitForever) == osOK)
        {
            /* 根据 msg->color 和 msg->state 控制小灯 */
            vPortFree(msg);
        }
    }
}
```

`pvPortMalloc` 从 FreeRTOS 管理的堆中申请内存，配套的释放函数是 `vPortFree`。它与标准库 `malloc/free` 的区别在于堆的来源：`malloc` 用启动文件里定义的默认堆，`pvPortMalloc` 用 `configTOTAL_HEAP_SIZE` 指定的 FreeRTOS 堆。项目里选一种并保持一致，不要交叉释放。

只申请不释放就是内存泄漏。长时间运行的系统里，泄漏会逐步吃光堆，最后 `pvPortMalloc` 返回 `NULL`，任务拿不到内存，功能悄悄失效。

### 6.7 案例：串口命令缓冲区

上位机通过 USART2 发送命令帧：包头 `0xAA`、长度、若干组指令（颜色 + 开关）、校验和。传统做法是用环形缓冲区加两个索引，在中断里存字节，在主循环里解析。用队列可以更直接：串口中断每收到一个字节，就把字节塞进命令队列；命令任务从队列取字节，按协议拼帧、校验、执行。

中断回调：

```c
void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart)
{
    if (huart->Instance == USART2)
    {
        uint8_t byte = rx_byte;
        osMessageQueuePut(commandQ, &byte, 0, 0);   /* 中断中必须 0 超时 */
        HAL_UART_Receive_IT(&huart2, &rx_byte, 1);
    }
}
```

命令任务：

```c
void StartCommandTask(void *argument)
{
    uint8_t frame[32];
    uint32_t index = 0;
    uint8_t byte;

    for (;;)
    {
        if (osMessageQueueGet(commandQ, &byte, NULL, osWaitForever) != osOK)
            continue;

        if (index == 0 && byte != 0xAA)
            continue;                     /* 等包头 */

        frame[index++] = byte;

        if (index == 2)
        {
            if (frame[1] < 4 || frame[1] > sizeof(frame))
                index = 0;                /* 长度非法，重新找包头 */
        }
        else if (index >= 2 && index == frame[1])
        {
            if (ChecksumOk(frame, index))
                ExecuteFrame(frame, index);
            index = 0;
        }
    }
}
```

这个队列同时承担了缓冲和事件通知：命令任务平时阻塞在 `osMessageQueueGet`，串口来一个字节就醒来处理一个，处理完继续阻塞。队列长度按一帧的最大字节数再加余量设置，例如 32 或 64。

### 6.8 案例：光敏采集流水线

需求：光敏电阻接 ADC，周期性采集环境光；暗度超过 75% 时三灯全亮，50%～75% 亮两灯，20%～50% 亮一灯，低于 20% 全灭；OLED 实时显示光强曲线。

任务划分：

- **SensorTask**：每 100 ms 采样一次 ADC，把原始值写入光强队列。优先级中等。
- **ProcessTask**：从光强队列取 10 个样本做滑动平均，按阈值控制三路 LED，并把显示数据写入显示队列。优先级最高。
- **DisplayTask**：从显示队列取数据，刷新 OLED。优先级最低。

队列设计：

- `lightQ`：单元为 `uint16_t`，长度 10。ADC 是 12 位，原始值放得下；长度 10 用于缓冲高频采样，配合滑动平均抑制噪声。
- `displayQ`：单元为 `DisplayData` 结构体，包含滤波后的光强、LED 状态、暗度百分比，长度 5。

数据流是一条生产者—消费者链：SensorTask 是 `lightQ` 的生产者，ProcessTask 既是 `lightQ` 的消费者，又是 `displayQ` 的生产者，DisplayTask 是 `displayQ` 的消费者。

```c
typedef struct
{
    uint16_t light;
    uint8_t  ledMask;
    uint8_t  darkness;
} DisplayData;

void StartSensorTask(void *argument)
{
    uint16_t raw;
    for (;;)
    {
        raw = ReadLightAdc();
        osMessageQueuePut(lightQ, &raw, 0, 0);
        osDelay(100);
    }
}

void StartProcessTask(void *argument)
{
    uint16_t raw;
    DisplayData data;
    for (;;)
    {
        if (osMessageQueueGet(lightQ, &raw, NULL, osWaitForever) == osOK)
        {
            data.light = SlidingAverage(raw);
            data.darkness = ToDarkness(data.light);
            data.ledMask = DecideLeds(data.darkness);
            ApplyLeds(data.ledMask);
            osMessageQueuePut(displayQ, &data, 0, 0);
        }
    }
}
```

优先级分配的理由：ProcessTask 决定灯的亮灭，直接影响控制效果，给最高；SensorTask 负责采样，周期固定，给中等；DisplayTask 只给人看，刷新一次耗时较长，给最低。显示任务占用 CPU 时间较长，如果给它高优先级，会拖慢采样和控制。

## 7 信号量

### 7.1 信号量是计数器

**定义**：信号量是一个由内核维护的计数器。任务调用 `give/release` 让计数加一，调用 `take/acquire` 让计数减一；计数为零时，取用者阻塞等待，直到有人释放。

信号量不传递数据。它只回答一个问题：现在能不能用，或者某件事发生了没有。银行取号机是一个直观类比：窗口数量固定，取到号的人才能办业务，没号的人在等候区等，窗口空出来叫下一个号。

队列和信号量的差别在用途：队列传数据，信号量传“许可”或“事件”。信号量的 `give` 和 `take` 是原子操作，不会被其他任务或中断打断，要么成功，要么不成功，不存在“减到一半”的中间状态。

### 7.2 二值与计数

**二值信号量**的计数只能取 0 或 1。初始值为 0 表示资源初始不可用，任务想用就得等别人释放；初始值为 1 表示资源初始可用，第一个任务可以直接取用。

在 FreeRTOS 内部，二值信号量用长度为 1、单元大小为 0 的队列实现。它没有数据存储区，只用队列的“当前有多少项”属性表示 0 或 1。故二值信号量适合通知单个事件，或保护单个资源。

**计数信号量**把上限放开，可以设成 10、20。它有两种用法：

- **盘点事件**：每发生一次事件就 `release` 一次，计数加一；消费者每处理一次就 `acquire` 一次，计数减一。事件发生几次，就处理几次，不会像二值信号量那样把多次事件合并成一次。
- **管理多资源**：系统有 3 个相同的加密芯片、10 个停车位、5 个网络连接，创建计数信号量时把最大值和初始值都设为资源数。任务使用资源前 `acquire`，计数减一；用完 `release`，计数加一。计数为零时，后来的任务阻塞等待。

### 7.3 API

CMSIS-OS V2：

```c
osSemaphoreId_t alarmSem;
osSemaphoreId_t parkingSem;

alarmSem   = osSemaphoreNew(1, 0, NULL);    /* 二值，初始不可用 */
parkingSem = osSemaphoreNew(10, 10, NULL);  /* 计数，最大 10，初始 10 */

osSemaphoreAcquire(alarmSem, osWaitForever);
osSemaphoreRelease(alarmSem);

uint32_t count = osSemaphoreGetCount(parkingSem);
```

FreeRTOS 原生：

```c
SemaphoreHandle_t bin = xSemaphoreCreateBinary();          /* 初始 0 */
SemaphoreHandle_t cnt = xSemaphoreCreateCounting(10, 10);  /* 最大 10，初始 10 */

xSemaphoreTake(bin, portMAX_DELAY);
xSemaphoreGive(bin);
```

`xSemaphoreCreateBinary()` 创建的信号量初始不可用，这一点与某些资料里“创建后即可用”的说法不同。要让二值信号量初始可用，创建后先 `give` 一次，或用计数信号量 `xSemaphoreCreateCounting(1, 1)`。

中断中的释放使用 `FromISR` 版本：

```c
BaseType_t woken = pdFALSE;
xSemaphoreGiveFromISR(alarmSem, &woken);
portYIELD_FROM_ISR(woken);
```

CMSIS-OS 的 `osSemaphoreRelease` 在中断中也能调用，但不能有阻塞等待。

### 7.4 案例：中断通知任务

温度超限报警。ADC 采样在中断里完成，温度超过上限时置位一个标志；报警任务平时阻塞，收到通知后执行报警动作。

```c
osSemaphoreId_t alarmSem;

void HAL_ADC_ConvCpltCallback(ADC_HandleTypeDef *hadc)
{
    if (Temperature() > LIMIT)
    {
        osSemaphoreRelease(alarmSem);
    }
}

void StartAlarmTask(void *argument)
{
    for (;;)
    {
        if (osSemaphoreAcquire(alarmSem, osWaitForever) == osOK)
        {
            BeepOn();
            FanOn();
        }
    }
}
```

为什么不在中断里直接报警？中断的原则是快进快出。蜂鸣器、风扇、串口输出都可能耗时，放在中断里会拉长中断响应时间，影响其他中断和任务。中断只做最短的通知：释放信号量；具体处理交给任务。

二值信号量的局限也在这里：如果温度在报警任务处理期间又超限多次，二值信号量的计数只会是 1，多次事件被合并。报警场景可以接受（一直报警即可），如果需要“超限几次就处理几次”，应改用计数信号量。

### 7.5 案例：停车场

停车场有 10 个车位，按键 A 模拟一辆车进场，按键 B 模拟一辆车出场，OLED 显示剩余车位。

```c
osSemaphoreId_t parkingSem;   /* osSemaphoreNew(10, 10, NULL) */

void StartKeyTask(void *argument)
{
    for (;;)
    {
        if (KeyA_Pressed())
        {
            if (osSemaphoreAcquire(parkingSem, 0) == osOK)
                OLED_ShowMessage("Car in");
            else
                OLED_ShowMessage("Parking full");
        }

        if (KeyB_Pressed())
        {
            if (osSemaphoreRelease(parkingSem) == osOK)
                OLED_ShowMessage("Car out");
            else
                OLED_ShowMessage("Parking empty");
        }

        OLED_ShowNumber(0, 32, osSemaphoreGetCount(parkingSem));
        osDelay(20);
    }
}
```

初始计数为 10，前 10 次按键 A 都能取到，计数从 10 减到 0；第 11 次取不到，提示满位。按键 B 释放一次，计数加一，最多加回 10；超过上限的释放返回 `osErrorResource`，提示已空。

这个案例只用了一个计数信号量，替代了“剩余车位数”这个共享变量。读写计数的操作由内核保证原子性，不需要额外的临界区保护。

### 7.6 案例：加密芯片资源池

系统外挂 3 片相同的加密芯片，多个任务都需要用芯片做加解密。芯片同一时刻只能被一个任务使用，用计数信号量管理：

```c
osSemaphoreId_t cryptoSem;   /* osSemaphoreNew(3, 3, NULL) */

void StartCryptoTask(void *argument)
{
    for (;;)
    {
        if (osSemaphoreAcquire(cryptoSem, osWaitForever) == osOK)
        {
            Crypto_Encrypt(data, len);   /* 占用一片芯片 */
            osDelay(10000);              /* 模拟芯片工作 10 秒 */
            osSemaphoreRelease(cryptoSem);
        }
        osDelay(1000);
    }
}
```

三个任务同时运行时，计数从 3 减到 0；第四个任务（例如导弹发射任务）再来取，取不到就阻塞。某个任务用完释放，计数加一，阻塞的任务被唤醒，取到资源继续执行。资源数、占用时长、等待行为都由计数信号量的初值和任务代码决定，不需要额外的状态机。

这个案例还暴露了一个衍生问题：多个任务共用串口打印时，一个任务释放信号量后正在打印，时间片到期，另一个刚被唤醒的任务也去打印，串口状态还是忙，输出就会丢失。资源保护的粒度要覆盖整个使用区间，而不仅是“获取资源”这一瞬间。串口这类单资源，用二值信号量或互斥锁保护更合适。

### 7.7 使用边界

信号量用错，常见的有四种。

**把二值信号量当计数信号量**。系统有 3 个资源，却用最大值 1 的二值信号量管理，最多只有一个任务能同时使用，另外两个资源闲置。资源数大于 1，就选计数信号量。

**忘记释放**。任务 `acquire` 后中途 `return`、跳过了 `release`，计数永远少一，其他任务永久阻塞。获取和释放要成对出现，最好让它们在同一个函数内、同一层缩进里，方便检查。

**死锁**。任务 A 持有信号量 1，等待信号量 2；任务 B 持有信号量 2，等待信号量 1。两者互相等待，谁也无法推进。避免方法是给所有共享资源规定统一的获取顺序，或者获取第二个资源时设置超时，超时就释放已持有的资源再重试。

**超时设置不合理**。超时太短，资源只是短暂占用就误判失败；超时太长，任务在被占用的资源上空等，响应变慢。超时值要按资源的最长占用时间和任务的实时要求来定，无法确定时先用有限超时加日志观察。

## 8 互斥锁

### 8.1 优先级反转

三个任务：低优先级任务 L 负责写日志，中优先级任务 M 负责计算，高优先级任务 H 负责报警。L 先拿到串口资源，正在写日志；H 发生紧急事件，需要串口发报警，但串口被 L 占用，H 阻塞等待；此时 M 的就绪条件满足，抢占了 L 的 CPU。

结果：H 等 L，L 等 M，M 的优先级比 H 低，H 却被迫等 M 运行完。高优先级任务的响应时间被中优先级任务拉长，这种现象叫优先级反转。

```text
L 持有串口，运行
H 就绪，需要串口，阻塞
M 就绪，抢占 L（M 的优先级高于 L）
M 长时间计算，L 得不到 CPU，无法释放串口
H 继续等 L，实际在等 M
```

优先级反转不是逻辑错误，是调度顺序造成的。它出现的条件是：低优先级任务持有高优先级任务需要的资源，且中间有中优先级任务可运行。概率不高，但一旦出现，表现为偶发的响应延迟，很难复现。

### 8.2 优先级继承

互斥锁（Mutex）是带优先级继承的二值信号量。当高优先级任务 H 尝试获取被低优先级任务 L 持有的互斥锁时，内核临时把 L 的优先级提升到与 H 相同。这样 M 无法再抢占 L，L 能尽快执行完临界区、释放锁，H 随即拿到锁。L 释放锁后，优先级恢复原值。

优先级继承缓解了反转，但没有消除等待：H 仍然要等 L 用完资源。资源本身不能中途换人使用，这段等待无法避免；互斥锁保证等待时间只取决于 L 的临界区长度，不再受 M 影响。

### 8.3 API 与实验

CMSIS-OS V2：

```c
osMutexId_t uartMutex = osMutexNew(NULL);

osMutexAcquire(uartMutex, osWaitForever);
/* 临界区：访问共享资源 */
osMutexRelease(uartMutex);
```

FreeRTOS 原生：

```c
SemaphoreHandle_t m = xSemaphoreCreateMutex();
xSemaphoreTake(m, portMAX_DELAY);
xSemaphoreGive(m);
```

实验工程配置三个任务和四个同步对象：

- `LogTask`：优先级 Low，每 500 ms 取串口互斥锁，打印日志，延时 500 ms 后释放。
- `AlarmTask`：优先级 High，等待危险信号量，收到后取串口互斥锁，打印报警，释放。
- `CalcTask`：优先级 Normal，等待测试信号量，收到后用 `HAL_Delay` 忙等几秒，模拟长时间计算。
- `dangerSem`、`testSem`：二值信号量，按键中断里分别释放，触发报警和计算。
- `uartSem` 或 `uartMutex`：保护串口。

先用二值信号量保护串口，按一下按键：报警信息要等好几秒才打印，日志任务被中优先级计算任务压住，无法释放串口。把保护对象换成互斥锁，再按按键：报警信息很快打印，日志任务因为继承了高优先级，先于计算任务完成临界区并释放锁。

实验里故意让日志任务在释放锁前延时 500 ms，是为了拉长临界区、提高触发反转的概率。实际工程应反过来：尽可能晚获取锁，尽可能早释放锁，临界区里只放真正需要保护的资源操作。

### 8.4 与二值信号量的区别

| 对比项 | 二值信号量 | 互斥锁 |
| --- | --- | --- |
| 优先级继承 | 无 | 有 |
| 所有权 | 无，任何任务可释放 | 有，谁获取谁释放 |
| 中断中使用 | 可以 `GiveFromISR` | 不可以 |
| 典型用途 | 事件通知、单资源互斥 | 共享资源保护 |
| 初始状态 | 常为 0，等待事件 | 创建即可用 |

互斥锁的所有权是硬约束：任务 A 获取的锁，任务 B 不能释放。中断不是任务，内核无法记录中断的所有权，故互斥锁不能在中断中获取或释放。事件通知用二值信号量，共享资源保护用互斥锁，两者不要混用。

## 9 消息缓冲区

### 9.1 变长数据的原子传输

队列的每个单元大小固定，适合定长数据。图像、协议包、配置包的长度经常变化，用队列要么按最大长度分配，浪费内存；要么拆成多段，接收方还要自己拼包。

**定义**：消息缓冲区（Message Buffer）在字节流之上增加长度头，每次发送把“长度 + 数据”作为一个整体写入，接收时先读长度，再按长度取走整块数据。消息要么完整到达，要么完全失败，不会出现只收到一半的情况。

长度头在 32 位平台上默认占 4 字节。发送 288 字节的位图，实际占用 292 字节。消息缓冲区基于流缓冲区实现，流缓冲区负责字节的连续存储，消息缓冲区在每次写入前加上长度信息，从而维护消息边界。

### 9.2 与队列、流缓冲区的对比

| 对比项 | 队列 | 流缓冲区 | 消息缓冲区 |
| --- | --- | --- | --- |
| 数据单位 | 定长数据项 | 字节流 | 变长消息 |
| 消息边界 | 天然有（每项一条） | 无 | 有，长度头维护 |
| 原子性 | 单条数据项原子 | 不保证整包 | 整包原子 |
| 典型用途 | 数值、结构体、命令 | 串口/DMA 字节流 | 协议包、图像、配置包 |
| 内存开销 | 长度 × 单元大小 | 连续字节区 | 数据 + 4 字节长度头 |

选择顺序：定长数据用队列；只关心字节流、不需要边界用流缓冲区；需要整包原子性、长度可变用消息缓冲区。

### 9.3 API

消息缓冲区使用 FreeRTOS 原生 API，CMSIS-OS V2 没有对应封装。需要包含 `FreeRTOS.h` 和 `message_buffer.h`。

```c
MessageBufferHandle_t mb = xMessageBufferCreate(512);

size_t sent = xMessageBufferSend(mb, data, length, timeout);
size_t received = xMessageBufferReceive(mb, buffer, buffer_size, timeout);
```

`xMessageBufferSend` 返回实际写入的字节数，空间不足时返回 0；`xMessageBufferReceive` 返回读出的字节数，超时返回 0。发送和接收都支持阻塞，超时参数与队列一致。中断中使用 `xMessageBufferSendFromISR` 和 `xMessageBufferReceiveFromISR`。

消息缓冲区总容量要大于“最大消息长度 + 长度头”。发送前可用 `xMessageBufferSpacesAvailable` 查询剩余空间。频繁发送很小的消息会产生较多长度头开销，也可能造成内部碎片；小块定长数据仍应优先用队列。

### 9.4 案例：表情图片显示

按键 A 显示 48×48 笑脸，按键 B 显示 32×32 哭脸，OLED 通过 I2C 刷新。两张图的数据长度不同，适合用消息缓冲区传递。

位图按行打包，1 位表示一个像素。48×48 的位图占 48 × 48 / 8 = 288 字节，32×32 占 128 字节。加上 4 字节长度头，消息缓冲区至少需要 292 字节；取 512 字节留余量。

```c
MessageBufferHandle_t emojiMb;

void StartKeyTask(void *argument)
{
    for (;;)
    {
        if (KeyA_Pressed())
            xMessageBufferSend(emojiMb, smileData, sizeof(smileData), 0);
        if (KeyB_Pressed())
            xMessageBufferSend(emojiMb, cryData, sizeof(cryData), 0);
        osDelay(20);
    }
}

void StartDisplayTask(void *argument)
{
    uint8_t buf[300];
    for (;;)
    {
        size_t n = xMessageBufferReceive(emojiMb, buf, sizeof(buf), portMAX_DELAY);
        if (n == sizeof(smileData))
        {
            OLED_ClearArea(0, 0, 48, 48);
            OLED_DrawBitmap(0, 0, 48, 48, buf);
        }
        else if (n == sizeof(cryData))
        {
            OLED_ClearArea(0, 0, 48, 48);
            OLED_DrawBitmap(0, 0, 32, 32, buf);
        }
    }
}
```

接收方先按 48×48 的区域清屏，再根据实际长度画图。如果先画 48×48 笑脸再画 32×32 哭脸而不清屏，笑脸的残留像素会留在哭脸周围。清屏区域按最大图像尺寸固定，绘制区域按实际长度决定，逻辑简单，刷新量也可控。

位图数据可以用取模软件生成：导入 BMP 图片，设置数据前缀 `0x`、数据后缀逗号、行前缀空、行后缀逗号，输出一维数组，数组的排列顺序要与 OLED 驱动的显示函数一致。

## 10 其他机制与内存管理

### 10.1 事件组

事件组用一个 32 位变量记录多个事件位（可用位受 `configUSE_16_BIT_TICKS` 影响，通常 24 位），任务可以等待一个或多个位同时成立。

```c
EventGroupHandle_t eg = xEventGroupCreate();

xEventGroupSetBits(eg, BIT0 | BIT1);
EventBits_t bits = xEventGroupWaitBits(eg, BIT0 | BIT1, pdTRUE, pdTRUE, portMAX_DELAY);
```

最后一个 `pdTRUE` 表示“所有指定位都成立才返回”，改成 `pdFALSE` 表示“任意一位成立就返回”。事件组适合“WIFI 初始化完成、传感器就绪、云端连接成功”这类多条件汇合的场景。CMSIS-OS 对应 `osEventFlagsNew/Set/Wait`。

### 10.2 任务通知

任务通知直接修改目标任务的控制块，不经过队列，速度比队列和信号量都快。每个任务有一个 32 位通知值和一个通知状态，可以模拟二值信号量、计数信号量、事件标志或邮箱。

```c
/* 发送方 */
xTaskNotifyGive(workerHandle);

/* 接收方 */
ulTaskNotifyTake(pdTRUE, portMAX_DELAY);
```

限制是一对一：通知必须指定接收任务，不能像队列那样多个消费者竞争。CMSIS-OS 用 `osThreadFlagsSet` 和 `osThreadFlagsWait`。任务通知适合中断通知单个任务、任务间简单计数，不适合广播或多消费者。

### 10.3 流缓冲区与队列集

流缓冲区（Stream Buffer）是连续字节区，单生产者单消费者，支持触发阈值：接收方可以等“至少 N 字节”再唤醒。串口 DMA 接收常用它：DMA 把字节写入流缓冲区，任务按帧长读取。FreeRTOS 原生接口为 `xStreamBufferCreate/Send/Receive`，CMSIS-OS 没有封装。

队列集（Queue Set）允许一个任务同时等待多个队列或信号量，任意一个就绪就唤醒。适用于“既要处理串口命令，又要处理按键事件”的汇聚任务。接口为 `xQueueCreateSet`、`xQueueAddToSet`、`xQueueSelectFromSet`。

### 10.4 软件定时器

软件定时器由内核的定时器服务任务统一管理，到期时调用回调函数。它不是硬件定时器，精度受节拍和任务调度影响，不适合微秒级或硬实时场合。

```c
TimerHandle_t t = xTimerCreate("blink", pdMS_TO_TICKS(500), pdTRUE, NULL, BlinkCallback);
xTimerStart(t, 0);
```

CMSIS-OS 对应 `osTimerNew` 和 `osTimerStart`。回调函数运行在定时器服务任务上下文，不能阻塞，不能调用可能阻塞的 API。

### 10.5 内存管理

FreeRTOS 提供五种堆管理方案，放在 `portable/MemMang` 下：

- **heap_1**：只分配不释放，适合创建后永不删除的对象。
- **heap_2**：支持释放，但不合并相邻空闲块，容易碎片化。
- **heap_3**：包装标准库 `malloc/free`，通过挂起调度器保证线程安全。
- **heap_4**：支持释放并合并相邻空闲块，最常用。
- **heap_5**：在 heap_4 基础上支持多块不连续内存区域。

CubeMX 工程常见配置是 heap_4，具体以工程中的 `heap_x.c` 为准。`pvPortMalloc/vPortFree` 从 FreeRTOS 堆分配，`malloc/free` 从启动文件定义的默认堆分配，两套堆不要混用。

堆大小由 `configTOTAL_HEAP_SIZE` 决定，单位是字节。任务栈、队列、信号量、消息缓冲区、`pvPortMalloc` 申请的内存都从这块堆里出。堆不够时创建任务或队列会失败，`pvPortMalloc` 返回 `NULL`。CubeMX 的 FreeRTOS 配置页会显示堆使用量，添加任务后出现红色报错，通常就是堆超了，要增大堆或减小任务栈。

栈大小以字为单位，堆大小以字节为单位。这两个单位在 CubeMX 界面上都不标，配置时容易混。

## 11 工程落点

### 11.1 任务划分与优先级

按“独立的事件源或独立的周期”划分任务。按键扫描、串口命令解析、ADC 采样、控制运算、显示刷新，各自是一个任务。不要把互不相关的逻辑塞进同一个任务，也不要把一个完整的功能拆得过碎，任务切换本身有开销。

优先级按响应紧迫程度分配：

- 按键、串口命令等输入处理任务优先级较高，避免漏事件。
- 控制运算任务高于显示和日志任务，保证控制周期。
- 显示、日志任务优先级最低，占用 CPU 时间长但不影响核心功能。
- 周期越短、截止时间越紧的任务，优先级越高，这条规则来自速率单调调度。

### 11.2 中断约束

中断服务程序只做三件事：读硬件状态、清中断标志、通知任务。耗时操作交给任务。

在中断中调用 FreeRTOS API 有三条约束：

- 使用带 `FromISR` 后缀的函数，CMSIS-OS 中用 `osMessageQueuePut`、`osSemaphoreRelease` 时超时参数填 0。
- 不在中断中获取互斥锁，不在中断中阻塞。
- 调用 FreeRTOS API 的中断，其 NVIC 优先级数值必须大于等于 `configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY`。STM32 的优先级数值越小，硬件优先级越高；该宏通常配置为 5，故中断优先级数值要设为 5 及以上。Cortex-M 上的 `configMAX_SYSCALL_INTERRUPT_PRIORITY` 由它左移到优先级寄存器的高位，两者是同一个限制的两种写法。优先级数值小于 5 的中断不能调用 FreeRTOS API，否则会破坏内核的临界区保护。

`portYIELD_FROM_ISR(woken)` 放在中断退出前，只有 `woken` 为 `pdTRUE` 时才真正触发切换，让被唤醒的高优先级任务立即运行，而不是等下一个节拍。

### 11.3 共享资源的使用顺序

多个任务共享一个资源时，先明确保护对象：串口、I2C 总线、SPI 总线、全局数据结构、外部芯片。每个共享资源配一个互斥锁或二值信号量，不要让一个锁保护多个不相关的资源。

使用原则：

- 尽可能晚获取锁，尽可能早释放锁。临界区只包住真正的资源操作，串口打印前的数据拼装放在锁外。
- 需要多个锁时，所有任务按同一顺序获取，避免循环等待。
- 获取第二个锁时设置超时，超时就释放已持有的锁再重试，避免死锁。
- 锁的持有者负责释放，不要跨任务释放。
- 中断与任务共享的资源，任务侧用二值信号量或临界区保护，不要用互斥锁。

### 11.4 内存与栈

任务栈从 FreeRTOS 堆中分配。栈大小的估算方法是：先给一个保守值，运行最坏路径后用 `uxTaskGetStackHighWaterMark` 查看剩余，再逐步调整。`printf`、浮点格式化、大局部数组是栈消耗大户。

动态创建的任务和队列，在确定不再使用时调用 `osThreadTerminate`、`osQueueDelete`、`osSemaphoreDelete` 释放。长时间运行的系统，反复创建删除会产生碎片，能静态创建的对象尽量静态创建，或在初始化阶段一次性创建。

`pvPortMalloc` 与 `vPortFree` 成对使用。中断中不要调用 `pvPortMalloc`，堆操作可能阻塞，也不保证中断安全。

### 11.5 观察运行状态

调试 FreeRTOS 程序，先看任务状态和栈水位，再看具体代码。支持 RTOS 感知的调试器（如 STM32CubeIDE、Ozone、CLion 配合 OpenOCD）可以直接列出所有任务、状态、优先级、栈使用量和队列长度，比在代码里打印更直观。

代码内可用的查询接口：

```c
eTaskState s = eTaskGetState(handle);                  /* 任务状态 */
UBaseType_t hw = uxTaskGetStackHighWaterMark(handle);  /* 栈最小剩余，单位字 */
UBaseType_t n = uxQueueMessagesWaiting(queue);         /* 队列当前项数 */
size_t free_heap = xPortGetFreeHeapSize();             /* 堆剩余字节数 */
```

这些值在运行中变化，适合在低优先级任务里周期打印，或在调试断点处查看。栈水位接近 0、堆剩余持续下降、队列长期接近满，都是需要调整配置的信号。

## 12 综合案例：环境光监测

### 12.1 需求与任务划分

光敏电阻接 ADC1 的 IN12 通道（PC2），三个 LED 接 PB0、PB1、PB5，OLED 接 I2C1。暗度超过 75% 时三灯全亮，50%～75% 亮两灯，20%～50% 亮一灯，低于 20% 全灭；OLED 显示当前光强和一条实时曲线。

三个任务：

- **SensorTask**：每 100 ms 读取 ADC，原始值写入 `lightQ`，优先级 Normal。
- **ProcessTask**：从 `lightQ` 取样本，10 点滑动平均，按阈值算 LED 掩码并输出，把显示数据写入 `displayQ`，优先级 High。
- **DisplayTask**：从 `displayQ` 取数据，刷新 OLED 数值和曲线，优先级 Low。

### 12.2 队列与数据流

```mermaid
flowchart LR
    S["SensorTask<br/>100 ms 采样"] -->|"lightQ uint16_t × 10"| P["ProcessTask<br/>滤波与阈值判断"]
    P -->|"displayQ DisplayData × 5"| D["DisplayTask<br/>OLED 刷新"]
    P --> L["三路 LED"]
```

`lightQ` 的长度取 10，与滑动平均窗口一致，采样速度再快也有缓冲。`displayQ` 的长度取 5，显示刷新慢时允许积压几帧，但积压再多也没有意义，显示任务只取最新一帧也能工作。若希望始终显示最新数据，可以在显示任务取数据前用 `xQueueReset` 清空旧帧，或把队列长度设为 1 并在发送时使用覆盖写。

### 12.3 关键代码

```c
typedef struct
{
    uint16_t light;
    uint8_t  darkness;
    uint8_t  ledMask;
} DisplayData;

static uint16_t history[10];
static uint8_t  histIndex;
static uint32_t histSum;

uint16_t SlidingAverage(uint16_t raw)
{
    histSum -= history[histIndex];
    history[histIndex] = raw;
    histSum += raw;
    histIndex = (histIndex + 1) % 10;
    return (uint16_t)(histSum / 10);
}

uint8_t ToDarkness(uint16_t light)
{
    /* 光敏电阻反逻辑：ADC 值越大，环境越暗 */
    return (uint8_t)((uint32_t)light * 100 / 4095);
}

uint8_t DecideLeds(uint8_t darkness)
{
    if (darkness >= 75) return 0x07;   /* 三灯全亮 */
    if (darkness >= 50) return 0x03;   /* 两灯 */
    if (darkness >= 20) return 0x01;   /* 一灯 */
    return 0x00;                       /* 全灭 */
}

void StartProcessTask(void *argument)
{
    uint16_t raw;
    DisplayData data;
    for (;;)
    {
        if (osMessageQueueGet(lightQ, &raw, NULL, osWaitForever) == osOK)
        {
            data.light = SlidingAverage(raw);
            data.darkness = ToDarkness(data.light);
            data.ledMask = DecideLeds(data.darkness);
            ApplyLeds(data.ledMask);
            osMessageQueuePut(displayQ, &data, 0, 0);
        }
    }
}
```

`ApplyLeds` 按掩码的位控制 PB0、PB1、PB5。OLED 显示任务把 `darkness` 转成字符串显示在固定位置，把 `light` 映射成曲线上的纵坐标，每来一帧在横向上移动一个点。曲线只刷新新增的一列，避免整屏重绘。

上电后 `history` 数组初值为 0，前 10 个样本的平均值会被初值拉低，读数偏低。可以在初始化时先采样 10 次填满窗口，或者丢弃前 10 次结果再开始显示。

### 12.4 现象

遮挡光敏电阻，环境变暗，三路 LED 逐级点亮，OLED 上的暗度数值上升，曲线向暗度增大的方向移动；移开遮挡，LED 逐级熄灭，数值回落。快速遮挡再移开，曲线出现一个尖峰，但 LED 不会频繁抖动，因为 10 点滑动平均把短时噪声压掉了。

这套结构可以继续扩展：增加按键任务切换手动/自动模式，增加串口任务上报光强，增加低功耗模式在长时间无操作时降频。新增功能只增加任务和队列，不需要改动已有的采样、处理、显示逻辑。

## 参考资料

- B 站课程《AI 辅助学习 FreeRTOS》，BV12awoeNET9，共 12 个分 P。
- B 站课程《FreeRTOS 极速通关》，合集 BV1mhWqzFEzn，共 10 集。
- FreeRTOS 官方文档与《Mastering the FreeRTOS Real Time Kernel》：https://www.freertos.org/Documentation/RTOS_book.html
- STM32CubeMX 与 CMSIS-RTOS v2 用户文档。
