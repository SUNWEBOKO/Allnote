# 03 时钟系统：时钟树、PLL 与 HAL 配置

上一篇：[[02 OLED 调试：I2C 显示数据流]] ｜ 下一篇：[[04 中断系统：EXTI 与 NVIC 优先级]]

8 MHz 的晶振怎么变成 72 MHz？配置写进工程后，软件和硬件各自能确认到什么程度？这一章沿时钟树走一遍，先用 LED 做定性对照，再用 MCO 把 PLL 输出引到引脚上实测。

## 1 时钟与时钟树

CPU、存储器和外设按同一个节拍工作，这个节拍就是时钟。节拍快，同一段代码跑得就快；串口波特率、定时器步长、ADC 采样率也都由它分出来，所以时钟错了，所有跟时间有关的数字都会跟着错。

![STM32F1 时钟树总览](image/clock-tree.png)

时钟树的主线是三行：

```text
HSI/HSE → PLL → SYSCLK
              → AHB 分频 → HCLK
              → APB1/APB2 分频 → PCLK1/PCLK2 → GPIO、串口、定时器、ADC
```

四个时钟源的名字由“高速/低速”和“内部/外部”组合而成：

| 时钟源 | 频率与特点 | 用途 |
| --- | --- | --- |
| `HSI` | 片内 RC，8 MHz，启动快、精度低 | 默认系统时钟、PLL 输入 |
| `HSE` | 外部晶振，常见 4~16 MHz，精度高 | 系统主频、PLL 输入 |
| `LSI` | 片内低速 RC，约 40 kHz | 独立看门狗、RTC 备选 |
| `LSE` | 外部 32.768 kHz 晶振 | RTC |

HSI 不依赖外部元件，上电即可用，但频率会随温度和电压漂移；HSE 是板上的石英晶振，频率稳定，需要精确时钟时都用它。CubeMX 里使用板载晶振，选 `Crystal/Ceramic Resonator`。

时钟送到总线之后，每个外设还有自己的门控开关，用对应的 `__HAL_RCC_*_CLK_ENABLE()` 打开：

```c
__HAL_RCC_GPIOC_CLK_ENABLE();  /* GPIOC 在 APB2 */
__HAL_RCC_TIM2_CLK_ENABLE();   /* TIM2 在 APB1 */
__HAL_RCC_DMA1_CLK_ENABLE();   /* DMA1 在 AHB */
```

## 2 PLL 与主频计算

### 2.1 从 8 MHz 到 72 MHz

PLL 是一个可控倍频器，输出频率等于输入频率乘以倍频系数：

$$
f_{\mathrm{PLL}} = f_{\mathrm{PLL\ in}} \times M
$$

F103 的 PLL 输入可以选 `HSI/2`、`HSE` 或 `HSE/2`，倍频挡位为 `x2~x16`。输入必须在 1~25 MHz，输出必须在 16~72 MHz，越界会锁不住或超规运行。

本章用 8 MHz 的 HSE，倍频系数取 9：

$$
f_{\mathrm{SYSCLK}} = 8 \times 9 = 72\,\mathrm{MHz}
$$

72 MHz 是 F103 的设计上限，再高不能保证正常工作。`8 × 9` 也没有取整余量，所以板载晶振必须确实是 8 MHz。

软件这一侧也有对应的前提：`stm32f1xx_hal_conf.h` 里的 `HSE_VALUE` 默认是 `8000000U`，HAL 靠这个宏反推主频，它并不知道板上晶振实际有多快。板子换成 12 MHz 晶振却忘了改宏，PLL 实际输出 `12 × 9 = 108 MHz`，而 `HAL_RCC_ClockConfig()` 仍按 `8 × 9` 把 `SystemCoreClock` 记成 72 MHz，于是芯片已经超频、软件还以为自己在 72 MHz，串口波特率和 `HAL_Delay()` 一起偏掉。改成 12 MHz 之后 HAL 会算出 108 MHz，但它不校验上限，照样返回成功，所以宏和 `PLL Mul` 必须一起改：`HSE_VALUE` 填 `12000000U`，`PLL Mul` 换成 `x6`，主频仍是 72 MHz。

### 2.2 AHB 与 APB 分频

不是所有外设都能跑 72 MHz，所以 SYSCLK 先经 AHB 分频得到 HCLK，再经两个 APB 分频得到 PCLK1 和 PCLK2：

$$
f_{\mathrm{HCLK}} = \frac{f_{\mathrm{SYSCLK}}}{N_{\mathrm{AHB}}}, \qquad
f_{\mathrm{PCLK1}} = \frac{f_{\mathrm{HCLK}}}{N_{\mathrm{APB1}}}, \qquad
f_{\mathrm{PCLK2}} = \frac{f_{\mathrm{HCLK}}}{N_{\mathrm{APB2}}}
$$

三条总线的上限和挂载对象：

| 节点 | 上限 | 典型对象 |
| --- | --- | --- |
| `HCLK` | 72 MHz | Cortex-M3、Flash、SRAM、DMA |
| `PCLK1` | 36 MHz | USART2/3、I2C、TIM2~TIM4 |
| `PCLK2` | 72 MHz | GPIO、ADC、USART1、SPI1、TIM1 |

常用的 72 MHz 配置是：

```text
HSE = 8 MHz
PLL = HSE × 9 = 72 MHz
SYSCLK = 72 MHz
AHB  = /1 → HCLK  = 72 MHz
APB1 = /2 → PCLK1 = 36 MHz
APB2 = /1 → PCLK2 = 72 MHz
```

CubeMX 的 `Clock Configuration` 页会在参数非法时标红。页面上的频率只是按输入算出的图纸值，它不知道板上的晶振实际有多快。

### 2.3 定时器与专用外设时钟

APB 上的定时器不直接使用 PCLK，而是按下面的规则取时钟：

$$
f_{\mathrm{TIM}x} =
\begin{cases}
f_{\mathrm{PCLK}x}, & N_{\mathrm{APB}x} = 1 \\
2 f_{\mathrm{PCLK}x}, & N_{\mathrm{APB}x} > 1
\end{cases}
$$

所以本章 `PCLK1 = 36 MHz`，但 TIM2/3/4 的时钟是 72 MHz。第 05 章算 PWM 频率时若拿 36 MHz 去算，实测周期会正好差一倍。

其余几路时钟：

- SysTick 由 HCLK 驱动。`HAL_Init()` 先按当时的 `SystemCoreClock`（复位默认 8 MHz）配一次 1 ms 中断，切到 72 MHz 后由 `HAL_RCC_ClockConfig()` 重新调用 `HAL_InitTick()` 再配一次，所以 `HAL_Delay()` 的计时不受切频影响；
- ADC 时钟由 PCLK2 再分频，72 MHz 下 `/6` 得 12 MHz、`/8` 得 9 MHz，都在 F103 的 14 MHz 上限内；`/2` 的 36 MHz 和 `/4` 的 18 MHz 都超限，CubeMX 会直接标红；
- USB 需要精确的 48 MHz，由 PLL 输出再经 1.5 分频得到，所以走 USB 时 PLL 必须锁在 72 MHz；
- RTC 可选 LSE、LSI 或 HSE/128，32.768 kHz 经 32768 分频得到 1 Hz；
- 独立看门狗只能由 LSI 驱动；
- Flash 频率越高，读取越跟不上 CPU，必须插入等待周期，本章 72 MHz 用 `FLASH_LATENCY_2`。

## 3 CubeMX 与 HAL 配置

### 3.1 CubeMX 设置

以 HSE 8 MHz、PLL ×9、72 MHz 为例：

1. `Pinout & Configuration → RCC`，`HSE` 选 `Crystal/Ceramic Resonator`。
2. `Clock Configuration` 确认 `HSE = 8 MHz`。
3. `PLL Source` 选 `HSE`，HSE 预分频 `/1`，`PLL Mul` 选 `x9`。
4. `System Clock Mux` 选 `PLLCLK`。
5. `AHB = /1`、`APB1 = /2`、`APB2 = /1`，确认没有红色错误提示。
6. 生成代码。

### 3.2 初始化顺序

```text
Reset_Handler → SystemInit() → C 运行库 → main()
main() → HAL_Init() → SystemClock_Config() → MX_xxx_Init() → 主循环
```

`SystemInit()` 在 F1 上只做最基础的系统初始化，不配置时钟，此时芯片还跑在复位默认的 HSI 8 MHz 上。`HAL_Init()` 设置 NVIC 分组并把 SysTick 配成 1 ms。真正把主频推到 72 MHz 的是 `SystemClock_Config()`：

```c
void SystemClock_Config(void)
{
  RCC_OscInitTypeDef RCC_OscInitStruct = {0};
  RCC_ClkInitTypeDef RCC_ClkInitStruct = {0};

  RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_HSE;
  RCC_OscInitStruct.HSEState = RCC_HSE_ON;
  RCC_OscInitStruct.HSEPredivValue = RCC_HSE_PREDIV_DIV1;
  RCC_OscInitStruct.HSIState = RCC_HSI_ON;
  RCC_OscInitStruct.PLL.PLLState = RCC_PLL_ON;
  RCC_OscInitStruct.PLL.PLLSource = RCC_PLLSOURCE_HSE;
  RCC_OscInitStruct.PLL.PLLMUL = RCC_PLL_MUL9;
  if (HAL_RCC_OscConfig(&RCC_OscInitStruct) != HAL_OK)
  {
    Error_Handler();
  }

  RCC_ClkInitStruct.ClockType = RCC_CLOCKTYPE_HCLK | RCC_CLOCKTYPE_SYSCLK
                              | RCC_CLOCKTYPE_PCLK1 | RCC_CLOCKTYPE_PCLK2;
  RCC_ClkInitStruct.SYSCLKSource = RCC_SYSCLKSOURCE_PLLCLK;
  RCC_ClkInitStruct.AHBCLKDivider = RCC_SYSCLK_DIV1;
  RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV2;
  RCC_ClkInitStruct.APB2CLKDivider = RCC_HCLK_DIV1;

  if (HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_2) != HAL_OK)
  {
    Error_Handler();
  }
}
```

这段代码分两步，对应前面两节：`HAL_RCC_OscConfig()` 把 HSE 和 PLL 的 ×9 打开，`HAL_RCC_ClockConfig()` 再切换 SYSCLK 来源并设置三条总线分频。切主频的同时必须给出 Flash 等待周期，72 MHz 对应 `FLASH_LATENCY_2`；两个 `Error_Handler()` 是 HAL 的回读校验，任一条件不满足（晶振没起振、PLL 没锁定）都会停在这里，而不是带着错误主频继续跑。

时钟必须先于外设初始化。先初始化串口再改主频，波特率就会按错误的时钟算出来。

## 4 实验：比较 8 MHz 与 72 MHz

接线只需要最小系统板和 ST-LINK，`PC13` 配成 GPIO 输出，保留 `Serial Wire`。对照组不启用 HSE 和 PLL，SYSCLK 停在 HSI 8 MHz；实验组用上一节的 72 MHz 配置。

```c
/* USER CODE BEGIN PV */
volatile uint32_t i;
/* USER CODE END PV */

int main(void)
{
  HAL_Init();
  SystemClock_Config();
  MX_GPIO_Init();

  while (1)
  {
    HAL_GPIO_TogglePin(GPIOC, GPIO_PIN_13);
    for (i = 0U; i < 1000000U; i++)
    {
    }
  }
}
```

`volatile` 防止编译器把空循环优化掉。循环时间还受优化等级和 Flash 等待周期影响，所以这个实验只做定性比较：同样一百万次计数，72 MHz 下 LED 闪烁应明显快于 8 MHz，理想比值约 9 倍，快一个量级就算对。

对照组的做法是把 `SystemClock_Config()` 里的 PLL 关掉、`SYSCLKSource` 改成 `RCC_SYSCLKSOURCE_HSI`，其余不动。两个版本必须用同一优化等级编译，否则编译器对空循环的处理不同，比值就没有可比性；本项目 Release 用 `-Os`、Debug 用 `-O0`，比较时别混用。

### 4.1 用 MCO 把 PLL 输出引出来

定性对照只能看出“快了一个量级”。要确认 PLL 真的按 8 MHz × 9 工作，把 `PA8` 配成 MCO 输出，用示波器测频率。F1 的 `RCC_MCO1SOURCE_PLLCLK` 在头文件里注明是 **PLL/2**，即硬件固定再二分频，所以 72 MHz 会输出 36 MHz。这个二分频恰好也把结果压进了引脚的输出能力：`HAL_RCC_MCOConfig()` 把 `PA8` 配成 50 MHz 输出模式（`GPIO_SPEED_FREQ_HIGH`），该模式的 I/O 最大翻转频率就是 50 MHz，36 MHz 有余量，而未分频的 72 MHz 会超规。

```c
/* USER CODE BEGIN 2 */
HAL_RCC_MCOConfig(RCC_MCO1, RCC_MCO1SOURCE_HSE, RCC_MCODIV_1);      /* PA8 = 8 MHz */
/* USER CODE END 2 */
```

先测 HSE：读到 8.000 MHz，说明晶振起振。再把源换成 PLL：

```c
HAL_RCC_MCOConfig(RCC_MCO1, RCC_MCO1SOURCE_PLLCLK, RCC_MCODIV_1);   /* PA8 = 36 MHz */
```

读到 36 MHz，说明 8 MHz × 9 = 72 MHz 成立；读到 18 MHz，说明 PLL 源用了 HSI/2（4 MHz × 9 ÷ 2），HSE 没起振或 PLL 源选错。`HAL_RCC_MCOConfig()` 内部会配置 `PA8` 为复用推挽并开时钟，不需要额外写 GPIO 初始化。
