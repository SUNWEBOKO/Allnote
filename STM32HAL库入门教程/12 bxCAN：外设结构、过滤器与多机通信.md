# 12 bxCAN：外设结构、过滤器与多机通信

## 本章问题

第 11 章把 CAN 协议讲完了：差分电平、帧格式、位填充、位时序、仲裁和错误处理。这些工作如果都用软件做，逐位采样、CRC、填充和仲裁会占掉大量 CPU 时间；STM32 的 bxCAN 把它们全部做进硬件，程序只需要配置位时序和过滤器、写发送邮箱、读接收 FIFO。

本章把这份分工落到 HAL 工程上：先用一块板做环回自测，再用三块板复刻课程的广播通信，然后逐项验证四种帧、标识符过滤器、中断接收和三种数据传输策略。原课程代码基于标准库，本章保留它的实验顺序、接线和参数，代码按 `STM32Cube FW_F1 V1.8.7` 的 HAL 重写。工程基线沿用第 00 章：STM32CubeMX 6.17.0、FW_F1 V1.8.7、VS Code + STM32 扩展 + CMake/Ninja/arm-none-eabi-gcc。

## 学习目标

- 说出 bxCAN 的发送邮箱、过滤器组、接收 FIFO 和中断通路。
- 在 CubeMX 中把 CAN1 配到 125 kbit/s，并解释 Prescaler、BS1、BS2、SJW。
- 用 HAL 完成初始化、过滤器、发送、查询接收和中断接收。
- 做通单板环回、三机广播、四种帧和四类过滤器实验。
- 用定时、触发、请求三种策略组织多帧数据。
- 把标准库的 CAN 代码逐项对应到 HAL，并知道两者的行为差异。

## 1. bxCAN 的结构与能力

STM32F103C8T6 内部只有 `CAN1`，也就是一个 bxCAN 控制器。bxCAN 支持 CAN 2.0A 和 2.0B，标准格式和扩展格式都能收发；位时序、位填充、CRC、应答、仲裁和错误计数都由硬件完成。

![bxCAN 的邮箱、过滤器与 FIFO 通路](image/bxcan-block.svg)

bxCAN 的资源可以按“发、收、过滤、中断”四块记：

| 资源 | 数量 | 作用 |
| --- | ---: | --- |
| 发送邮箱 | 3 个 | 存放待发报文，CPU 写入后由硬件排队发送 |
| 接收 FIFO | 2 组，每组 3 级 | 存放通过过滤器的接收报文，CPU 按队列读取 |
| 过滤器组 | 14 组 | 按 ID、IDE、RTR 过滤接收报文，决定进哪个 FIFO |
| 中断源 | 发送邮箱空、FIFO 有报文/满/溢出、错误与状态改变 | 通知 CPU 处理事件 |

### 1.1 三个发送邮箱

发送一帧时，CPU 把 ID、IDE、RTR、DLC 和数据写进一个空邮箱，再置发送请求位；剩下的等待总线空闲、逐位发送、仲裁、重传都由硬件完成。三个邮箱是缓冲：总线忙时，CPU 可以继续把后面的报文写进另外两个邮箱，不必原地等待。

多个邮箱都有待发报文时，先发哪个由 `TXFP` 决定：

- `TransmitFifoPriority = DISABLE`：按报文 ID 的优先级发送，ID 小的先发；
- `TransmitFifoPriority = ENABLE`：按请求的先后发送，先写邮箱的先发。

课程代码用 `DISABLE`，与标准库的 `CAN_TXFP = DISABLE` 一致。

### 1.2 两组接收 FIFO 与 14 个过滤器

总线上所有报文都会先经过验收过滤器。过滤器可以配置为只放行某些 ID、某些帧类型，或者全部放行；只有通过过滤器的报文才会进入 `FIFO0` 或 `FIFO1` 排队。每组 FIFO 最多排 3 帧，CPU 没及时读走时，后面的帧可以在队列里等。

FIFO 满之后再来新帧，行为由 `RFLM` 决定：

- `ReceiveFifoLocked = DISABLE`：新帧覆盖队列末尾的旧帧；
- `ReceiveFifoLocked = ENABLE`：新帧直接丢弃，队列保持原样。

课程用 `DISABLE`。两组 FIFO 没有硬件优先级，可以把重要报文分到一组、普通报文分到另一组，避免普通报文把重要报文挤掉。

### 1.3 引脚与工作模式

F103C8T6 默认把 `CAN_RX` 放在 `PA11`、`CAN_TX` 放在 `PA12`；这两个引脚同时是 USB 的差分线，所以不重映射时 USB 和 CAN 不能同时用。F103 也支持通过 AFIO 把 CAN 重映射到 `PB8/PB9`，这样可以避开 USB，但会占用 OLED 软件 I2C 的两根线；本章按课程接线使用默认引脚。收发器的 `TXD` 接 `PA12`，`RXD` 接 `PA11`，不交叉。

bxCAN 有四种工作模式：

| 模式 | HAL 常量 | 发送 | 接收 | 典型用途 |
| --- | --- | --- | --- | --- |
| 正常 | `CAN_MODE_NORMAL` | 可以 | 可以 | 多机总线 |
| 环回 | `CAN_MODE_LOOPBACK` | 可以，内部回送 | 可以 | 单板自测，不需要 ACK |
| 静默 | `CAN_MODE_SILENT` | 不驱动总线 | 可以 | 只听不发，监控总线 |
| 环回静默 | `CAN_MODE_SILENT_LOOPBACK` | 内部回送，不驱动总线 | 可以 | 完全离线的自测 |

环回模式的发送帧会在内部回送给自己的接收端，所以一块板就能看到自发自收；它不需要别的节点给 ACK。课程还观察到，环回节点发出的帧仍会出现在总线上，静默节点可以监视到；但环回节点不按正常总线的仲裁和应答规则工作，不能把它当成正常节点使用。正常模式至少要有两个节点，否则发送方收不到 ACK，会报应答错误并重传。

静默模式只接收、不应答，适合做总线监听。一个正常节点即使过滤器把某帧过滤掉，只要帧本身接收正确，它仍会在 ACK 槽应答；静默节点则完全不出手。调试“总线明明有波形，为什么发送方报 ACK 错误”时，先数一数总线上有几个正常节点。

## 2. CubeMX 配置：72 MHz 与 125 kbit/s

### 2.1 时钟与引脚

先按第 03 章把时钟配到 72 MHz：HSE 8 MHz，PLL ×9，`SYSCLK = 72 MHz`，`APB1 = 36 MHz`。CAN 挂在 APB1 上，所以 `f_PCLK = 36 MHz`；如果 APB1 不是 36 MHz，下面的分频参数要重算。

在 CubeMX 中启用 `CAN1` 后，`PA11` 会自动配成 `CAN_RX`，`PA12` 配成 `CAN_TX`：

- `PA11`：输入，上拉；
- `PA12`：复用推挽输出，高速；
- 本章用默认引脚，不需要重映射；若改到 `PB8/PB9`，才需要打开 AFIO 并调用 `__HAL_AFIO_REMAP_CAN1_2()`。

### 2.2 CAN 参数

| CubeMX 项 | 取值 | 对应 HAL 字段 | 说明 |
| --- | --- | --- | --- |
| Mode | Loopback / Normal | `Init.Mode` | 单板环回先选 Loopback，三机实验改 Normal |
| Prescaler | 48 | `Init.Prescaler` | 36 MHz / 48 = 750 kHz 的 tq 时钟 |
| Time Quanta in Bit Segment 1 | 2 | `Init.TimeSeg1` | 对应 `CAN_BS1_2TQ` |
| Time Quanta in Bit Segment 2 | 3 | `Init.TimeSeg2` | 对应 `CAN_BS2_3TQ` |
| ReSynchronization Jump Width | 2 | `Init.SyncJumpWidth` | 对应 `CAN_SJW_2TQ` |
| Auto Retransmission | Enable | `Init.AutoRetransmission` | 对应 `CAN_NART = DISABLE` |
| Auto Bus Off | Disable | `Init.AutoBusOff` | 对应 `CAN_ABOM = DISABLE` |
| Auto Wake Up | Disable | `Init.AutoWakeUp` | 对应 `CAN_AWUM = DISABLE` |
| Time Triggered Mode | Disable | `Init.TimeTriggeredMode` | 对应 `CAN_TTCM = DISABLE` |
| Receive FIFO Locked | Disable | `Init.ReceiveFifoLocked` | 对应 `CAN_RFLM = DISABLE` |
| Transmit FIFO Priority | Disable | `Init.TransmitFifoPriority` | 对应 `CAN_TXFP = DISABLE` |

按第 11 章的公式核对：

```text
tq = 48 / 36 MHz = 1.333 µs
位时间 = (1 + 2 + 3) × 1.333 µs = 8 µs
波特率 = 125 kbit/s
采样点 = (1 + 2) / 6 = 50%
```

CubeMX 会直接显示 125 kBit/s 和采样点；如果显示的不是这两个值，先查 APB1 是否真是 36 MHz，再查 BS1/BS2 是否填反。

### 2.3 过滤器与中断

本章的过滤器都在代码里用 `HAL_CAN_ConfigFilter()` 配置，因为实验要反复改 ID、位宽和模式，代码比 CubeMX 的过滤器界面更好核对。CubeMX 里可以先保持默认，生成工程后再改。

中断实验需要在 NVIC 中勾选 CAN1 的 RX0 中断：

- 中断通道：`USB_LP_CAN1_RX0_IRQn`；
- 抢占优先级和响应优先级都设为 1（只有一个 CAN 中断时可按需调整）；
- CubeMX 会在 `stm32f1xx_it.c` 生成 `USB_LP_CAN1_RX0_IRQHandler()`，内部调用 `HAL_CAN_IRQHandler(&hcan)`。

如果用的是查询接收，不需要开这个中断。

## 3. HAL 初始化、发送与接收

### 3.1 初始化顺序

CubeMX 生成的 `MX_CAN_Init()` 只做参数配置，真正的启动顺序是：

```c
HAL_CAN_Init(&hcan);              /* 进入初始化模式，写 BTR 和 MCR，状态变为 READY */
HAL_CAN_ConfigFilter(&hcan, &filter); /* 配置验收过滤器 */
HAL_CAN_Start(&hcan);             /* 清除 INRQ，离开初始化模式，开始收发 */
HAL_CAN_ActivateNotification(&hcan, CAN_IT_RX_FIFO0_MSG_PENDING); /* 需要中断时才加 */
```

`HAL_CAN_Init()` 结束时并没有离开初始化模式，`HAL_CAN_Start()` 才清 `INRQ`。只调 `Init` 不调 `Start`，邮箱里写了报文也不会真正发到总线上。过滤器要在 `Start` 之前配好，避免启动后先收进一堆不想要的帧。

如果运行时只想换过滤器，直接调用 `HAL_CAN_ConfigFilter()`；`HAL_CAN_Start()` 只在初始化时调用一次，重复调用会因状态不是 `READY` 而失败。本章的过滤器实验都是改好配置后重新编译下载，不在运行时来回切换。

### 3.2 发送

```c
HAL_StatusTypeDef MyCAN_Transmit(const CAN_TxHeaderTypeDef *header,
                                 const uint8_t data[8])
{
    uint32_t mailbox;

    if (HAL_CAN_GetTxMailboxesFreeLevel(&hcan) == 0U)
    {
        return HAL_BUSY;
    }

    return HAL_CAN_AddTxMessage(&hcan, header, data, &mailbox);
}
```

`HAL_CAN_AddTxMessage()` 是非阻塞的：写进空邮箱、置发送请求后立即返回。三个邮箱都满时它返回错误，所以先查空闲邮箱数；返回 `HAL_BUSY` 时由调用者决定重试还是丢弃。

这里有一个 HAL 的坑：`HAL_CAN_AddTxMessage()` 不管 `DLC` 是多少，都会从 `data` 指针读满 8 个字节写进邮箱。发遥控帧时 `DLC = 0`，也不能传 `NULL`，要给一个 8 字节的占位数组：

```c
uint8_t dummy[8] = {0};
CAN_TxHeaderTypeDef remote = {
    .StdId = 0x300U,
    .ExtId = 0U,
    .IDE = CAN_ID_STD,
    .RTR = CAN_RTR_REMOTE,
    .DLC = 0U,
    .TransmitGlobalTime = DISABLE
};

(void)MyCAN_Transmit(&remote, dummy);
```

### 3.3 查询接收

```c
uint8_t MyCAN_ReceiveFlag(void)
{
    return (HAL_CAN_GetRxFifoFillLevel(&hcan, CAN_RX_FIFO0) > 0U) ? 1U : 0U;
}

HAL_StatusTypeDef MyCAN_Receive(CAN_RxHeaderTypeDef *header, uint8_t data[8])
{
    return HAL_CAN_GetRxMessage(&hcan, CAN_RX_FIFO0, header, data);
}
```

`HAL_CAN_GetRxMessage()` 读取 FIFO 队首并自动释放邮箱，FIFO 的报文数减一；`data` 也必须指向至少 8 个字节的缓冲区，即使这一帧的 `DLC` 小于 8。

### 3.4 过滤器：从标准库到 HAL

`CAN_FilterTypeDef` 的字段和标准库的 `CAN_FilterInitTypeDef` 基本一一对应，只是多了 `FilterBank`，常量名换成了 HAL 的写法：

| 标准库字段 | HAL 字段 | 说明 |
| --- | --- | --- |
| `CAN_FilterNumber` | `FilterBank` | 过滤器组编号 0~13 |
| `CAN_FilterMode` | `FilterMode` | `CAN_FILTERMODE_IDMASK` / `CAN_FILTERMODE_IDLIST` |
| `CAN_FilterScale` | `FilterScale` | `CAN_FILTERSCALE_16BIT` / `CAN_FILTERSCALE_32BIT` |
| `CAN_FilterIdHigh` | `FilterIdHigh` | 32 位模式的高 16 位；16 位模式的一个条目 |
| `CAN_FilterIdLow` | `FilterIdLow` | 32 位模式的低 16 位；16 位模式的一个条目 |
| `CAN_FilterMaskIdHigh` | `MaskIdHigh` | 32 位模式的 mask 高 16 位；16 位模式的 mask 或 ID |
| `CAN_FilterMaskIdLow` | `MaskIdLow` | 32 位模式的 mask 低 16 位；16 位模式的 mask 或 ID |
| `CAN_FilterFIFOAssignment` | `FilterFIFOAssignment` | `CAN_FILTER_FIFO0` / `CAN_FILTER_FIFO1` |
| `CAN_FilterActivation` | `FilterActivation` | `ENABLE` / `DISABLE` |

![过滤器 32 位与 16 位字段布局](image/can-filter-layout.svg)

32 位过滤器的位布局：

```text
bit 31..21 : STID[10:0]
bit 20..3  : EXID[17:0]
bit 2      : IDE
bit 1      : RTR
bit 0      : 0
```

16 位过滤器的位布局：

```text
bit 15..5 : ID[10:0]
bit 4     : IDE
bit 3     : RTR
bit 2..0  : 0
```

16 位模式下，一个 32 位的 `FR` 寄存器装两个 16 位条目。HAL 的装配关系是：

```text
FR1 = (MaskIdLow  << 16) | IdLow
FR2 = (MaskIdHigh << 16) | IdHigh
```

所以屏蔽模式下，`IdLow/MaskIdLow` 是一对，`IdHigh/MaskIdHigh` 是一对；列表模式下，这四个字段都当作 ID 使用。列表模式的四个 ID 之间没有先后区别，谁放在 `IdHigh`、谁放在 `IdLow` 不影响过滤结果。

这也解释了为什么 16 位 ID 都要左移 5 位：11 位 ID 要放到 bit15..5，IDE 在 bit4，RTR 在 bit3。只收遥控帧时，16 位条目要或上 `0x8`（RTR），不是 `0x10`；`0x10` 是 IDE 位。32 位条目里 RTR 是 bit1，也就是 `0x2`。这两个位位置不同，是过滤器实验最容易写错的地方。

### 3.5 标准库与 HAL 对照

| 标准库 | HAL | 行为差异 |
| --- | --- | --- |
| `CAN_Init` | `HAL_CAN_Init` | HAL 结束后仍在初始化模式，要再调 `HAL_CAN_Start` |
| `CAN_FilterInit` | `HAL_CAN_ConfigFilter` | 多一个 `FilterBank` 字段 |
| `CAN_Transmit` | `HAL_CAN_AddTxMessage` | HAL 非阻塞，邮箱满返回错误；不等待发送完成 |
| `CAN_TransmitStatus` | `HAL_CAN_IsTxMessagePending` / `HAL_CAN_GetTxMailboxesFreeLevel` | 查询邮箱是否还占着 |
| `CAN_Receive` | `HAL_CAN_GetRxMessage` | 都自动释放 FIFO；HAL 的缓冲区要 8 字节 |
| `CAN_MessagePending` | `HAL_CAN_GetRxFifoFillLevel` | 返回 FIFO 中的报文数 |
| `CAN_ITConfig` + NVIC | `HAL_CAN_ActivateNotification` + NVIC + 回调 | HAL 用回调，不直接写中断函数 |
| `CAN_GetITStatus` | `HAL_CAN_RxFifo0MsgPendingCallback` | 回调被调用就表示 FIFO0 有报文 |
| `CAN_OperatingModeRequest` | `HAL_CAN_RequestSleep` / `HAL_CAN_WakeUp` | 睡眠/唤醒 |
| `CAN_GetLastErrorCode` | `HAL_CAN_GetError` | 返回 HAL 错误码，不是 LEC 原始值 |

## 4. 实验一：单设备环回

### 4.1 接线

一个节点就够：

| STM32 | TJA1050 模块 | 说明 |
| --- | --- | --- |
| `PA12` | `TXD` | CAN_TX 接 TXD，不交叉 |
| `PA11` | `RXD` | CAN_RX 接 RXD |
| 5 V | `VCC` | 收发器必须 5 V 供电 |
| GND | `GND` | 与 MCU 共地 |
| `PB8` | OLED `SCL` | 软件 I2C，沿用第 02 章 |
| `PB9` | OLED `SDA` | 软件 I2C |
| `PB1` | 按键 K1 | 按下接地，内部上拉 |

环回测试不依赖总线应答，`CANH/CANL` 可以悬空，也可以接模块自带的 120 Ω 终端电阻。先只接一个节点，把自发自收跑通，再上三机。

### 4.2 CubeMX 配置

- `CAN1` 的 Mode 选 `Loopback`；
- Prescaler 48、BS1 2、BS2 3、SJW 2；
- Auto Retransmission 选 Enable，其余按 2.2 节的表；
- 不开 CAN 中断，接收用查询；
- 过滤器在代码里配成全通。

### 4.3 全通过滤器与 MyCAN 模块

先写一个所有实验共用的 `MyCAN` 模块。`MyCAN_Start()` 负责配过滤器并启动 CAN，`MyCAN_Transmit()` 和 `MyCAN_Receive()` 封装 HAL 的发送/接收。

```c
/* MyCAN.h */
#ifndef MYCAN_H
#define MYCAN_H

#include "main.h"
#include "can.h"

void MyCAN_Start(const CAN_FilterTypeDef *filter);
HAL_StatusTypeDef MyCAN_Transmit(const CAN_TxHeaderTypeDef *header,
                                 const uint8_t data[8]);
uint8_t MyCAN_ReceiveFlag(void);
HAL_StatusTypeDef MyCAN_Receive(CAN_RxHeaderTypeDef *header, uint8_t data[8]);
void MyCAN_EnableRxInterrupt(void);

extern volatile uint8_t g_can_rx_flag;
extern CAN_RxHeaderTypeDef g_can_rx_header;
extern uint8_t g_can_rx_data[8];

#endif
```

```c
/* MyCAN.c */
#include "MyCAN.h"

volatile uint8_t g_can_rx_flag;
CAN_RxHeaderTypeDef g_can_rx_header;
uint8_t g_can_rx_data[8];

void MyCAN_Start(const CAN_FilterTypeDef *filter)
{
    if (HAL_CAN_ConfigFilter(&hcan, filter) != HAL_OK)
    {
        Error_Handler();
    }
    if (HAL_CAN_Start(&hcan) != HAL_OK)
    {
        Error_Handler();
    }
}

HAL_StatusTypeDef MyCAN_Transmit(const CAN_TxHeaderTypeDef *header,
                                 const uint8_t data[8])
{
    uint32_t mailbox;

    if (HAL_CAN_GetTxMailboxesFreeLevel(&hcan) == 0U)
    {
        return HAL_BUSY;
    }
    return HAL_CAN_AddTxMessage(&hcan, header, data, &mailbox);
}

uint8_t MyCAN_ReceiveFlag(void)
{
    return (HAL_CAN_GetRxFifoFillLevel(&hcan, CAN_RX_FIFO0) > 0U) ? 1U : 0U;
}

HAL_StatusTypeDef MyCAN_Receive(CAN_RxHeaderTypeDef *header, uint8_t data[8])
{
    return HAL_CAN_GetRxMessage(&hcan, CAN_RX_FIFO0, header, data);
}

void MyCAN_EnableRxInterrupt(void)
{
    if (HAL_CAN_ActivateNotification(&hcan, CAN_IT_RX_FIFO0_MSG_PENDING) != HAL_OK)
    {
        Error_Handler();
    }
}

void HAL_CAN_RxFifo0MsgPendingCallback(CAN_HandleTypeDef *hcan_cb)
{
    if (hcan_cb->Instance == CAN1)
    {
        if (HAL_CAN_GetRxMessage(hcan_cb, CAN_RX_FIFO0,
                                 &g_can_rx_header, g_can_rx_data) == HAL_OK)
        {
            g_can_rx_flag = 1U;
        }
    }
}
```

全通过滤器就是 32 位屏蔽模式，ID 和 mask 全 0：

```c
static CAN_FilterTypeDef CAN_FilterAllPass(void)
{
    CAN_FilterTypeDef filter = {0};

    filter.FilterBank = 0U;
    filter.FilterMode = CAN_FILTERMODE_IDMASK;
    filter.FilterScale = CAN_FILTERSCALE_32BIT;
    filter.FilterIdHigh = 0x0000U;
    filter.FilterIdLow = 0x0000U;
    filter.FilterMaskIdHigh = 0x0000U;
    filter.FilterMaskIdLow = 0x0000U;
    filter.FilterFIFOAssignment = CAN_FILTER_FIFO0;
    filter.FilterActivation = ENABLE;
    filter.SlaveStartFilterBank = 14U;

    return filter;
}
```

`HAL_CAN_Init()` 由 CubeMX 的 `MX_CAN_Init()` 调用；在 `main()` 里按顺序调用 `MX_CAN_Init()`、`MyCAN_Start(&filter)`、`OLED_Init()`、`Key_Init()`。`MyCAN_Start()` 只调一次，不要放在主循环里。

### 4.4 主程序

```c
static CAN_TxHeaderTypeDef tx = {
    .StdId = 0x555U,
    .ExtId = 0U,
    .IDE = CAN_ID_STD,
    .RTR = CAN_RTR_DATA,
    .DLC = 4U,
    .TransmitGlobalTime = DISABLE
};

uint8_t tx_data[8] = {0x11, 0x22, 0x33, 0x44};
CAN_RxHeaderTypeDef rx;
uint8_t rx_data[8];

int main(void)
{
    HAL_Init();
    SystemClock_Config();
    MX_GPIO_Init();
    MX_CAN_Init();

    OLED_Init();
    Key_Init();

    CAN_FilterTypeDef filter = CAN_FilterAllPass();
    MyCAN_Start(&filter);

    OLED_ShowString(1, 1, "TxID:");
    OLED_ShowHexNum(1, 6, tx.StdId, 3);
    OLED_ShowString(2, 1, "RxID:");
    OLED_ShowString(3, 1, "Leng:");
    OLED_ShowString(4, 1, "Data:");

    while (1)
    {
        if (Key_GetNum() == 1U)
        {
            for (uint8_t i = 0U; i < 4U; i++)
            {
                tx_data[i]++;
            }
            (void)MyCAN_Transmit(&tx, tx_data);
        }

        if (MyCAN_ReceiveFlag())
        {
            if (MyCAN_Receive(&rx, rx_data) == HAL_OK)
            {
                OLED_ShowHexNum(2, 6, rx.StdId, 3);
                OLED_ShowHexNum(3, 6, rx.DLC, 1);
                OLED_ShowHexNum(4, 6, rx_data[0], 2);
                OLED_ShowHexNum(4, 9, rx_data[1], 2);
                OLED_ShowHexNum(4, 12, rx_data[2], 2);
                OLED_ShowHexNum(4, 15, rx_data[3], 2);
            }
        }
    }
}
```

### 4.5 现象与边界

按下 K1，屏幕第一行显示发送 ID `555`，第二行显示接收 ID `555`，第三行长度 `4`，第四行数据从 `11 22 33 44` 开始递增。环回模式下发送方自己就是接收方，所以不接第二个节点也能收到。

如果按下 K1 后屏幕只更新发送数据、接收区不动，先查 `MyCAN_Start()` 是否调用、`HAL_CAN_Start()` 是否返回 `HAL_OK`，再查过滤器是否真的全通。如果把 `MyCAN_Transmit()` 的返回值临时显示出来，`HAL_BUSY` 说明三个邮箱都占着，环回模式下通常不会发生，检查是否在中断里也调用了发送。

## 5. 实验二：三设备广播

### 5.1 接线

三个节点按第 11 章的拓扑接线：

| 节点 | MCU | 收发器 | OLED | 按键 |
| --- | --- | --- | --- | --- |
| 1 | STM32F103C8T6 | TJA1050 | PB8/PB9 | K1=PB1，K2=PB11 |
| 2 | STM32F103C8T6 | TJA1050 | PB8/PB9 | K1=PB1，K2=PB11 |
| 3 | STM32F103C8T6 | TJA1050 | PB8/PB9 | K1=PB1，K2=PB11 |

每个节点的 TJA1050：`VCC` 接 5 V，`GND` 与自己的 MCU 共地，`TXD` 接 `PA12`，`RXD` 接 `PA11`，`CANH/CANL` 并到总线。总线两端各保留一个 120 Ω；中间的模块如果方便，把自带的 120 Ω 去掉，不方便时短距离实验可以保留，但要知道这不符合规范。

下载时只给一块板接 ST-LINK，另外两块用充电宝或 USB 供电，避免两个 ST-LINK 同时接电脑互相干扰。三块板的程序只差发送 ID：

```c
tx.StdId = 0x555U;   /* 节点 1 */
tx.StdId = 0x666U;   /* 节点 2 */
tx.StdId = 0x777U;   /* 节点 3 */
```

每块板只保留自己那一行，不要三行都编译进去。

### 5.2 配置差异

把 `CAN1` 的 Mode 从 `Loopback` 改成 `Normal`，其余参数不变；过滤器仍用全通，接收用查询。三块板都下载同一套代码，只改 `tx.StdId`。

### 5.3 现象与边界

按下节点 1 的 K1，节点 2 和节点 3 的第二行显示 `555`，长度 4，数据递增；节点 1 自己不显示这帧，因为正常模式下控制器不会把自己的发送帧回送给自己。按节点 2、节点 3 的 K1，另外两个节点分别收到 `666`、`777`。

三机实验有三个硬条件：

- 至少两个节点处于正常模式，否则发送方收不到 ACK；
- 三个节点的波特率必须一致；本章统一 125 kbit/s；
- 三个节点的发送 ID 不能相同，否则同时发送时仲裁段完全一样，硬件无法分胜负。

如果只有发送方的屏幕在动、其他节点都没反应，按“物理层 → 模式 → 波特率 → 过滤器”的顺序查：先看 `CANH/CANL` 是否接反、终端电阻是否只在两端，再确认三块板都下载了 Normal 模式、都用了 125 kbit/s，最后确认过滤器没有被改成只放行某个 ID。若发送方自己报 ACK 错误，说明总线上没有第二个正常节点应答，不是接收代码的问题。

## 6. 实验三：标准/扩展、数据/遥控帧

### 6.1 四种帧的发送结构

把待发帧做成一个结构体数组，每按一次 K1 发下一帧：

```c
typedef struct
{
    CAN_TxHeaderTypeDef header;
    uint8_t data[8];
} CanTxFrame;

static CanTxFrame tx_frames[] = {
    {
        .header = { .StdId = 0x555U, .ExtId = 0U, .IDE = CAN_ID_STD,
                    .RTR = CAN_RTR_DATA, .DLC = 4U,
                    .TransmitGlobalTime = DISABLE },
        .data = {0x11, 0x22, 0x33, 0x44}
    },
    {
        .header = { .StdId = 0U, .ExtId = 0x12345678U, .IDE = CAN_ID_EXT,
                    .RTR = CAN_RTR_DATA, .DLC = 4U,
                    .TransmitGlobalTime = DISABLE },
        .data = {0xAA, 0xBB, 0xCC, 0xDD}
    },
    {
        .header = { .StdId = 0x666U, .ExtId = 0U, .IDE = CAN_ID_STD,
                    .RTR = CAN_RTR_REMOTE, .DLC = 0U,
                    .TransmitGlobalTime = DISABLE },
        .data = {0}
    },
    {
        .header = { .StdId = 0U, .ExtId = 0x0789ABCDU, .IDE = CAN_ID_EXT,
                    .RTR = CAN_RTR_REMOTE, .DLC = 0U,
                    .TransmitGlobalTime = DISABLE },
        .data = {0}
    }
};

static uint8_t tx_index;

/* 以下放在 main() 的 while (1) 内 */
if (Key_GetNum() == 1U)
{
    (void)MyCAN_Transmit(&tx_frames[tx_index].header,
                         tx_frames[tx_index].data);
    tx_index++;
    if (tx_index >= sizeof(tx_frames) / sizeof(tx_frames[0]))
    {
        tx_index = 0U;
    }
}
```

发送时取当前项，发完下标加一，到末尾回到 0。注意扩展帧的 ID 是 29 位，`0x0789ABCD` 合法，`0x6789ABCD` 超出范围；HAL 的断言只在调试版生效，超出范围时不要指望它替你报错。

### 6.2 接收与显示

```c
if (MyCAN_ReceiveFlag())
{
    if (MyCAN_Receive(&rx, rx_data) == HAL_OK)
    {
        if (rx.IDE == CAN_ID_STD)
        {
            OLED_ShowString(1, 6, "Std ");
            OLED_ShowHexNum(2, 6, rx.StdId, 8);
        }
        else
        {
            OLED_ShowString(1, 6, "Ext ");
            OLED_ShowHexNum(2, 6, rx.ExtId, 8);
        }

        if (rx.RTR == CAN_RTR_DATA)
        {
            OLED_ShowString(1, 10, "Data  ");
            OLED_ShowHexNum(3, 6, rx.DLC, 1);
            OLED_ShowHexNum(4, 6, rx_data[0], 2);
            OLED_ShowHexNum(4, 9, rx_data[1], 2);
            OLED_ShowHexNum(4, 12, rx_data[2], 2);
            OLED_ShowHexNum(4, 15, rx_data[3], 2);
        }
        else
        {
            OLED_ShowString(1, 10, "Remote");
            OLED_ShowHexNum(3, 6, rx.DLC, 1);
            OLED_ShowHexNum(4, 6, 0x00, 2);
            OLED_ShowHexNum(4, 9, 0x00, 2);
            OLED_ShowHexNum(4, 12, 0x00, 2);
            OLED_ShowHexNum(4, 15, 0x00, 2);
        }
    }
}
```

字符串 `Data  ` 后面留两个空格，是为了覆盖 `Remote` 的尾巴；OLED 不会自动清掉旧字符，长度不一致会留下残影。

### 6.3 现象与边界

环回模式下按 K1，屏幕依次显示：标准数据帧 `0x555`、扩展数据帧 `0x12345678`、标准遥控帧 `0x666`、扩展遥控帧 `0x0789ABCD`，然后回到第一帧。遥控帧没有数据段，第四行显示 `00 00 00 00`，DLC 为 0。

把 Mode 改成 Normal，把发送和接收拆到两个节点，也能看到同样四种帧。注意正常模式下发送节点不会收到自己的帧；如果两个节点都烧同一份“发送+接收”代码，发送方屏幕的接收区不应期待出现自己刚发的帧。

## 7. 实验四：标识符过滤器

过滤器实验用环回模式最方便：一个节点既发又收，改过滤器后按 K1 依次发送一组 ID，看哪些 ID 能被自己接收。课程用的待发 ID 是 `0x123、0x234、0x345、0x456、0x567、0x678`，每次按 K1 发下一个。下面每小节只列出要改的字段；`FilterBank = 0`、`FilterFIFOAssignment = CAN_FILTER_FIFO0`、`FilterActivation = ENABLE`、`SlaveStartFilterBank = 14` 沿用 7.1 的配置。

### 7.1 16 位列表模式

目标：只接收 `0x234、0x345、0x567`。

```c
CAN_FilterTypeDef filter = {0};

filter.FilterBank = 0U;
filter.FilterMode = CAN_FILTERMODE_IDLIST;
filter.FilterScale = CAN_FILTERSCALE_16BIT;
filter.FilterIdHigh = 0x234U << 5;
filter.FilterIdLow = 0x345U << 5;
filter.FilterMaskIdHigh = 0x567U << 5;
filter.FilterMaskIdLow = 0x000U << 5;
filter.FilterFIFOAssignment = CAN_FILTER_FIFO0;
filter.FilterActivation = ENABLE;
filter.SlaveStartFilterBank = 14U;
```

列表模式下四个 16 位字段都当作 ID，`FilterMaskId*` 不再表示 mask。四个 ID 的先后顺序不影响结果，所以这段代码和标准库版本只是常量名和 `FilterBank` 的差别。

列表模式没有“空位”概念：第四个字段填 0，相当于放行 ID `0x000` 的标准数据帧。测试列表里没有 `0x000`，所以看不出影响；要严谨，可以把不用的条目设成一个不会出现的 ID，或者只使用实际需要的过滤器组。

预期现象：按 K1 循环发送，只有 `0x234、0x345、0x567` 会被接收区显示，`0x123、0x456、0x678` 被过滤掉。用第二个静默模式的节点监听总线，可以看到所有 ID 都确实发出了，只是第一个节点没收。

### 7.2 16 位屏蔽模式

目标：接收 `0x200~0x2FF` 和 `0x320~0x32F` 两组标准数据帧。

```c
filter.FilterMode = CAN_FILTERMODE_IDMASK;
filter.FilterScale = CAN_FILTERSCALE_16BIT;
filter.FilterIdHigh = 0x200U << 5;
filter.FilterMaskIdHigh = (0x700U << 5) | 0x10U | 0x08U;
filter.FilterIdLow = 0x320U << 5;
filter.FilterMaskIdLow = (0x7F0U << 5) | 0x10U | 0x08U;
```

`0x700 << 5` 比较 ID 的高 3 位，放行 `0x200~0x2FF`；`0x7F0 << 5` 比较 ID 的高 7 位，放行 `0x320~0x32F`。`0x10` 是 IDE 位，`0x08` 是 RTR 位，把它们放进 mask 并让 ID 对应位为 0，就要求“标准格式 + 数据帧”。如果只想收遥控帧，把 ID 的 RTR 位或上 `0x8`；不要把 RTR 写成 `0x10`。

预期现象：`0x200、0x201、0x2F1、0x2FF` 和 `0x320、0x321、0x32E、0x32F` 被接收；`0x100`、`0x310` 等被过滤。课程用每组首尾各两个 ID 做代表，不必把每组 256 个 ID 都发一遍。

### 7.3 32 位列表模式

目标：接收标准帧 `0x123` 和扩展帧 `0x12345678`。

```c
uint32_t id1 = (uint32_t)0x123U << 21;                 /* 标准 ID，IDE=0，RTR=0 */
uint32_t id2 = ((uint32_t)0x12345678U << 3) | 0x4U;    /* 扩展 ID，IDE=1，RTR=0 */

filter.FilterMode = CAN_FILTERMODE_IDLIST;
filter.FilterScale = CAN_FILTERSCALE_32BIT;
filter.FilterIdHigh = (uint16_t)(id1 >> 16);
filter.FilterIdLow = (uint16_t)(id1 & 0xFFFFU);
filter.FilterMaskIdHigh = (uint16_t)(id2 >> 16);
filter.FilterMaskIdLow = (uint16_t)(id2 & 0xFFFFU);
```

32 位列表模式下，`FR1` 是第一个 ID，`FR2` 是第二个 ID，两者没有先后区别。标准 ID 左移 21 位放到 `STID[10:0]`；扩展 ID 左移 3 位后，bit2 置 1 表示扩展帧，bit1 保持 0 表示数据帧。

预期现象：`0x123` 和 `0x12345678` 被接收，其他标准/扩展 ID 被过滤。

### 7.4 32 位屏蔽模式

目标：接收扩展 ID `0x12345600~0x123456FF`。

```c
uint32_t id = ((uint32_t)0x12345600U << 3) | 0x4U;
uint32_t mask = ((uint32_t)0x1FFFFF00U << 3) | 0x4U | 0x2U;

filter.FilterMode = CAN_FILTERMODE_IDMASK;
filter.FilterScale = CAN_FILTERSCALE_32BIT;
filter.FilterIdHigh = (uint16_t)(id >> 16);
filter.FilterIdLow = (uint16_t)(id & 0xFFFFU);
filter.FilterMaskIdHigh = (uint16_t)(mask >> 16);
filter.FilterMaskIdLow = (uint16_t)(mask & 0xFFFFU);
```

`0x1FFFFF00` 把扩展 ID 的低 8 位屏蔽掉，所以 `0x12345600~0x123456FF` 都通过；`0x4` 要求 IDE=1（扩展帧），`0x2` 要求 RTR=0（数据帧）。如果把 mask 的 `0x2` 去掉，遥控帧也会通过；如果 ID 的 `0x4` 去掉，标准帧也可能通过。

预期现象：`0x12345600、0x12345601、0x123456F1、0x123456FF` 被接收，`0x0789ABxx` 等被过滤。

### 7.5 只收遥控帧

32 位屏蔽模式只比较 RTR 位：

```c
filter.FilterMode = CAN_FILTERMODE_IDMASK;
filter.FilterScale = CAN_FILTERSCALE_32BIT;
filter.FilterIdHigh = 0U;
filter.FilterIdLow = 0x0002U;         /* RTR=1：遥控帧 */
filter.FilterMaskIdHigh = 0U;
filter.FilterMaskIdLow = 0x0002U;     /* 只比较 RTR */
```

这样任意 ID 的遥控帧都能通过，数据帧被挡住。只收数据帧时把 `FilterIdLow` 改成 0，mask 仍为 `0x0002`。

如果坚持用 16 位过滤器，RTR 在 bit3，条目要或上 `0x8`；课程字幕里出现过“或上 0x10”的说法，那是把 IDE 位当成了 RTR，实际代码要用 `0x8`。

### 7.6 多过滤器与静默监视

一个过滤器组不够用时，可以配置多个组。每组的 `FilterBank` 不同，都调用一次 `HAL_CAN_ConfigFilter()`；通过任意一组的报文都能进 FIFO。比如过滤器 0 放行 `0x234、0x345、0x567`，过滤器 1 放行 `0x123、0x678`，两组都激活，就能放行五个 ID。

调试过滤器时，准备一个静默模式的节点做“总线监听”：它不发送、不应答，只接收所有帧，能证明被过滤掉的 ID 确实发到了总线上。静默节点的过滤器配全通，OLED 显示所有 ID；被测节点只显示通过过滤器的 ID。两者对照，过滤器的行为一目了然。

## 8. 实验五：中断接收

### 8.1 中断链路

查询接收适合单帧、低频的场景；数据帧多、需要组包时，中断更合适。bxCAN 的接收中断链路是：

```text
FIFO0 收到报文 → FMP0 置位 → CAN1_RX0 中断 → HAL_CAN_IRQHandler(&hcan)
→ HAL_CAN_RxFifo0MsgPendingCallback(&hcan) → HAL_CAN_GetRxMessage()
```

CubeMX 里要勾选 CAN1 的 RX0 中断，生成 `USB_LP_CAN1_RX0_IRQHandler()`；HAL 的中断处理函数负责分派中断、清除可清标志并调用回调，FMP0 则由读 FIFO 递减。应用层只需要重写 `HAL_CAN_RxFifo0MsgPendingCallback()`，不要在回调里再写一套标志清除。

### 8.2 代码

在 `MyCAN_Start()` 之后调用：

```c
MyCAN_EnableRxInterrupt();
```

回调已经在 4.3 节的 `MyCAN.c` 里给出：读取 FIFO0，把数据存到全局结构体，置 `g_can_rx_flag`。主循环只判断标志：

```c
if (g_can_rx_flag == 1U)
{
    g_can_rx_flag = 0U;
    /* 用 g_can_rx_header / g_can_rx_data 显示或处理 */
}
```

不要在回调里做 OLED 刷新、长延时或复杂计算；中断里只做“取走数据 + 置标志”，把显示和协议处理留给主循环。

### 8.3 现象与边界

中断接收的现象和查询接收一样：按 K1 发帧，屏幕显示收到的帧。区别在数据量大时才体现：FIFO 可以缓冲 3 帧，CPU 晚一点处理也不会立刻丢；如果 FIFO 满了，按 `RFLM` 的配置覆盖或丢弃。

两个容易踩的点：

- 回调里读了 FIFO，FMP 会自动减一；不要试图用 `HAL_CAN_ClearITPendingBit()` 清 FMP，HAL 没有为 FMP 提供这个接口，硬清还可能丢掉队列里的报文。
- 如果回调里不读 FIFO，FMP 一直非零，中断会反复进入，主循环像卡死一样。课程在调试时看到“程序一直停在中断函数”，原因就是只进了中断、没有读走数据。

## 9. 实验六：三种数据传输策略

前五个实验解决“怎么发一帧、怎么收一帧”；实际项目还要决定“什么时候发”。课程总结了三种策略：定时传输、触发传输、请求传输。发送设备用一块板，接收设备用另一块板，都配 Normal 模式、全通过滤器。

### 9.1 定时传输

数据提供方按固定周期广播，接收方只管收。课程用 100 ms 周期；这里用 `HAL_GetTick()` 实现，不额外配定时器：

```c
CAN_TxHeaderTypeDef tx_timed = {
    .StdId = 0x100U,
    .ExtId = 0U,
    .IDE = CAN_ID_STD,
    .RTR = CAN_RTR_DATA,
    .DLC = 4U,
    .TransmitGlobalTime = DISABLE
};

uint8_t timed_data[8] = {0x11, 0x22, 0x33, 0x44};
uint32_t last_tick;

/* 主循环 */
if (HAL_GetTick() - last_tick >= 100U)
{
    last_tick += 100U;
    for (uint8_t i = 0U; i < 4U; i++)
    {
        timed_data[i]++;
    }
    (void)MyCAN_Transmit(&tx_timed, timed_data);
}
```

定时传输适合频繁使用、接收方需要持续刷新的数据，比如转速、温度。周期由数据刷新率和总线负载共同决定；周期越短，占用总线越多。高优先级 ID 的定时帧不能发得太密，否则低优先级帧可能一直抢不到总线。

如果项目里已经按第 05 章配了 TIM2，可以把 `HAL_GetTick()` 换成 TIM2 更新中断置标志，主循环再判断标志；思路一样，都是“中断置位、主循环发送”，不要在中断里直接调用 CAN 发送和 OLED 显示。

### 9.2 触发传输

发送方平时不发，满足条件才发。课程用按键模拟触发：

```c
CAN_TxHeaderTypeDef tx_trigger = {
    .StdId = 0x200U,
    .ExtId = 0U,
    .IDE = CAN_ID_STD,
    .RTR = CAN_RTR_DATA,
    .DLC = 4U,
    .TransmitGlobalTime = DISABLE
};

uint8_t trigger_data[8] = {0x11, 0x22, 0x33, 0x44};
uint8_t trigger_flag;

/* 主循环 */
if (Key_GetNum() == 1U)
{
    trigger_flag = 1U;
}

if (trigger_flag == 1U)
{
    trigger_flag = 0U;
    for (uint8_t i = 0U; i < 4U; i++)
    {
        trigger_data[i]++;
    }
    (void)MyCAN_Transmit(&tx_trigger, trigger_data);
}
```

按键只是触发源的一种。实际项目里可以是“检测到故障”“数据变化超过阈值”“完成一次采样”等事件。触发传输的频率不固定，适合报警、通知和偶发事件。

### 9.3 请求传输

接收方主导：先发请求，发送方再回数据。课程规定：

- `0x300` 的标准遥控帧表示“请求 `0x300` 的数据”；
- `0x3FF` 的标准数据帧也是一种请求，数据段可以携带请求参数；
- 发送方收到请求后，回 `0x300` 的标准数据帧。

接收方的请求代码：

```c
CAN_TxHeaderTypeDef req_remote = {
    .StdId = 0x300U,
    .ExtId = 0U,
    .IDE = CAN_ID_STD,
    .RTR = CAN_RTR_REMOTE,
    .DLC = 0U,
    .TransmitGlobalTime = DISABLE
};

CAN_TxHeaderTypeDef req_data = {
    .StdId = 0x3FFU,
    .ExtId = 0U,
    .IDE = CAN_ID_STD,
    .RTR = CAN_RTR_DATA,
    .DLC = 0U,
    .TransmitGlobalTime = DISABLE
};

/* 主循环 */
uint8_t dummy[8] = {0};
uint8_t key = Key_GetNum();

if (key == 1U)
{
    (void)MyCAN_Transmit(&req_remote, dummy);
}
else if (key == 2U)
{
    (void)MyCAN_Transmit(&req_data, dummy);
}
```

`req_data` 这里 `DLC = 0`，只表达请求；要携带参数，把 `DLC` 和 `dummy` 换成实际参数即可。

发送方收到请求后置 `request_flag`，再回数据：

```c
CAN_TxHeaderTypeDef tx_request = {
    .StdId = 0x300U,
    .ExtId = 0U,
    .IDE = CAN_ID_STD,
    .RTR = CAN_RTR_DATA,
    .DLC = 4U,
    .TransmitGlobalTime = DISABLE
};

uint8_t request_data[8] = {0x11, 0x22, 0x33, 0x44};
uint8_t request_flag;

/* 主循环 */
if (MyCAN_ReceiveFlag())
{
    if (MyCAN_Receive(&rx, rx_data) == HAL_OK)
    {
        if ((rx.IDE == CAN_ID_STD) &&
            (rx.RTR == CAN_RTR_REMOTE) &&
            (rx.StdId == 0x300U))
        {
            request_flag = 1U;
        }
        if ((rx.IDE == CAN_ID_STD) &&
            (rx.RTR == CAN_RTR_DATA) &&
            (rx.StdId == 0x3FFU))
        {
            request_flag = 1U;
        }
    }
}

if (request_flag == 1U)
{
    request_flag = 0U;
    for (uint8_t i = 0U; i < 4U; i++)
    {
        request_data[i]++;
    }
    (void)MyCAN_Transmit(&tx_request, request_data);
}
```

请求传输是“君子协议”：收到遥控帧回不回数据、回哪个 ID，完全由软件决定；遥控帧和数据帧的 ID 也可以不同。数据帧请求比遥控帧更灵活，因为数据段可以带参数；实际项目里纯遥控帧用得并不多，但它是理解 CAN 请求式通信的好例子。

### 9.4 两机现象

接收设备的屏幕分四行：第一行 `Rx`，第二行 `Tim`，第三行 `Tri`，第四行 `Req`，第三、四行分别显示 `0x200` 和 `0x300` 的数据。发送设备也分四行：第一行 `Tx`，第二行 `Tim`，第三行 `Tri`，第四行 `Req`。

上电后：

- 第二行每 100 ms 刷新一次，接收方跟着刷新，这是定时传输；
- 按发送方的 K1，第三行变化，接收方第三行跟着变化，这是触发传输；
- 按接收方的 K1（遥控帧请求）或 K2（数据帧请求），发送方发 `0x300` 数据帧，接收方第四行变化，这是请求传输。

如果定时行不动，先看 `HAL_GetTick()` 是否在递增、`MyCAN_Transmit()` 是否返回 `HAL_OK`；如果触发/请求行不动，检查发送方是否真的收到了请求帧、过滤器是否把请求帧放行、接收方是否在请求后正确处理了回帧。

### 9.5 上层协议与 ID 规划

这三种策略只是“怎么发”的骨架，真正做项目还要规定“ID 怎么分配、数据段每个字节是什么意思”。这套约定叫上层协议。小项目可以自己定；大项目里各厂商各自定 ID，设备就很难整合，于是有了 CANopen、J1939 等标准。CANopen 规定了 ID 分配、SDO/PDO 传输模型；J1939 规定了 29 位 ID 的分段和参数组。入门阶段先把本章的三种策略跑通，后续用到哪个协议再查对应规范。

## 10. 本章小结

本章把第 11 章的协议落到了 STM32 的 bxCAN 上：

- bxCAN 负责位时序、位填充、CRC、ACK、仲裁和错误计数，程序只面对邮箱、过滤器和 FIFO；
- 125 kbit/s 的配置是 APB1 36 MHz、Prescaler 48、BS1 2、BS2 3、SJW 2，采样点 50%；
- HAL 的启动顺序是 `HAL_CAN_Init → HAL_CAN_ConfigFilter → HAL_CAN_Start`，中断再加 `HAL_CAN_ActivateNotification`；
- 环回模式用于单板自测，正常模式至少两个节点，静默模式只监听不应答；
- 过滤器要按 32 位/16 位、列表/屏蔽分别计算位位置，16 位 RTR 是 `0x8`，32 位 RTR 是 `0x2`；
- 定时、触发、请求三种策略对应三种数据使用场景，ID 分配和发送频率要在项目层面统一设计。

原课程代码基于标准库，本章的 HAL 版本保留了实验顺序、接线和参数；两者在寄存器级的行为一致，差别主要在接口形态：标准库示例的发送封装带状态轮询，HAL 的发送函数非阻塞、需要自己查邮箱；标准库的中断要自己查标志，HAL 用回调。把这些差异记住，再回头看标准库代码就不会混。

本章配图按课程内容自绘为 SVG；标准库源码对照课程公开示例，HAL 代码按本机 FW_F1 1.8.7 重写并做过语法编译检查。

上一篇：[[11 CAN 协议基础：差分总线、帧格式、位时序与仲裁]]
