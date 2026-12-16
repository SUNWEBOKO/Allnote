# 02 第一个 FreeRTOS 工程

上一篇：[[01 从裸机大循环到 FreeRTOS]] ｜ 下一篇：[[03 任务与调度器]]

## 1. 建立工程起点

从 [[00 从零建立HAL工程]] 的模板继续，工具链仍是 CubeMX 生成 CMake、VS Code 调用 Ninja 和 `arm-none-eabi-gcc`，下载器用 ST-LINK V2。

1. CubeMX 选择 `STM32F103C8Tx`，工程名 `freertos_led`，路径不含中文和空格。
2. `Project Manager → Project` 选择 `CMake`，`Application Structure` 保持默认。
3. `System Core → SYS → Debug` 选 `Serial Wire`，否则 ST-LINK 不能下载。
4. `PB0`、`PB1` 设为 `GPIO_Output`，用户标签分别为 `LED1`、`LED2`，初始电平设为高。
5. 按 [[03 时钟系统：时钟树、PLL 与 HAL 配置]] 配置 HSE 和 72 MHz HCLK。

USART1 先设为异步、9600、8N1，后续任务用串口观察状态。收发回调与驱动的对应关系见 [[08 串口通信：轮询、中断与 DMA]]。

## 2. 配置 FreeRTOS

`Middleware and Software Packs → FREERTOS` 中把 `Interface` 设为 `CMSIS_V2`。随后处理下面四项。

### 2.1 HAL 时基改为 TIM2

`System Core → SYS → Timebase Source` 选 `TIM2`。FreeRTOS 用 SysTick 产生 tick，HAL 的延时和计时也依赖时基；把 HAL 移到 TIM2 后，两套计时不再互相屏蔽。`TIM1` 留给后续按键扫描，`TIM3`、`TIM4` 留给编码器和 PWM。

TIM2 的更新中断只调用 `HAL_IncTick()`，不碰任何 FreeRTOS API，所以它的抢占优先级可以设为 0（最高）：任务进入临界区屏蔽 SysTick 时，HAL 的计时照常前进。后面凡是中断里要调用 FreeRTOS 或 CMSIS API 的（串口、ADC、EXTI），抢占优先级必须 ≥ `configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY`（CubeMX 默认 5），子优先级 0；数值越小优先级越高，这两条规则不能混用。

### 2.2 创建两个任务

在 `Tasks and Queues` 中把默认任务改为：

| 参数 | LED1_Task | LED2_Task |
| --- | --- | --- |
| `Entry Function` | `StartLED1Task` | `StartLED2Task` |
| `Priority` | `Normal` | `Normal` |
| `Stack Size` | 128 字 | 128 字 |
| `Code Generation Option` | `Default` | `Default` |

CubeMX 界面的任务栈单位是“字”，Cortex-M3 为 4 字节，所以 128 字是 512 字节。生成的 CMSIS 属性 `stack_size` 单位是字节，会写成 `128 * 4`。

### 2.3 堆与标准库

- `Config parameters → TOTAL_HEAP_SIZE = 10240`，单位字节。
- `Advanced settings → USE_NEWLIB_REENTRANT = Enabled`，让多个任务调用 `snprintf`、`printf` 时各有重入结构。
- 保留 `configTICK_RATE_HZ = 1000`、`configUSE_PREEMPTION = 1`；时间片轮转由 `configUSE_TIME_SLICING` 控制，生成的 `FreeRTOSConfig.h` 不显式写出，`FreeRTOS.h` 默认取 1。
- 调试阶段设置 `configCHECK_FOR_STACK_OVERFLOW = 2`。

生成的 `FreeRTOSConfig.h` 中重点核对：

| 配置 | 本工程取值 | 影响 |
| --- | --- | --- |
| `configTICK_RATE_HZ` | 1000 | 1 ms 一个系统节拍 |
| `configUSE_PREEMPTION` | 1 | 允许高优先级抢占 |
| `configUSE_TIME_SLICING` | 1（`FreeRTOS.h` 默认，生成文件未显式定义） | 同优先级任务时间片轮转 |
| `configMAX_PRIORITIES` | 56 | 匹配 CMSIS-RTOS V2 的优先级范围 |
| `configTOTAL_HEAP_SIZE` | 10240 | FreeRTOS 堆的字节数 |
| `configCHECK_FOR_STACK_OVERFLOW` | 2 | 切换时检查任务栈 |
| `configSUPPORT_STATIC_ALLOCATION` | 1 | CMSIS-RTOS V2 适配层需要静态分配接口 |
| `configUSE_PORT_OPTIMISED_TASK_SELECTION` | 0 | 允许 56 级优先级 |
| `INCLUDE_uxTaskGetStackHighWaterMark` | 1 | 启用第 03 章的栈高水位查询 |

最后在 `Project Manager → Code Generator` 中勾选“为每个外设生成独立的 .c/.h 文件”，再生成代码。

## 3. 读懂生成代码

`Core/Src/main.c` 的启动顺序是：

```c
int main(void)
{
    HAL_Init();
    SystemClock_Config();
    MX_GPIO_Init();
    MX_USART1_UART_Init();

    osKernelInitialize();
    MX_FREERTOS_Init();
    osKernelStart();

    while (1)
    {
    }
}
```

外设就绪后再创建任务。`osKernelStart()` 启动调度器后不返回，所以 `main` 最后的 `while (1)` 不会执行，真正运行的是任务函数。裸机工程把业务循环放在 `main`，FreeRTOS 工程把业务循环搬进任务，`main` 只负责初始化并启动内核。

![从复位到调度器](img/freertos-02-boot-sequence.svg)

图上从复位开始依次经过 HAL 初始化、外设初始化、内核初始化、任务创建、启动调度器，最后停在任务循环。读这张图要确认的是控制权在哪一步交出去：`osKernelStart()` 之后 CPU 不再回到 `main`，`main` 末尾的 `while (1)` 永远不会执行。

`Core/Src/freertos.c` 中，`MX_FREERTOS_Init()` 负责创建任务：

```c
void MX_FREERTOS_Init(void)
{
    const osThreadAttr_t led1_attributes = {
        .name = "LED1_Task",
        .stack_size = 128 * 4,
        .priority = (osPriority_t)osPriorityNormal,
    };
    led1Handle = osThreadNew(StartLED1Task, NULL, &led1_attributes);

    const osThreadAttr_t led2_attributes = {
        .name = "LED2_Task",
        .stack_size = 128 * 4,
        .priority = (osPriority_t)osPriorityNormal,
    };
    led2Handle = osThreadNew(StartLED2Task, NULL, &led2_attributes);

    if (led1Handle == NULL || led2Handle == NULL)
    {
        Error_Handler();
    }
}
```

`osThreadNew` 的参数依次是任务函数、任务参数和属性。创建失败返回 `NULL`，空句柄不能用于挂起、恢复或查询。

属性结构体的每个字段都对应一个可改的行为：

| 字段 | 本工程取值 | 含义 |
| --- | --- | --- |
| `name` | `"LED1_Task"` | 任务名，调试器任务列表和栈溢出钩子里显示 |
| `stack_size` | `128 * 4` | 任务栈字节数；CubeMX 界面填的是字，这里已换算 |
| `priority` | `osPriorityNormal` | CMSIS 优先级枚举，映射到 `configMAX_PRIORITIES = 56` 的范围 |
| `attr_bits` | 缺省 0 | 线程属性位，如 `osThreadDetached` |
| `cb_mem` / `stack_mem` | 缺省 `NULL` | 静态分配时由调用者提供控制块和栈的存储区 |

两个任务各占 512 字节栈，再加各自的控制块和内核空闲任务的栈，`configTOTAL_HEAP_SIZE = 10240` 在只有两个 LED 任务时远够用。堆是所有动态对象共用的池子，后面每加一个任务、一个队列或一个信号量都从这里扣，第 13 章按实际对象数重算这块预算。

## 4. 写入两个任务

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

任务函数使用不返回的循环。需要主动结束任务时才调用 `osThreadExit()` 或 `osThreadTerminate()`，不要从入口函数直接返回。

任务延时用 `osDelay`，不用 `HAL_Delay`。前者把当前任务置为阻塞，调度器可以运行其他任务；后者占着 CPU 空等。`osDelay` 的参数是 tick，不是毫秒；默认 1 tick = 1 ms 时数值恰好相等，因此统一用 `pdMS_TO_TICKS(500U)` 显式换算。

CubeMX 默认使用 CMSIS 接口，本章句柄类型是 `osThreadId_t`。后续章节会用到原生接口，对应关系先在这里建立：

| 功能 | CMSIS-OS V2 | FreeRTOS 原生 |
| --- | --- | --- |
| 创建任务 | `osThreadNew` | `xTaskCreate` |
| 任务延时 | `osDelay` | `vTaskDelay` |
| 创建队列 | `osMessageQueueNew` | `xQueueCreate` |
| 创建二值信号量 | `osSemaphoreNew(1, 0, NULL)` | `xSemaphoreCreateBinary` |
| 创建互斥锁 | `osMutexNew` | `xSemaphoreCreateMutex` |

CMSIS 函数内部调用 FreeRTOS 原生函数，但两套句柄类型不能直接混写。消息缓冲区、流缓冲区和队列集没有 CMSIS 封装，使用时再切到原生 API，并先包含 `FreeRTOS.h`，再包含对应的 `task.h`、`queue.h` 或 `message_buffer.h`。

## 5. 编译、下载与观察

1. VS Code 打开工程目录，等待 CMake 配置完成。
2. 编译并确认 `Middlewares` 中的 FreeRTOS 源码参与构建。首次构建会同时编译内核和 CMSIS 适配层，比裸机工程慢。
3. 连接 ST-LINK，下载程序。
4. 观察 LED1 每 500 ms 翻转、LED2 每 1000 ms 翻转。

用秒表或逻辑分析仪量相邻两次翻转的间隔：LED1 为 500 ms，LED2 为 1 s，两者相位互不锁定——LED1 翻转的那一刻 LED2 不动，反之亦然。两个节拍互相独立，说明它们各自被调度器按自己的延时装填，而不是被同一个 `while (1)` 顺序执行。若两个 LED 同频或都不闪，本章的实验链没有闭合。

下载后两个 LED 都不闪时，先在 `MX_FREERTOS_Init()` 返回处打断点确认两个句柄非空：句柄为空说明创建失败（堆不足或优先级越界），句柄非空却仍不闪才查栈溢出和时钟。编译报 `undefined reference` 时先确认 `CMakeLists.txt` 包含 `Middlewares`。

CubeMX 重新生成代码会覆盖 `Core/`。任务多以后，把业务任务放到 `User/Src`、`User/Inc`，CubeMX 中选择 `As External`，只生成声明；驱动、FreeRTOS 配置和应用任务分别维护。

> `osThreadAttr_t` 与 `osThreadNew` 的字段定义见 [CMSIS-RTOS2 文档](https://arm-software.github.io/CMSIS_5/RTOS2/html/index.html)。
