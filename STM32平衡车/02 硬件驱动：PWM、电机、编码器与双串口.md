# 02 硬件驱动：PWM、电机、编码器与双串口

上一篇：[[01 硬件驱动：OLED、LED、1 ms 时基、按键与 MPU6050]]
下一篇：[[03 俯仰角与互补滤波]]

## 1 四个模块的硬件落点

上一篇完成显示、指示、时基、按键和姿态采样，本篇把剩下的四组驱动接上：PWM 与 Motor 驱动两个直流电机，Encoder 读两个电机的编码器，Serial 和 BlueSerial 提供有线与蓝牙两条调试通道。NRF24L01 留到第二部分。

F103C8T6 只有 TIM1～TIM4 四个定时器，TIM1 已在上一篇用作 1 ms 时基，剩下的三个定时器按硬件引脚分配：TIM2 的两个通道输出 PWM，TIM3 和 TIM4 各自接一路编码器。串口用 USART1 和 USART2。

| 模块 | 作用 | 外设 | 引脚 | CubeMX 配置 |
| --- | --- | --- | --- | --- |
| PWM | 两路电机调速 | TIM2 CH1、CH2 | PA0、PA1 | PSC=35，ARR=99，PWM1 模式，复用推挽 |
| Motor | 电机方向 | GPIOB | PB12、PB13、PB14、PB15 | 推挽输出，初始低电平 |
| Encoder | 左右轮测速 | TIM3、TIM4 编码器接口 | PA6、PA7；PB6、PB7 | TI12 模式，ARR=65535，输入滤波 15 |
| Serial | 有线调试 | USART1 | PA9（TX）、PA10（RX） | 9600，8 位数据，1 位停止，无校验，接收中断 |
| BlueSerial | 蓝牙模块 | USART2 | PA2（TX）、PA3（RX） | 9600，8 位数据，1 位停止，无校验，接收中断 |

电机驱动芯片是 TB6612，A 路接左电机、B 路接右电机，驱动电源 VM 直接接电池盒的 7.4 V，逻辑电源 VCC 接板上的 3.3 V，与 STM32 的供电电压一致。TB6612 的 A 路和 B 路各有一组方向引脚加一路 PWM：方向引脚决定电机两端谁接正、谁接负，PWM 决定平均电压。

控制板背面的两个编码电机接口各是六针：最外侧两针接直流电机的 M+ 与 M−，中间四针接编码器。左轮接口的网络编号是 M1+、M1− 和 E1A、E1B，右轮是 M2+、M2− 和 E2A、E2B；M1 接 TB6612 的 AO1、AO2，M2 接 BO1、BO2。PWM 驱动电机只用到最外侧两针，中间四针留给第 4 节的编码器接口。

![STM32 与 TB6612 的电机控制接线](image/balance-02-motor-drive.svg)

上图给出六条控制线的对应关系：PA0、PA1 是两路 PWM，PB12 到 PB15 是四个方向电平，AO1/AO2 与 BO1/BO2 是 TB6612 送到电机的两根线。驱动直流电机前必须打开电池盒上的总开关，否则 VM 没有电，电机不转或者只能转得很慢。

## 2 PWM：TIM2 输出两路 20 kHz

系统时钟 72 MHz，APB1 分频系数为 2，PCLK1 是 36 MHz；定时器挂在 APB1 上时计数时钟取 PCLK1 的两倍，所以 TIM2 的计数时钟仍是 72 MHz。CubeMX 里 TIM2 设预分频 PSC=35、自动重装值 ARR=99，PWM 频率为

$$
f_{\mathrm{PWM}}=\frac{f_{\mathrm{TIM}}}{(PSC+1)(ARR+1)}=\frac{72\times10^6}{36\times100}=20\ \mathrm{kHz}.
$$

周期 50 µs。输出比较模式选 PWM1、极性为高，计数器从 0 数到 99，CNT 小于 CCR 时引脚输出高电平，所以占空比由 CCR 决定：

$$
D=\frac{CCR}{ARR+1}=\frac{CCR}{100}.
$$

![TIM2 输出的 PWM 波形](image/balance-02-pwm-duty.svg)

图中 CCR 取 30，高电平占 30 个计数、也就是 15 µs，其余 35 µs 为低电平。CCR 的取值范围是 0 到 100，CCR 等于 100 时占空比 100%，电机两端拿到全部电压。

时基单元和两个通道的比较模式都由 CubeMX 配好，用户驱动只做两件事：启动通道、写入比较值。

```c
void PWM_Init(void)
{
	HAL_TIM_PWM_Start(&htim2, TIM_CHANNEL_1);
	HAL_TIM_PWM_Start(&htim2, TIM_CHANNEL_2);
}

void PWM_SetCompare1(uint16_t Compare)
{
	__HAL_TIM_SET_COMPARE(&htim2, TIM_CHANNEL_1, Compare);
}

void PWM_SetCompare2(uint16_t Compare)
{
	__HAL_TIM_SET_COMPARE(&htim2, TIM_CHANNEL_2, Compare);
}
```

`HAL_TIM_PWM_Start()` 启动通道后，引脚才真正开始输出波形；只调 `MX_TIM2_Init()` 而不启动通道，PA0 和 PA1 会一直停在低电平。`__HAL_TIM_SET_COMPARE()` 直接写 CCR 寄存器，写入后下一个周期生效，不需要等待。

## 3 Motor：方向引脚加带符号的 PWM

PWM 只管电压高低，电机往哪边转由方向引脚决定。`Motor_Init()` 先把四个方向引脚拉低，再启动底层 PWM：

```c
void Motor_Init(void)
{
	HAL_GPIO_WritePin(GPIOB, GPIO_PIN_12, GPIO_PIN_RESET);
	HAL_GPIO_WritePin(GPIOB, GPIO_PIN_13, GPIO_PIN_RESET);
	HAL_GPIO_WritePin(GPIOB, GPIO_PIN_14, GPIO_PIN_RESET);
	HAL_GPIO_WritePin(GPIOB, GPIO_PIN_15, GPIO_PIN_RESET);
	PWM_Init();
}
```

`Motor_SetPWM()` 用一个参数区分左右电机，再用一个带符号的整数同时表达方向和大小：

```c
void Motor_SetPWM(uint8_t n, int16_t PWM)
{
	if (n == 1) {
		if (PWM >= 0) {
			HAL_GPIO_WritePin(GPIOB, GPIO_PIN_12, GPIO_PIN_SET);
			HAL_GPIO_WritePin(GPIOB, GPIO_PIN_13, GPIO_PIN_RESET);
			PWM_SetCompare1((uint16_t)PWM);
		} else {
			HAL_GPIO_WritePin(GPIOB, GPIO_PIN_12, GPIO_PIN_RESET);
			HAL_GPIO_WritePin(GPIOB, GPIO_PIN_13, GPIO_PIN_SET);
			PWM_SetCompare1((uint16_t)(-PWM));
		}
	} else {
		if (PWM >= 0) {
			HAL_GPIO_WritePin(GPIOB, GPIO_PIN_14, GPIO_PIN_RESET);
			HAL_GPIO_WritePin(GPIOB, GPIO_PIN_15, GPIO_PIN_SET);
			PWM_SetCompare2((uint16_t)PWM);
		} else {
			HAL_GPIO_WritePin(GPIOB, GPIO_PIN_14, GPIO_PIN_SET);
			HAL_GPIO_WritePin(GPIOB, GPIO_PIN_15, GPIO_PIN_RESET);
			PWM_SetCompare2((uint16_t)(-PWM));
		}
	}
}
```

驱动不做百分比换算，也不做限幅，`PWM` 的绝对值原样写进 CCR，范围由主程序限制在 ±100 以内。负数取反后写入 CCR，方向引脚的电平对调。

| 电机 | PWM | PB12 / PB14 | PB13 / PB15 | CCR 写入 | 轮子转向 |
| --- | --- | --- | --- | --- | --- |
| 左（n=1） | ≥ 0 | PB12 = 1 | PB13 = 0 | PWM_SetCompare1(PWM) | 前进 |
| 左（n=1） | < 0 | PB12 = 0 | PB13 = 1 | PWM_SetCompare1(−PWM) | 后退 |
| 右（n≠1） | ≥ 0 | PB14 = 0 | PB15 = 1 | PWM_SetCompare2(PWM) | 前进 |
| 右（n≠1） | < 0 | PB14 = 1 | PB15 = 0 | PWM_SetCompare2(−PWM) | 后退 |

左右两列方向引脚的电平组合看起来相反，这不是笔误。两个电机的安装方向镜像，同一组电平在左右轮上产生的转向也相反。实测时把左右 PWM 都设为正值，观察哪一边让小车前进：左电机是 PB12=1、PB13=0 时前进，右电机需要把 set 和 reset 对调成 PB14=0、PB15=1 才前进，取反之后两边同号同向。

`n` 的分支写法有两种：课程用 `if (n == 1) ... else if (n == 2)`，非法值落到最后的 `return 0`；本工程用 `if (n == 1) ... else`，除 1 以外的任何值都按右电机处理。两种都能跑，前者多一层保护，后者少一次比较。

原课程把函数名从 `Motor_SetSpeed` 改成了 `Motor_SetPWM`。这个函数只把占空比写进 CCR，并不是闭环控制转速，叫 SetSpeed 会让人以为它在调速。

电机测试用四个按键加两个变量：K1、K2 让左电机 PWM 加减 10，K3、K4 让右电机 PWM 加减 10，主循环把两个变量送进 `Motor_SetPWM()`，OLED 显示当前值。按住 K1 多次，左电机逐渐加速；PWM 变成负数后电机反转；PWM 到 100 时转速最大。这段测试代码就是 `main.c` 第 4 段测试程序，也是当前生效的那一段；蓝牙回显在第 5 段，启用前要把第 4 段注释掉，见 01 第 9 节。

## 4 Encoder：TIM3 与 TIM4 的编码器接口

两个编码电机的正交信号分别接在 PA6、PA7 和 PB6、PB7 上。查引脚定义表，PA6、PA7 复用 TIM3 的 CH1 和 CH2，PB6、PB7 复用 TIM4 的 CH1 和 CH2，所以左轮用 TIM3、右轮用 TIM4 的编码器接口读取。

CubeMX 把两个定时器都配成编码器模式：EncoderMode 选 TI12，预分频 0，自动重装值 65535，输入滤波 15。TI12 表示两个通道的边沿都用来计数，也就是常说的四倍频。

![编码器 A、B 相正交波形与 CNT 计数](image/balance-02-encoder-quadrature.svg)

电机正转时 A 相超前 B 相 90°，反转时 B 相超前 A 相。TI12 模式下 A、B 的每个跳变沿都让计数器加一，一个完整的正交周期有四个沿，所以 CNT 的增减方向跟着旋转方向走，停止时 CNT 不变。

驱动同样只有启动和读取两个动作：

```c
void Encoder_Init(void)
{
	HAL_TIM_Encoder_Start(&htim3, TIM_CHANNEL_ALL);
	HAL_TIM_Encoder_Start(&htim4, TIM_CHANNEL_ALL);
}

int16_t Encoder_Get(uint8_t n)
{
	int16_t Temp;
	if (n == 1) {
		Temp = (int16_t)__HAL_TIM_GET_COUNTER(&htim3);
		__HAL_TIM_SET_COUNTER(&htim3, 0);
		return Temp;
	} else if (n == 2) {
		Temp = (int16_t)__HAL_TIM_GET_COUNTER(&htim4);
		__HAL_TIM_SET_COUNTER(&htim4, 0);
		return Temp;
	}
	return 0;
}
```

`__HAL_TIM_GET_COUNTER()` 读出的是累计位置，编码器接口的 CNT 随电机旋转自增或自减，停止时停在原地。`Encoder_Get()` 读出后立刻清零，返回值就是两次调用之间的增量。定时器是 16 位的，增量超过 ±32767 时会回绕，读取得足够频繁就不会越界。

增量值就是速度。位置对时间的变化率是速度，两次读取之间 CNT 的变化量除以间隔时间，得到的就是这段时间内的平均速度。这就是编码器测速的基本原理。

### 4.1 速度值的单位

直接把增量当速度用是可行的，PID 计算只关心数值是否随转速单调变化，不关心它的单位。但增量值的单位不是标准单位，换算之后调试时更好对照。

编码电机内部有一个多极磁铁，常用的是 22 极，一圈有 11 个 N 极和 11 个 S 极。两个霍尔元件在磁极扫过时输出高低电平，磁铁转一圈，A 相和 B 相各输出 11 个脉冲。TI12 模式下每个跳变沿计数一次，A 相 11 个脉冲有 22 个沿，B 相同样 22 个沿，合计 44：

$$
\text{磁铁转一圈，CNT 记 44 个数。}
$$

每秒读一次 CNT 增量，若增量正好是 44，说明磁铁每秒转一圈；增量是 88，就是每秒两圈。读数间隔换成 50 ms，增量 44 对应每 50 ms 一圈，也就是每秒 20 圈。于是

$$
n_{\text{磁铁}}=\frac{\Delta CNT}{44\cdot \Delta t}\quad(\text{转/秒}).
$$

电机还带减速箱，磁铁在电机轴上，轮子在减速箱输出轴上。620 rpm 型号的减速比算出来是 9.27666，磁铁转速除以减速比就是输出轴转速：

$$
n_{\text{输出轴}}=\frac{\Delta CNT}{44\cdot \Delta t\cdot 9.27666}.
$$

主程序在 1 ms 回调里用 `count` 分频，每 50 ms 读一次：

```c
void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim)
{
  static uint16_t count = 0;
  if (htim->Instance == TIM1) {
    Key_Tick();
    count++;
    if (count == 50) {
      count = 0;
      speed1 = Encoder_Get(1) / 44.0 / 0.05 / 9.27666;
      speed2 = Encoder_Get(2) / 44.0 / 0.05 / 9.27666;
    }
  }
}
```

第一个除数写成 `44.0` 而不是 `44`。整数除法会直接丢掉小数，`Encoder_Get()` 的返回值是 `int16_t`，除以整数 44 后仍然是整数，磁铁每 50 ms 不足一圈时结果全为 0。写成浮点数后整条表达式按浮点运算，`speed1` 和 `speed2` 也声明为 `float`。

读取间隔 50 ms 对应算式里的 0.05。间隔改成 10 ms，算式里的 0.05 要一起改成 0.01，否则速度值整体偏大五倍。间隔不是越短越好：编码器测速靠数脉冲，间隔越短，一个间隔内能数到的脉冲越少，速度的分辨率越低、误差越大。50 ms 是兼顾刷新率和分辨率的取值。

### 4.2 编码器极性

下载后把 `speed1`、`speed2` 显示到 OLED 上，手动拨动左右轮子，数值应随转动变化，停止时归零。右轮出现极性反了的情况：电机正转时读到的速度是负的，反转时是正的。原因是右轮编码器的 A、B 相接线顺序与左轮相反。

改法只动一处：把 TIM4 编码器配置的 IC2Polarity 从 `TIM_ICPOLARITY_RISING` 改成 `TIM_ICPOLARITY_FALLING`，相当于把 B 相的计数方向反过来，CNT 的增减方向随之翻转。TIM3 保持两个通道都是上升沿。

```c
sConfig.IC1Polarity = TIM_ICPOLARITY_RISING;
sConfig.IC2Polarity = TIM_ICPOLARITY_FALLING;   /* 右轮编码器极性取反 */
```

## 5 Serial：USART1 有线调试

板子右侧的串口排针接 USART1，TX 是 PA9、RX 是 PA10。CubeMX 把波特率设成 9600、8 位数据、1 位停止位、无校验，并打开 USART1 的中断。HAL 的初始化完成之后，接收靠中断逐字节进行，发送用轮询。

```c
void Serial_Init(void)
{
	HAL_UART_Receive_IT(&huart1, &Serial_RxData, 1);
}

void Serial_SendByte(uint8_t Byte)
{
	HAL_UART_Transmit(&huart1, &Byte, 1, HAL_MAX_DELAY);
}
```

`HAL_UART_Receive_IT()` 指定接收一个字节，收到后触发接收完成回调。回调必须重新调用一次 `HAL_UART_Receive_IT()` 才会继续接收下一个字节，漏掉这一句串口就只收得到第一个字节。

一个工程里 `HAL_UART_RxCpltCallback()` 只能有一份。两个串口共用它，所以在回调里按 `huart->Instance` 分支：

```c
void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart)
{
	if (huart->Instance == USART1) {
		Serial_RxFlag = 1;
		HAL_UART_Receive_IT(&huart1, &Serial_RxData, 1);
	}
	else if (huart->Instance == USART2) {
		/* 蓝牙数据包解析见第 6 节 */
		HAL_UART_Receive_IT(&huart2, &BlueSerial_RxData, 1);
	}
}
```

发送侧是一组逐级封装函数：`Serial_SendByte()` 发送一个字节，`Serial_SendArray()` 发送一段数组，`Serial_SendString()` 发送以 `'\0'` 结尾的字符串，`Serial_SendNumber()` 按固定宽度发送十进制数字。

```c
void Serial_Printf(char *format, ...)
{
	char String[100];
	va_list arg;
	va_start(arg, format);
	vsnprintf(String, sizeof(String), format, arg);
	va_end(arg);
	Serial_SendString(String);
}
```

`Serial_Printf()` 用 `vsnprintf()` 把格式化结果写进 100 字节的局部数组，再交给 `Serial_SendString()` 逐字节发出，超长时自动截断。标准库的 `printf()` 要先把 `fputc()` 重定向到串口，还要在工程选项里勾选 Use MicroLIB，才能把浮点数打印出来；`Serial_Printf()` 不需要这两步，用法与 `printf()` 相同，直接替换即可。

接收侧提供两个函数：`Serial_GetRxFlag()` 在有未读字节时返回 1 并自动清零标志，`Serial_GetRxData()` 取出最近收到的那个字节。主循环里判断标志位再取数据，不会重复处理同一个字节。

有线串口的测试这样做：CH340 模块接板子右侧排针，TX 接 RX、RX 接 TX、GND 共地；串口助手选对应端口、波特率 9600 打开。把 `main.c` 切到第 5 段测试程序，它在 `Serial_Init()` 之后发一句 `Hello` 和一句 `World`，按一下复位键，助手应收到这串字符。接收测试把助手的发送区切成 HEX 模式，随手发一个字节，主循环里用 `Serial_GetRxFlag()` 判断并把 `Serial_GetRxData()` 显示到 OLED。目前这套驱动一次只收一个字节，需要接收字符串时再移植串口收发数据包的写法。

## 6 BlueSerial：USART2 与文本数据包

蓝牙模块插在板子左侧的插座上，串口走 USART2，TX 是 PA2、RX 是 PA3。工程里已经有一个 `serial` 模块占用 USART1，蓝牙串口的文件和函数整体改名为 `BlueSerial_` 前缀，避免符号重复定义。

改名之后还有两处冲突要处理。`BlueSerial.c` 从串口收发文本数据包的工程里带过来一个 `fputc()` 重定向函数，而 `serial.c` 里已经有一个，一个工程只能留一个，直接删掉蓝牙那份即可。另一处是中断函数：蓝牙模块改用 USART2 之后两个串口各有一个中断函数，互不冲突；忘记把外设从 USART1 换成 USART2 的话，就会和 `serial.c` 的中断函数重复定义。改外设时总线也要跟着改，USART1 挂在 APB2，USART2 挂在 APB1。

蓝牙串口要收的不是单个字节，而是一整包文本。包头是左方括号 `[`，包尾是右方括号 `]`，中间是内容。接收用一个两状态的状态机完成：

```mermaid
stateDiagram-v2
    [*] --> 等待包头
    等待包头 --> 接收内容: 收到 '[' 且 RxFlag == 0<br/>pRxPacket = 0
    等待包头 --> 等待包头: 其他字节
    接收内容 --> 等待包头: 收到 ']'<br/>补 '\0'，RxFlag = 1
    接收内容 --> 接收内容: 普通字节且未满<br/>写入 RxPacket
    接收内容 --> 等待包头: 已满 99 字节<br/>丢弃本包
```

状态机在 USART2 的接收完成回调里逐字节推进：

```c
else if (huart->Instance == USART2)
{
	static uint8_t RxState = 0;      /* 0 等待包头，1 接收内容 */
	static uint8_t pRxPacket = 0;    /* 数据包写入位置 */

	if (RxState == 0)
	{
		if (BlueSerial_RxData == '[' && BlueSerial_RxFlag == 0)
		{
			RxState = 1;
			pRxPacket = 0;
		}
	}
	else if (RxState == 1)
	{
		if (BlueSerial_RxData == ']')
		{
			RxState = 0;
			BlueSerial_RxPacket[pRxPacket] = '\0';
			BlueSerial_RxFlag = 1;
		}
		else if (pRxPacket < sizeof(BlueSerial_RxPacket) - 1)
		{
			BlueSerial_RxPacket[pRxPacket] = BlueSerial_RxData;
			pRxPacket ++;
		}
		else
		{
			RxState = 0;
		}
	}

	HAL_UART_Receive_IT(&huart2, &BlueSerial_RxData, 1);
}
```

`BlueSerial_RxPacket` 长 100 字节，写入条件是 `pRxPacket < 99`，留出最后一格放 `'\0'`。内容超过 99 字节时整包丢弃，状态机回到等待包头，不会越界写。

`BlueSerial_RxFlag` 在这里充当一个简单的互斥锁。等待包头的条件里带着 `BlueSerial_RxFlag == 0`：主循环还没处理完上一包时，中断不会开始接收新的一包，两包的数据就不会混进同一个数组。主循环处理完成后必须把标志清零，否则蓝牙串口从此收不到新包。

```c
while (1)
{
	if (BlueSerial_RxFlag == 1)
	{
		OLED_Printf(0, 0, OLED_8X16, "Rx: %s", BlueSerial_RxPacket);
		BlueSerial_SendString(BlueSerial_RxPacket);
		OLED_Update();
		BlueSerial_RxFlag = 0;
	}
}
```

发送侧的函数族与 `serial` 完全对应，`BlueSerial_SendByte()`、`BlueSerial_SendArray()`、`BlueSerial_SendString()`、`BlueSerial_SendNumber()`、`BlueSerial_Printf()` 只是换了一个串口句柄。

蓝牙测试这样做：把 HC-04 模块按板上图示方向插进左侧插座，手机微信搜索小程序"蓝牙串口-江协科技"，点击连接并扫描，连接 HC04BLE。`main.c` 切到第 5 段测试程序，按一下板子的复位键，手机端应收到 `hello` 和 `world` 两段字符串。发送区发一个用方括号包住的字符串，例如 `[ABCDEFG]`，OLED 第二行显示 `ABCDEFG`。第 5 段只显示不回传，要回传得自己在主循环里加一句 `BlueSerial_SendString(BlueSerial_RxPacket)`。

`BlueSerial.h` 里声明了 `BlueSerial_GetRxFlag()`，但 `BlueSerial.c` 没有实现它，`serial` 模块里对应的 `Serial_GetRxFlag()` 是有的。当前主循环直接读全局变量 `BlueSerial_RxFlag`，所以链接不会报错；以后要统一两个串口的读取写法时，再把函数补上。

## 7 接入约定与当前状态

四组驱动都接好之后，主程序的初始化顺序按依赖排：CubeMX 生成的初始化在前，用户驱动在后，`Timer_Init()` 放在最后。

```c
MX_GPIO_Init();
MX_TIM1_Init();
MX_TIM2_Init();
MX_TIM3_Init();
MX_TIM4_Init();
MX_USART1_UART_Init();
MX_USART2_UART_Init();

Key_Init();
Motor_Init();
Encoder_Init();
OLED_Init();
Timer_Init();
Serial_Init();
BlueSerial_Init();
```

`Motor_Init()` 内部会调用 `PWM_Init()`，所以主程序不再单独调 PWM；`Timer_Init()` 启动 1 ms 中断后，回调里会读编码器，因此放在所有外设就绪之后。这段顺序就是 `main.c` 第 4 段测试程序的初始化，第 5 段在此基础上换成 `OLED_Init()`、`Serial_Init()`、`BlueSerial_Init()` 和两句发送。

主循环和 1 ms 回调的分工沿用上一篇的约定：

| 执行位置 | 工作 |
| --- | --- |
| 主循环 | OLED 刷新、蓝牙数据包处理、按键事件处理 |
| TIM1 1 ms 回调 | `Key_Tick()`、每 50 ms 读一次编码器 |
| 不放入 | OLED 刷新、`HAL_Delay()`、阻塞串口发送 |

`Serial_SendString()` 和 `BlueSerial_SendString()` 底层是 `HAL_UART_Transmit()` 加 `HAL_MAX_DELAY`，发送期间阻塞；`Serial_Printf()` 在栈上开 100 字节数组，也不适合放进中断。

驱动清单的状态更新如下：

| 驱动 | 状态 |
| --- | --- |
| OLED、LED、TIM1、Key、MyI2C 与 MPU6050 | 上一篇完成 |
| PWM 与 Motor、Encoder、Serial、BlueSerial | 本篇完成 |
| NRF24L01 | 第二部分遥控器篇 |

当前 `main.c` 生效的是第 4 段直流电机与编码器测试：主循环按按键加减 `pwml`、`pwmr`，把两个变量送进 `Motor_SetPWM()`，再把 `speed1`、`speed2` 和两个 PWM 值刷到 OLED；`speed1`、`speed2` 每 50 ms 在回调里更新一次。要测蓝牙回显，把第 4 段注释掉、打开第 5 段即可，见 01 第 9 节。后面写平衡控制时，姿态数据、速度值和电机输出都接到这一套时基上：读姿态用 `MPU6050_GetData()`，读速度用 `Encoder_Get()`，输出用 `Motor_SetPWM()`，调试信息用两条串口发出去。
