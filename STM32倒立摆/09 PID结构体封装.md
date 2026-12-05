# 09 PID结构体封装

上一篇：[[08 双环PID闭环控制]] ｜ 下一篇：[[10 倒立摆双环PID控制实验]]

## 学习目标

- 说明 12 号工程里哪些代码重复，封装后哪些东西变了、哪些没变。
- 设计 `pid_t` 的成员，解释 `OutMax`、`OutMin` 为什么放进结构体。
- 用指针参数实现 `PID_Update()`，分清函数内外的职责。
- 把 12 号工程改造成 13 号工程，保持原有的双环控制行为。
- 用同一个函数扩展更多环路，并识别初始化与共享数据的边界。

## 1 封装解决什么问题

12 号工程里，内环和外环各写了一遍 PID：误差传递、积分判断、三项相加、输出限幅，两段代码的结构逐行相同，只有变量前缀和限幅数值不同。双环还能接受，再加一个角度环或第三路 PID，就要复制第三份、第四份；变量名越写越长，改公式时容易漏掉其中一份。

13 号工程做两件事：

- 用结构体把一组 PID 变量打包，一个 `pid_t` 实例就是一路 PID；
- 用函数把 PID 的计算逻辑封装，内环和外环调用同一个 `PID_Update()`，传入不同的结构体地址。

封装改变的是代码组织，不是控制算法。13 号工程仍然是位置式 PID，仍然是 40 ms 周期，仍然先内环后外环；`PID_Update()` 算出的公式和 12 号工程展开写的公式完全一样。

职责要分清：

| 位置             | 职责                                                                       |
| -------------- | ------------------------------------------------------------------------ |
| 主循环            | 读电位器，写 `Outer.Target`、`Outer.Kp` 等参数；刷新 OLED 和串口                         |
| 定时中断           | 读编码器，写 `Inner.Actual`、`Outer.Actual`；调用 `PID_Update()`；把 `Out` 送给执行器或下一层 |
| `PID_Update()` | 误差传递、积分累加、PID 公式、输出限幅                                                    |
| 驱动层            | `Encoder_Get()` 取增量，`Motor_SetPWM()` 输出 PWM                              |

`PID_Update()`只认结构体里的 `Target`、`Actual`、增益和限幅，算完把结果写回 `Out`

## 2 结构体与接口

### 2.1 pid_t 的成员

13 号工程新建 `pid.c` 和 `pid.h`。头文件里定义结构体类型和函数声明：

```c
#ifndef __PID_H__
#define __PID_H__

typedef struct
{
    float Target;
    float Actual;
    float Out;
    float Kp;
    float Ki;
    float Kd;
    float Error;
    float Error1;
    float ErrorInt;
    float OutMax;
    float OutMin;
} pid_t;

void PID_Update(pid_t *pid);

#endif
```

成员分成四组：

| 成员 | 作用 |
| --- | --- |
| `Target`、`Actual` | 本环的目标值和实际值，由调用者在函数外写入 |
| `Out` | 本环的输出，由 `PID_Update()` 刷新 |
| `Kp`、`Ki`、`Kd` | 三个增益 |
| `Error`、`Error1`、`ErrorInt` | 本次误差、上次误差、误差积分 |
| `OutMax`、`OutMin` | 本环的输出上下限 |

![pid_t 结构体与调用关系](image/pid-struct-layout.svg)

图中左侧是一个 `pid_t` 实例的成员分组，右侧是中断与 `PID_Update()` 的调用关系：中断写 `Actual`，函数读写误差状态和 `Out`，中断再把 `Out` 送给执行器或下一层。限幅和增益随实例走，同一个函数才能服务不同环路。

`OutMax`、`OutMin` 放进结构体，而不是写死在函数里，原因很直接：每路 PID 带自己的上下限，函数才能通用。

限幅放在结构体里还带来一个用法：运行时可以改。比如把 `Outer.OutMax` 改成 50、`Outer.OutMin` 改成 −10，正转最大速度 50、反转最大速度 10

这个版本的结构体只覆盖 12 号工程用的标准位置式 PID，没有微分先行、不完全微分、积分分离这些改进字段。13 号工程的功能和 12 号完全相同。

### 2.2 PID_Update 的实现

`pid.c` 里只有一个函数：

```c
#include "pid.h"

void PID_Update(pid_t *pid){
    pid->Error1 = pid->Error;
    pid->Error = pid->Target - pid->Actual;
    if(pid->Ki != 0){
            pid->ErrorInt += pid->Error;
    } else {
        pid->ErrorInt = 0;
    }

    pid->Out = pid->Kp * pid->Error + pid->Ki * pid->ErrorInt + pid->Kd * (pid->Error - pid->Error1);

    if(pid->Out > pid->OutMax){
        pid->Out = pid->OutMax;
    } else if(pid->Out < pid->OutMin){
        pid->Out = pid->OutMin;
    }
}
```

执行顺序和 12 号工程展开的代码一一对应：

1. `Error1 = Error` 把上一轮的本次误差转存为 `Error1`，再计算本轮误差。顺序反了，D 项永远拿不到上一次的值。
2. `Error = Target - Actual` 用当前目标减当前实际。
3. `Ki != 0` 时累加积分；`Ki == 0` 时把积分清零，防止调参时从零切到非零，历史积分突然释放。
4. 三项相加得到全量输出。这是位置式 PID，不是增量式。
5. 用本结构体的 `OutMax`、`OutMin` 限幅。

参数写成 `pid_t *pid`，调用时必须传地址。

`PID_Update()`只负责计算，实际值的读取和输出的使用都在函数外：


```c
Inner.Actual = Speed;
PID_Update(&Inner);
Motor_SetPWM(Inner.Out);
```

## 3 改造主程序

### 3.1 结构体实例与初值

12 号工程的两组变量在 13 号里变成两个结构体实例：

```c
pid_t Inner = {
  .Kp = 0.3,
  .Ki = 0.3,
  .OutMax = 100,
  .OutMin = -100,
};

pid_t Outer = {
  .Kp = 0.3,
  .Kd = 0.4,
  .OutMax = 150,
  .OutMin = -150,
};
```

只给列出的成员赋值，其余自动清零；`Inner` 对应内环 `0.3/0.3/0`，`Outer` 对应外环 `0.3/0/0.4`。这两个结构体是文件作用域的全局变量

`Outer` 的初值有一个实际陷阱：主循环仍然用三个电位器写 `Outer.Kp`、`Outer.Ki`、`Outer.Kd`，所以 `.Kp=0.3` 和 `.Kd=0.4` 只在进入主循环前有效，之后每个循环都被电位器读数覆盖。要让结构体里的固定参数真正生效，必须把写这三个成员的三行代码注释掉；课程在调参完成后就是这么做的。

### 3.2 主循环

主循环的角色和 12 号相同，只是成员访问变了：

```c
Outer.Kp = RP_GetValue(1) / 4095.0 *2;
Outer.Ki = RP_GetValue(2) / 4095.0 * 2;
Outer.Kd = RP_GetValue(3) / 4095.0 * 2;

Outer.Target = RP_GetValue(4) / 4095.0 * 816-408;

OLED_Printf(64, 16, OLED_8X16, "Tar:%+04.0f", Outer.Target);
OLED_Printf(64, 32, OLED_8X16, "Act:%+04.0f", Outer.Actual);
OLED_Printf(64, 48, OLED_8X16, "Out:%+04.0f",Outer.Out);

Serial_Printf("%f,%f,%f\r\n",Outer.Target,Outer.Actual,Outer.Out);
```

OLED 和串口仍然只显示外环的目标、实际和输出。`%f` 仍依赖根 `CMakeLists.txt` 里的 `-u _printf_float`。

三个增益电位器仍在时，把 RP1～RP3 拧到零，外环输出为零，内环目标为零；内环仍然在维持零速度，用手拧转盘会有阻力。这个现象和 12 号相同，说明封装没有改变双环的运行方式。

### 3.3 中断

中断里的代码从两段展开的 PID 变成两次函数调用：

```c
void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim)
{
	if (htim->Instance == TIM1)
	{
      Key_Tick();
      static uint16_t Count1,Count2;
		  Count1 ++;
		if (Count1 >= 40)
		{
			Count1 = 0;
			Speed = Encoder_Get();
      Location += Speed;

      Inner.Actual = Speed;

      PID_Update(&Inner);

      Motor_SetPWM(Inner.Out);
    }
      Count2 ++;
		if (Count2 >= 40)
		{
			Count2 = 0;

      Outer.Actual = Location;
      PID_Update(&Outer);

      Inner.Target = Outer.Out;
    }
  }
}
```

逐句对应 12 号的内环和外环：

- `Speed = Encoder_Get(); Location += Speed;` 仍然只读一次编码器，速度和位置各得一份。
- `Inner.Actual = Speed;` 写入内环实际值，`PID_Update(&Inner)` 刷新 `Inner.Out`，再送 `Motor_SetPWM()`。
- `Outer.Actual = Location;` 写入外环实际值，`PID_Update(&Outer)` 刷新 `Outer.Out`，最后赋给 `Inner.Target`。

每路结构体保存自己的 `Error`、`Error1`、`ErrorInt`。调用 `PID_Update(&Inner)` 只动 `Inner` 的误差状态，调用 `PID_Update(&Outer)` 只动 `Outer` 的误差状态

## 4 封装后的能力与边界

### 4.1 运行时改限幅

课程在 13 号工程里演示了动态改限幅：

```c
Outer.OutMax = 50;
Outer.OutMin = -10;
```

正转目标速度上限 50，反转目标速度上限 10

### 4.2 移植与竞争边界

`pid.c` 只包含 `pid.h`，不依赖 HAL；把这两个文件复制到别的工程，写好 `Actual`、`Target` 和限幅，调用 `PID_Update()`，就得到一路位置式 PID。