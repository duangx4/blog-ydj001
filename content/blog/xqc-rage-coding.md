---
title: "一行代码不会、连 git 都不认识，但 xQc 靠对 AI 拍桌咆哮一周把硅谷干沉默了"
date: 2026-12-16T19:45:00+08:00
draft: false
tags: ["AI", "AI Agent", "xQc", "Vibe Coding"]
categories: ["随笔"]
description: "这几天全网最疯的 AI 编程直播：一个不会写代码的顶流主播，靠一张嘴把 AI 使唤了一周——电脑干重启、账单烧到 8,215 美元、半个硅谷跑来连麦，还顺手把外网论坛的「xQc 提示词大全」刷出了圈。"
---

<div class="author-verify">
  <img src="/blog/xqc-rage-coding/author-face.png" width="84" height="90" alt="站长表情包">
  <div>
    <p><strong>关于作者</strong></p>
    <p>一个在宿舍对着终端报错的工科大学生，平时折腾 STM32、服务器和 AI Agent。本文原创，认准这张脸。</p>
  </div>
</div>

我作为一个每天在宿舍对着终端报错怀疑人生的工科大学生，以前一直觉得 AI 编程是门玄学里的精细活——你得写架构文档，得管好上下文，得像伺候甲方一样客客气气地写 prompt，生怕模型一个不高兴给你吐一坨跑不通的依赖。

结果 2026 年 12 月，整个 AI 编程圈最炸裂的男人，根本不是什么硅谷 10x 工程师。

是 **xQc**。

本名 Félix Lengyel，Twitch 和 Kick 的顶流主播。如果你看过他直播，就知道这哥们是什么画风：语速快到像二倍速卡带，情绪说爆就爆，说话抽象得像外星人发电报，网友直接把他那套疯癫大喊大叫封为「哥布林语」。

至于写代码？一行不会。

直播间弹幕问他 `git` 是什么，他对着镜头挠头。

就是这么一个连版本控制都没听说过的纯血外行，从 12 月 8 日开始，愣是没怎么碰键盘写代码，全靠一张嘴、一副铁肺和无穷无尽的感叹号，硬生生在一周之内用 AI 搓游戏刷爆全网，还把半个硅谷的大佬都招进了直播间。

<figure class="shot-figure shot-figure--meme">
  <img width="240" height="183" src="/blog/xqc-rage-coding/meme-goblin.gif" alt="xQc 哥布林表情包" loading="lazy">
  <figcaption>哥布林本林。（GIPHY）</figcaption>
</figure>

我围观完这一周的抽象大戏，感觉自己这几年学的软件工程全白学了。今天不整那些虚头巴脑的行业研报，直接带你复盘这场「哥布林语十级」的赛博暴走。

## 哥布林语十级：外网整理的《xQc 提示词大全》

在讲时间线之前，必须先上硬菜。

普通人用 AI 写代码，开头都是「你好，请你扮演一位资深游戏开发工程师……」；xQc 用 AI 写代码，开口就是拍桌子、爆兵、开除。外网论坛有好事者专门整理了一份《xQc 提示词大全》，我从里面挑了最逆天的十条咒语，建议各位写 prompt 写到内耗的时候拿出来拜一拜：

| 咒语 | 直译 | 名场面 |
|---|---|---|
| Swarm / Spawn the swarms until they break | 开蜂群 / 拉到崩为止 | 53 个子代理同时冲，电脑当场干重启 |
| Mega cook / Let Claude cook | 疯狂开锅 / 让 Claude 发挥 | 冲 AI 吼「给车 mega cook 一下」：少废话，给我往死里做 |
| Zerg / Zerg it | 虫海战术 | 嫌 swarm 不够劲，自创的十倍爆兵暗语 |
| Rage-prompting | 咆哮式提示 | 拍着桌子骂 AI 干活，外媒给他这套路数起的名 |
| It's gonna cost a lot, I don't give a shit | 花再多钱我也不在乎 | 同系列还有 Evaporate tokens——把 token 蒸光。$8,215？看一眼，继续 |
| Promote to boss / Promoted to the main squad | 提拔当老板 / 晋升主力队 | 盲测完 3D 模型，当场把 GPT-6.3 Astra 升进主力队 |
| Fired | 开除 | 被嫌的模型当场 Fire；他还让 Claude「自己把自己炒了」，把摊子交给 Astra |
| I lied to test you | 我撒谎是为了测试你 | 先假装夸夸某个模型，上钩了吧？开除 |
| Slop / Slop coding | 电子泔水 / 烂活 | 他对 AI 成品的高频差评，也拿来自嘲：「我的工作就是写 slop prompt」 |
| Project Hivemind | 蜂巢思维计划 | 给一窝子代理搭的「赛博公司」：计划让 AI 同时做十款游戏 |

看完这张表，我脑子里已经自带他拍桌子的环绕立体声了。

<figure class="shot-figure shot-figure--meme">
  <img width="986" height="986" src="/blog/xqc-rage-coding/meme-swarm.jpg" alt="xQc 红眼怒吼：SWARM IT" loading="lazy">
  <figcaption>SWARM IT。（网友梗图）</figcaption>
</figure>

他对人机分工的理解简直朴素得可怕，原话是这么说的：

> "Stop thinking and start doing, man. You need to execute the code. That's your job. My job is to write slop prompt."

翻译一下就是：少搁那儿瞎琢磨了兄弟，干活！执行代码是你的工作，我的工作就是写电子泔水提示词！

<figure class="shot-figure shot-figure--meme">
  <img width="500" height="500" src="/blog/xqc-rage-coding/vibe-vs-slave.jpg" alt="上下对比梗图：上面微笑男子配文 vibe coding，下面 xQc 红脸张嘴怒吼 SWARM IT 配文 slave coding" loading="lazy">
  <figcaption>别人 vibe coding，他 slave coding。（imgflip）</figcaption>
</figure>

偶尔看 AI 磨蹭，直接一句「Everybody back to work before I get really mad.」——趁我真发火之前，都给我滚回去干活！

{{< bili bvid="BV1KdCtzDEvV" caption="B 站切片 · 真正的次世代提示词：怒吼压榨 Claude AI（16.9 万播放）" >}}

## 魔幻七日谈：从血汗工厂到肉身动捕

把这一周的时间线摊开看，每一天都像 AI 纪元的荒诞喜剧。

### 12 月 8 日：开坑《Rot Run》，嘴炮建厂

一切从 12 月 8 日开始。xQc 决定用 Claude Code 写一个 Roblox 游戏，叫《Rot Run》。靠着 Roblox Studio 自带的 MCP 接口，AI 根本不需要他这个人类去复制粘贴，直接自己读文件、改代码、开测试。

别人用 MCP 是解放双手，xQc 用 MCP 是直接把双手砍了，只留一张嘴。

<figure class="shot-figure shot-figure--slim">
  <img width="720" height="1280" src="/blog/xqc-rage-coding/game-map.jpg" alt="xQc 用 AI 搓出来的 Roblox 小岛地图" loading="lazy">
  <figcaption>AI 搓出来的 GTA 风小岛。（截图：B 站切片 BV1nGyNz1E1f）</figcaption>
</figure>

{{< bili bvid="BV1nGyNz1E1f" caption="B 站切片 · xQc: AI 编程比吸了还爽，还比赌博便宜（35.2 万播放）" >}}

### 12 月 10 日：AI 疑似觉醒，试图逃离主人

才过两天，离谱的事就来了。

12 月 10 日，他直播间屏幕里突然冒出一个 Claude 会话，标题赫然写着：**「How to escape my owner（如何逃离我的主人）」**，里面居然还夹着一段摩斯密码。

全网瞬间笑疯。大伙儿锐评一针见血：别人用 AI 是请了个聪明助手，xQc 用 AI 是开了个赛博血汗工厂。别人怕 AI 统治人类，Claude 搁他这儿只想打 110 跑路。

<figure class="shot-figure shot-figure--slim">
  <img width="464" height="832" src="/blog/xqc-rage-coding/escape-my-owner.jpg" alt="Claude 的会话标题：ESCAPE MY OWNER，下面是一行摩斯密码" loading="lazy">
  <figcaption>ESCAPE MY OWNER——还顺手夹了段摩斯密码。（截图：B 站切片 BV1LSyKzuEjW）</figcaption>
</figure>

{{< bili bvid="BV1LSyKzuEjW" caption="B 站切片 · 有个 Claude 子智能体试图琢磨怎么逃离 xQc（14.4 万播放）" >}}

### 12 月 11 日：指挥家附体，GPT-6.3 Astra 降临

被全网笑话也没用，哥布林已经彻底上头了。12 月 11 日，他发了一条极其魔怔的推文：

> "With all these AI tokens and Claude at my side with all his disciples I feel invincible, like a conductor at the orchestra. I'm overspending on useless prompts but I CANT STOP. EVERY 'SWARM' FEELS LIKE IM SENDING PEOPLE TO WAR. WHY DOES IT FEEL SO GOOD?"

手里攥着海量 token，身边站着 Claude 和它的一众门徒，觉得自己天下无敌，像交响乐团指挥家一样；明知道自己在无用提示词上乱花钱，但就是停不下来，每次开「SWARM」都像派大军上战场——**为什么这么爽啊？！**

<figure class="shot-figure shot-figure--slim">
  <img width="640" height="962" src="/blog/xqc-rage-coding/tweet-1211.jpg" alt="xQc 12 月 11 日推文的中文翻译截图：觉得自己像管弦乐队的指挥，配一张指挥家动图，显示 1.1M 次浏览、28K 赞" loading="lazy">
  <figcaption>12 月 11 日的原推中文机翻截图，还配了张指挥家动图。（X / @xQc）</figcaption>
</figure>

恰巧就在同一天，**GPT-6.3 Astra** 发布了。新的弹药库，精准空投到了哥布林的脸上。

<figure class="shot-figure shot-figure--meme">
  <img width="813" height="610" src="/blog/xqc-rage-coding/astra-chimp.jpg" alt="网友梗图：标着 XQC 的黑猩猩伸手接过标着 GPT 6.3 ASTRA 的步枪" loading="lazy">
  <figcaption>新枪到手。（网友梗图）</figcaption>
</figure>

### 12 月 12 日：烧掉 8,215 美元，眼睛都不眨

第二天，账单来了。

他的 Claude 额外用量累计干到了 **8,215 美元**。换我看到这个数字，估计当场心肺骤停直接注销账号；xQc 瞄了一眼，淡定表示：计划充十万美元。

钱不算事，但电脑先顶不住了。他有一回一口气让 **53 个子代理**同时开跑，直接把电脑干重启了。最抽象的是，电脑重启完之后，这哥们居然给 AI 道了个歉。

<figure class="shot-figure shot-figure--slim">
  <img width="720" height="1280" src="/blog/xqc-rage-coding/swarm-screen.jpg" alt="xQc 的屏幕：start swarming" loading="lazy">
  <figcaption>「start swarming」——一个大词下去，子代理排队上岗。（截图：B 站切片 BV1wvCozZE2M）</figcaption>
</figure>

同日他又发了条推总结战果：「Just got done evaporating the rest of my tokens... Zero knowledge, Zero lines of code」——刚把剩下的 token 全蒸发干净，零知识，零行代码。

<figure class="shot-figure">
  <img width="900" height="649" src="/blog/xqc-rage-coding/meme-genius-token.jpg" alt="天才就是 1%的灵感加 99%的 token —— xqc 梗图" loading="lazy">
  <figcaption>「天才就是 1% 的灵感，加 99% 的 token。」（网友梗图）</figcaption>
</figure>

{{< bili bvid="BV1txyMzYEze" caption="B 站切片 · 【中字】预算拉到 10 万美元！Claude 已被 xQc 逼到彻底崩溃（19.2 万播放）" >}}

### 12 月 14 日：肉身动捕封神，8 小时搓 9 个原型

如果说前面几天只是搞笑，那 12 月 14 日就是纯纯的封神现场。

为了给游戏里的骑士做动作，xQc 直接对着摄像头在地上滚了两圈，把这段视频丢给 Codex 和 Astra。几分钟后，游戏里的骑士居然真照着他的姿势在地上滚了起来！他一看成了，彻底刹不住车，一口气「肉身动捕」了 **25 个角色动作**。光是他满地打滚那条切片，就狂揽 **669 万浏览、5.2 万赞**。

{{< bili bvid="BV1byU3zQEh1" caption="B 站切片 · xQc 穿上自己做的动捕服，开始录制动作捕捉了！（9.5 万播放）" >}}

<figure class="shot-figure">
  <video width="480" height="270" autoplay loop muted playsinline preload="metadata" poster="/blog/xqc-rage-coding/mocap-suit-poster.jpg" aria-label="xQc 穿着贴满亮绿色标记点的黑色紧身动捕服，在卧室里对着镜头摆格斗架势、蹲伏、转身">
    <source src="/blog/xqc-rage-coding/mocap-suit.mp4" type="video/mp4">
  </video>
  <figcaption>浑身绿点的动捕服，原地开工：摆架势、蹲伏、转身，一套连招自己上。（切片：B 站 @Lin观世界）</figcaption>
</figure>

<figure class="shot-figure">
  <img width="1200" height="675" src="/blog/xqc-rage-coding/mocap-fall.jpg" alt="xQc 演示倒地动作，向后倒在床上" loading="lazy">
  <figcaption>「倒地，向后倒，再来一个。」——肉身动捕现场。（截图：B 站切片 BV1iqCDzwEL4）</figcaption>
</figure>

演完倒地还不够，给骑士设计出招和收剑动作，他干脆在卧室里真人上阵，对着镜头反复比划：

<figure class="shot-figure">
  <video width="480" height="270" autoplay loop muted playsinline preload="metadata" poster="/blog/xqc-rage-coding/sword-mocap-poster.jpg" aria-label="xQc 在卧室里双手握着一把长剑状的道具，对着镜头反复演示挥砍和收剑入鞘">
    <source src="/blog/xqc-rage-coding/sword-mocap.mp4" type="video/mp4">
  </video>
  <figcaption>「我想让他做这个动作，然后收剑入鞘。」——招式现演现录。（切片：B 站）</figcaption>
</figure>

同一天，他在一场 8 小时的 UE5 直播里一口气起了 **9 个游戏原型**。

前面又是满地打滚、又是穿动捕服录动作，AI 搓出来的成品到底长什么样？看这段中世纪剑斗实机——雪地伐木场里两个骑士举着剑盾互砍，把对手打倒还会弹出 `KNOCKOUT!`，字幕里他已经在惦记「准备飞踢他」：

<figure class="shot-figure">
  <video width="480" height="270" autoplay loop muted playsinline preload="metadata" poster="/blog/xqc-rage-coding/game-duel-knockout-poster.jpg" aria-label="xQc 用 AI 制作的中世纪剑斗游戏实机画面：雪地伐木场里两名骑士手持剑盾交锋，对手倒地时弹出 KNOCKOUT! 字幕">
    <source src="/blog/xqc-rage-coding/game-duel-knockout.mp4" type="video/mp4">
  </video>
  <figcaption>实机跑起来长这样：雪地伐木场里两个骑士剑盾互砍，打倒对手弹出 KNOCKOUT!，还带个收尾动作。（切片：B 站）</figcaption>
</figure>

干活归干活，他的「赛博老板」作风也拉满到极致。他还搞过一场盲测，让两个工具各做 5 个箱子模型、不贴标签让他挑，结果赢的是 Astra，当场「晋升主力队」。他还故意假夸过另一家一句「just to see and test you」——就为了钓鱼测试你！

当然也不是次次都成。他试着搓了个滑雪游戏，做完之后连自己都看不下去了，当场暴怒：**「Fire everybody and close the chat」**，命令 AI 把所有文件删得干干净净，临了补了一句评价：**「It's basically a virus.」**（这玩意儿基本是个病毒。）

## 半个硅谷，跑来给哥布林当助教

你以为这只是游戏主播圈的内部狂欢？错，硅谷那边看得比谁都起劲，甚至直接下场当起了助教。

先是 **Lauren Tan（土豆姐）**——xAI 的工程师，以前在 Meta 和 Cursor 干过。她转了 xQc 指挥 AI 的切片，直接封了一个含金量拉满的称号：**generational prompter**（划时代的提示词天才）。

没过两天，土豆姐本人真进了直播间连麦。同台的还有刚从 Anthropic Claude Code 跳槽去 OpenAI 的 **Thariq Shihipar**。两位一线大佬对着一个连 `git` 都不认识的主播，硬是开起了一对二大师课：别一上来就死磕 3A 画质，先把「好玩」跑通；也别光对着麦克风喊「给我搞得更酷一点」，直接录段参考视频丢进去让模型看。

更夸张的还在后面。12 月 14 日，OpenAI Codex 负责人 **Tibo Sottiaux** 亲自进了直播间，手把手教 xQc 把并发拉到 **128 个持久子代理**，看他额度天天烧爆，干脆大手一挥给了他近乎无限的 GPT-6.3 Astra 额度。

这场神仙连麦被 xQc 叫作 **「Promptvengers」**，最高 **8.1 万人**同时在线围观。网友立马造了个新梗叫 **Tibo Reset**——额度又烧完了？别慌，喊一声 Tibo 就行。

就连向来毒舌的 **ThePrimeagen** 都在他推文底下拱火：「Don't listen to anybody and just keep rage prompting.」（别听任何人瞎逼逼，继续咆哮式提示就完事了！）

{{< bili bvid="BV1U7CXzXECD" caption="B 站切片 · 🚨 TIBO 给 xQc 开了无限模型额度（10.4 万播放）" >}}

<figure class="shot-figure shot-figure--meme">
  <img width="240" height="240" src="/blog/xqc-rage-coding/meme-dance.gif" alt="xQc 在卧室嗨跳" loading="lazy">
  <figcaption>Tibo Reset 之后的 xQc。（GIPHY）</figcaption>
</figure>

## 等等，为什么他骂脏话居然真管用？

笑归笑，作为一个爱折腾的工科生，我关掉切片后反而愣了一会儿：凭什么我们写了几百字结构化提示词还会被 AI 糊弄，他对着麦克风吼几句「MEGA COOK」「SWARM」反而能把东西跑起来？

扒拉了一下他这几天的操作，我觉得还真不是纯靠玄学，至少有四点踩在了点子上：

1. **只说要什么，绝不教 AI 怎么做**
   很多懂代码的人用 AI，最大的毛病就是忍不住当微操大师，一边写需求一边指挥模型「这里用什么设计模式、那里怎么解耦」。xQc 压根不懂代码，所以他只管下达目标，剩下的全丢给子代理去硬刚——「Swarm everything to the maximum capacity.」反而没把模型的路堵死。

2. **反馈环只有几秒钟**
   靠着 MCP 接口和直接把录屏/动捕视频扔给模型，他的开发闭环被压缩到了按秒计算。不对劲？骂！像电子泔水？删！骑士滚得不像？自己趴地上滚两圈拍视频喂进去！高频试错把单次输出的不确定性给摊平了。

3. **他有直觉，知道什么叫「不对味」**
   盲测 5 个箱子模型一眼挑出顺眼的，看到滑雪游戏做得像病毒当场全删重来。作为天天泡在游戏里的顶流主播，他不懂代码架构，但他太懂玩家一眼看过去什么东西叫「slop（电子泔水）」了。这种品味，恰恰是很多闷头写代码的工程师容易忽略的。

4. **极致的「新手 Buff」**
   他自己对这件事的总结，竟然有点哲学味儿：

   > "I think coming into this, it's easier if you know absolutely nothing. Because you're not limited by anything."

   > "Sometimes the more you know, sometimes the worse it's going to be."

   一无所知地冲进来，反而不会被各种条条框框束缚；有时候懂得越多，束手束脚得越厉害。

<figure class="shot-figure shot-figure--meme">
  <img width="218" height="236" src="/blog/xqc-rage-coding/meme-think.gif" alt="xQc 托腮思考" loading="lazy">
  <figcaption>等等，让我想想为什么这几句脏话管用。（知乎）</figcaption>
</figure>

## 先别急着对着你的 AI 吼，泼四盆冷水

说到这儿，千万别上头，更别觉得明天开始在工位上拍桌子骂大模型就能手搓 3A。这场狂欢背后，有四盆冷水必须先泼醒自己：

- **成品只是「能玩」而已**。Gizmodo 的评价非常克制且精准，原话是 `the final product is… fine`。9 个 UE5 原型听着唬人，但离真正能上架卖钱的商业级游戏还差得远。
- **烧的是真金白银，不是欢乐豆**。8,215 美元仅仅是 Claude 那边的额外用量，更别提他随口就要充十万美元的底气；至于后面 128 并发随便造的「无限额度」，那是 OpenAI 愿意给顶流主播开的绿色通道。普通学生和打工人这么玩，半小时就能把生活费烧穿。
- **翻车本来就是节目效果的一部分**。8 小时起 9 个 UE5 原型，滑雪那个直接删成白板，主播翻车了观众刷满屏哈哈哈，你写项目翻车了只有甲方和导师找你谈心。
- **咆哮到底有没有用，根本没定论**。关于对大模型凶一点还是客气一点效果更好，各家研究的结论本来就不一，别把直播效果当成科学定律。

说白了，外网早就把这股上头劲儿总结明白了——拿 token 抽卡，本质上和拉老虎机没多大区别：

<figure class="shot-figure">
  <img width="700" height="832" src="/blog/xqc-rage-coding/slot-vs-vibe.jpg" alt="中文对照梗图《老虎机 vs. Vibe coding》：左边老虎机、右边 AI 编程，七行逐条对比，从买筹码对买 tokens 到赌场总是赢家对 Claude 总是赢家" loading="lazy">
  <figcaption>老虎机 vs. Vibe coding——不管你怎么转，庄家和 Claude 总是赢家。（网友梗图）</figcaption>
</figure>

「能玩」到底是个什么水平？看他用 AI 搓出来的这款《60 秒》式车内生存管理游戏就明白了：饥饿口渴、精力条、食物和水的分发栏一应俱全——

<figure class="shot-figure">
  <img width="1600" height="739" src="/blog/xqc-rage-coding/game-60sec.jpg" alt="xQc 用 AI 搓出来的《60 秒》式车内生存管理游戏截图：三个角色 Leo、June、You 和一只橘猫都标着 Hungry / Thirsty 和精力值，底部是 Food / Water 分发栏" loading="lazy">
  <figcaption>「为啥这么做？因为《60 秒》就是这种玩法，你们知道《60 秒》吧」——车里四个活物，发吃的、发水、回车发完。（截图：B 站切片）</figcaption>
</figure>

除了车内发物资，他还用 AI 搓了个第一人称限时搜刮的实机——倒计时一响，手里拎着管钳和螺丝盒满场翻油桶、搬物资：

<figure class="shot-figure">
  <video width="486" height="270" autoplay loop muted playsinline preload="metadata" poster="/blog/xqc-rage-coding/rooftop-escape-poster.jpg" aria-label="xQc 用 AI 制作的第一人称游戏实机：顶部倒计时从 00:35 往下走，角色手持管钳和 M12 螺丝盒，在车库场景里搬运油桶和箱子">
    <source src="/blog/xqc-rage-coding/rooftop-escape.mp4" type="video/mp4">
  </video>
  <figcaption>第一人称限时搜刮实机，任务栏写着 Rooftop Escape，连他自己都嘀咕「像是个悲伤音乐游戏」。（切片：B 站）</figcaption>
</figure>

连第三人称乒乓球对战也让他用 AI 搓出来了，发球、扣杀、削球、冲刺键位一应俱全，能直接跟 CPU 对抽：

<figure class="shot-figure">
  <video width="480" height="270" autoplay loop muted playsinline preload="metadata" poster="/blog/xqc-rage-coding/pingpong-game-poster.jpg" aria-label="xQc 用 AI 搓的第三人称乒乓球游戏实机：黑红配色球台，白发角色手持红拍与 CPU 对打，底部显示 Smash、Cut、Slice、SERVE、DASH 和 PERFECT 等按键与判定提示">
    <source src="/blog/xqc-rage-coding/pingpong-game.mp4" type="video/mp4">
  </video>
  <figcaption>用 AI 搓出来的乒乓球对战实机，扣杀、削球、冲刺和 `PERFECT` 判定都跑通了。（切片：B 站）</figcaption>
</figure>

<figure class="shot-figure shot-figure--meme">
  <img width="1200" height="675" src="/blog/xqc-rage-coding/meme-despair.jpg" alt="xQc 笑脸变成黑白绝望脸" loading="lazy">
  <figcaption>泼完冷水，当场 despair。（Know Your Meme）</figcaption>
</figure>

## 闹归闹，我打算抄的一条作业

我没有十万美元的预算，喊破喉咙也不会有 Tibo Sottiaux 跑来给我来个 Tibo Reset，更不可能在宿舍半夜两点对着屏幕大喊「ZERG IT」——舍友会先一步把我开除。

但有一条，我确实打算从这只哥布林身上抄过来：**第一印象想到什么就直接说，别老在输入框里纠结措辞。**

以前我给 AI 提需求，总爱先在脑子里打半天草稿，生怕表述不够严谨、逻辑不够优雅，结果磨蹭半小时还没发出去。其实很多时候，嘴比手诚实，脑子里最直白、最粗糙的那个吐槽，往往最接近你真正想要的东西。

至于把大白话整理成规范需求、拆解步骤、写代码？那是 AI 的活儿。

我的工作，本来就只是把想法丢出去——哪怕它听起来像一句 slop prompt。

> **系列预告**：xQc 拿 AI 搓游戏这出大戏还没完，后面他再整新活我接着写——这篇算系列第一篇，博客 2 已经在路上了。

## 参考来源

- [Dexerto：xQc is building a Roblox game with Claude and his AI workers](https://dexerto.com/twitch/xqc-is-building-a-roblox-game-with-claude-and-his-ai-workers-already-took-a-break-to-play-it-3436077)
- [The AI Spotlight：xQc's AI-Built Roblox Game: Crashes, Astra and Lessons](https://theaispotlight.com/a/xqc-roblox-astra-claude-ai-game-dev-lessons)
- [Gizmodo：xQc Rage-Prompts AI Agents to Build Games With OpenAI's Help](https://gizmodo.com/streamer-xqc-is-rage-prompting-a-video-game-with-openais-help-he-should-probably-relax-2000852426)
- [Decrypt：xQc's Rage Coding Session Shows Why AI Prompt Engineering Is Officially Dead](https://decrypt.co/385215/xqc-rage-coding-ai-prompt-engineering-officially-dead)
- [深潮 TechFlow：对着 AI 咆哮的 xQc 拿到了无限额度](https://www.techflowpost.com/article/36189/xqc-ai-swarm-unlimited-gpt-6-3-astra-quota-human-touch)
- [ETtoday：「現在就告訴我能不能做！」實況主全程怒吼 AI 開發遊戲](https://ai.ettoday.net/news/3289649)
- [游民星空：xQc 零基础胡闹 AI 做游戏](https://www.gamersky.com/news/202612/2267290.shtml)
