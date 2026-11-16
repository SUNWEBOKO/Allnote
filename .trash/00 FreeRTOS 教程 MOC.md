# 00 FreeRTOS 教程 MOC

## 学习目标

- 在 STM32F103C8T6 上建立可编译、可下载的 FreeRTOS 工程。
- 用任务、队列、信号量、互斥锁和消息缓冲区组织多任务程序。
- 把课程里的案例落到本教程统一的引脚、驱动和工程结构上。
- 根据串口、OLED 和调试器的现象定位任务划分与资源配置问题。

这套教程是 B 站课程的主题整理，工程环境与 [[STM32HAL库入门教程/README|STM32 HAL 库入门教程]] 保持一致：CubeMX 生成 CMake 工程，VS Code + STM32 扩展负责编译、下载和调试。

![FreeRTOS 学习路线](image/freertos-roadmap.svg)

路线分成四段：基础、任务、通信、进阶。先跑通工程，再学任务和状态，然后学队列和信号量，最后补消息缓冲区、互斥锁和内存管理。

## 0. 实验环境

软件：

| 软件 | 用途 |
| --- | --- |
| STM32CubeMX 6.17.0 | 配置时钟、GPIO、FreeRTOS，生成 CMake 工程 |
| VS Code + STM32 官方扩展 | 编辑、编译、下载、调试 |
| CMake + Ninja + arm-none-eabi-gcc | 实际构建链，由 STM32 扩展调起 |
| STM32Cube FW_F1 V1.8.7 | HAL 库固件包，由 CubeMX 管理 |
| FreeRTOS | CubeMX 自带，接口选 CMSIS-RTOS v2 |
| ST-LINK V2 | 下载与调试 |

硬件按整套教程统一，课程原接线不同的地方已换成 C8T6 上可用的引脚：

| 功能 | 引脚 | 说明 |
| --- | --- | --- |
| LED1 / LED2 / LED3 | `PB0` / `PB1` / `PB5` | 外接 LED，串联 `470 Ω~1 kΩ`，低电平点亮 |
| K1 / K2 | `PB10` / `PB11` | 上拉输入，按下为低，沿用 HAL 教程 `KEY` 驱动的 K1、K2 |
| 光敏电阻 | `PC2` | `ADC1_IN12`，与固定电阻分压 |
| OLED | `PB8` / `PB9` | 软件 I2C，`SCL` / `SDA`，开漏输出 |
| 串口 | `PA9` / `PA10` | `USART1`，`9600 8N1` |
| 调试 | `PA13` / `PA14` | SWD |

## 1. 与 HAL 教程的衔接

代码边界与 HAL 教程一致：CubeMX 管理 `Core/`，自己写的任务和驱动放 `User/Src`、`User/Inc`、`User/Drivers`，新文件登记进根 `CMakeLists.txt`。任务创建代码由 CubeMX 生成在 `Core/Src/freertos.c`，任务函数可以留在 `freertos.c`

本教程用到的 BSP 接口：

| 模块 | 接口 | 来源 |
| --- | --- | --- |
| LED | `LED3_Init()`、`LED3_WriteMask(uint8_t mask)` | 本教程新增，`bit0~2` 对应 `PB0`、`PB1`、`PB5`，1 为亮 |
| 按键 | `Key_Init()`、`Key_GetNum()`、`Key_Tick()` | HAL 教程驱动库 `KEY` + `TIMER` |
| OLED | `OLED_Init()`、`OLED_Clear()`、`OLED_ShowString()`、`OLED_ShowNum()`、`OLED_ShowImage()`、`OLED_ClearArea()`、`OLED_Update()`、`OLED_UpdateArea()` | HAL 教程驱动库 `OLED（软件IIC）` |
| 光敏 | `Light_ReadRaw()` | 本教程新增，单次转换 `ADC1_IN12` |
| 串口 | `Serial_Init()`、`Serial_SendString()`、`Serial_Printf()` | HAL 教程驱动库 `SERIAL` |

串口命令队列那一章要自己接管 `USART1` 的接收中断，工程里不要同时编译 `serial.c`，否则两个 `HAL_UART_RxCpltCallback()` 会重复定义。

## 2. 怎么读每一章

每章结构固定，第一遍按顺序走，回查时直接跳到对应位置：

| 位置 | 作用 |
| --- | --- |
| 本章问题 | 接住上一章的结果，提出本章要解决的问题 |
| 学习目标 | 读完应当能做到的几件事 |
| 正文 | 原理 → CubeMX 配置 → 代码 → 现象与排查 |
| 章末导航 | 上一篇、下一篇 |

案例章先给接线和任务划分，再给完整任务代码；BSP 驱动不贴厂商源码，只给接口和配置要点。遇到现象不符时，回到该实验的接线表和 CubeMX 配置逐项核对。

## 3. 文档索引

- [[01 从裸机大循环到 FreeRTOS]]
- [[02 第一个 FreeRTOS 工程]]
- [[03 任务与调度器]]
- [[04 任务状态与控制]]
- [[05 任务间通信总览]]
- [[06 队列]]
- [[07 队列案例：光敏采集与显示]]
- [[08 信号量]]
- [[09 信号量实验案例]]
- [[10 消息缓冲区]]
- [[11 消息缓冲区案例：表情图片]]
- [[12 互斥锁与优先级反转]]
- [[13 其他机制与内存管理]]

## 4. 参考资料

| 资料                                        | 用途                                                           | 链接                                                                                                                                        |
| ----------------------------------------- | ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| FreeRTOS 官方中文站                            | 内核、任务、队列、信号量等概念与 API 入口                                      | <https://www.freertos.org/zh-cn-cmn-s/>                                                                                                   |
| FreeRTOS API 参考（任务）                       | `xTaskCreate`、优先级、任务状态                                       | <https://www.freertos.org/Documentation/02-Kernel/04-API-references/01-Task-creation/00-TaskHandle>                                       |
| FreeRTOS 消息缓冲区说明（中文）                      | 变长整包、单写单读约束                                                  | <https://www.freertos.org/zh-cn-cmn-s/Documentation/02-Kernel/02-Kernel-features/04-Stream-and-message-buffers/03-Message-buffer-example> |
| CMSIS-RTOS2 文档                            | `osThread`、`osMessageQueue`、`osSemaphore`、`osMutex` 的 API 定义 | <https://arm-software.github.io/CMSIS_5/RTOS2/html/index.html>                                                                            |
| 野火《FreeRTOS 内核实现与应用开发实战—基于STM32》          | 中文系统教材：任务、队列、信号量、互斥量、内存管理                                    | <https://doc.embedfire.com/rtos/freertos/zh/latest/index.html>                                                                            |
| FreeRTOS-Kernel 源码                        | 内核实现、移植层与 `heap_*.c`                                         | <https://github.com/FreeRTOS/FreeRTOS-Kernel>                                                                                             |
| ST UM1722                                 | STM32Cube + FreeRTOS 官方应用笔记                                  | <https://www.st.com/resource/en/user_manual/um1722-developing-applications-on-stm32cube-with-rtos-stmicroelectronics.pdf>                 |


下一篇：[[01 从裸机大循环到 FreeRTOS]]
