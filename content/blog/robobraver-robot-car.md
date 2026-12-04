---
title: "17 个固件目录、一台装反的电机：校内工程挑战赛电控复盘"
date: 2026-11-27T09:20:00+08:00
draft: false
tags: ["STM32", "嵌入式", "竞赛", "硬件", "实战经验", "电机控制"]
categories: ["个人项目"]
description: "2025 年 12 月，六个人的队、一辆不到 30 厘米的小车，我负责电控。19 天、17 个固件目录、15 份不同的代码，最后打了三轮，第三轮因为一台装反的备用电机一个球都没扫上去。这篇把迭代、参数、配置和失败都摊开。"
---

2025 年 12 月 20 日，校内工程挑战赛，在践行楼 204。

队里总共六个人，车是初始尺寸不到 30 厘米的一小台。我分到的活：让它动起来、能按线跑、再把弹丸扫进筐里。

最后成绩止步八强。没有奖状，就赛后群里留了条记录。前后打了三轮比赛，第三轮上去还不到一分钟就直接离场了。死因真不是代码，是我们换备用电机时给装反了。

这篇就记三件事：固件怎么从第一版折腾到参赛版，哪些参数是拿命试出来的，以及到底哪里没做好。

## 先说结论

| 项 | 数 |
|---|---|
| 备战跨度 | 2025-12-01 16:17 → 2025-12-20 15:48，19 天 |
| 固件目录 | **17 个**（其中 2 个是重复版本与备份点，**真正不同的代码 15 份**） |
| 最长一版 | `car2.5 增加运动速度挡位`，1001 行 |
| 参赛版 | `car2.4 - 双电机+舵机`，866 行 |
| 架构 | STM32F103C8T6 + HAL 库 + Keil MDK + CubeMX |
| 执行机构 | 四轮差速底盘、双 TT 减速电机扫弹、舵机、四路灰度、USART1 蓝牙 |
| 结果 | 八强，无奖状佐证 |

按对我自己管不管用，排三条教训：

不是代码推倒，是车推倒了。麦轮阶段前前后后跑了 5 版，其实只有前两版真的写了逆解。最后推倒它不是因为代码跑不通，纯粹是时间不够把麦轮调出来，硬件一换，代码只能老老实实从空工程重建。

巡线的修正量不能给太小。微调那一侧我是从 150（直行 200 减 50）一路提到 190 车才跑得住。手软把修正量给小了，车一旦偏出去根本拉不回来，直接出线。

赛前没写的那行互锁，和赛前装反的那台电机，完全是一类错误。都是在指望人肉操作别犯傻，而不是在系统层面把犯错的口子堵死。

## 一、这是个什么比赛

比赛分两段，时间卡得死死的。后面所有技术取舍，全看这两段的时间账怎么算。

| 项目 | 内容 |
|---|---|
| 赛制 | 淘汰赛，抽签分组，5–6 人一队 |
| 自动阶段 | **45 秒**，可选自动巡线，要过直角弯停进预备区 |
| 手动阶段 | **4 分钟**，手动操控收弹丸 |
| 出弯硬线 | 手动阶段 **1 分钟内必须出弯**，否则拿 80% 负增益 |
| 计分 | 小弹丸 1 分、大弹丸 10 分；倒入容器内的 **×2**，掉出车筐不计 |
| 复位代价 | 小车异常复位到启动区，**扣 2 分** |
| 尺寸 | 初始 ≤300³ mm，变形后 ≤400³ mm，轮径 ≤100 mm |

规则里有两条直接把电控给绑死了。

一条是底盘电机指定用 TT 电机或者 TT 金属电机，减速比只能在 1:48 和 1:90 里面挑，检录时还得给裁判看商品参数截图。不是你想跑多快就能跑多快，物理上限就摆在那里。

另一条，自动巡线的时候扫弹机构不能开。这条后来成了全文最尴尬的一笔，后面第七节再说。

更难受的不是卡时间，而是这比赛里电控根本没有独立的增益项。结构和电路组每个动作都能拿百分比加分——图纸相似度、自研最小系统，还有 PCB 现画、手焊、上车这些，一层层往上叠；轮到电控，就剩一条“让小车按规则跑起来”的及格线。车要是动不了，前面别人拿的所有加分直接归零。

## 二、为什么最后是普通四轮，不是麦轮

最初在白板上争的是“要速度还是要稳定”。定下四轮差速 + C8T6 + 四路灰度之后，轮子上纠结了很久：麦轮能横移，理论上在中心资源区更灵活。

我们真做了，但只做了一半就停了。`CAR1.0` 和 `car1.0re` 两个版本里是完整的麦轮逆解：双轴摇杆两路 ADC、四路独立 PWM、按四个轮子分解速度。到了 `CAR1.1_NOM`，代码里就找不到麦轮逆解了，改成了前后轮分组 PWM，只把左右两侧当两组来控。再往后三版也全是这个结构。

麦轮不是被“越改越烂”改死的，是物理上直接被换掉了：

| | `car1.3`（12-02 23:20，麦轮车最后一版） | `car2.0`（12-06 15:14，重启第一版） |
|---|---|---|
| ADC | 两路（PA0 / PA1，双轴摇杆） | **零** |
| PWM | TIM1 四通道 CH1–CH4 | TIM2 **两**通道 |
| 串口 | 无 | USART1（PA9 / PA10，蓝牙） |
| 方向线 | 8 条（其中 PB0 被 CubeMX 误配成输入） | 4 条 |
| main.c | 331 行 | **180 行，`while(1)` 里一行代码都没有** |

外设从“四个电机 + 摇杆”变成“两个电机 + 蓝牙”，底盘直接换了。四个麦轮电机变成两个 TT 电机，摇杆换成了手机蓝牙。

时间更明显：`car1.3` 停在 12-02 23:20，`car2.0` 出现是在 12-06 15:14。中间隔了三天零十六小时，一个版本都没有，那段时间根本没在写代码，全在换硬件和等件。

没时间把麦轮调出来，就换了一辆更简单的车。代码只能跟着车推倒重来，`car2.0` 就是那时候新建的 CubeMX 空工程，只初始化了三个外设，主循环里还是空的。

后来 `car2.1`（12-11）把四轮独立控制和蓝牙控车补了回来，工程配置里也把 PB12–PB15 配成了输入，但这版 `main.c` 里依然没有一行读灰度的代码。真正的循迹闭环，一直拖到 `car2.1test`（12-14 11:12）才写进去。

从 12-02 到 12-14 这十二天，车在代码层面其实根本看不见黑线，纯手操。

## 三、15 份代码是怎么长出来的

归档里塞了 17 个目录，但真把它们全摊开对一遍，口径得改一下。比对过就会发现，`CAR1.1_NOM` 和 `CAR1.2_NOM` 里面的 `main.c` md5 完全一致（那天纯粹只动了工程配置，一行代码都没改）；另一个 `无麦仑成品BKUP` 和 `car2.1` 也分毫不差，就是个纯备份点。掐掉这两个水分，实际上是 **17 个目录、15 份不同的代码**。

| 时间 | 版本 | 行数 | 新增外设 | 这一版干了什么 |
|---|---|---|---|---|
| 12-01 16:17 | `CAR1.0` | 421 | ADC1 + TIM2 | 麦轮解算起点 |
| 12-01 16:53 | `car1.0re` | 339 | 同上 | 同一天精简重做 |
| 12-02 17:18 | `CAR1.1_NOM` | 331 | TIM1 四通道 | 前/后轮分组 PWM |
| 12-02 17:42 | `CAR1.2_NOM` | 331 | — | 代码未改，与 1.1 完全相同 |
| 12-02 23:20 | `car1.3` | 331 | 同上 | 麦轮路线末版 |
| 12-06 15:14 | `car2.0` | 180 | TIM2 + USART1 | **空工程，换底盘** |
| 12-11 09:17 | `car2.1` | 352 | +TIM3 +四路灰度 | 四轮控制成型，PB12–15 配成输入（未读） |
| 12-11 09:17 | `无麦仑成品BKUP` | 352 | 同上 | car2.1 原样备份 |
| 12-14 11:12 | `car2.1test` | 535 | — | **首次灰度循迹闭环** |
| 12-14 16:06 | `car2.2滚筒单电机` | 615 | — | 扫弹滚筒上车 |
| 12-15 15:52 | `car2.3` | 551 | — | 简化成直行/转向三支 |
| 12-18 07:33 | `car2.5 速度挡位` | 1001 | **+TIM4（舵机）** | 三挡速度 |
| 12-18 15:40 | `car2.4 寻路优化` | 825 | 同上 | 同日另一条分支 |
| 12-19 11:33 | `car2.4_now` | 937 | 同上 | 功能叠加期 |
| 12-19 12:40 | `car2.4 就差舵机` | 960 | 同上 | 行数峰值，中间态 |
| 12-19 15:44 | `car2.4 副本` | 796 | 同上 | 合并前快照 |
| 12-20 15:48 | **`car2.4 双电机+舵机`** | **866** | 同上 | 参赛版 |

看这堆名字很容易踩坑：目录编号根本不等于时间先后。比如 12-18 大清早折腾出来的 `car2.5`（1001 行），其实只是个测“多挡速度”的功能分支；而当天下午开出来的 `car2.4 - 寻路逻辑优化`（825 行），是平行的另一条线。这两路改动直到后面才慢慢并进 `car2.4` 系列。代码行数也挺戏剧性的，峰值并不在最后的参赛版，而是功能疯狂往上堆砌时的中间态——也就是 960 行的 `car2.4 - 就差舵机，循迹`，后面删删减减，最终版反倒瘦身成了 866 行。

整个过程大体能划出四个阶段：**麦轮阶段**（5 版，2 天）→ **架构重启**（2 版，5 天）→ **循迹闭环 + 扫弹**（3 版，4 天）→ **冲刺**（6 版，2 天）。把这些加起来正好是 16 个目录，剩下的 `无麦仑成品BKUP` 单纯是个备份点，不计入任何阶段。

{{< archify src="/archify/fw-timeline.html" wide="1" caption="19 天里固件走的三段路（图里把架构重启和循迹闭环并成了「换车后主线」，正文按四个阶段讲）：麦轮两天被换掉，换车后用九天把四轮控制和循迹补回来，最后两天并分支、瘦身定稿。" >}}

## 四、循迹：把"修正量"调小是个陷阱

硬件是四路灰度，PB12–PB15 从左到右依次是 L1 / L2 / R1 / R2，低电平 = 压到黑线。

判线在最终参赛版里写了六个分支。其实中间断过一次：12-14 的快照里本来就已经分了六级转向，到了 `car2.3` 又被缩减成了直行/转向三分支，直到最后参赛版才重新加回来，顺手提了速。下表左边是 12-14 的快照，右边是参赛版：

| 触发条件 | 行为 | 12-14 快照 | 参赛版 |
|---|---|---|---|
| L2 + R1（双中间） | 直行 | 200 | 200 |
| 仅 L2 / 仅 R1 | 单侧微调 | **150**（直行 200 − 50） | **190**（直接给） |
| L1 + L2 / R2 + R1 | 中幅转向 | **120** | **170** |
| 仅 L1 / 仅 R2 | 90° 硬转弯（原地差速 + 延时 300 ms） | 180 | 180 |
| 四路全无 | 停止 | 0 | 0 |
| — | 寻线重试 | — | 150，最多 2 次 |

{{< archify src="/archify/line-decide.html" wide="1" caption="主循环每 10 ms 跑一遍：先看是不是冲坡那 8 秒，再过全黑、全白两道门，最后才按四路组合判方向。" >}}

表里那两行改大的数字，是我整篇复盘里最值钱的教训。

最开始的想法特天真：车稍微偏一点，那就温柔点修回去呗。12-14 那份快照里写的还是「直行 200 减 50」——偏的那侧降到 150，另一侧维持 200。可实测根本不是那么回事。车在线上偏了半厘米，两边差速就 50，修正量完全不够。还没等它拉回来，整台车已经滑出线外了；一旦出了线，四路全白，直接掉进寻线逻辑，最后越跑越歪。

后来参数被整体往上砸：单侧微调 150 改成 190（不再做减法，直接给绝对值），中幅 120 抬到 170。逻辑其实就一条：轻轻纠正是掰不动的，要偏就偏得狠一点，但时间必须掐短。这也是为什么微调、中幅、硬弯分别配了 50 / 150 / 300 ms 三种延时——速度管幅度，延时管力度，两个得捆在一起调。

### 冲坡这 8 秒

赛道有个坡。参赛版里留了这么一段：

```c
#define LINE_SPEED_UPHILL   600   // 冲坡高速度
#define LINE_UPHILL_TIME    8000  // 冲坡时间（8 秒，单位 ms）
```

切进循迹后的前 8 秒，直接拉到 600 硬冲，而且主动把全黑/全白检测关掉。

原因很现实：车一上坡，车头姿态是仰着的，四个探头全悬在白区上面，`IS_ALL_WHITE()` 秒触发。然后车就会停在半坡开始原地找线，接着直接滑下去。

所以这 8 秒只能硬着头皮只看线跑，不判全黑全白；撑过 8 秒再把检测开回来，速度降回平地的 200。

从 4 秒改成 8 秒就发生在最后一天。翻代码归档能看到，`car2.4 - 双电机+舵机 - 副本`（12-19 15:44，796 行）文件头还写着“新增巡线前 4 秒高速度冲坡”；到了 `car2.4 - 双电机+舵机`（12-20 15:48，866 行），就变成了“8 秒 + 关闭全黑/全白检测”。两份文件差了一天零四分钟，中间多出来 70 行。备赛记录里参赛版又记成了 12-19 18:51，跟手头归档的时间戳对不上，我也找不到第二份证据核对到底是哪个时刻，但能确定的是，把 4 秒翻成 8 秒确实是最后一天干的。

比赛就在 12-20。冲坡冲不过去，直接把时间加长是最粗暴的解法。

## 五、一个字节的蓝牙协议

遥控直接走 USART1 中断，一帧就塞一个 ASCII 字符。中间加了个 50 ms 防抖（也就是同一个字符 50 ms 内重复发，直接丢弃）。

| 指令 | 含义 | 指令 | 含义 |
|---|---|---|---|
| `X` | 停止 | `M` | 模式切换（蓝牙 ↔ 循迹） |
| `W` / `S` | 前进 / 后退 | `Z` / `C` | 扫弹电机开 / 关 |
| `A` / `D` | 左转 / 右转 | `Y` | 扫弹电机组反转 |
| `Q` / `E` / `R` | 舵机 30° / 90° / 150° | `1` / `2` / `3` | 速度挡位 300 / 500 / 700 |

单字节图的就是省事，中断里完全不用做协议解析，收到就往缓存一扔，甩给主循环去执行。

但偷懒的代价明明白白写在这了：没有校验，没有重传。比赛第一轮直接吃了大亏。现场蓝牙频繁断连，发过去的指令丢了就是丢了，车根本不知道，就按上一秒最后收到的指令一直跑。

## 六、比赛当天

上午刚到场地，车就先出了个跟代码毫无关系的岔子。视觉组一测试，纯白的车身在白底场地里根本识别不出来，识别框在屏幕上满屏乱飘。没办法，我只能当场拔腿跑去校门口买黑色电工胶布，买回来整台车贴满。

等到真正上场，自动阶段一次都没跑成过。按蓝牙没反应，要不就是死活冲不上坡。后两轮我们干脆认命，放弃自动巡线，全靠手动遥控硬撑把 45 秒跑完。

比赛一共三轮，每轮四台车同场。

第一轮基本是灾难，蓝牙动不动就断，指令丢了一大片，时间全花在重新连蓝牙上。

第二轮不知道怎么突然就顺了。状态很猛，功率提上去以后扫弹效率也跟着起来，拿了不少分。

坏就坏在第二轮和第三轮中间。测试时看滚筒转速明显变慢，判断是电机烧了，紧急换了个备用电机上去。然后第三轮，遥控器一按，滚筒转得很别扭，一个球都扫不上去，只能遗憾离场。

赛后回场地拆开一看，真是一口血吐出来：备用电机装反了。

不是什么高深的算法崩了，也不是现场断电。就只是装配的时候压根没人多看一眼、停下来确认一下正反。代码哪管你电机朝哪边装，你给什么方向电平，它就尽职尽责地往那个方向死转。

## 七、现场

这些东西当时全堆在我电脑里的一个文件夹，今年十月才打包成一个 332 MB 的归档。12 张照片、14 段视频，都是手机随手拍的，没修，画面里队友出镜了也没打码。

### 车在变

六个阶段拼在这，方案换了几轮一清二楚：

<div class="media-grid">
  <figure><img width="1600" height="1200" src="/blog/robobraver-robot-car/photos/p03-foam-prototype.jpg" alt="最早的原型：泡沫/纸板车身，黄轮、绿色电调板、蓝色模块，杜邦线全露在外面" loading="lazy"><figcaption>最早的原型：泡沫/纸板车身，黄轮、绿色电调板、蓝色模块，杜邦线全露在外面</figcaption></figure>
  <figure><img width="1600" height="1200" src="/blog/robobraver-robot-car/photos/p04-mecanum-wood.jpg" alt="麦轮时期的车：木质激光切割车体 + 四个黑色麦克纳姆轮" loading="lazy"><figcaption>麦轮时期的车：木质激光切割车体 + 四个黑色麦克纳姆轮</figcaption></figure>
  <figure><img width="1600" height="1200" src="/blog/robobraver-robot-car/photos/p10-joystick.jpg" alt="CAR1.x 阶段的控制端：木质镂空底盘上挂着黑色双轴摇杆" loading="lazy"><figcaption>CAR1.x 阶段的控制端：木质镂空底盘上挂着黑色双轴摇杆</figcaption></figure>
  <figure><img width="1200" height="1600" src="/blog/robobraver-robot-car/photos/p09-final-chassis.jpg" alt="最终形态：白色亚克力底盘、四个黄轮、蓝色电池组、绿色 PCB、红色拨动开关" loading="lazy"><figcaption>最终形态：白色亚克力底盘、四个黄轮、蓝色电池组、绿色 PCB、红色拨动开关</figcaption></figure>
  <figure><img width="1200" height="1600" src="/blog/robobraver-robot-car/photos/p08-led-strip.jpg" alt="车头四颗蓝色 LED 灯条点亮，这是规则要求「有视觉就要有固定小灯」的落实" loading="lazy"><figcaption>车头四颗蓝色 LED 灯条点亮，这是规则要求「有视觉就要有固定小灯」的落实</figcaption></figure>
  <figure><img width="1200" height="1600" src="/blog/robobraver-robot-car/photos/p11-taped-body.jpg" alt="比赛当天临时改的：车身缠满黑白胶带——纯白车体在摄像头里跟白底场地分不开" loading="lazy"><figcaption>比赛当天临时改的：车身缠满黑白胶带——纯白车体在摄像头里跟白底场地分不开</figcaption></figure>
</div>

### 调试与比赛日

<div class="media-grid">
  <figure><img width="1200" height="1600" src="/blog/robobraver-robot-car/photos/p06-arena-balls.jpg" alt="比赛场地：木板围出的赛道、黑色引导线、地上散着绿色弹丸。车前那个白色网筐就是存弹丸的容器" loading="lazy"><figcaption>比赛场地：木板围出的赛道、黑色引导线、地上散着绿色弹丸。车前那个白色网筐就是存弹丸的容器</figcaption></figure>
  <figure><img width="1200" height="1600" src="/blog/robobraver-robot-car/photos/p12-console.jpg" alt="站在车边用手机遥控" loading="lazy"><figcaption>站在车边用手机遥控</figcaption></figure>
  <figure><img width="1600" height="1200" src="/blog/robobraver-robot-car/photos/p01-lab-debug.jpg" alt="赛前调试：车放在实验台的台面上，旁边摊着图纸" loading="lazy"><figcaption>赛前调试：车放在实验台的台面上，旁边摊着图纸</figcaption></figure>
  <figure><img width="1200" height="1600" src="/blog/robobraver-robot-car/photos/p02-team-cad.jpg" alt="备赛期：笔记本上开着三维模型，结构组正在对图纸" loading="lazy"><figcaption>备赛期：笔记本上开着三维模型，结构组正在对图纸</figcaption></figure>
  <figure><img width="1600" height="1200" src="/blog/robobraver-robot-car/photos/p05-glue-gun.jpg" alt="几个人围着桌子联调，笔记本上开着代码" loading="lazy"><figcaption>几个人围着桌子联调，笔记本上开着代码</figcaption></figure>
  <figure><img width="1200" height="1600" src="/blog/robobraver-robot-car/photos/p07-solder-motor.jpg" alt="给 TT 减速电机焊线" loading="lazy"><figcaption>给 TT 减速电机焊线</figcaption></figure>
</div>

### 动起来的

一共十四段。从跑线、焊接一直到装车，全在这儿了。真要看那些参数是怎么试出来的，看前两段就行——一段俯视跑线，一段直接在白纸上手画黑线做标定。

<div class="media-grid media-grid--video">
  <figure><video controls preload="metadata" poster="/blog/robobraver-robot-car/videos/v02-top-view.jpg"><source src="/blog/robobraver-robot-car/videos/v02-top-view.mp4" type="video/mp4"></video><figcaption>俯视视角跑线，看到的就是四路灰度在追那条黑线（16.8 秒）</figcaption></figure>
  <figure><video controls preload="metadata" poster="/blog/robobraver-robot-car/videos/v03-calibration.jpg"><source src="/blog/robobraver-robot-car/videos/v03-calibration.mp4" type="video/mp4"></video><figcaption>白纸上手绘黑线做循迹标定——参数就是这么试出来的（15.0 秒）</figcaption></figure>
  <figure><video controls preload="metadata" poster="/blog/robobraver-robot-car/videos/v07-crossing.jpg"><source src="/blog/robobraver-robot-car/videos/v07-crossing.mp4" type="video/mp4"></video><figcaption>瓷砖地上沿黑色胶带过十字路口（10.7 秒）</figcaption></figure>
  <figure><video controls preload="metadata" poster="/blog/robobraver-robot-car/videos/v05-assembly.jpg"><source src="/blog/robobraver-robot-car/videos/v05-assembly.mp4" type="video/mp4"></video><figcaption>两个人用热熔胶枪装车（13.6 秒）</figcaption></figure>
  <figure><video controls preload="metadata" poster="/blog/robobraver-robot-car/videos/v11-parts.jpg"><source src="/blog/robobraver-robot-car/videos/v11-parts.mp4" type="video/mp4"></video><figcaption>底盘散件：黄色 TT 电机、轮子、铜柱、螺丝（6.8 秒）</figcaption></figure>
  <figure><video controls preload="metadata" poster="/blog/robobraver-robot-car/videos/v08-soldering.jpg"><source src="/blog/robobraver-robot-car/videos/v08-soldering.mp4" type="video/mp4"></video><figcaption>焊接前的手持特写（9.9 秒）</figcaption></figure>
  <figure><video controls preload="metadata" poster="/blog/robobraver-robot-car/videos/v12-multimeter.jpg"><source src="/blog/robobraver-robot-car/videos/v12-multimeter.mp4" type="video/mp4"></video><figcaption>万用表量元件（4.3 秒）</figcaption></figure>
  <figure><video controls preload="metadata" poster="/blog/robobraver-robot-car/videos/v10-wiring.jpg"><source src="/blog/robobraver-robot-car/videos/v10-wiring.mp4" type="video/mp4"></video><figcaption>接线最乱的时候（9.6 秒）</figcaption></figure>
  <figure><video controls preload="metadata" poster="/blog/robobraver-robot-car/videos/v06-led-on.jpg"><source src="/blog/robobraver-robot-car/videos/v06-led-on.mp4" type="video/mp4"></video><figcaption>通电亮灯，红绿 LED 和车头灯条（12.6 秒）</figcaption></figure>
  <figure><video controls preload="metadata" poster="/blog/robobraver-robot-car/videos/v04-vision.jpg"><source src="/blog/robobraver-robot-car/videos/v04-vision.mp4" type="video/mp4"></video><figcaption>视觉组联调摄像头模块（15.0 秒）</figcaption></figure>
  <figure><video controls preload="metadata" poster="/blog/robobraver-robot-car/videos/v01-jumper-car.jpg"><source src="/blog/robobraver-robot-car/videos/v01-jumper-car.mp4" type="video/mp4"></video><figcaption>手持满身跳线的自制小车（最长一段）（20.7 秒）</figcaption></figure>
  <figure><video controls preload="metadata" poster="/blog/robobraver-robot-car/videos/v09-discussion.jpg"><source src="/blog/robobraver-robot-car/videos/v09-discussion.mp4" type="video/mp4"></video><figcaption>指着用胶带固定的车讨论方案（9.7 秒）</figcaption></figure>
  <figure><video controls preload="metadata" poster="/blog/robobraver-robot-car/videos/v13-explain.jpg"><source src="/blog/robobraver-robot-car/videos/v13-explain.mp4" type="video/mp4"></video><figcaption>有人指着小车零件讲解（3.0 秒）</figcaption></figure>
  <figure><video controls preload="metadata" poster="/blog/robobraver-robot-car/videos/v14-lab.jpg"><source src="/blog/robobraver-robot-car/videos/v14-lab.mp4" type="video/mp4"></video><figcaption>实验室日常花絮（2.5 秒）</figcaption></figure>
</div>

> 顺手把视频全转成了 H.264（原片是 HEVC，很多浏览器直接放不了），码率也压了下，手机点开就能看。原片 332 MB 全量归档在服务器上，不在这个仓库里。

## 八、复盘：规则要求的，我们落实了多少

| 规则要求 | 我们的落实 | 证据 |
|---|---|---|
| 底盘电机指定 TT，减速比 1:48 / 1:90 | 黄色 TT 减速电机，代码按电机独立控制 | 代码 `TT_Motor1/2_*` |
| 自动阶段巡线过直角弯进预备区 | 四路灰度 + 六级转向 + 寻线重试 | 第四节 |
| 手动阶段 1 分钟出弯 | 三挡速度 + 起步 8 秒 600 冲坡 | 第四节 |
| 弹丸自动存入容器 | 滚筒扫弹，单电机 → 双 TT 机组，支持正反转 | 代码 `TT_Motor_Group_*` |
| 有视觉则车顶固定小灯 | 车头 LED 灯条 + 视觉组联调 | 现场素材 |
| 变形 ≤400³、自制底盘 | 定制亚克力底盘，三轮方案迭代 | 现场素材 |
| **自动阶段扫弹不得启动** | **固件层无任何约束** | 见下 |

### 那条没装的互锁

看最终版的控制入口：

```c
void Car_Control(Car_CmdTypeDef cmd) {
    switch(cmd) {
        ...
        case CMD_TT_MOTOR_ON:
            TT_Motor_Group_On();      // 收到就开，不看当前模式
            break;
        case CMD_TT_MOTOR_REVERSE:
            TT_Motor_Group_Reverse(); // 同上
            break;
    }
}
```

`Mode_Switch()` 纯粹只管“蓝牙 ↔ 循迹”的切换和停车，扫弹这块它根本管不着。换句话说，自动阶段那 45 秒里到底违不违规，整台车自己毫无防备，全看操作手手里的手机别按错。

堵住它明明只要一行：

```c
case CMD_TT_MOTOR_ON:
    if (current_mode == MODE_LINE_WALKING) break;  // 自动阶段，拒绝
    TT_Motor_Group_On();
    break;
```

当时完全没意识到这是个漏洞。直到赛后复盘，把代码和比赛规则一条一条对着看才揪出来。写下来，记在这。

## 九、还没修好的

归档里那份 866 行的参赛固件，互锁我到现在都没加。无非是补两行代码的事，但我故意没动——留着当个具体的物证，比改完了更记得住。

电机装反这事也完全没有任何防错。机械上没做不对称接插件，电气上没有方向自检，代码里也没写上电自测。三轮比赛的最后一次机会，最后就输在一个人人都能做对的环节上。

剩下的东西也基本全是悬案。八强只有群里的聊天记录，没有官方名次文件，更没有奖状，比赛结果可以说是毫无凭证。

电路组那一堆加分项也全打了水漂。规则里自研最小系统、PCB、驱动、降压模块每一项都能叠加加分，板子我们实际是做了，但图纸和过程凭证根本没留，增益凭证直接算零。

视觉组更惨，进度只推到了车头小灯。装甲板识别代码确实写了，但完全没到能联动扫弹的程度。

## 十、小结

866 行代码，最后定生死的就那几十个数字。微调 190，冲坡 600 跑 8 秒，硬弯 180 再加 300 ms 延时。哪有什么公式推导，全是我在地板上、瓷砖上、拿白纸画的线上硬试出来的。

但那一轮输掉，真不怪这些数字。

就是一台装反的电机，外加一行没写的判断。

本质上是一回事：只要你把“这次先这样”写进系统里，比赛当天就只能指望运气去补。代码不会因为电机装反了就给你报警，固件违规了更不可能自己停下来——你不写判断，它就只会一路傻服从下去。
