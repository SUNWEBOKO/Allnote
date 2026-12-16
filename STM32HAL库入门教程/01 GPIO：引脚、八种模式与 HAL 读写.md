# 01 GPIO：引脚、八种模式与 HAL 读写

上一篇：[[00 从零建立HAL工程]] ｜ 下一篇：[[02 OLED 调试：I2C 显示数据流]]

GPIO 是所有外设的地基：LED 要输出电平，按键要读回电平，串口和 I2C 最终也落在具体引脚上。引脚名字怎么读、一根引脚内部有哪些通路、八种模式各在什么场合用、“写 0”和“LED 亮”之间是什么关系，这四个问题决定了后面每一章能不能接对线。

## 1 引脚、端口与复用

### 1.1 端口和编号

STM32F103C8T6 的 GPIO 按字母分组，每组最多 16 个引脚，编号 `0`~`15`：

```text
GPIOA: PA0 ... PA15
GPIOB: PB0 ... PB15
GPIOC: PC13、PC14、PC15
GPIOD: PD0、PD1
```

`GPIOC` 只有 13~15、`GPIOD` 只有 0~1，是因为 48 脚封装扣掉电源、晶振和调试引脚后，能分给 GPIO 的只剩这么多。

代码里端口和编号分开写：`PA9` 对应 `GPIOA` 与 `GPIO_PIN_9`，`PC13` 对应 `GPIOC` 与 `GPIO_PIN_13`。HAL 用一个端口指针加一个 16 位掩码定位引脚，所以参数总是“端口 + 编号”两项。

每个端口由寄存器和驱动器两部分组成。寄存器挂在 `APB2` 总线上，CPU 写的是寄存器，电流要经驱动器才到引脚。

### 1.2 引脚内部结构

![GPIO 端口内部结构](image/gpio-port-structure.png)

一根引脚内部可以分成输入通路和输出通路，两条通路共用同一个引脚，由模式决定接通哪一条。

输入通路从引脚进来，先经过保护二极管，再由上拉、下拉电阻决定悬空时的默认电平，然后进入施密特触发器。施密特触发器有上、下两个不同的翻转阈值：外部电压缓慢上升时，要越过较高的阈值才翻成高；缓慢下降时，要低于较低的阈值才翻成低。阈值附近的小波动因此不会让输出反复跳变，整形后的稳定电平写入输入数据寄存器 `IDR`。`HAL_GPIO_ReadPin()` 读的就是这一位。保护二极管把引脚电压限制在供电轨附近，但它不是任意电压、任意电流都能灌入引脚的许可，电压范围和注入电流仍受数据手册限制。

配成模拟输入时，数字输入缓冲和施密特触发器关闭，引脚直接接到 ADC，`IDR` 不再反映有效的数字电平。

通用输出时，控制权在输出数据寄存器 `ODR`；复用输出时，控制权交给串口、定时器等外设。
输出级由一对开关管组成：
- 推挽保留上、下两管，能把引脚主动拉到 `VDD` 或 `VSS`；
- 开漏只保留下管，写 `1` 时引脚高阻，高电平必须由外部上拉提供。
输入模式下两管都关闭，但引脚并没有断开：输入通路保留，引脚仍能被外部电路拉高拉低，也能被 `IDR` 读到。一根引脚同一时刻只能有一路输出控制权，却可以被多个内部单元读取。

端口的数据按位组织，16 位对应 16 根引脚。`IDR` 保存引脚当前电平，`ODR` 保存软件写出的电平；`BSRR` 的低 16 位用于置 1，高 16 位用于清 0，`BRR` 只做清 0。改一位不必把整个 `ODR` 读出、改完再写回，也就不会顺手覆盖同端口其他引脚的状态。`HAL_GPIO_WritePin()` 写 `SET` 和 `RESET` 都通过 `BSRR` 完成，写 `RESET` 时用的是高 16 位；`HAL_GPIO_ReadPin()` 返回 `IDR` 的对应位。

上拉、下拉都是弱电阻，只负责给出默认电平，不能代替 LED 的限流电阻。

F103 的部分引脚标有 `FT`，输入可容忍 `5 V`；输出高电平仍由 `VDD` 决定，不会输出 `5 V`。某个引脚能不能接 `5 V`，要查具体封装的引脚定义。

### 1.3 特殊引脚

| 引脚                              | 作用                            |
| ------------------------------- | ----------------------------- |
| `VDD` / `VSS`                   | 电源正端 / 地，接线时常写作 `VCC` / `GND` |
| `VBAT`                          | 后备域电源                         |
| `NRST`                          | 复位输入                          |
| `BOOT0`                         | 启动模式选择                        |
| `PC14/PC15`                     | 用作低速外部晶振 `LSE`                |
| `PD0/PD1`                       | 用作高速外部晶振 `HSE`                |
| `PA13 (SWDIO)` / `PA14 (SWCLK)` | SWD 数据线 / 时钟线                 |
| `PA15` / `PB3` / `PB4`          | JTAG 引脚                       |

电源、复位、晶振和启动配置引脚都不能当普通 GPIO 用。`NRST` 被误碰会随机复位；`BOOT0` 决定上电从哪里启动；`PA13`/`PA14` 是下载调试的生命线，被占用后可能无法下载。`PA15`、`PB3`、`PB4` 复位后默认是 JTAG 功能，要当普通 GPIO 必须先关闭 JTAG：

```c
/* USER CODE BEGIN 2 */
__HAL_RCC_AFIO_CLK_ENABLE();
__HAL_AFIO_REMAP_SWJ_NOJTAG();
/* USER CODE END 2 */
```

放在 `MX_GPIO_Init()` 之后。关掉 JTAG-DP 后 SWD 仍可用，ST-LINK 还能下载。

### 1.4 复用

一个引脚内部连着一排开关，配置决定它接到 GPIO 单元，还是接到串口、定时器等外设。`PA9` 既可以是普通 GPIO，也可以是 `USART1_TX`。启用 USART1 后，这个引脚由串口外设控制，应用代码不能再用 GPIO API 翻转它。

## 2 八种工作模式

方向只有输入和输出两种，八种模式是方向、输出结构和控制权三件事的组合：

| 方向 | 模式 | 典型用途 |
| --- | --- | --- |
| 输出 | 通用输出推挽 | LED、数字控制线 |
| 输出 | 通用输出开漏 | I2C、线与逻辑、需要外部上拉的信号 |
| 复用输出 | 复用输出推挽 | USART、SPI、定时器输出 |
| 复用输出 | 复用输出开漏 | 外设的开漏复用功能 |
| 输入 | 输入浮空 | 外部电路始终提供确定电平 |
| 输入 | 输入上拉 | 按键断开时默认读 `1` |
| 输入 | 输入下拉 | 按键断开时默认读 `0` |
| 模拟 | 模拟输入 | ADC 采样，不作数字读取 |

### 2.1 推挽与开漏

推挽输出内部有两个开关：上管接 `VDD`，下管接 `VSS`。写 `0` 时下管导通，引脚被拉到地；写 `1` 时上管导通，引脚被拉到电源。高低电平都有管子主动出力，边沿快、驱动能力强。

开漏输出去掉了上管，只留下管。写 `0` 时引脚被拉到地，写 `1` 时下管也断开，引脚呈高阻态，电平由外部电路决定。要得到稳定的高电平，必须外接上拉电阻。

开漏适合多设备共用一条总线。如果两个推挽输出一个拉高、一个拉低，电源到地会形成短路；开漏输出只会拉低，任何一方拉低总线就是低电平，不会互相冲突。I2C 的 `SCL`、`SDA` 就是靠这个机制工作的。

![GPIO 输出级内部结构](image/gpio-output-driver.png)

图中输出数据寄存器的值经输出控制送到 P-MOS 与 N-MOS 的栅极：推挽让两只管子轮流导通，开漏则让 P-MOS 始终关闭，只剩 N-MOS 能拉低。

### 2.2 通用与复用

通用输出的控制权在用户代码，`HAL_GPIO_WritePin()` 写哪个引脚就改哪个引脚。复用输出把控制权交给外设，启用 `USART1_TX` 后波形由串口逻辑产生，同一引脚不能再当普通 GPIO 用。

### 2.3 三种数字输入

输入模式相当于用高内阻电压表观察外部电平，几乎不取电流。它们的区别只在于外部没有驱动时引脚读到什么：

- 浮空输入：内部不接电阻，引脚悬空，干扰会让读数在 0/1 之间乱跳；
- 上拉输入：内部经弱电阻接 `VDD`，无驱动时默认读 `1`；
- 下拉输入：内部经弱电阻接 `VSS`，无驱动时默认读 `0`。

按键、开关这类可能断开的信号，必须给一个默认电平，否则读数不确定。以按键一端接地为例，配上拉后松开读 `1`，按下时触点把引脚接到地，读 `0`。

模拟输入会关闭数字输入通路，只供 ADC 使用。

### 2.4 怎么选

| 任务                 | 推荐配置    | 初始电平   | 有效电平  |
| ------------------ | ------- | ------ | ----- |
| 引脚经电阻接 LED 阳极，高电平亮 | 输出推挽    | `Low`  | 高     |
| 阳极接电源、阴极接引脚，低电平亮   | 输出推挽或开漏 | `High` | 低     |
| 按键一端接 `GND`        | 输入上拉    | —      | 低（按下） |
| 按键一端接 `VDD`        | 输入下拉    | —      | 高（按下） |
| 采集模拟电压             | 模拟输入    | —      | —     |
| 串口、定时器等外设信号        | 复用输出    | 由外设决定  | 由外设决定 |

初始电平和有效电平是两件事。初始电平只在引脚刚配成输出的瞬间起作用，用来避免上电闪烁；有效电平由电路接法决定，决定写 `SET` 还是 `RESET` 才能点亮。板载 LED 就是初始写 `High`（上电灭）、点亮靠写 `RESET`。

## 3 常见器件电路

引脚外面接什么，决定了高、低电平各自意味着什么。LED、蜂鸣器和带比较器的传感器模块是最常见的三类负载，先把它们的电流路径看清楚。

### 3.1 LED 的两种接法

LED 正向导通才发光，导通后的压降近似固定，必须串联限流电阻。按电流方向只有两类接法：

- 阳极经电阻接 `VDD`，阴极接引脚。引脚写 `0` 时，电流从 `VDD` 经 LED 和电阻流入引脚，称灌电流，低电平点亮。
- 阳极经电阻接引脚，阴极接 `GND`。引脚写 `1` 时，电流从引脚流出，称拉电流，高电平点亮。

实验一的板载 LED 只要求引脚灌电流，推挽和开漏都能点亮；外接 LED 靠引脚拉电流，必须用推挽。

限流电阻承担 `VDD` 与 LED 压降之差，把导通电流限制在安全范围；单个引脚和整组 `VDD`/`VSS` 引脚的电流上限不同。

### 3.2 有源蜂鸣器与三极管驱动

蜂鸣器分有源和无源。有源蜂鸣器内部带振荡器，接上合适的直流电压就发出固定频率的声音；无源蜂鸣器只是一个换能器，需要 MCU 连续输出方波，改变方波频率才能改变音调。GPIO 直接驱动无源蜂鸣器时，程序必须自己产生方波；这里只讨论有源蜂鸣器。

蜂鸣器模块自带三极管时，`VCC`、`GND` 接好，控制脚接 GPIO，GPIO 仍按普通推挽输出配置。程序只负责给出有效电平，负载电流不经过引脚。

### 3.3 光敏模块的数字输出

带比较器的光敏模块有两个输出。`AO` 是光敏电阻分压后的连续电压，留给 ADC 采样；`DO` 是比较器把 `AO` 与电位器设定的阈值比较后的数字结果，可以直接接 GPIO 输入。

`DO` 的极性由模块电路决定：有的模块遮光输出高、见光输出低，有的相反。接线后先看模块上的 `DO` 指示灯，或遮光、见光各读一次电平，再决定程序分支。读 `DO` 用输入模式。`DO` 只给二值结果，光强连续变化仍要另接 `AO` 采样。

模块与 MCU 必须共地，否则 `DO` 的高低电平没有共同参考。

## 4 输出速度

电平从 0 跳到 1 需要时间，速度档位决定边沿有多陡：

| 档位 | 上升/下降时间（参考） | 可用频率上限 |
| --- | ---: | ---: |
| 低速 | 约 `125 ns` | 约 `2 MHz` |
| 中速 | 约 `25 ns` | 约 `10 MHz` |
| 高速 | 约 `5 ns` | 约 `50 MHz` |

档位是能力上限，不是必须达到的频率。LED 以 1 Hz 闪烁，选低速绰绰有余。档位只影响边沿快慢，不改变逻辑电平。LED 和低速控制线用低速，SPI、定时器等较快信号再按需选中速或高速。

## 5 HAL 的 GPIO 接口

### 5.1 初始化顺序

```text
HAL_Init()
→ SystemClock_Config()
→ MX_GPIO_Init()
→ 其他外设初始化
→ while (1)
```

`HAL_Init()` 启动 SysTick 时基，`HAL_Delay()` 靠它计数；`SystemClock_Config()` 把主频配到 72 MHz；`MX_GPIO_Init()` 配置引脚。顺序不能调换，时钟没起来就配置外设不会生效。

以实验一为例，`Core/Src/gpio.c` 中的初始化函数是：

```c
void MX_GPIO_Init(void)
{
  GPIO_InitTypeDef GPIO_InitStruct = {0};

  /* 先开端口时钟 */
  __HAL_RCC_GPIOC_CLK_ENABLE();
  __HAL_RCC_GPIOD_CLK_ENABLE();
  __HAL_RCC_GPIOA_CLK_ENABLE();

  /* 先写初始电平，再改模式，避免上电毛刺 */
  HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);
  HAL_GPIO_WritePin(GPIOA, GPIO_PIN_9, GPIO_PIN_RESET);

  GPIO_InitStruct.Pin = GPIO_PIN_13;
  GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_OD;
  GPIO_InitStruct.Pull = GPIO_NOPULL;
  GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;
  HAL_GPIO_Init(GPIOC, &GPIO_InitStruct);

  GPIO_InitStruct.Pin = GPIO_PIN_9;
  GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_PP;
  GPIO_InitStruct.Pull = GPIO_NOPULL;
  GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;
  HAL_GPIO_Init(GPIOA, &GPIO_InitStruct);
}
```

第一步必须是开时钟。STM32 每个外设都有独立的时钟开关，默认关闭，时钟没开时写寄存器不会生效。

第二步是先写电平、再改模式。引脚配成输出的瞬间，电平由输出数据寄存器 `ODR` 决定，而它的复位值是 `0`。如果先调用 `HAL_GPIO_Init()`，`PC13` 会先变低，板载 LED 会闪一下才熄灭。

### 5.2 读、写、翻转、延时

```c
void HAL_GPIO_WritePin(GPIO_TypeDef *GPIOx, uint16_t GPIO_Pin,
                       GPIO_PinState PinState);
GPIO_PinState HAL_GPIO_ReadPin(GPIO_TypeDef *GPIOx, uint16_t GPIO_Pin);
void HAL_GPIO_TogglePin(GPIO_TypeDef *GPIOx, uint16_t GPIO_Pin);
void HAL_Delay(uint32_t Delay);
```

`GPIOx` 是端口，如 `GPIOA`；`GPIO_Pin` 是引脚掩码，如 `GPIO_PIN_9`；`PinState` 取 `GPIO_PIN_SET` 或 `GPIO_PIN_RESET`。`HAL_GPIO_ReadPin()` 返回这两个枚举之一。

`HAL_Delay()` 的参数单位是毫秒，`HAL_Delay(500U)` 是半秒。它靠 SysTick 中断计数，适合入门实验。

## 6 实验一：LED 闪烁

目标是让板载 LED 和外接 LED 同亮同灭，亮 500 ms、灭 500 ms，用两种相反的有效电平说明“写电平 + 知道接法”。

### 6.1 接线

- 板载 LED 接 `PC13`，常见的接法是阳极经板载电阻接 `VDD`、阴极接 `PC13`，写 `0` 点亮，属低电平有效；
- 外接 LED 的阳极经限流电阻接 `PA9`，阴极接 `GND`，写 `1` 点亮，属高电平有效。

两种接法分别对应灌电流和拉电流，所以同一段主循环里两行写电平相反。

限流电阻不能省，阻值可在 `470 Ω~1 kΩ` 之间选，再按颜色和目标电流调整：

$$
I \approx \frac{3.3\,\mathrm{V}-V_f}{R}
$$

### 6.2 CubeMX 配置

1. 打开 `.ioc`，确认 `System Core → SYS → Debug` 为 `Serial Wire`。
2. 点 `PC13`，选 `GPIO_Output`，在 `GPIO` 面板设置：初始电平 `High`，模式 `Output Open Drain`，无上下拉，速度 `Low`。
3. 点 `PA9`，选 `GPIO_Output`，设置：初始电平 `Low`，模式 `Output Push Pull`，速度 `Low`。
4. 确认 `Toolchain/IDE` 是 `CMake`，点 `GENERATE CODE`。

`PC13` 驱动板载 LED 只灌电流，推挽和开漏都能点亮；这里用开漏，写 `0` 时引脚只负责灌电流。

### 6.3 主循环

```c
while (1)
{
    /* PC13 低电平点亮，PA9 高电平点亮 */
    HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_RESET);
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_9, GPIO_PIN_SET);
    HAL_Delay(500U);

    HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_9, GPIO_PIN_RESET);
    HAL_Delay(500U);
}
```

下载后两个 LED 应同时亮、同时灭，每 500 ms 翻转一次，周期 1 s。

## 7 实验二：按键控制 LED

目标是按住按键时板载 LED 亮，松开熄灭，走通“读输入 → 判断 → 写输出”。

先断电拆掉实验一接在 `PA9` 上的外接 LED。按键一端接 `PA9`，另一端接 `GND`，`PA9` 配成上拉输入：松开时内部上拉把引脚拉到高，读 `1`；按下时触点接地，读 `0`。

CubeMX 中 `PC13` 保持实验一的配置，把 `PA9` 改成 `GPIO_Input`，`GPIO mode` 选 `Input mode`，上下拉选 `Pull-up`。若漏配上拉，引脚浮空，读数会随机跳变。

```c
while (1)
{
    GPIO_PinState key = HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_9);

    if (key == GPIO_PIN_RESET)
    {
        HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_RESET);  /* 按下点亮 */
    }
    else
    {
        HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);    /* 松开熄灭 */
    }

    HAL_Delay(10U);   /* 轮询间隔 10 ms */
}
```

主循环每 10 ms 看一次按键，用 `if/else` 把输入映射到输出。按住多久亮多久，松手立刻灭。

## 8 按键抖动与软件消抖

按键内部是两片金属触点，按下瞬间会弹跳几次才稳定接触。反映在电平上，就是在几毫秒内反复跳变：

![按键抖动实测波形](image/button-bounce-waveform.png)

按下和松手时的弹跳各约 `5~10 ms`，中间稳定段约 `50~200 ms`。

实验二这种“电平跟随”的用法对抖动不敏感，肉眼分辨不出那几毫秒的闪烁。但只要程序要数“按了几次”，抖动就会让一次按下被读成多次，计数和菜单选择全部失灵。

消抖的思路是：读到低电平后等 15 ms 越过弹跳区，再读一次，两次一致才算有效。还要等按键松开，否则按住不放会被反复计数。

在 `USER CODE BEGIN PV` 区域声明计数器：

```c
static uint32_t press_count = 0U;
```

把主循环换成：

```c
while (1)
{
    if (HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_9) == GPIO_PIN_RESET)
    {
        HAL_Delay(15U);
        if (HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_9) == GPIO_PIN_RESET)
        {
            press_count++;
            HAL_GPIO_TogglePin(GPIOC, GPIO_PIN_13);

            /* 等松手，避免重复计数 */
            while (HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_9) == GPIO_PIN_RESET)
            {
                HAL_Delay(10U);
            }
        }
    }

    HAL_Delay(10U);
}
```

## 9 实验三：光控蜂鸣器

实验一、二把 HAL 调用直接写在主循环里，负载是一只 LED 和一颗按键；这次换成两个模块：光敏模块的 `DO` 接输入引脚，蜂鸣器模块的控制脚接输出引脚，主循环把“遮光”翻译成“响”。3.2、3.3 节的两类电路在这里同时上板。

### 9.1 接线

蜂鸣器用有源模块，板上自带三极管，控制脚只取电平，蜂鸣器的电流不经过 MCU 引脚：

- 蜂鸣器模块和光敏模块的 `VCC` 都接 3.3 V，两个 `GND` 与最小系统板共地；
- 蜂鸣器控制脚（常标 `I/O` 或 `IN`）接 `PB12`，光敏模块的数字输出 `DO` 接 `PB13`，`AO` 留空。

光敏模块上的电位器决定比较阈值。按 3.3 节的办法先确认 `DO` 的极性：本实验按“遮光时 `DO` 为高”写代码，模块方向相反时，后面把两个分支对调。

### 9.2 CubeMX 配置

实验三单独建工程，只配这两根引脚和调试口：

1. `PB12` 选 `GPIO_Output`，初始电平 `Low`，模式 `Output Push Pull`，无上下拉，速度 `Low`。初始电平写低，蜂鸣器在上电配置阶段就是关的；实验一 `PC13` 写 `High` 并不矛盾——那边低电平才点亮。
2. `PB13` 选 `GPIO_Input`，上下拉选 `Pull-up`。模块 `DO` 能主动输出高低电平时，上拉只是并联的弱电阻；连线断开或模块没上电时，上拉把引脚固定在高电平，读数不会乱跳。
3. `System Core → SYS → Debug` 保持 `Serial Wire`，`Toolchain/IDE` 为 `CMake`，生成代码。

生成的 `MX_GPIO_Init()` 会打开 `GPIOB` 时钟，先写 `PB12` 的初始电平，再配置两根引脚。

### 9.3 驱动模块

引脚号散落在主循环里，改接线就要逐行找。把蜂鸣器的动作收进 `Buzzer.c`，只留三个函数：

```c
#include "Buzzer.h"

void Buzzer_Init(void)
{
    HAL_GPIO_WritePin(GPIOB, GPIO_PIN_12, GPIO_PIN_RESET);
}

void Buzzer_On(void)
{
    HAL_GPIO_WritePin(GPIOB, GPIO_PIN_12, GPIO_PIN_SET);
}

void Buzzer_Off(void)
{
    HAL_GPIO_WritePin(GPIOB, GPIO_PIN_12, GPIO_PIN_RESET);
}
```

`Buzzer.h` 声明这三个函数并包含 `main.h`，`GPIOB`、`GPIO_PIN_12` 和 `HAL_GPIO_WritePin()` 才有定义：

```c
#ifndef __BUZZER_H__
#define __BUZZER_H__

#include "main.h"

void Buzzer_Init(void);
void Buzzer_On(void);
void Buzzer_Off(void);

#endif
```

光敏侧只有一个读动作，不需要初始化函数。`Lightsensor.c` 直接返回 `PB13` 的电平：

```c
#include "Lightsensor.h"

GPIO_PinState LightSensor_Get(void)
{
    return HAL_GPIO_ReadPin(GPIOB, GPIO_PIN_13);
}
```

`Lightsensor.h` 同样包含 `main.h` 取得 `GPIO_PinState` 类型：

```c
#ifndef __LIGHTSENSOR_H__
#define __LIGHTSENSOR_H__

#include "main.h"

GPIO_PinState LightSensor_Get(void);

#endif
```

新加的 `.c` 文件要登记到 `CMakeLists.txt` 的源文件清单，漏登记会在链接时报找不到函数。

### 9.4 主循环与现象

`main.c` 在包含区加入两个头文件，在初始化区把蜂鸣器关一次：

```c
/* USER CODE BEGIN Includes */
#include "Buzzer.h"
#include "Lightsensor.h"
/* USER CODE END Includes */
```

```c
/* USER CODE BEGIN 2 */
Buzzer_Init();
/* USER CODE END 2 */
```

主循环只做读、判断、写三步：

```c
while (1)
{
    if (LightSensor_Get() == GPIO_PIN_SET)
    {
        Buzzer_On();      /* 遮光时 DO 为高 */
    }
    else
    {
        Buzzer_Off();
    }
}
```

循环里不加延时。读一次引脚只要几个时钟周期，`DO` 翻转后的下一轮循环就把蜂鸣器切过去，遮光、见光都能立刻跟随。

下载后遮住光敏电阻，蜂鸣器响；移开手见光，蜂鸣器停。若遮光与见光的结果正好相反，按 9.1 的极性说明对调两个分支。若蜂鸣器一直响，先查 `PB13`：`DO` 没接、模块没供电或没有共地时，上拉把引脚固定在读 `1`，程序就一直走 `Buzzer_On()`。光强恰好停在阈值附近时，`DO` 可能来回跳，蜂鸣器跟着断续；把模块上的电位器偏离当前光强一点即可。
