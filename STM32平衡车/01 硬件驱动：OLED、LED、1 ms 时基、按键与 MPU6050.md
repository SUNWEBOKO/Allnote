# 01 硬件驱动：OLED、LED、1 ms 时基、按键与 MPU6050

上一篇：[[00 课程简介与硬件平台]]
下一篇：[[02 硬件驱动：PWM、电机、编码器与双串口]]

## 1 驱动清单与接线

课程把平衡车底层拆成一组驱动模块。本节先移植前五个，电机、编码器和串口留到下一篇。

| 模块 | 作用 | 外设或引脚 | 本节 |
| --- | --- | --- | --- |
| OLED | 显示调试信息 | PB8/PB9 软件 I2C | 移植 |
| LED | 运行指示 | PC13 | 移植 |
| Timer | 1 ms 定时中断 | TIM1 | 移植 |
| Key | 四个板载按键 | PB1、PB0、PA5、PA4 | 移植 |
| MyI2C 与 MPU6050 | 姿态原始数据 | PB10/PB11 软件 I2C | 移植 |
| PWM 与 Motor | 两个直流电机 | TIM2 | 下一篇 |
| Encoder | 两路编码器 | TIM3、TIM4 | 下一篇 |
| Serial | 串口排针 | USART1 | 下一篇 |
| BlueSerial | 蓝牙模块 | USART2 | 下一篇 |
| NRF24L01 | 遥控器无线通信 | SPI | 第二部分 |

F103C8T6 只有 TIM1～TIM4 四个定时器，分配跟着硬件走：TIM1 出 1 ms 定时中断，TIM2 输出 PWM 驱动电机，TIM3 和 TIM4 分别接两个电机的编码器。PWM 通道和编码器接口都绑定定时器的指定引脚，换定时器就要重新分配引脚。

接线分两路。ST-LINK 接 STM32 最小系统板右侧排针，ST-LINK 有两排针脚，插远离缺口的一排；控制板已经用电池供电时，ST-LINK 的 3.3 V 红线不接，避免两个电源并联。USB 转串口接绿色控制板上的四针串口排针，模块的 TX 接板上的 RX、RX 接板上的 TX、GND 共地，只在需要有线调试时连接。

平衡车装上电池、打开电池盒上的总开关后，板上模块由 3.3 V 供电。控制板原理图是模块之间的直接连接，写驱动时以网络标号和下面的引脚表为准。

## 2 工程接入与引脚

CubeMX 负责引脚模式、时钟和外设参数，用户驱动不再重复配置。本节的引脚分配如下。

| 功能 | 引脚 | CubeMX 配置 |
| --- | --- | --- |
| LED | PC13 | 推挽输出，初始高 |
| OLED SCL/SDA | PB8/PB9 | 开漏输出，初始化后释放为高 |
| MPU6050 SCL/SDA | PB10/PB11 | 开漏输出，初始化后释放为高 |
| TIM1 | 内部时钟 | PSC=71，ARR=999，更新中断 |

按键的引脚和键码一一对应。

| 按键 | 引脚 | 键码 |
| --- | --- | --- |
| K1 | PB1 | 1 |
| K2 | PB0 | 2 |
| K3 | PA5 | 3 |
| K4 | PA4 | 4 |

四个按键都配置为输入上拉，按下接地，`Key_GetState()` 读到低电平就返回对应键码。

TIM1 是高级定时器，挂在 APB2。系统时钟 72 MHz，定时器时钟也是 72 MHz，1 ms 的定时周期由预分频和自动重装值决定：

$$
T=\frac{(PSC+1)(ARR+1)}{f_{TIM}}=\frac{72\times1000}{72\times10^6}=1\ \mathrm{ms}.
$$

新增的用户源文件登记到根 `CMakeLists.txt`：

```cmake
target_sources(${CMAKE_PROJECT_NAME} PRIVATE
    Core/Src/OLED.c
    Core/Src/OLED_Data.c
    Core/Src/led.c
    Core/Src/Timer.c
    Core/Src/key.c
    Core/Src/MyI2C.c
    Core/Src/MPU6050.c
)
```

`pwm.c`、`motor.c`、`encoder.c`、`serial.c`、`BlueSerial.c` 在下一篇登记。

初始化顺序按依赖排：先让各驱动就绪，最后启动 1 ms 时基。下面是把本节五个驱动全接上时的顺序，各段测试程序按需取用其中几行。

```c
MX_GPIO_Init();
MX_TIM1_Init();

LED_Init();
Key_Init();
OLED_Init();
MPU6050_Init();

Timer_Init();   /* 最后启动，回调会读 MPU6050 */
```

TIM1 一启动就每 1 ms 进入回调，回调读 MPU6050 时会和初始化争用 PB10/PB11 这条软件 I2C 总线，所以 `Timer_Init()` 必须排在 `MPU6050_Init()` 之后。`01 基础驱动代码` 的 `main.c` 把这条顺序写在第 3 段测试程序里，平时是注释状态，见第 9 节。

HAL 的 `MX_xxx_Init()` 已经配置好时钟、引脚和 NVIC，用户的 `XX_Init()` 只负责启动外设或建立初始状态。例如 `Key_Init()` 是空函数，按键的 GPIO 已由 `MX_GPIO_Init()` 配好；`Timer_Init()` 只调用 `HAL_TIM_Base_Start_IT()` 启动更新中断。

## 3 OLED

OLED 用 PB8/PB9 的软件 I2C，四条驱动文件来自 0.96 寸 OLED 模块教程的 V2.0 UTF-8 汉字版：`OLED.c`、`OLED.h`、`OLED_Data.c`、`OLED_Data.h`。这一版能显示小字体、浮点数和汉字；STM32 入门教程里那份 OLED 模块功能少一些，两份接口不同，不能混用。引脚配置为开漏输出，写 1 只是释放总线，高电平靠 OLED 模块上的上拉电阻。

初始化后先写显存，再调用 `OLED_Update()` 把显存送到屏幕：

```c
OLED_Init();
OLED_ShowString(0, 0, "Hello", OLED_8X16);
OLED_ShowString(0, 16, "world", OLED_6X8);
OLED_Update();
```

`OLED_8X16` 是 8×16 字体，`OLED_6X8` 是 6×8 小字体。显示函数只改 MCU 内部的显存，不调用 `OLED_Update()` 时屏幕不会变化；这是移植后最容易漏的一步。

原课程在 Keil 下编译含 UTF-8 汉字的 OLED 字库时，需要在 C/C++ 选项里加 `--no-multibyte-chars`；本工程的 GCC/CMake 构建不需要这一项。

下载后应看到第一行 `Hello`、第二行较小的 `world`。显示正常说明 OLED 的电源、I2C 总线和驱动都通了。

## 4 LED

板载 LED 接 PC13，低电平点亮。驱动用四个宏描述引脚和有效电平：

```c
#define LED_PORT        GPIOC
#define LED_PIN         GPIO_PIN_13
#define LED_ON_LEVEL    GPIO_PIN_RESET
#define LED_OFF_LEVEL   GPIO_PIN_SET
```

`LED_Init()` 把引脚写成熄灭状态，`LED_ON()`、`LED_OFF()` 和 `LED_Turn()` 分别点亮、熄灭和翻转：

```c
void LED_Init(void)
{
	HAL_GPIO_WritePin(LED_PORT, LED_PIN, LED_OFF_LEVEL);
}

void LED_ON(void)
{
	HAL_GPIO_WritePin(LED_PORT, LED_PIN, LED_ON_LEVEL);
}

void LED_OFF(void)
{
	HAL_GPIO_WritePin(LED_PORT, LED_PIN, LED_OFF_LEVEL);
}

void LED_Turn(void)
{
	if (HAL_GPIO_ReadPin(LED_PORT, LED_PIN) == LED_ON_LEVEL)
	{
		LED_OFF();
	}
	else
	{
		LED_ON();
	}
}
```

循环里翻转并延时 500 ms，板上 LED 应每 500 ms 改变一次状态。`HAL_Delay()` 依赖 SysTick 且会阻塞主循环，只用于这种点亮测试，不放进控制节拍。

## 5 1 ms 时基

TIM1 的更新中断是后续所有定时任务的基础：按键扫描、MPU6050 采样、以及后面的控制计算都挂在它上面。CubeMX 设 PSC=71、ARR=999，计数时钟 1 MHz，计满 1000 个数就是 1 ms。

`Timer.c` 只启动更新中断：

```c
void Timer_Init(void)
{
	HAL_TIM_Base_Start_IT(&htim1);
}
```

主程序定义唯一的定时回调，按 `Instance` 区分定时器：

```c
void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim)
{
	if (htim->Instance == TIM1)
	{
		Key_Tick();
		MPU6050_GetData(&data);
		Timercount = __HAL_TIM_GetCounter(&htim1);
	}
}
```

验证 1 ms 可以用一个自增变量：回调里 `Count++`，主循环用 `%05d` 显示。1 ms 下一次加一，1 s 加 1000，所以显示值的千位每秒进一；千位变化一次就是 1 s。

## 6 按键

四个按键的扫描不放在主循环里等，而是由 1 ms 回调驱动。`Key_Tick()` 每 20 ms 采样一次，检测到松手瞬间才把键码写进 `Key_Num`：

```c
uint8_t Key_Num;

uint8_t Key_GetState(void)
{
	if (HAL_GPIO_ReadPin(GPIOB, GPIO_PIN_1) == GPIO_PIN_RESET) return 1;
	if (HAL_GPIO_ReadPin(GPIOB, GPIO_PIN_0) == GPIO_PIN_RESET) return 2;
	if (HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_5) == GPIO_PIN_RESET) return 3;
	if (HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_4) == GPIO_PIN_RESET) return 4;
	return 0;
}

void Key_Tick(void)
{
	static uint8_t Count;
	static uint8_t CurrState, PrevState;

	Count ++;
	if (Count >= 20)
	{
		Count = 0;
		PrevState = CurrState;
		CurrState = Key_GetState();
		if (CurrState == 0 && PrevState != 0)
		{
			Key_Num = PrevState;
		}
	}
}

uint8_t Key_GetNum(void)
{
	uint8_t Temp;
	if (Key_Num)
	{
		Temp = Key_Num;
		Key_Num = 0;
		return Temp;
	}
	return 0;
}
```

`Key_GetState()` 只读当前按住的键，不消抖；`Key_Tick()` 用 20 ms 采样和“上次有键、这次无键”的条件过滤抖动，并在松手时发布键码；`Key_GetNum()` 读取后自动清零，主循环不会重复处理同一个键。

测试时把键码映射成加减：K1 加 1、K2 减 1、K3 加 10、K4 减 10，同时显示一个不断刷新的计数。按住按键不放，计数仍在刷新，说明主循环没有被按键阻塞。

`Key_Tick()` 必须由 1 ms 回调调用。漏掉这一句，`Key_GetNum()` 永远返回 0，按键看起来完全没反应。

## 7 MPU6050

MPU6050 用 PB10/PB11 的软件 I2C，和 OLED 的 PB8/PB9 是两条独立总线。模块板上有上拉电阻，MCU 侧配置开漏输出即可。

初始化先读 `WHO_AM_I`（0x75），返回值是 0x68 或 0x74 才继续；然后退出睡眠、选择时钟源、设置采样率分频、DLPF、陀螺量程 ±2000 °/s、加速度量程 ±16 g。初始化的每一步都通过 `HAL_OK`/`HAL_ERROR` 返回状态，主程序可以先看 `MPU6050_Init()` 的返回值再继续。

读原始数据从 0x3B 开始，一次突发读 14 字节。数据排列是：

| 字节 | 内容 |
| --- | --- |
| 0～1 | AccX 高、低 |
| 2～3 | AccY 高、低 |
| 4～5 | AccZ 高、低 |
| 6～7 | 温度高、低（本节跳过） |
| 8～9 | GyroX 高、低 |
| 10～11 | GyroY 高、低 |
| 12～13 | GyroZ 高、低 |

突发读的关键是只启动一次传输：写寄存器地址、重复起始、读地址，然后连续读 14 个字节；除最后一个字节给非应答，其余都给应答，最后发停止条件。MPU6050 内部地址指针会自动递增。

```c
HAL_StatusTypeDef MPU6050_ReadReg(uint8_t reg, uint8_t *data, uint16_t length)
{
	uint16_t i;

	MyI2C_Start();
	MyI2C_SendByte(MPU6050_ADDR_WRITE);
	if (MyI2C_ReceiveACK() != 0U) goto nack;

	MyI2C_SendByte(reg);
	if (MyI2C_ReceiveACK() != 0U) goto nack;

	MyI2C_Start();                  /* 重复起始 */
	MyI2C_SendByte(MPU6050_ADDR_READ);
	if (MyI2C_ReceiveACK() != 0U) goto nack;

	for (i = 0; i < length; i++)
	{
		data[i] = MyI2C_ReadByte();
		if (i != (length - 1U))
		{
			MyI2C_SendACK();
		}
		else
		{
			MyI2C_SendNACK();
		}
	}

	MyI2C_Stop();
	return HAL_OK;

nack:
	MyI2C_Stop();
	return HAL_ERROR;
}
```

`MPU6050_GetData()` 把 14 字节拼成六个有符号 16 位数，温度的 6、7 字节跳过，角速度从 8 开始：

```c
HAL_StatusTypeDef MPU6050_GetData(MPU6050_Data *data)
{
	uint8_t buffer[14];
	HAL_StatusTypeDef status;

	status = MPU6050_ReadReg(MPU6050_ACCEL_XOUT_H, buffer, 14);
	if (status != HAL_OK) return status;

	data->AccX = (int16_t)(buffer[0] << 8 | buffer[1]);
	data->AccY = (int16_t)(buffer[2] << 8 | buffer[3]);
	data->AccZ = (int16_t)(buffer[4] << 8 | buffer[5]);
	data->GyroX = (int16_t)(buffer[8] << 8 | buffer[9]);
	data->GyroY = (int16_t)(buffer[10] << 8 | buffer[11]);
	data->GyroZ = (int16_t)(buffer[12] << 8 | buffer[13]);
	return HAL_OK;
}
```

主循环里读取并显示六个原始值，晃动板子时数值应随之变化：

```c
MPU6050_Data data;
MPU6050_Init();

while (1)
{
	MPU6050_GetData(&data);
	OLED_Printf(0, 0, OLED_8X16, "%+06d", data.AccX);
	OLED_Printf(0, 16, OLED_8X16, "%+06d", data.AccY);
	OLED_Printf(0, 32, OLED_8X16, "%+06d", data.AccZ);
	OLED_Printf(64, 0, OLED_8X16, "%+06d", data.GyroX);
	OLED_Printf(64, 16, OLED_8X16, "%+06d", data.GyroY);
	OLED_Printf(64, 32, OLED_8X16, "%+06d", data.GyroZ);
	OLED_Update();
}
```

这里显示的是原始码值，不是角度。加速度量程 ±16 g、陀螺量程 ±2000 °/s，换算成物理量再融合成姿态角是下一节的内容。

独立测试时把读取放在主循环；确认六个值都能跟着板子变化后，再把 `MPU6050_GetData()` 移进 1 ms 回调，主循环只保留显示。

`MyI2C` 直接用 GPIO 翻转，没有加延时。72 MHz 下 HAL 的函数调用本身已经够慢，MPU6050 能正常响应；换更高主频的 MCU 时，要在 SCL/SDA 翻转之间补延时，避免超过 I2C 的总线速率上限。

## 8 1 ms 中断的重叠与负载

MPU6050 的读取放进 1 ms 回调后，回调的执行时间必须小于 1 ms。课程的原始代码用逐字节读取，每个字节都启动一次传输；带延时的时候回调超过 1 ms，去掉延时后仍有约 900 µs，主循环只剩很少时间。

![1 ms 中断的正常与重叠时序](image/balance-01-isr-overlap.svg)

上图的上排是正常情况：中断执行 0.3 ms，主循环在两次中断之间运行。下排是重叠：中断执行 1.2 ms，跨过 3 ms 的更新时刻，更新标志在中断期间置位；退出前该标志仍为 1，就说明这一拍没有被及时处理。

清标志的位置决定超时后的现象：

| 清标志位置 | 超时后的行为 | 现象 |
| --- | --- | --- |
| 进中断即清（HAL 默认） | 回调期间新置位的标志保留，退出后立即重入 | 中断连续执行，主循环得不到时间 |
| 退出前清 | 回调期间的新标志被清掉，这一拍丢弃 | 主循环恢复，但定时变慢 |

HAL 的 `HAL_TIM_IRQHandler()` 在调用用户回调之前就已经清除了更新标志，所以默认行为是上表第一行。回调超过 1 ms 时，下一次更新在回调期间把标志重新置 1，回调退出后中断立刻再次进入。

判断是否重叠：在回调末尾检查更新标志，仍为 1 就置一个错误标志，然后清掉它再退出。

```c
volatile uint8_t TimerErrorFlag;
volatile uint16_t Timercount;

void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim)
{
	if (htim->Instance == TIM1)
	{
		MPU6050_GetData(&data);

		if (__HAL_TIM_GET_FLAG(&htim1, TIM_FLAG_UPDATE) != RESET)
		{
			TimerErrorFlag = 1;
		}
		__HAL_TIM_CLEAR_FLAG(&htim1, TIM_FLAG_UPDATE);

		Timercount = __HAL_TIM_GetCounter(&htim1);
	}
}
```

`Timercount` 是回调结束时 TIM1 的计数值。计数时钟 1 MHz，一个数就是 1 µs，回调小于 1 ms 时读到的值近似等于执行时间。课程里逐字节读取时约 900 µs，改成一次突发读 14 字节后降到约 300 µs，主循环的刷新明显变快。回调超过 1 ms 时计数器会回绕，这个读数不再有绝对意义，先看 `TimerErrorFlag`。

上面的诊断代码选择在退出前清标志：主循环能恢复，但超时的那一拍被丢弃。如果不清，退出后标志仍为 1，中断会立刻重入。这段回调就是 `main.c` 第 3 段测试程序的内容，打开注释即可复现课程里的重叠现象。

优化手段就是第 7 节的突发读：把 14 次“起始—读一个字节—停止”压成一次传输，ACK/NACK 只在最后一个字节切换。中断里只保留采样和短计算，OLED 刷新、串口打印和阻塞发送都放主循环。

## 9 main.c 里的五段测试程序

`01 基础驱动代码/Core/Src/main.c` 按江科大原工程的样子并列放了五段测试程序，每段按需给出「全局变量 + 初始化 + 主循环 + 回调」，全部写在 `USER CODE` 区内，重新生成 CubeMX 代码不会丢。

| 段 | 测试内容 | 下载后应看到 |
| --- | --- | --- |
| 1 | OLED 与 LED | OLED 显示两行 `Hello World!`，PC13 上的 LED 以 1 s 为周期闪烁 |
| 2 | 定时中断与非阻塞式按键 | `Count` 每 1 ms 加一；K1～K4 让 `Num` 加 1、减 1、加 10、减 10；按住按键时 `Count` 仍在刷新 |
| 3 | MPU6050 与中断重叠诊断 | OLED 显示六轴原始值、`TimerErrorFlag` 和 `TimerCount` |
| 4 | 直流电机与编码器 | K1、K2 调左电机 PWM，K3、K4 调右电机 PWM；OLED 显示 PWM 值和输出轴转速 |
| 5 | 串口与蓝牙串口 | 复位瞬间两个串口各发一段字符串；串口收到字节、蓝牙收到 `[...]` 数据包后显示在 OLED 上 |

同一时刻只保留一段生效：把要测的那一段的 `//` 全部去掉，把其余四段（包括当前生效的第 4 段）逐行加上 `//`。第 1 段和第 5 段不启动定时器，不需要定时中断回调；第 5 段沿用文件末尾那个共用的 `HAL_UART_RxCpltCallback()`。

原课程在 Keil 里是并列五个完整的 `main()`，一次注释掉四个。HAL 工程里 `main()` 的骨架（`HAL_Init()`、`SystemClock_Config()`、`MX_xxx_Init()`）由 CubeMX 生成，写在 `USER CODE` 区之外，注释掉整个 `main()` 会在下次重新生成时丢失，所以这里只把「初始化 + 主循环 + 回调」三块放进 `USER CODE` 区，骨架不动。

## 10 驱动状态与接入约定

本节完成后，平衡车的显示、指示、时基、按键和姿态采样都跑通了，逐项现象由第 9 节的五段测试程序验证。

| 驱动 | 状态 |
| --- | --- |
| OLED、LED、TIM1、Key、MyI2C 与 MPU6050 | 本节完成 |
| PWM 与 Motor、Encoder、Serial、BlueSerial | 下一篇 |
| NRF24L01 | 第二部分遥控器篇 |

主循环和 1 ms 回调的分工固定下来：

| 执行位置 | 工作 |
| --- | --- |
| 主循环 | OLED 刷新、按键事件处理、慢速任务 |
| TIM1 1 ms 回调 | `Key_Tick()`、`MPU6050_GetData()`、后续控制计算 |
| 不放入 | OLED 刷新、`HAL_Delay()`、阻塞串口发送 |

`Key_GetNum()` 读取即清零，只允许一个消费者；`MPU6050_GetData()` 返回 `HAL_OK`/`HAL_ERROR`，调用者按需处理；OLED 的显示函数只写显存，统一由 `OLED_Update()` 送到屏幕。下一篇在这套时基上接入 PWM、电机、编码器、串口和蓝牙串口。
