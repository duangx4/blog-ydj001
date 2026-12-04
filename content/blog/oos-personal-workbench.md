---
title: "OOS 个人工作台：一台只记真实的本地 Agent 工作台"
date: 2026-08-12T11:00:00+08:00
draft: false
tags: ["开发", "个人项目", "Agent", "状态管理", "OOS"]
categories: ["个人项目"]
---

## 缘起：一份不存在的规格

这项目开头挺荒诞的。

当时我手里只有一份自称 `oos-builder` 的 SKILL.md，上面标着 "Release status: 5.1.0"，说只要装上就能有一个个人 Agent 工作台。结果全盘搜了一圈，磁盘里根本没有任何它写着该有的文件：没有 `.claude/skills/oos-builder/`，没有 `assets/oos-template/`，没有 `scripts/init_oos.js`，连那 6 份 `references/*.md` 也全部失踪。

说白了，95% 的工作量根本不是什么“安装”，全得自己写 Runtime 本体。

行吧，这份空头规格干脆就当验收契约用了。什么 schema、操作语义、导航约束、排版下限，规矩全部照着它定，但代码只能从零一点点搓。靠着 Claude Code 迭代折腾了数天，最后总算交付出来一个零依赖、无构建、纯本地的个人工作台——OOS（Out-of-Site，"事实出外"）。

## 核心理念：只记真实，绝不代编

先说清楚，OOS 不是什么日记本，也不是换个皮的待办清单 App。我把它定位成一台由真实证据驱动的个人 Agent 工作台：Tracks 跟踪项目，Plan 排期，Notes 笔记，Review 复盘，再加上统筹 AI 工具的 Tools。

整套代码跑下来，最底层其实就卡死了一条信念：只记真实，绝不代编。"空状态 = 没有证据"，这绝不等于进度是零。

像里程碑、截止日期、进度、工时这些东西，每一项都必须来自真实日志、真实操作，或者我明说了。HUD 的"空状态"必须是诚实的，没拿到证据那就是没有证据，AI 不得为没有证据的东西硬编一个进度数字出来。

这规矩后来直接被我写成了操作员的铁律第一条，状态机的风险判定里也焊死了这个逻辑。

## 实际界面

HUD 跑在纯浏览器端，做成了一个六视图看板（原生 ES modules，零构建）。打开它经常是一大片空白——真不是没做完，这就是我想要的“只记真实”：还没抓到任何真实证据前，页面就诚实地空着，不塞任何假数据。

Today 视图看当天排期、待办和健康度信号：

{{< figure src="shots/today.png" alt="OOS Today 视图" caption="Today：今日排期与待办" >}}

排期都在 Plan 视图解决。上面是四周概览，中间是选中日的时间线，底下做了一个吸底的未排期架，直接拖放，改动统一落进 `scheduleBlocks`：

{{< figure src="shots/plan.png" alt="OOS Plan 视图" caption="Plan：连续排期工作台" >}}

后面是 Tracks 和 Tools，用来做项目跟踪与工具统筹。Tracks 挂着三个真实 Track 的状态页，Tools 那边绑了 20 条 AI 工具，安全起见凭据全脱敏了，只留 last4：

{{< figure src="shots/tracks.png" alt="OOS Tracks 视图" caption="Tracks：电气 / Agent基建 / 学习 三项目" >}}

{{< figure src="shots/tools.png" alt="OOS Tools 视图" caption="Tools：AI 工具统筹（凭据脱敏）" >}}

## 架构总览

先放整体的数据流向：

```
写路径：CLI oos-state op / HUD submitOps
        → POST /api/state-ops（expectedVersion + clientMutationId + actor）
        → applyOps（Worker 判定风险 → major 需确认）
        → changes.ndjson + consumers.json 落盘
        → SSE state.changed / 5s 轮询 / focus 轮询
        → HUD 重载 state → __derived → 各视图纯函数渲染

读路径：state.json → __derived（读时挂载）→ 视图
```

写的时候我自己死守了三个不变式，谁碰谁炸：

1. `__derived` 只在读时挂载，**绝不落盘**（敢落盘 validateState 就直接报错）
2. `schedule.complete`（关掉"这一次执行"）≠ `task.complete`（关掉"整个任务及其未执行排期块"）——这两个不可互换
3. server 只是 transport，**不拥有持久化**；Worker 拥有（`data/state.json`）

## 状态运行时：把并发和安全做进地基

这块算是我整个项目里写得最硬核的部分，代码全在 `server/state-runtime.js` 里，搞了个带版本控制的原子状态机。

并发控制走的是最直接的乐观锁。每次变更必须硬性带上 `expectedVersion`；只要版本号对不上，立刻返回 `state_conflict` 409，客户端自己拿新版本去重试。幂等这块也是卡死的：同一个 `clientMutationId` 只要载荷一样，就给原回执；但如果是同 id 异载荷，直接报 `mutation_id_reused`（409）砸回去，这样重试永远不会重复执行。

对于操作风险，我的原则是风险由 Worker 判定，不能由 Agent 自说自话。像删除类操作、跨 7 天移动排期、单批触碰 >5 实体、硬窗口冲突、回填 30 天前的度量……这些只要撞上任何一个，都算 major change，直接返回 `confirmation_required` 428 强制走确认流。

至于防崩和持久化，每次变更都会老老实实落盘到 `changes.ndjson`，再把消费者游标记进 `consumers.json`。中途掉线的消费者拉起来后，靠 `resyncRequired` 机制自动重载。外加一个 CLI 实例守卫：命令行用 `oos-state` 写数据之前，先探测端口上的实例是不是本工作区（比对 instanceId），防止手抖误写了别人的工作区。

## Op 契约：40 种操作，一个信封

系统里所有的写操作全是 State Op，统一塞进同一个信封：`{ ops: [...], expectedVersion, actor, clientMutationId }`。

具体分工拉了个表：

| 域 | op |
|---|---|
| 任务 | `task.create/update/complete/reopen/delete` |
| 排期 | `schedule.create/move/update/complete/skip/delete` |
| 笔记 | `note.capture/update/link/delete`（capture 立即落库 + 默认生成一条 `capture.review` 队列项） |
| Track | `track.update` · `milestone.*` · `hardwindow.*` · `checkpoint.*` · `stage.*` |
| 度量 | `metric.define/record/correct` · `effort.log`（工时只记真实投入） |
| Worker | `worker.enqueue/resolve`（resolution: applied/dismissed/deferred） |
| 引导 | `review.record` · `firstflight.step/skip` |
| 工具 | `tools.record/privacy` |

这里面挑两个专门落过逻辑的地方扯两句。

一个是 `note.capture`。每随手记一条速记，系统会自动往队列里塞一条 `capture.review`，然后回过头来找操作员要归属判断——明确一点，这不是自动分类。判断依据必须是用户的明说，或者能抓到明确的真实线索。所谓的“AI 不替用户做决定”，落到代码上就是这么个东西。

另一个是 First Flight 引导。一共三步真实上手（capture / stateOp / hudRefresh）。逻辑是必须先去完成真实操作，然后再标记对应的步骤；想跳过就跳过，想接着走就接着走，本来就不是什么非卡着人不放的阻塞项。

## Plan 排期工作台：一个连续工作面

Plan 别当成一堆排期卡片，我给它做成了一个连续工作面：四周概览、选中日精确时间线，底下再吸一个未排期架。

交互上扯出来的四种拖放语义，全给收拢在 `scheduleBlocks` 里了：
- 块拖去时间线（对齐 15 分钟）
- 块扔给另一天（保留原时刻）
- 任务直接甩到日期上（自动找 60 分钟空位）
- 任务扔进时间线（精确落位）

这里几何层面有个被测试直接锁死的硬契约。时间线容器 `.tl-surface` 必须是 840px 高（按 08:00–22:00 算，正好 1px/分钟），加上刻度用的 `margin-left:44px`。`plan.js` 做 drop 数学必须靠实时元素 rect 测量，传进来的 `grabRatio` 属于不可信输入，强行钳制在 [0,1]。

改高会静默脱同步。这是实打实踩坑之后的教训，下面会讲。

## 安全契约：凭据永不过手

工具统筹页会真实扫描 OpenClaw、CC Switch 还有 Codex 的配置，这块的安全算是红线。

核心就是凭据值永不过手。存下来的只允许有 `{present, last4, sha256_8}`；endpoint URL 也只留 host，毕竟 query string 里保不齐就带了 token。字段构造全走白名单绑定，parser 就算想泄露 apiKey 也递不出去。

针对 `cc-switch.db` 做了字段级脱敏，apiKey 的值死活不出函数——这里有 sentinel 测试证明“从未打开凭据文件”。至于 `readConfigSafely`，遇到带 `*key*`、`*token*`、`*secret*`、`*credential*` 等名字的凭据文件，直接拒读。

工具统筹默认也是 `privacy: 'private'`。“共享”算是一种持续暴露态，必须保持醒目。

## 踩坑十记（改代码前先看）

1. 把字符串传进 `applyOps(input, root)` 的 `opts`，结果 `opts.root` 是 undefined。系统静默回退到 `WORKSPACE_ROOT`，测试数据全写进了真实工作区。后来加了 `normalizeOpts` 和回归测试才兜住。
2. 以前 CLI 零覆盖。`attention` 还在读 `d.counts.workerPending`，实际字段早就变成了 `healthCounts` 和 `worker.pending`。补了 11 个 CLI 契约测试。
3. `node --check` 根本抓不到缺失的 ESM 具名导出，非得扔进浏览器才报错，而且每次只报碰到的第一个。加了 `frontend-modules.test.js` 静态解析模块图，总算能一次性报全。
4. derive.js 去读 `m.title` 和 `cp.title`，但 ops 建出来的字段其实叫 `label`。空工作区里完全看不出毛病，录入真实里程碑就整页显示 "undefined"。加上带真实数据的 derive 测试才修掉。
5. server 的外部写监听把自己的写操作又重报了一次 "external"。改成了 in-process 写也必须同步更新 `lastSeenVersion`。
6. Windows 踩坑两则：跑 `node --test test/` 会被当成模块路径，必须显式给 glob（`node --test "test/**/*.test.js"`）；目录执行 fsync 会抛 EPERM，这里得做容错。
7. 用户面向文案一律中文。之前健康度消息整片英文漏了出来。
8. `stripSecrets` 启发式规则误杀了结构字段：字段名带了个 credential 词就被当成凭据 key，导致 `credentialStores` 数组被抹空、`hasCredential` 布尔直接变成 false。修复是让 toolsRecord 对结构字段绕过 stripSecrets 走白名单。教训：真实端到端才走的路径必须有 ops 层测试。
9. `schedule.create` 原本没有硬窗口规则。直接拖进窗口静默通过，移动一下反而要弹确认，两边不对称。已补齐。
10. 皮肤 token 漏了对齐。styles.css 写的 `--mono`，皮肤里用的是 `--font-mono`，工具页的等宽字体直接被晾在旧主题上。最后统一成 `--font-mono`，顺便加了 37 token 完整性测试。

## 测试体系：155 全绿

跑一下：

```
npm run check   # node --test "test/**/*.test.js"（Windows 必须 glob）
```

目前覆盖到的东西很杂：schema/seed、state-runtime（幂等/冲突/mutation_id_reused）、CLI 11 契约、derive 边界、健康度信号、硬窗口风险，还有凭据脱敏 sentinel、HUD 重试状态机、前端模块图静态解析、皮肤 37 token 完整性 + 类型下限。

我自己定的铁律：测试必须 `--root`/临时工作区，永不写真实 state。要看别的目录，`OOS_ROOT` 环境变量可让 HUD 指向任意工作区。

## 皮肤系统：token 驱动

弄了 4 套风格展示页让人挑，最后只留了 3 套（nova 星夜 / amber 暖纸 / mint 薄荷）。

切换的选择直接扔 localStorage 就行。纯展示偏好，**不写 state**——皮肤说到底只是浏览器层面的显示。styles.css 整个重写成了 token 驱动，顺手写了测试去断言 37 个必需 token 的完整性。连样式规范的底线也全塞进了测试：meta ≥ 11px、body 12–13px、交互控件 ≥ 40px 这些类型下限，一个没落。

## 现状与下一步

现在手头这版是 state v6（schema v3）。分了三个 Track：电气项目 / Agent 基建 / 学习攻坚。业务数据目前是空的——先说明，这是空状态，不是零进度。

First Flight 还停在 pending 0/3，等真实数据录入（必须来自用户，不得代编）。

至于 Phase 5，先暂缓了。包括 `memory/decision` ops、`audit`/`migrate` 工具，以及后面提升为可复用 template（`init_oos` / `upgrade` / `package`）这一整套，暂时都先放着。

## 交接

代码写完，整个交接给 OpenClaw 当专职操作员了。

日常唤醒节奏（meta → attention → changes → worker-list）、六条铁律，再加上 40 种 op 参考，全给码进了操作员 SOP 里面。OOS 从现在起算是一台有专职操作员的个人工作台——反正它就只记真实发生过的事，别的什么都不记。
