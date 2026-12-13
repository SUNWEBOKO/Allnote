# 10 倒立摆双环PID控制实验

上一篇：[[09 PID结构体封装]] ｜ 下一篇：[[11 倒立摆自动起摆]]

## 1 控制对象与双环结构

### 1.1 两个控制目标不能混成一个误差

手动把摆杆扶到接近竖直后，控制器要做两件事：摆杆向一边倒时，电机带动横杆向同一边“接住”；横杆偏离原位后，再把它拉回来。前者是**角度内环**，后者是**位置外环**。

只控角度，横杆会越走越远；只控位置，又不能及时抑制倾倒。故位置环不直接驱动电机，而是修正角度环的目标值：

$$
\theta^*=\theta_0-u_p,
$$

其中 $\theta_0$ 是中心角度对应的 ADC 数值，$u_p$ 是位置环输出，$\theta^*$ 是角度环目标值。位置环输出每 50 ms 更新一次，角度环每 5 ms 根据 $\theta^*$ 与实际角度 $\theta$ 计算 PWM。外环慢、内环快，位置修正到来时，角度环有能力跟上。

![倒立摆位置外环与角度内环的控制框图](image/inverted-pendulum-dual-loop.svg)

图中要盯住两个符号：角度反馈和位置反馈都构成负反馈，位置环输出以负号叠加到中心角度。后一个负号不是 PID 公式里的误差符号，而是本套装置的机械方向、编码器方向和电机方向共同决定的串级极性。

本章程序实现的是**手动起摆后的双环平衡控制**。上电后仍需用手把摆杆扶到中心附近，再按 K1 启动；从自然下垂状态自动摆起见 [[11 倒立摆自动起摆]]。

![倒立摆硬件状态|402](image/ppt-pendulum-state.jpg)

图中下方是控制板，中间是电机与联轴器，上方是摆杆和角度传感器。角度传感器随摆杆转动，把摆杆角度变成 ADC 码；电机通过横杆给摆杆提供水平方向的加速度。

### 1.2 课程参数与复刻工程参数

课程最终参数与本地 `15 倒立摆` 工程如下；中心角度与装配、传感器零位有关，不能把课程数值当成所有装置的固定值。

| 参数                |          本工程 | 在程序中的含义              |
| ----------------- | -----------: | -------------------- |
| `CENTER_ANGLE`    |         2090 | 摆杆接近竖直时的 ADC 读数      |
| `CENTER_RANGE`    |          500 | 中心附近允许启动和运行的范围       |
| 角度环 $K_p,K_i,K_d$ | 0.3，0.01，0.4 | 输出直接送到电机 PWM         |
| 位置环 $K_p,K_i,K_d$ |      0.4，0，4 | 输出用于修正角度环目标          |
| 两环输出限幅            | $[-100,100]$ | 内环限制 PWM；外环限制目标角度修正量 |
| 内环、外环周期           |   5 ms，50 ms | 由 1 ms 中断分频得到        |
| 一圈位置计数            |          408 | K2、K3 每次改变的目标位置量     |

复刻工程的中心角度为 2090，故保护判断使用的区间端点是 $2090-500=1590$ 和 $2090+500=2590$；位置环输出限制在 $\pm100$ 时，角度环目标被限制在 $[1990,2190]$。外环不会把内环目标直接推出倾倒保护区间。

## 2 先搭安全启停框架

### 2.1 调试装置与初始化

主控仍是 STM32F103C8T6 与 PID 实验板，套件切换到倒立摆机械状态。角度传感器接 PB0，对应 ADC1_IN8；编码器使用 PA6、PA7 与 TIM3；电机使用 PA0 的 TIM2_CH1 PWM 以及 PB12、PB13 方向脚。

![角度传感器电路|478](image/ppt-angle-sensor-circuit.png)

图中 RP1 是角度传感器电位器，输出经滤波后接 ADC。摆杆转动时滑动端分压变化，ADC 码随之变化；C1、C2 用来削弱电刷噪声。输出端是一个随角度连续变化的电压。

![角度传感器安装位置](image/ppt-angle-sensor-mount.jpg)

图中传感器固定在摆杆转轴处，随摆杆一起转动。安装松动或零位偏移会直接改变 `CENTER_ANGLE`，所以调参前先确认机械固定。

首次调试以及修改电机极性、控制周期时，用夹子把倒立摆底板固定在桌边，并在底板下垫小木块，避免夹坏底板。程序失控时，固定装置不会带着整套机构乱甩；手扶摆杆也能在电机方向错误时立即接管。

主程序先完成 HAL 外设初始化，传感器模块`Sensor_Init()` 校准 ADC1；`Sensor_get()` 每次把 ADC1 规则通道设为通道 8、采样时间设为 55.5 个 ADC 周期，启动一次转换并返回 12 位结果。

```c
void Sensor_Init(void)
{
    HAL_ADCEx_Calibration_Start(&hadc1);
}

uint16_t Sensor_get(void)
{
    ADC_ChannelConfTypeDef sConfig = {0};
    sConfig.Channel = ADC_CHANNEL_8;
    sConfig.Rank = ADC_REGULAR_RANK_1;
    sConfig.SamplingTime = ADC_SAMPLETIME_55CYCLES_5;
    HAL_ADC_ConfigChannel(&hadc1, &sConfig);

    if (HAL_ADC_Start(&hadc1) == HAL_OK) {
        HAL_ADC_PollForConversion(&hadc1, HAL_MAX_DELAY);
    }
    return HAL_ADC_GetValue(&hadc1);
}
```

这里的 55.5 周期会覆盖 `MX_ADC1_Init()` 中先写入的采样时间。`Sensor_get()` 在 1 ms 中断里调用，工程用 `HAL_MAX_DELAY` 等待转换；正常转换约 5.7 µs。

### 2.2 K1 切换 RunState，停止时明确关掉电机

`RunState` 是全局 `uint8_t` 变量，静态初始值为 0；主循环写、中断读。主循环读取并消费按键事件，K1 对应切换运行状态：

```c
if(KeyNum == 1){
    RunState = !RunState;
}
```

`RunState` 在 0、1 之间切换。LED 亮表示允许执行 PID，LED 灭表示控制停止。

### 2.3 倾倒判断放在 PID 之前

每次 1 ms 中断先读角度，再判断角度是否仍在中心附近：

```c
Angle = Sensor_get();

if(!((Angle > CENTER_ANGLE - CENTER_RANGE) && (Angle < CENTER_ANGLE + CENTER_RANGE))){
    RunState = 0;
}
```

以复刻工程的 2090、500 代入，只有 $1590<\text{Angle}<2590$ 才允许继续运行。摆杆已经偏离中心太远时，继续加大电机输出通常不能把它拉回，反而会让机构剧烈动作。

### 2.4 停止分支的清理

本工程在原教程的关 PWM 上，还加入了状态清理：

```c
} else {
    Motor_SetPWM(0);
    Location = 0;
    AnglePID.Target = CENTER_ANGLE;
    AnglePID.Error = AnglePID.ErrorInt = 0;
    LocationPID.Error = LocationPID.ErrorInt = 0;
}
```

这些语句各自有明确作用：`Location = 0` 把当前位置设为下次启动的零点；`AnglePID.Target = CENTER_ANGLE` 撤销外环上次的角度修正；两环的 `Error`、`ErrorInt` 清零，避免旧误差和旧积分进入下一次启动；`LocationPID.Target` 保留，重启后外环会朝这个目标运动。`Out` 没有清零，OLED 可能显示上次输出。

## 3 双环 PID 的代码实现

### 3.1 两环共用位置式 PID

[[09 PID结构体封装]] 中的 `pid_t` 和 `PID_Update()` 原样用于本工程。令本次误差为 $e[k]$，上次误差为 $e[k-1]$，积分累加量为 $I[k]=I[k-1]+e[k]$，程序计算的是

$$
u[k]=K_p e[k]+K_i I[k]+K_d\bigl(e[k]-e[k-1]\bigr).
$$

两路结构体保存各自的误差、积分、增益和限幅。`AnglePID.Out` 的范围是 $\pm100$，与 `Motor_SetPWM()` 的输入范围一致；`LocationPID.Out` 也是 $\pm100$，但它不是 PWM，而是 ADC 角度计数的目标修正量。

```c
pid_t AnglePID = {
  .Target = CENTER_ANGLE,
  .Kp = 0.3,
  .Ki = 0.01,
  .Kd = 0.4,
  .OutMax = 100,
  .OutMin = -100,
};

pid_t LocationPID = {
  .Target = 0,
  .Kp = 0.4,
  .Ki = 0,
  .Kd = 4,
  .OutMax = 100,
  .OutMin = -100,
};
```

### 3.2 每 1 ms 采样一次，编码器只读一次

定时回调在运行状态判断之前执行：

```c
Angle = Sensor_get();
Speed = Encoder_Get();
Location += Speed;
```

`Encoder_Get()` 读取 TIM3 的 `CNT`，随后把 `CNT` 清零，返回值是相邻两次调用之间的有符号计数增量。`Speed` 是“每 1 ms 的编码器增量”；`Location += Speed` 把增量累加成位置。`Angle`、`Location` 在中断写、主循环读；工程没有给它们加 `volatile`。

### 3.3 角度内环每 5 ms 更新并直接驱动电机

`count1` 每 1 ms 加一，到 5 时执行一次内环：写入实际角度 `Angle`，调用 `PID_Update(&AnglePID)`，再把 `AnglePID.Out` 送给电机。`Angle` 虽然每 1 ms 采样一次，内环只取每 5 ms 当时的最新值。

### 3.4 位置外环每 50 ms 修正一次角度目标

`count2` 到 50 时执行一次外环：写入 `LocationPID.Actual = Location`，调用 `PID_Update(&LocationPID)`，再用 `CENTER_ANGLE - LocationPID.Out` 更新角度目标。外环输出为零时，内环目标就是 2090；外环输出为 $+30$ 时，内环目标变为 2060；外环输出为 $-30$ 时，内环目标变为 2120。

### 3.5 固定参数与电位器调参不能同时覆盖

调参阶段，主循环用 RP1～RP3 分别写角度环的 $K_p,K_i,K_d$，映射为 `RP_GetValue(n)/4095.0`；位置环的前两项相同，$K_d$ 的量程扩大到 0～9。最终工程中这六行均已注释，结构体里的固定参数因而不会被主循环覆盖。重新调参时，只解除当前所调环路的三行注释。

### 3.6 OLED 与按键目标组成操作界面

OLED 左栏显示角度环的增益、目标、实际和输出，右栏显示位置环的对应量；右栏实际位置用全局 `Location`，停机清零后立即回到零点。右栏首行文字仍写着 `Angle`，是保留的标题字符串，数据来源按 `Tar/Act/Out` 辨认。

K2、K3 每次把目标位置改变 408 个计数，并在 $\pm4080$ 处夹住。一圈对应 408 计数，故一次按键对应目标正转或反转一圈，边界对应正反转各十圈。

### 3.7 回调顺序

完整回调见工程 `Core/Src/main.c`。所有状态共用前面的采样与越界判断；运行状态为真时执行两级分频，为假时执行停止清理。关键的两段是：

```c
if (RunState){
    count1++;
    if (count1 >= 5){
        count1 = 0;
        AnglePID.Actual = Angle;
        PID_Update(&AnglePID);
        Motor_SetPWM(AnglePID.Out);
    }
    count2++;
    if (count2 >= 50){
        count2 = 0;
        LocationPID.Actual = Location;
        PID_Update(&LocationPID);
        AnglePID.Target = CENTER_ANGLE - LocationPID.Out;
    }
} else {
    Motor_SetPWM(0);
    Location = 0;
    AnglePID.Target = CENTER_ANGLE;
    AnglePID.Error = AnglePID.ErrorInt = 0;
    LocationPID.Error = LocationPID.ErrorInt = 0;
}
```

## 4 从极性到参数的整定过程

### 4.1 先用已知正常程序划分硬件与软件

课程先运行资料中的综合测试程序，确认套件能倒立。正常程序能平衡而自己的不能，问题主要在自己的代码；正常程序也不能平衡，先查螺丝、插头、传感器和执行模块。初次搭建时，先把两环增益置零验证安全框架：扶正后 OLED 的 `Act` 显示中心附近读数；K1 切换 LED；把摆杆移出允许区间，LED 自动熄灭、PWM 归零。链路通过后再加入 PID 输出。

### 4.2 内环先判断“接不接得住”，再调反应和阻尼

角度环以 PD 为主、少量 I 为辅。调参时手动扶住摆杆，三个增益从零开始，按 K1 启动后先给较小的 $K_p$，再稍微放松摆杆，观察横杆运动方向。

在课程装置的方向定义下，摆杆向左倒时横杆向左移动，摆杆向右倒时横杆向右移动，电机是在“接住”摆杆，极性正确；若摆杆向左倒而横杆向右跑，就会进一步加重倾倒，此时继续增大增益只会让正反馈更剧烈。

极性正确后，课程的内环整定过程为：

1. $K_p=0.1$ 偏慢，0.2 改善，0.3 出现明显来回调节，0.4 抖动过大，暂取 0.3。
2. 在 $K_p=0.3$ 上加 $K_d$：0.1 效果不明显，0.2 仍需增大，0.3 有改善，0.4 较合适，取 0.4。P 决定纠偏力度，D 抑制冲过头。
3. 若摆杆仍缓慢倒向一边，先校准中心角度，再决定是否加积分；中心不准时，再大的 P、D 也不能把错误目标变成竖直位置。

复刻工程按自己的装配零位从 2048 开始尝试，最终取 2090。位置总向右跑就减小 `CENTER_ANGLE`，总向左跑就增大。

PD 调好后，中心附近的小误差可能只剩很小的比例输出，无法克服摩擦等因素。课程给角度环加入 $K_i=0.01$ 后，摆杆可以较长时间保持倒立。此时横杆位置仍可能漂移，因为位置环尚未接入，这不是角度环失效。

### 4.3 外环先纠正串级符号，再成对调整 P、D

位置环调参前把目标位置设为 0，并给较小的 $K_p$。课程最初写成

```c
AnglePID.Target = CENTER_ANGLE + LocationPID.Out;
```

手动让横杆左移时，位置环输出为负，内环目标随之减小；在该装置上，这一变化又让位置继续左移，形成正反馈。把加号改为减号后，同样的左移会让内环目标增大，控制作用转为把位置拉回，故最终代码为 `CENTER_ANGLE - LocationPID.Out`。

外环同样以 PD 为主。课程先取 $K_p=0.2$，位置摆动幅度逐渐增大；$K_d$ 加到 1 仍未压住，于是把 RP3 的 $K_d$ 量程从 0～1 扩到 0～9，$K_d\approx2$ 时摆动明显衰减。为加快回归，再把 $K_p$ 增到 0.4、$K_d$ 增到 4，最终超调不大。

### 4.4 中心偏差为什么会变成位置稳态误差

位置环不加 I 时，若设定中心角度与真正竖直角度不一致，位置环需要保留一个非零输出，才能让角度目标抵消这个偏差。设设定中心为 $\theta_0$，真实竖直角为 $\theta_v$，令 $\delta=\theta_0-\theta_v$。稳态时 D 项为零，若位置环只有 P，则

$$
u_p=K_p e_p,\qquad \theta^*=\theta_0-u_p.
$$

要保持真正竖直，需要 $\theta^*=\theta_v$，故 $u_p=\delta$，从而

$$
e_{p,\mathrm{ss}}=\frac{\delta}{K_p}.
$$

位置稳态误差的方向由中心偏差方向决定，大小还受 $K_p$ 影响。

源头处理是校准 `CENTER_ANGLE`；补偿处理可给位置环加少量 $K_i$，但较大位置扰动下积分会带来明显超调，因此还需要积分分离。复刻工程把中心角度校准为 2090，位置环保持 $K_i=0$，没有实现积分分离。

## 5 从当前工程完整复现

### 5.1 编译与下载

工程路径为 `E:\ProjectStm\PIDproject\15 倒立摆`，新增控制文件 `Core/Src/pid.c`、`Core/Src/sensor.c` 已登记到根 `CMakeLists.txt`

编译后生成 `build/Debug/PID.elf`，用 VS Code 的 STM32 扩展通过 ST-LINK 下载

### 5.2 上电后的操作与可观察结果

1. 将套件置于倒立摆状态并固定底板，把摆杆扶到接近竖直。OLED 左栏 `Act` 应显示 2090 附近的实时 ADC 值；重新装配后中心改变时要重新校准。
2. 按下并松开 K1，LED 点亮，角度环每 5 ms 输出 PWM，位置环每 50 ms 修正角度目标；轻给摆杆或横杆一个扰动，横杆应先接住摆杆，再由位置环把位置拉回。
3. OLED 左栏 `Tar` 随外环变化，右栏 `Tar/Act/Out` 是位置环数据。K2、K3 每次把右栏目标改变 408，横杆在双环控制下正转或反转一圈；目标夹在 $\pm4080$，这个边界是软件值，先确认机械行程够走。
4. 再次按 K1，LED 熄灭，PWM 归零，`Location` 清零，角度目标恢复 2090。若摆杆进入 $[1590,2590]$ 之外，程序也会自动执行同一停止分支。停止后右栏 `Tar` 保留，下次启动会从清零后的 `Location` 向它运动；目标离当前位置很远时，重启第一拍外环 D 项可能顶到限幅，平稳重启先把目标调回 0。

闭环链路是：角度与编码器输入 → 1 ms 采样和状态管理 → 5 ms 角度 PID、50 ms 位置 PID → PWM 与角度目标输出 → OLED、LED 和运动反馈。当前仍需手动扶摆启动；自动起摆见 [[11 倒立摆自动起摆]]。
