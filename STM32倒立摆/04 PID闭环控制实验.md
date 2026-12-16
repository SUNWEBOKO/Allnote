# 04 PID闭环控制实验

上一篇：[[03 基础驱动：CubeMX与HAL库实现]]
下一篇：[[05 PID积分改进：积分限幅、积分分离与变速积分]]

## 1 四个程序与复制关系

四个实验保留相同驱动，只改变反馈量和 PID 核心。工程都在 `E:\ProjectStm\PIDproject` 下。

| 程序与工程            | 复制自          | 实际值  | 控制器 | 目标范围          |
| ---------------- | ------------ | ---- | --- | ------------- |
| `02 位置式PID定速控制`  | `01 PID基础驱动` | 窗口增量 | 位置式 | ±150 计数/40 ms |
| `03 增量式PID定速控制`  | 02           | 窗口增量 | 增量式 | ±150 计数/40 ms |
| `04 位置式PID定位置控制` | 02           | 累加位置 | 位置式 | ±408 计数       |
| `05 增量式PID定位置控制` | 03           | 累加位置 | 增量式 | ±408 计数       |

## 2 公共骨架

### 2.1 40 ms 周期与编码器

TIM1 每 1 ms 扫描按键，累计 40 次再执行控制。

```c
void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim)
{
    if (htim->Instance == TIM1)
    {
        Key_Tick();
        static uint16_t Count;
        Count ++;
        if (Count >= 40)
        {
            Count = 0;
            Speed = Encoder_Get();
            /* 以下四个程序各不相同 */
        }
    }
}
```

`Encoder_Get()` 读后清零，只有这个控制路径读取；主循环显示保存值，不能另取一次增量。速度反馈为 `Actual = Speed`，单位是计数/40 ms；位置反馈为 `Actual += Speed`，单位是计数。

### 2.2 变量、限幅与执行器

文件作用域的零初值对应静止、零目标启动：

```c
uint8_t KeyNum;
int16_t Speed;

float Target,Actual,Out;
float Kp,Ki,Kd = 0;
float Error0,Error1,ErrorInt;
```

只有 `Kd` 写了初值，`Kp`、`Ki` 靠文件作用域变量的零初始化。

02/04 保留 `ErrorInt`；03/05 将它换成文件作用域的 `float Error2;`。包含 `<math.h>`，`KI_MIN` 在工程里定义为 `#define KI_MIN (1e-4f)`，它只是把极小积分增益视为零的阈值。

输出先限制在 −100～100，再执行 `Motor_SetPWM(Out)`。

### 2.3 调参界面与串口

RP1～RP3 分别给三个增益，范围 0～2；RP4 给目标（Target）：

```c
Kp = RP_GetValue(1) / 4095.0 *2;
Ki = RP_GetValue(2) / 4095.0 *2;
Kd = RP_GetValue(3) / 4095.0 *2;

Target = RP_GetValue(4) / 4095.0 * 300-150;
```

### 2.4 极性检查

断开 PID 输出，用小占空比测试确认：正 PWM 对应编码器正增量，反向则为负。方向不一致时，只改电机方向或编码器符号中的一处，再测一次；闭环内保持 `Target-Actual` 的统一定义。方向反了，误差会越调越大，形成正反馈，`Out` 直接顶到限幅。本复刻工程实测：PWM 为正时电机顺时针旋转，编码器增量为正，极性正确。

## 3 程序 02：位置式定速控制

使用位置式 PID：

```c
Actual = Speed;
Error1 = Error0;
Error0 = Target - Actual;

if(fabs(Ki) > KI_MIN){
    ErrorInt += Error0;
} else {
    ErrorInt = 0;
}

Out = Kp*Error0+Ki*ErrorInt+Kd*(Error0-Error1);

if(Out >100){
    Out = 100;
}
if (Out < -100) {
    Out = -100;
}

Motor_SetPWM(Out);
```

先保存旧误差再计算新误差，D 项才能得到相邻差分。`Ki` 近零时清积分，避免关闭 I 期间继续积累、重新开启时突然释放；运行中 `Ki≠0` 时仍可能积分饱和。课程记录满 PWM 时速度约为 ±180 计数/40 ms，Target 限制到 ±150 留余量。

整定顺序是先 P、再 I：

1. `Ki=Kd=0`，`Kp` 从 0.2 逐步增加。实际速度随比例增强而提高，静差减小；出现明显抖动就回退。课程取约 0.3。
2. 固定 `Kp=0.3`，`Ki` 从 0.05 增到 0.2，观察恒定目标下静差减小及阶跃后的超调。积分过强会增加超调和恢复时间。
3. 课程加 `Kd=0.2` 后输出抖动增加，因此最终取 `0.3/0.2/0`。

速度暂时下降时输出应上升，负载移除后可能短暂上冲。正常跟踪不代表抗饱和有效。

## 4 程序 03：增量式定速控制

删除积分累加变量，增加 `Error2`。控制函数体替换为：

```c
Actual = Encoder_Get();
Error2 = Error1;
Error1 = Error0;
Error0 = Target - Actual;

Out += Kp*(Error0-Error1)+Ki*Error0+Kd*(Error0-2*Error1+Error2);

if(Out >100){
    Out = 100;
}
if (Out < -100) {
    Out = -100;
}

Motor_SetPWM(Out);
```

历史按最旧到最新更新，控制器累加增量，对电机仍输出全量。固定参数、相同初态、未触发限幅时，应与位置式得到相同输出。

用课程同组参数 `0.3/0.2/0` 比较两版正常跟踪。随后把三个增益置零：位置式计算得到零输出；增量式只得到零增量，仍保留上次 PWM。重新上电后两者初态相同，可以立即重新建立稳定跟踪。

## 5 程序 04：位置式定位置控制

复制 02，只把采样改为 `Actual += Encoder_Get();`，目标映射改为 ±408 计数；位置式 PID、40 ms 周期和 ±100 输出限幅不变。

![定位置闭环的信号流](image/position-loop-block.svg)

图中反馈是累计位置，PID 输出仍是 PWM；“位置式”是算法形式，“定位置”是被控量，二者不能混为一谈。

```c
Actual += Encoder_Get();

Error1 = Error0;
Error0 = Target - Actual;

if(fabs(Ki) > KI_MIN){
    ErrorInt += Error0;
} else {
    ErrorInt = 0;
}

Out = Kp*Error0+Ki*ErrorInt+Kd*(Error0-Error1);

if(Out >100){
    Out = 100;
}
if (Out < -100) {
    Out = -100;
}

Motor_SetPWM(Out);
```

先停驱动，只观察位置：沿定义正向手转输出轴一圈，累计值应约增加 408；转回原位应接近 0；反向一圈应约为 −408。上电位置是相对零点；将转盘放到期望零位后再初始化计数并启动节拍。

纯 P 位置环在无持续外力、静止不需驱动时，可以在误差为零处保持位置。实际电机有静摩擦与驱动死区，小 PWM 可能带不动最后几个计数，于是留下较小的稳态残差。

![纯 P 位置控制的响应示意](image/position-p-response.svg)

图是理想响应示意：运动时输出明显，到理想目标时输出归零。若实物停在非零误差处，P 输出仍可非零，只是不足以克服静摩擦。

位置环整定先 P、再 D：

1. `Ki=Kd=0`，用较小位置阶跃。课程 `Kp=0.1` 时慢，0.3 左右较平稳，0.6 时超调增大。
2. 加 D 抑制接近目标时的快速运动。课程最终取 `Kp=0.4, Ki=0, Kd=0.2`；D 太大可能放大量化噪声或造成过早制动。
3. 若必须消除持续残差，再从很小的 I 开始。课程 `Ki=0.1` 时超调明显增加。

## 6 程序 05：增量式定位置控制

复制 03，把速度采样改成 `Actual += Encoder_Get();`，目标改为 ±408；保留增量公式、历史更新、限幅和输出：

```c
Actual += Encoder_Get();

Error2 = Error1;
Error1 = Error0;
Error0 = Target - Actual;

Out += Kp*(Error0-Error1)+Ki*Error0+Kd*(Error0-2*Error1+Error2);

if(Out >100){
    Out = 100;
}
if (Out < -100) {
    Out = -100;
}

Motor_SetPWM(Out);
```

## 7 下载与观察

在各工程目录配置、编译后下载，每次只运行一版。课程参数对应同一套电机、40 ms 周期和 ±100 输出范围。

四个实验分别观察：02 的速度静差如何被 I 消除；03 的零增益是否保留输出；04 的位置残差与 D 阻尼；05 的大目标变化是否触发限幅并改变输出状态。有 I 的位置式也有历史状态，不能概括成“误差为零就一定零输出”。
