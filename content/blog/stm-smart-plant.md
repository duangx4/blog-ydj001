---
title: "新生杯电赛：从零搭一台 STM32 智能盆栽管家"
date: 2026-09-24
draft: false
tags: ["STM32", "嵌入式", "电子设计大赛", "硬件", "实战经验"]
categories: ["个人项目"]
---

> 一块洞洞板，一颗 STM32F103C8T6，外加一个 0.96 寸 OLED。

折腾这么多东西，本质上就是为了把“浇水”这点小事，搞成一套能自证的闭环系统。

## 一、缘起：新生杯 A 题

大一上学期参加了学院的新生杯电赛。当时选了 A 题「智能盆栽管家」，要求列得很具体：

| 模块 | 要求 |
|---|---|
| 基础① | 实时采集土壤湿度 + 环境光照，在显示屏上分区/分页显示 |
| 基础② | 三个独立按键：切换自动/手动、手动开关补光灯、手动开关水泵；湿度低于安全阈值时**声光报警** |
| 基础③ | 自动模式下：光照低于 $L_{min}$ 开补光灯、高于 $L_{max}$ 关；湿度低于阈值自动开泵浇水 3 秒 |
| 发挥① | 每 10s 记录一组数据，按键分页查看过去 1 分钟趋势 |
| 发挥② | 接入小型太阳能板 + 电源管理电路，实现充电与切换供电 |

就我和队友两个人。从画原理图一直干到写固件，整套系统全做完了，最后拿了个**优胜奖**。

这篇不想写成那种论文式的流水账。只记真正做出来的硬件和功能、代码里真实跑着的逻辑，还有回头看时才发现的那些当时根本没意识到的问题。

## 二、系统方案

### 选型：为什么是 STM32

题目虽然允许用 51，但 51 的资源根本撑不住我们要的功能。多路 ADC 采样、I2C 驱动 OLED、PWM 调光、历史数据缓冲，再加上分页界面，全都要同时跑。STM32F103C8T6 算是这类题的标准答案了：Cortex-M3、72MHz、64KB Flash / 20KB RAM，外设够用，价格够低，网上的资料也够多。

顺便记一条赛题规则：用现成核心板会直接扣设计报告里「电路设计」的 3 分。没办法，最小系统、电源、驱动这几块只能全自己画原理图打板。

### 整体框图

{{< figure src="block-diagram.png" alt="系统整体框图" caption="系统整体框图：感知 → 主控 → 执行 + 显示" >}}

### 电源：太阳能 + 双 18650 切换

发挥部分第②项要求的电源管理，我们做的是双电池切换，没搞简单的二极管并联。

5V 太阳能板接充电管理芯片给 18650 电池充。光照充足的时候，电池 A 充电、电池 B 供电；光照不足就切到电池 A 供电。这里做了限制：电池 A 在供电期间不允许充电，避免边充边放。

切换逻辑是用运放把光照采样值和 3.3V 基准比较，输出去驱动 PMOS / NMOS 完成通路切换。最后统一经 LDO 稳压到 3.3V 给整个系统。

{{< figure src="power-switch.png" alt="电源切换原理图" caption="电源切换：运放比较 + PMOS/NMOS 双路互锁" >}}

{{< figure src="ldo.png" alt="LDO 降压电路" caption="LDO 降压：5V → 3.3V，输出并联 22µF + 0.1µF 滤波" >}}

### 感知与执行

接线分这几路：

土壤湿度走湿敏电阻与固定电阻分压，接 PA3（ADC1_IN3）；环境光照是光敏电阻和 10K 分压，进 PA4（ADC1_IN4）。

补光灯由 PB10 输出 PWM（TIM2_CH3，部分重映射 2），串一个 15K 限流电阻进 NMOS，靠占空比调亮度。微型水泵接 PB12 推 NMOS，纯开关控制。报警就是 PA5 挂一个红色 LED。

{{< figure src="sensor.png" alt="传感器电路" caption="湿敏 / 光敏分压采样电路" >}}

{{< figure src="driver.png" alt="驱动电路" caption="补光灯 PWM 调光 + 水泵开关，均由 NMOS 驱动" >}}

### 人机交互

屏幕用 0.96 寸 OLED（SSD1306 12864），I2C 接 PB6/PB7，地址 `0x78`。

四个独立按键的分配：

| 按键 | 引脚 | 功能 |
|---|---|---|
| KEY_MODE | PA8 | 自动 / 手动切换 |
| KEY_LIGHT | PB13 | 手动开关补光灯 |
| KEY_PUMP | PB14 | 手动开关水泵（最终改由 PA9 承担） |
| KEY_RECORD | PB15 | 查看历史数据 / 翻页 |

{{< figure src="board-min-system.png" alt="STM32 最小系统" caption="STM32F103C8T6 最小系统：8MHz 晶振、复位、SWD、去耦电容" >}}

{{< figure src="flow-key.jpeg" alt="按键功能流程图" caption="按键功能总流程图" >}}

## 三、固件设计

### 主循环：一切以 2 秒为节拍

没上 RTOS，就一个裸的 `while(1)` 带着定时触发跑：

```c
while (1)
{
  KEY_Value key = Key_Scan();               // 按键扫描（阻塞式，带防抖）

  uint8_t pa9_now = HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_9);
  if (pa9_last == 1 && pa9_now == 0) {      // 下降沿 → 手动浇水
    if (work_mode == MODE_MANUAL) { /* 动画 + 开泵 3s */ }
  }
  pa9_last = pa9_now;

  switch (key) { /* 模式切换 / 历史页 / 手动补光 */ }

  if (HAL_GetTick() - oled_refresh_tick >= 2000) {  // 2 秒一次
    oled_refresh_tick = HAL_GetTick();
    OLED_Show();   // 采集 + 显示 + 存历史
    Auto_Run();    // 自动控制
  }

  HAL_Delay(30);
}
```

卡死在 2 秒是有原因的：一次完整的传感器采集本身就慢，主循环狂刷根本没意义，而且对盆栽这种慢变量来说，两秒一拍完全够了。

### ADC：20 次平均换稳定性

土壤和光照变确实慢，但架不住单次读出来的裸数据直蹦。我的办法是同一个通道连抓 20 次算均值，采样时间直接拉满到 239.5 个周期：

```c
uint32_t Get_ADC(uint32_t ch)
{
  uint32_t sum = 0;
  for (uint8_t i = 0; i < SAMPLE_NUM; i++)   // SAMPLE_NUM = 20
  {
    sConfig.Channel = ch;
    sConfig.SamplingTime = ADC_SAMPLETIME_239CYCLES_5;
    HAL_ADC_ConfigChannel(&hadc1, &sConfig);
    HAL_ADC_Start(&hadc1);
    HAL_ADC_PollForConversion(&hadc1, 50);
    sum += HAL_ADC_GetValue(&hadc1);
    HAL_ADC_Stop(&hadc1);
    HAL_Delay(5);
  }
  return sum / SAMPLE_NUM;
}
```

### 把 ADC 值翻译成人能看懂的数

拿出来的原始 ADC 也就是个 0~4095 的数字，得换算成百分比。这两个传感器的变化方向是反着的，写的时候脑子很容易转不过弯：

- 土壤越湿，湿敏电阻越小，分压越小，ADC 越小，但湿度百分比要越高。
- 光照越强，光敏电阻越小，分压越小，ADC 越小，光照百分比也是越高（代码里写的是 `100 - adc*100/4095`）。

```c
#define DRY_ADC   3300   // 土壤干燥时的 ADC 值
#define WET_ADC   1300   // 土壤湿润时的 ADC 值

uint8_t Get_Humi(void)
{
  uint32_t adc = Get_ADC(ADC_CHANNEL_3);
  if (adc >= DRY_ADC) return 0;     // 极干
  if (adc <= WET_ADC) return 100;   // 极湿
  return (uint8_t)((DRY_ADC - adc) * 100UL / (DRY_ADC - WET_ADC));
}
```

代码里的 `3300` 和 `1300` 不是抄的，也不是拿公式算出来的。就是拿干土和湿土分别插一遍记下来的数字——传感器标定只能信实测，看手册屁用没有。

### 自动控制：阈值 + 线性调光

```c
#define HUMI_WATER  30    // 低于 30% 自动浇水
#define LIGHT_LOW   60    // 低于 60% 自动补光

void Auto_Run(void)
{
  if (work_mode != MODE_AUTO) return;

  if (humi < HUMI_WATER) {                     // 自动浇水 2 秒
    HAL_GPIO_WritePin(GPIOB, GPIO_PIN_12, GPIO_PIN_SET);
    HAL_Delay(2000);
    HAL_GPIO_WritePin(GPIOB, GPIO_PIN_12, GPIO_PIN_RESET);
  }

  if (light < LIGHT_LOW) {                     // 光照不足 → PWM 补光
    uint16_t pwm_val = (LIGHT_LOW - light) * 900 / LIGHT_LOW;
    if (pwm_val > 999) pwm_val = 999;
    __HAL_TIM_SET_COMPARE(&htim2, TIM_CHANNEL_3, pwm_val);
  } else {
    __HAL_TIM_SET_COMPARE(&htim2, TIM_CHANNEL_3, 0);
  }
}
```

补光没做成非开即关的硬切，而是缺多少补多少：光照 0% 时占空比拉满到 90%，快接近 60% 时就慢慢灭掉。

定时器配置：TIM2 预分频 71、自动重装 999，在 72MHz 主频下算出来正好是 1kHz 的 PWM 调光频率，人眼看不出闪烁。

### 历史数据：10 秒一条的环形缓冲

发挥部分要求记录 1 分钟趋势，没搞什么花哨的，直接开个 6 槽位的环形缓冲区：10 秒塞一条进去，写满了就覆盖最老的。

```c
#define RECORD_INTERVAL  10000   // 10 秒一条
#define MAX_RECORDS      6       // 6 条 = 1 分钟

typedef struct { uint8_t humidity; uint8_t light; } DataRecord;
DataRecord record_buffer[MAX_RECORDS];
```

OLED 那点地方一屏放不下，改成每页打 3 条，两页刚好翻完。刚开机里面没东西，屏幕会规规矩矩显示 `NO data / wait plz`。宁可多打几个字符提示一下，也别留个大白屏，省得看着像板子挂了。

{{< figure src="flow-history.jpeg" alt="历史数据显示流程图" caption="历史数据：分页查看流程图" >}}

### 交互细节：让机器「有话可说」

写这一块纯粹是答辩时能捞分，虽然写的时候最容易被当成细枝末节跳过去。

手动浇水的时候搞了个动画，水滴其实就是拿句号一帧一帧往下挪：

```c
void Watering_Animation(void)
{
  for (uint8_t y = 1; y <= 4; y++) {
    OLED_Clear();
    OLED_ShowString(5, y, ".");                  // 水滴下落
    OLED_ShowString(0, 5, "watering........");
    HAL_Delay(300);
  }
  OLED_Clear();
}
```

{{< figure src="flow-water.jpeg" alt="手动浇水流程图" caption="手动浇水（PA9 下降沿触发）流程图" >}}

开机先印几行字：`Smart Plant / System Ready / f8fq 4.0`，死等 1.5 秒，给屏幕一点醒过来的时间。

还有报警那块。湿度一旦掉到 20% 以下，屏幕直接蹦出 `!!! DRY !!!`，PA5 接的红灯跟着亮起来；指标正常的时候，屏幕就安安静静挂着 `NORMAL`。

{{< figure src="flow-main.jpeg" alt="主程序流程图" caption="主程序流程图" >}}

{{< figure src="flow-auto.jpeg" alt="自动模式流程图" caption="自动模式：浇水与补光决策流程" >}}

## 四、实物与实测

装完后的整机：

{{< figure src="photo-overall.jpeg" alt="作品整体图" caption="作品整体：太阳能板、双 18650、主控板、水泵、传感器" >}}

{{< figure src="photo-detail.png" alt="作品局部" caption="局部：补光灯点亮状态与水泵" >}}

屏幕显示这块，实时界面抓到了湿度归零触发报警的画面：

{{< figure src="oled-realtime.png" alt="OLED 实时界面" caption="实时界面：Humi 0% / Light 93% / !!! DRY !!!" >}}

切到历史界面，存了正常土壤湿度下的 3 条记录：

{{< figure src="oled-history.png" alt="OLED 历史界面" caption="历史界面：Humi 67/60/59%，Light 91/92/91%" >}}

上电实测了一圈，湿度响应、光照响应、自动浇水、PWM 调光、报警 LED，还有历史分页都正常工作。连续运行下来系统挺稳，没出什么幺蛾子。

## 五、回头看：三个当时没意识到的问题

写这篇的时候把固件重读了一遍，有几处当时完全没当回事，现在看特别扎眼：

### 1. 阻塞式延时把整个系统卡住了

`Get_ADC()` 里 20 次采样各带一个 `HAL_Delay(5)`，采一次湿度就得耗掉至少 100ms；`OLED_Show()` 还要连着采两次（湿度+光照），直接吃掉 200ms。自动浇水更绝，一个 `HAL_Delay(2000)` 扔进去，主循环当场冻住 2 秒。水在浇，按键在那 2 秒里完全没响应。现在看肯定得用状态机加时间戳，把「浇水 2 秒」拆成「开泵 → 记录时刻 → 到点关泵」，主循环一刻不停地跑。

### 2. 赛题要求的「声光报警」只落地了一半

赛题原文明明写着「蜂鸣器鸣响、红色 LED 闪烁」。去翻最终固件，查来查去就只有 PA5 红色 LED 常亮——既没有蜂鸣器驱动，也没写闪烁逻辑。15 分的基础项，漏掉的全是可量化的分。验收清单确实得对着题目逐条打勾。

### 3. 自动浇水固定 2 秒，和题目写的 3 秒对不上

赛题写的是「自动开启水泵 3 秒」，我 `Auto_Run()` 里敲的却是 `HAL_Delay(2000)`；最逗的是手动浇水那边反而是 3 秒。同一件事跑出两个参数，就是典型的没对齐。

## 六、小结

回过头看，这东西技术含量确实没多高。分压采样、阈值判断、PWM 调光，全都是课本上现成的。但从画原理图、打板、焊洞洞板一路搞到固件跑通，自己把整条链路死磕一遍，收获真比抄十个例程大得多。

踩完坑才算长了记性：传感器标定必须实测，数据手册里根本找不到能直接用的阈值。碰上这种慢变量系统，稳定远比跑得快重要——1 秒刷新一次只会让数字狂跳，老老实实做 20 次平均换来的平滑曲线比啥都管用。再就是交互细节真的很赚“演示分”，水滴动画、无数据提示、开机画面，做起来成本极低，但现场观感差得不是一点半点。最后是验收，一定得拿着赛题逐条打勾，千万别拿“我做了个更酷的”去顶“题目要的那个”。

最后拿了个优胜奖，成绩不算亮眼，但它好歹是我第一套完整闭环的嵌入式系统：有输入（传感器）、有决策（阈值+状态机）、有输出（水泵/灯/屏）、有记忆（历史数据）。后面的路，算全从这块板子开始了。

{{< figure src="award-cert.jpg" alt="新生杯电子设计竞赛获奖证书" caption="2026 年新生杯电子设计竞赛 · 获奖证书" >}}

---

**参考资料**

- STMicroelectronics. *STM32F103C8T6 Datasheet*. 2016.
- 王田苗. 《嵌入式系统设计与实践》. 电子工业出版社, 2020.
- 吴金戌. 《传感器原理及工程应用》. 西安电子科技大学出版社, 2018.
