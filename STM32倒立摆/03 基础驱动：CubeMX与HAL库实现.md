# 03 基础驱动：CubeMX与HAL库实现

上一篇：[[02 PID离散化]] ｜ 下一篇：[[04 PID闭环控制实验]]

## 学习目标

- 配置本套件的 GPIO、ADC、定时器与串口。
- 将用户驱动接入 CubeMX 工程。
- 通过独立实验观察输入、处理和输出。
- 合并唯一回调并划分主循环与中断职责。

## 1 工程骨架

### 1.1 代码归属与构建

本章以 STM32F103C8T6、CubeMX 6.18.1、STM32Cube FW_F1 V1.8.7 为基准。外设参数交给 CubeMX，用户驱动只封装启动与读写，应用代码放生成的 `main()` 用户区。

| 内容 | 放置位置 |
| --- | --- |
| 驱动实现、声明 | `Core/Src/*.c`、`Core/Inc/*.h` |
| 主程序包含项 | `USER CODE BEGIN Includes` |
| 文件作用域变量 | `USER CODE BEGIN PV` |
| 用户初始化 | `USER CODE BEGIN 2`，全部 `MX_*_Init()` 之后 |
| 循环体 | `while (1)` 内的用户区 |
| 定时回调 | `USER CODE BEGIN 4`，全工程仅一份 |

新增 `.c` 要登记到根 `CMakeLists.txt`：

```cmake
target_sources(${CMAKE_PROJECT_NAME} PRIVATE
    Core/Src/led.c
    Core/Src/key.c
    Core/Src/timer.c
    Core/Src/rp.c
    Core/Src/pwm.c
    Core/Src/motor.c
    Core/Src/encoder.c
    Core/Src/serial.c
    Core/Src/oled.c
    Core/Src/oled_data.c
)
target_include_directories(${CMAKE_PROJECT_NAME} PRIVATE Core/Inc)
```

### 1.2 HAL 的调用关系

`MX_xxx_Init()` 配置时钟、引脚、外设参数和 NVIC；而`HAL_TIM_*_Start()` 需要用户启动运行。用户 `XX_Init()` 不重复外设配置，例如 `Key_Init()` 可以为空，而 `Timer_Init()` 启动节拍。

中断链为“硬件 IRQ → 生成的 `IRQHandler()` → `HAL_*_IRQHandler()` → 用户回调”。用户定义同名函数覆盖 HAL 的弱实现。所有定时器共用 `HAL_TIM_PeriodElapsedCallback()`，须按 `Instance` 区分。

### 1.3 引脚与时钟

| 功能 | 引脚 | 配置 |
| --- | --- | --- |
| LED | PC13 | 推挽输出，低速，初始高 |
| K1～K4 | PB10、PB11、PA11、PA12 | 输入上拉，按下为低 |
| RP1～RP4 | PA2～PA5 | ADC2_IN2～IN5，模拟输入 |
| PWMA | PA0 | TIM2_CH1，PWM1，高有效 |
| AIN1 / AIN2 | PB12 / PB13 | 推挽输出，初始低 |
| 编码器 A/B | PA6 / PA7 | TIM3_CH1/CH2 |
| USART1 TX/RX | PA9 / PA10 | 9600、8N1，接收中断 |
| OLED SCL/SDA | PB8 / PB9 | 开漏输出，初始释放为高，外部上拉 |
| 角度传感器 | PB0 | ADC1_IN8，第 10 篇使用 |

HSE 8 MHz 经 PLL×9 得 SYSCLK=72 MHz；APB1=36 MHz，其定时器时钟为 72 MHz；APB2=72 MHz。ADC 采用 PCLK2/6=12 MHz。

## 2 套件状态、供电与下载

电机实验先断电，把倒立摆机械部分换成转盘：拔角度传感器接头，卸上部四个螺母；松开铜联轴器两个顶丝，取下上部结构和铜柱；装转盘时让顶丝对准输出轴切面后拧紧。

12 V 适配器接电机电源 VM 通路。板载稳压器已给 MCU 供电时，不再并联 ST-LINK 或 USB 转串口模块的 3.3 V 输出；各模块共地。

各实验完成配置和代码放置后，用 STM32 扩展通过 ST-LINK 下载。

## 3 板载 LED

PC13 输出低点亮、高熄灭。CubeMX 设推挽、低速、初始高电平。`led.c`：

```c
void LED_Init(void)
{
	HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);
}

void LED_ON(void)
{
	HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_RESET);
}

void LED_OFF(void)
{
	HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);
}

void LED_Turn(void)
{
	if (HAL_GPIO_ReadPin(GPIOC, GPIO_PIN_13) == GPIO_PIN_RESET)
	{
		HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);
	}
	else
	{
		HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_RESET);
	}
}
```

主程序调用 `LED_Init()` 后，在循环里依次亮、灭、翻转，应看到每 500 ms 改变一次状态。

## 4 按键与 1 ms 时基

### 4.1 按键扫描

四键上拉，按下接地。`Key_GetState()` 返回第一个按下的键，不处理组合键；`Key_Tick()` 每 1 ms 进入，每 20 次采样一次，检测到松手才发布键码。

```c
uint8_t Key_Num;

void Key_Init(void)
{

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

uint8_t Key_GetState(void)
{
	if (HAL_GPIO_ReadPin(GPIOB, GPIO_PIN_10) == GPIO_PIN_RESET)
	{
		return 1;
	}
	if (HAL_GPIO_ReadPin(GPIOB, GPIO_PIN_11) == GPIO_PIN_RESET)
	{
		return 2;
	}
	if (HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_11) == GPIO_PIN_RESET)
	{
		return 3;
	}
	if (HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_12) == GPIO_PIN_RESET)
	{
		return 4;
	}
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
```

### 4.2 TIM1 配置与启动

TIM1 选 Internal Clock，PSC=71、ARR=999，启用 `TIM1 update interrupt`，抢占优先级取 2。定时器时钟为 72 MHz 时：

$$
T=\frac{(PSC+1)(ARR+1)}{f_{TIM}}=\frac{72\times1000}{72\times10^6}=1\ \mathrm{ms}.
$$

`timer.c` 只启动更新中断；计数器和标志的初值由 CubeMX 配置：

```c
void Timer_Init(void)
{
	HAL_TIM_Base_Start_IT(&htim1);
}
```

主程序定义唯一回调：

```c
void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim)
{
	if (htim->Instance == TIM1)
	{
		Key_Tick();
	}
}
```

## 5 电位器：ADC2 单次转换

PA2～PA5 分别接 RP1～RP4 滑动端，电位器两端接低压电源与地，输入必须在 VSSA～VDDA 之间。ADC2 用于电位器，ADC1 留给倒立摆角度传感器。

CubeMX 启用 ADC2_IN2～IN5，Scan、Continuous 均 Disabled，规则组长度 1，软件触发，无 ADC 中断。`rp.c` 每次配置通道、启动一次转换并轮询：

```c
void RP_Init(void)
{
	HAL_ADCEx_Calibration_Start(&hadc2);
}

uint16_t RP_GetValue(uint8_t n)
{
	ADC_ChannelConfTypeDef sConfig = {0};

	if (n == 1)
	{
		sConfig.Channel = ADC_CHANNEL_2;
	}
	else if (n == 2)
	{
		sConfig.Channel = ADC_CHANNEL_3;
	}
	else if (n == 3)
	{
		sConfig.Channel = ADC_CHANNEL_4;
	}
	else if (n == 4)
	{
		sConfig.Channel = ADC_CHANNEL_5;
	}
	sConfig.Rank = ADC_REGULAR_RANK_1;
	sConfig.SamplingTime = ADC_SAMPLETIME_55CYCLES_5;
	HAL_ADC_ConfigChannel(&hadc2, &sConfig);

	HAL_ADC_Start(&hadc2);
	HAL_ADC_PollForConversion(&hadc2, HAL_MAX_DELAY);
	return HAL_ADC_GetValue(&hadc2);
}
```

采样时间为 55.5 个 ADC 周期，加 12.5 个转换周期，12 MHz 下约 5.7 µs。这是硬件转换时间。依次转动旋钮，原始码应在 0～4095 内变化。

## 6 电机：PWM 与 TB6612

### 6.1 供电、方向和零输出

TB6612 的 PWMA 接 PA0，AIN1/AIN2 接 PB12/PB13。VM 是电机电源，VCC 是逻辑电源，必须共地且 STBY 为高才能驱动。

![套件电机与减速箱](image/ppt-motor.jpg)

图中电机尾部是霍尔编码器，输出轴经联轴器带动转盘或摆杆。

| STBY | AIN1/AIN2 | PWMA | 状态 |
| --- | --- | --- | --- |
| 低 | 任意 | 任意 | 待机，高阻 |
| 高 | 低/高 | 高 | 本程序正向 |
| 高 | 高/低 | 高 | 本程序反向 |
| 高 | 低/低 | 高 | 高阻停止，允许惯性滑行 |
| 高 | 高/高 | 任意 | 短刹车 |
| 高 | 任意 | 低 | 短刹车 |

`Motor_SetPWM(0)` 令 PWMA 恒低，不是高阻滑行，也不保证转轴瞬停。

### 6.2 PWM 配置与驱动

TIM2_CH1 选 PWM Generation，PWM1、高有效，PSC=35、ARR=99、初始 CCR=0，不开 PWM 中断，PA0 使用复用推挽。

$$
f_{PWM}=\frac{72\ \mathrm{MHz}}{36\times100}=20\ \mathrm{kHz},
\qquad D=\frac{CCR}{ARR+1}=\frac{CCR}{100}.
$$

`pwm.c`：

```c
void PWM_Init(void)
{
	HAL_TIM_PWM_Start(&htim2, TIM_CHANNEL_1);
}

void PWM_SetCompare1(uint16_t Compare)
{
	__HAL_TIM_SET_COMPARE(&htim2, TIM_CHANNEL_1, Compare);
}
```

`motor.c` 用符号控制方向，用绝对值设置占空比：

```c
void Motor_Init(void)
{
	HAL_GPIO_WritePin(GPIOB, GPIO_PIN_12 | GPIO_PIN_13, GPIO_PIN_RESET);
	PWM_Init();
}

void Motor_SetPWM(int8_t PWM)
{
	if (PWM >= 0)
	{
		HAL_GPIO_WritePin(GPIOB, GPIO_PIN_12, GPIO_PIN_RESET);
		HAL_GPIO_WritePin(GPIOB, GPIO_PIN_13, GPIO_PIN_SET);
		PWM_SetCompare1(PWM);
	}
	else
	{
		HAL_GPIO_WritePin(GPIOB, GPIO_PIN_12, GPIO_PIN_SET);
		HAL_GPIO_WritePin(GPIOB, GPIO_PIN_13, GPIO_PIN_RESET);
		PWM_SetCompare1(-PWM);
	}
}
```

调用者保证输入在 −100～100。先低占空比短时观察方向。

## 7 编码器：TIM3 正交计数

### 7.1 计数原理与配置

A、B 两相信号相差 90°，超前关系确定方向。TIM3 用 TI1 and TI2 模式，对两相双边沿计数，一个信号周期计 4 次。课程电机的电机轴每圈用时11 周期，减速比 9.2767，输出轴每圈的总计数约

$$
11\times4\times9.2767\approx408\ \mathrm{count/rev}.
$$

![编码器接口与上拉](image/ppt-encoder-schematic.png)

图中 A、B 两相经上拉后接 TIM3 的 CH1、CH2；两相相位差 90°，TIM3 据此判方向并计数。

![编码器两相波形](image/ppt-encoder-waveform.png)

图中 A、B 的上升沿和下降沿都参与计数；同向转动时计数递增，反向转动时递减。CubeMX 将 TIM3 设为编码器模式 TI1 and TI2，PSC=0、ARR=65535；CH1 Rising、不反相，CH2 Falling、反相，两路 Input Filter=15。

### 7.2 驱动与增量契约

`encoder.c` 读后清零：

```c
void Encoder_Init(void)
{
	HAL_TIM_Encoder_Start(&htim3, TIM_CHANNEL_ALL);
}

int16_t Encoder_Get(void)
{
	int16_t Temp;
	Temp = (int16_t)__HAL_TIM_GET_COUNTER(&htim3);
	__HAL_TIM_SET_COUNTER(&htim3, 0);
	return Temp;
}
```

返回的是两次调用间增量，不是绝对位置；正向一整圈累计差应约 408。

## 8 USART1 收发

### 8.1 接线与配置

USB 转串口使用 3.3 V TTL：TX→PA10、RX→PA9、GND→GND，目标板独立供电时 VCC 不接。USART1 设 Asynchronous、9600、8 位、1 停止位、无校验、无流控，开 `USART1 global interrupt`。

### 8.2 接收

```c
uint8_t Serial_RxData;
uint8_t Serial_RxFlag;

void Serial_Init(void)
{
	HAL_UART_Receive_IT(&huart1, &Serial_RxData, 1);
}

void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart)
{
	if (huart->Instance == USART1)
	{
		Serial_RxFlag = 1;
		HAL_UART_Receive_IT(&huart1, &Serial_RxData, 1);
	}
}

uint8_t Serial_GetRxFlag(void)
{
	if (Serial_RxFlag == 1)
	{
		Serial_RxFlag = 0;
		return 1;
	}
	return 0;
}

uint8_t Serial_GetRxData(void)
{
	return Serial_RxData;
}
```

约定只有一个主循环消费者：`Serial_GetRxFlag()` 为 1 时，再取 `Serial_GetRxData()`。

### 8.3 发送与格式化

```c
void Serial_SendByte(uint8_t Byte)
{
	HAL_UART_Transmit(&huart1, &Byte, 1, HAL_MAX_DELAY);
}

void Serial_SendString(char *String)
{
	uint8_t i;
	for (i = 0; String[i] != '\0'; i ++)
	{
		Serial_SendByte(String[i]);
	}
}

void Serial_Printf(char *format, ...)
{
	char String[100];
	va_list arg;
	va_start(arg, format);
	vsprintf(String, format, arg);
	va_end(arg);
	Serial_SendString(String);
}
```

`String` 只有 100 字节，`vsprintf` 不做越界检查；格式串和参数长度要自己保证。阻塞发送只放主循环，不放控制中断。串口助手设 9600、8N1、文本接收，应看到以 CR LF 结尾的文本。

## 9 OLED 软件 I2C

PB8/PB9 可作 I2C1 重映射引脚，但本工程选择 GPIO 软件 I2C。CubeMX 设开漏、初始 High；写 1 只是释放线路，高电平依赖模块或外接的 3.3 V 兼容上拉。

包含 `oled.h`，登记驱动与字库文件，初始化后调用：

```c
OLED_Init();
OLED_ShowString(0, 0, "Hello,世界。", OLED_8X16);
OLED_ShowFloatNum(0, 16, 12.345, 2, 3, OLED_8X16);
OLED_Printf(0, 32, OLED_8X16, "Num=%d", 666);
OLED_Update();
```

显示函数先写 MCU 显存，`OLED_Update()` 才传到屏幕；本工程 API 是像素坐标，不是行列坐标。

## 10 接入闭环工程

独立实验跑通后，保留生成的外设初始化，按依赖启动驱动，最后启动控制时基。`Motor_Init()` 已启动 PWM，不再重复调用 `PWM_Init()`。

| 执行位置 | 工作 | 不放入的工作 |
| --- | --- | --- |
| 主循环 | RP 轮询、事件处理、OLED、低速发送 | 重复读取控制器独占的编码器 |
| TIM1 基础节拍 | 按键与控制分频 | 显示、延时、无限轮询 |
| 控制到期分支 | 采样、PID、限幅、输出 | 另一套独立编码器实验 |
| 串口接收回调 | 发布字节、重新挂接 | 打印、长解析 |
