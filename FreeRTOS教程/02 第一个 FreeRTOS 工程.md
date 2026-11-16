# 02 第一个 FreeRTOS 工程

## 本章问题

创建第一个 FreeRTOS 工程时，CubeMX 里要改哪几步？生成代码里为什么有两个死循环，一个在 `main` 里，一个在任务函数里？任务里的延时为什么不能用 `HAL_Delay`？任务栈填 128 到底是 128 字节还是 128 个字？

## 学习目标

- 从 HAL 教程的模板工程派生一个 FreeRTOS 工程。
- 在 CubeMX 中开启 CMSIS-RTOS v2，配置时基、任务、堆和标准库重入。
- 读懂 `main.c`、`freertos.c` 和任务属性结构体各自负责什么。
- 用 `osDelay` 写出不占用 CPU 的任务延时。
- 下载后观察两个 LED 独立闪烁，并能按现象排查配置错误。

## 1. 工程起点与工具链

工程从 HAL 教程第 00 章的模板派生：CubeMX 生成 CMake 工程，VS Code 的 STM32 扩展调用 CMake、Ninja 和 `arm-none-eabi-gcc` 完成编译、下载和调试。芯片选 `STM32F103C8T6`，下载器用 ST-LINK V2。

打开 CubeMX，`File → New Project`，在芯片选择器里输入 `STM32F103C8Tx`，选中后点 `Start Project`。工程名填 `freertos_led`，路径放在一个不含中文和空格的目录下。`Project Manager → Project` 里确认 `Toolchain/IDE` 为 `CMake`，`Application Structure` 保持默认。

先打开调试接口：`System Core → SYS → Debug` 选 `Serial Wire`。不打开 SWD，ST-LINK 无法下载和调试。开发板上的 LED 接 `PB0`、`PB1`，在芯片图上把这两个引脚设为 `GPIO_Output`，并在 `GPIO` 设置里加用户标签 `LED1`、`LED2`。标签会生成 `LED1_Pin`、`LED1_GPIO_Port` 这样的宏，代码里比 `GPIO_PIN_0` 可读。

时钟按 HAL 教程第 03 章配置：`RCC → HSE` 选外部晶振，`Clock Configuration` 里把 `HCLK` 设为 72 MHz。后面要用串口、ADC、I2C，时钟不准会直接影响这些外设的时序；只点灯可以不配，但工程一开始就把时钟配好，省得后面再改。

USART1 可以先配好：`Connectivity → USART1 → Mode = Asynchronous`，`Baud Rate = 9600`，`Word Length = 8 Bits`，`Parity = None`，`Stop Bits = 1`。`PA9`、`PA10` 会自动变成 `USART1_TX`、`USART1_RX`。第一个工程不用串口也能跑，但后面每个案例都要看日志，先配好省事。

## 2. HAL 时基为什么改成 TIM2

`System Core → SYS → Timebase Source` 默认是 `SysTick`。FreeRTOS 也用 SysTick 产生系统节拍，并且会把 SysTick 的中断优先级设得比较低，在临界区里还会屏蔽它。HAL 的 `HAL_Delay`、`HAL_GetTick` 也依赖 SysTick，两套代码抢同一个定时器，HAL 的计时就会错乱。

生成代码时 CubeMX 会给出警告：使用 RTOS 时，建议给 HAL 换一个 SysTick 以外的定时器作为时基。把 `Timebase Source` 改成 `TIM2`，重新生成代码，警告消失。FreeRTOS 的调度器继续用 SysTick，HAL 的时基交给 TIM2。

`TIM1` 留给后面的按键 1 ms 节拍，`TIM3`、`TIM4` 留给编码器、PWM 等实验，所以这里选 `TIM2`。高级定时器功能复杂，常被电机、PWM 占用，不要拿它当 HAL 时基。

## 3. 开启 FreeRTOS 与创建任务

在 `Middleware and Software Packs` 里找到 `FREERTOS`，`Interface` 选 `CMSIS_V2`。V2 是当前接口标准，CubeMX 也支持；V1 也能用，新工程直接用 V2。

选中后进入 `Tasks and Queues` 标签页。列表里有一个默认任务，把它改名为 `LED1_Task`，入口函数改为 `StartLED1Task`，栈大小保持 128，优先级设为 `Normal`。再点 `Add` 添加 `LED2_Task`，入口函数 `StartLED2Task`，栈大小 128，优先级 `Normal`。

| 参数 | 含义 | 本工程取值 |
| --- | --- | --- |
| `Task Name` | 调试器里显示的任务名 | `LED1_Task`、`LED2_Task` |
| `Priority` | 任务优先级 | `Normal`，两个任务相同 |
| `Stack Size` | 任务栈大小，单位是字 | 128 字，即 512 字节 |
| `Entry Function` | 任务入口函数 | `StartLED1Task`、`StartLED2Task` |
| `Code Generation Option` | 函数体生成位置 | `Default`，生成在 `freertos.c` |

`Stack Size` 的单位是字，不是字节。Cortex-M3 一个字 4 字节，128 字就是 512 字节。CMSIS 的 `osThreadAttr_t.stack_size` 单位是字节，CubeMX 生成代码时会自动写成 `128 * 4`。这个换算在后面估算内存时要用到。

另一个警告在 `Advanced settings` 里处理：把 `USE_NEWLIB_REENTRANT` 设为 `Enabled`。FreeRTOS 里任务可能同时调用 `snprintf`、`printf` 这类标准 C 库函数，标准库默认不可重入，开启这个选项让每个任务有一份独立的重入结构。开启后 CubeMX 的警告消失。

在 `Config parameters` 里把 `TOTAL_HEAP_SIZE` 设为 `10240`。任务栈、队列、信号量、消息缓冲区都从 FreeRTOS 堆里分配；C8T6 只有 20 KB SRAM，10 KB 堆之外还要放全局变量、OLED 显存和主栈，后面的案例增加任务后要回来看 CubeMX 的堆使用量提示。

FreeRTOS 的关键配置：

| 配置 | 取值 | 作用 |
| --- | --- | --- |
| `configTICK_RATE_HZ` | 1000 | 1 ms 一个系统节拍 |
| `configUSE_PREEMPTION` | 1 | 高优先级任务可抢占 |
| `configUSE_TIME_SLICING` | 1 | 同优先级任务按时间片轮转 |
| `configMAX_PRIORITIES` | 7 | 优先级数量，CMSIS 枚举映射到这套数值 |
| `configTOTAL_HEAP_SIZE` | 10240 | FreeRTOS 堆大小，单位字节 |
| `configCHECK_FOR_STACK_OVERFLOW` | 2 | 打开栈溢出检查，调试阶段建议开启 |

这些值在 CubeMX 的 `Config parameters` 或生成的 `FreeRTOSConfig.h` 里能看到。

`Project Manager → Code Generator` 里勾选“为每个外设生成独立的 .c/.h 文件”。这样 GPIO、USART 等外设的初始化各自成对，工程结构比全部堆在 `main.c` 里清楚。最后点 `Project → Generate Code`。

## 4. 生成代码的结构

`Core/Src/main.c` 的主函数结构是：

```c
int main(void)
{
  HAL_Init();
  SystemClock_Config();
  MX_GPIO_Init();
  MX_USART1_UART_Init();

  osKernelInitialize();     /* 初始化内核 */
  MX_FREERTOS_Init();       /* 创建任务、队列、信号量 */
  osKernelStart();          /* 启动调度器，不返回 */

  while (1)
  {
  }
}
```

裸机程序的 `main` 里初始化完外设后进入 `while (1)` 大循环；FreeRTOS 程序初始化完外设后，先初始化内核，再创建任务，然后启动调度器。调度器启动后，`main` 后面的 `while (1)` 永远不会执行，真正干活的是两个任务函数里的循环。`osKernelStart()` 不返回，它把 CPU 交给调度器。

![从复位到调度器](image/freertos-boot-sequence.svg)

启动顺序是单向的：HAL、时钟和外设先就绪，内核才能创建任务，最后 `osKernelStart()` 把 CPU 交给调度器；任务函数从这一刻才开始运行。

`Core/Src/freertos.c` 里能看到任务创建代码：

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

`osThreadNew` 有三个参数：任务函数、传给任务函数的参数、任务属性。属性结构体里，`stack_size` 的单位是字节，`priority` 用 CMSIS 的枚举。`osThreadNew` 成功时返回任务句柄，失败时返回 `NULL`；堆不够、优先级参数越界都会失败，创建后要检查返回值。

## 5. 两个任务函数

在 `freertos.c` 的两个入口函数里写入：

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

任务代码写在一个不返回的循环里，就像裸机时写在 `main` 的 `while (1)` 里一样。`osThreadNew` 创建任务后，调度器会执行任务函数；函数里的 `for (;;)` 让任务一直运行。任务函数不要返回，返回后这个任务就没有执行流了；需要结束任务时用 `osThreadExit` 或 `osThreadTerminate`。

任务里的延时函数一定要用 `osDelay`，不能用 `HAL_Delay`。`HAL_Delay` 原地空等，占着 CPU；`osDelay` 让任务进入阻塞态，把 CPU 让给其他任务。两个任务都用 `osDelay`，才能各自按 500 ms、1000 ms 的节奏运行，互不拖累。

`osDelay` 的参数是毫秒，内部按系统节拍换算。默认节拍是 1 ms，所以 `osDelay(500)` 就是阻塞 500 ms。若把 `configTICK_RATE_HZ` 改成别的值，`osDelay` 的毫秒换算会跟着变，不要同时改节拍和延时参数。

## 6. 编译、下载与现象

在 VS Code 里打开工程目录，STM32 扩展会读取 CubeMX 生成的 `CMakeLists.txt`。第一次编译时，FreeRTOS 的源码会一起编译，比裸机工程慢一些。编译完成后连接 ST-LINK，点下载。

下载成功后，两个 LED 以不同频率闪烁：LED1 每 500 ms 翻转一次，LED2 每 1000 ms 翻转一次。这个现象说明两个任务在并发运行，互不打扰。只点两个灯用 RTOS 有点大材小用，但任务多、逻辑复杂时，RTOS 能明显减少开发工作量；学习阶段先用简单例子把机制跑通。

如果要看任务有没有真正创建，可以在调试器里查看 `led1Handle`、`led2Handle` 是否为非 `NULL`，或者在 `MX_FREERTOS_Init()` 返回后打断点，确认两个句柄都有值。句柄为空时，后面调用 `osThreadSuspend`、`eTaskGetState` 会直接崩溃。

## 7. CMSIS-OS 与 FreeRTOS 原生接口

CubeMX 用 CMSIS 接口创建任务，生成的任务句柄类型是 `osThreadId_t`；如果用 FreeRTOS 原生 `xTaskCreate` 创建任务，句柄类型是 `TaskHandle_t`。两者不是同一个类型，混用时要注意转换。后面的任务状态案例里，LED1 用 CubeMX 创建，LED2 用原生代码动态创建，就是为了看清这两种句柄的差别。

CMSIS-OS 的函数在内部调用 FreeRTOS 原生函数。点进 `osThreadNew` 的实现，可以看到它最终调用了 FreeRTOS 创建任务的函数。常用的对应关系如下：

| 功能 | CMSIS-OS V2 | FreeRTOS 原生 |
| --- | --- | --- |
| 创建任务 | `osThreadNew` | `xTaskCreate` |
| 任务延时 | `osDelay` | `vTaskDelay` |
| 创建队列 | `osMessageQueueNew` | `xQueueCreate` |
| 创建二值信号量 | `osSemaphoreNew(1, 0, ...)` | `xSemaphoreCreateBinary` |
| 创建互斥锁 | `osMutexNew` | `xSemaphoreCreateMutex` |

CMSIS-OS 没有封装消息缓冲区、流缓冲区、队列集，这些要用原生 API。消息缓冲区案例里会绕过 CubeMX，直接调用 `xMessageBufferCreate` 等函数。使用原生 API 时，头文件要按 FreeRTOS 的要求包含：先包含 `FreeRTOS.h`，再包含 `task.h`、`queue.h`、`message_buffer.h` 等，顺序反了会编译报错。

## 8. 工程目录与代码边界

生成后的工程里，`Core/Src/main.c` 放主函数和外设初始化，`Core/Src/freertos.c` 放任务创建和任务函数。后面的案例把板级驱动放在 `User/Drivers`，把应用任务放在 `User/Src`、`User/Inc`，并在根 `CMakeLists.txt` 里登记源文件和头文件搜索路径。硬件驱动、FreeRTOS 配置和业务逻辑各自分开，工程变大后仍然能找得到代码。

CubeMX 重新生成代码时，`Core/` 会被覆盖，`User/` 不受影响。任务代码如果写在 `freertos.c` 里，重新生成前要确认 CubeMX 会保留 `USER CODE` 区域的内容；任务多起来后，建议把任务入口放到 `User/Src`，CubeMX 里把 `Code Generation Option` 改成 `As External`，只生成声明。

## 9. 现象与排查

| 现象 | 先查什么 | 处理 |
| --- | --- | --- |
| 两个 LED 都不亮 | 时钟、GPIO 模式、有效电平 | 确认 `HCLK = 72 MHz`，`PB0/PB1` 为推挽输出，LED 低电平点亮 |
| 只有一个 LED 闪 | 第二个任务是否创建成功 | 看 `led2Handle` 是否为空，堆是否够 |
| LED 闪烁但周期不对 | `osDelay` 参数、节拍频率 | 默认 1 tick = 1 ms；确认没有把 `configTICK_RATE_HZ` 改错 |
| 程序停住不闪 | 是否在任务里用了 `HAL_Delay` | 改用 `osDelay`；`HAL_Delay` 会占着 CPU |
| 编译报 `undefined reference` | FreeRTOS 源文件是否加入 CMake | 用 CubeMX 重新生成，检查 `CMakeLists.txt` 是否包含 `Middlewares` |
| 下载后 HardFault | 堆、栈、空句柄 | 增大 `TOTAL_HEAP_SIZE`，检查任务创建返回值，开 `configCHECK_FOR_STACK_OVERFLOW` |

第一个工程只用了两个任务和 10 KB 堆，C8T6 的 RAM 还有余量。后面的 OLED 案例会增加约 1 KB 显存和更多任务，届时回到 CubeMX 的堆使用量提示，按实际占用调整。

> 参考资料：`osThreadAttr_t` 与 `osThreadNew` 的字段定义见 [CMSIS-RTOS2 文档](https://arm-software.github.io/CMSIS_5/RTOS2/html/index.html)。

上一篇：[[01 从裸机大循环到 FreeRTOS]] ｜ 下一篇：[[03 任务与调度器]]
