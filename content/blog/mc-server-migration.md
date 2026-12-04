---
title: "MC 服务器大迁移：从 NAT 机到 VM 的 72 小时"
date: 2026-08-12T00:00:00+08:00
draft: false
tags: ["运维", "MC", "服务器迁移", "MCSM", "FRP", "Docker"]
categories: ["个人项目"]
---

## 背景

我的 MC 服（1.20.1 Fabric，机械动力全家桶）之前一直扔在山东枣庄的一台 NAT 机上跑。配置是 4 核 15G，但因为是 NAT 内网，走公网访问全得死磕 frp 隧道转发。最要命的是，这台机器马上要废弃了。

8 月 10 日到 12 日这几天，我把它整体迁到了一台 VMware 虚拟机里（系统 Debian 13，规格切成了 4 核 / 12G 内存 / 75G SSD）。既然搬了，顺手把管理面板、QQ 机器人和监控体系全部推倒重建了一遍。

写这篇记录一下迁移里踩过的坑，以及最终搞出来的架构。

## 时间线

先拉个流水账：

| 时间 | 事件 |
|------|------|
| 8/10 | 0号机 MC 服开机排障（MCSM v10 API 大坑） |
| 8/11 白天 | 镜像迁移 + 数据打包到 VM 机，MCSM 迁入 |
| 8/11 晚 | 面板打通、LLBot/EasyBot 恢复、假人权限开放 |
| 8/11 深夜 | Dynmap 头像修复 + SSL 证书 + spark 监控 |
| 8/12 | 硬重启后全服务自愈体系（systemd） |

## 架构最终形态

折腾到最后，整套拓扑差不多是这个样子：

```
玩家 ──→ hkmc.ydj001.xyz (SRV → hk.ydj001.xyz:25565) ──→ 香港 frps ──→ 2号机 VM ──→ MC 服 (Docker)
玩家 ──→ hj.wwszxc.tax:31552 (frp 直连，无 SRV) ──→ 2号机 VM（备用入口）

浏览器 ──→ map.ydj001.xyz ──→ 香港 nginx ──→ frp ──→ Dynmap 8123
浏览器 ──→ mcsm.ydj001.xyz ──→ 香港 nginx ──→ frp ──→ MCSM 面板
```

这里提一嘴，免得以后自己回头看犯迷糊：上面链路里的 SRV 和入口是按 2026-08-12 实际 DNS 查询改过来的。SRV 记录其实只有 `hkmc.ydj001.xyz` 有（指向 `hk.ydj001.xyz:25565`）；至于 `mc.ydj001.xyz`，只是套了 Cloudflare 代理的域名，玩家拿客户端直连根本进不来。

实际入口架构（DNS + 连通性实测）：

{{< figure src="srv-arch.png" alt="MC 服务器玩家入口架构图" caption="MC 服务器玩家入口架构（2026-08-12 实测）" >}}

搬家收尾后，2 号机（VM）本地跑着的东西全堆在这儿了：

| 服务 | 容器/进程 | 端口 |
|------|-----------|------|
| MC 服 | mcsmanager-daemon（MCDR + Fabric） | 25565 |
| MCSM 面板 | mcsmanager-web + daemon | 23333 / 24444 |
| EasyBot | easybot 容器 | 5000 |
| LLBot | llbot 容器 | 3081 / 3010 |
| Dynmap | 内嵌 MC 服 | 8123 |
| frp 客户端 | systemd ×2（浙江/香港） | — |
| mihomo 代理 | systemd | 7890 |

## 踩过的坑（按杀伤力排序）

### 1. MCSM v10 不是 v9，API 完全不一样

网上搜出来全是 v9 的老教程。到了 v10，路由跟鉴权全被推倒重写了：

API key 的 header 变成了 `x-request-api-key`，不是以前的 `x-api-key`；想发控制台命令，必须调 `/api/protected_instance/command`，如果还打 `/api/instance/command` 直接甩你一个 404；批量启停对应的是 `/api/instance/multi_open` 和 `multi_stop`；还有 daemon 的 24444 端口，上面只有 WebSocket，发 HTTP 请求全是 404。

最恶心的是它的报错机制。面板界面弹了个“令牌验证失败/权限不足”，我顺着权限查了半天，结果压根不是鉴权的问题——单纯是香港机 nginx 反代端口把 7244 手抖写成了 7344，web 端根本连不上 daemon。报错信息完全在瞎指路。

### 2. Dynmap 头像永远加载不出来

看配置才发现 `skin-url` 默认还指着 `http://skins.minecraft.net/...`，Mojang 多年前就彻底关停这个地址了。

改成 `https://minotar.net/skin/%player%` 走玩家名查皮肤就能好。另外 Dynmap 没有 reload 命令，改完只能重启整个服务器。

### 3. LLBot 硬重启后掉登录

QQ 协议端全这德行。VM 只要硬重启，进程被强杀，腾讯服务端直接把 session 判成异常下线，接着就得重新扫码。不管是 NapCat、Lagrange 还是 LLBot 都逃不掉，真没法根治。眼下只能保证关机前优雅停止容器，再挂个自愈脚本监控报警。

### 4. MCSM 停止后不能立刻启动

调用 `multi_stop` 接口，它返回成功不代表服务已经关干净了。如果紧跟着调 `multi_open`，面板会直接报「实例未处于关闭状态」。中间必须轮询等待，确认进程完全退出、status 变成 0/1 之后才能再起。

### 5. easybot 是"裸容器"

做自愈测试时执行 `docker compose up`，居然报了容器名冲突。翻出来看才发现 easybot 身上根本没有 compose 标签，是个裸跑的容器，不在编排管理里，哪天真挂了 compose 根本拽不起来它。

而且不能直接删。进容器看了一眼，实际挂载点有 5 个，但我这边的 compose 文件里只写了 2 个。要是头铁直接重建，数据库当场就没了。只能先把 compose 里的 volumes 补齐，删掉老容器，再用 compose 重新起一遍。

## 自动化：硬重启后全自动恢复

这次迁移下来，最有价值的产出就是这个 **systemd 自愈服务**（`mc-selfheal.service`）。

核心逻辑全写进脚本，开机直接自动执行：

```bash
# /usr/local/bin/mc-selfheal.sh（开机自动执行）
# 1. 等 Docker 就绪
# 2. docker compose up -d 拉起 3 个栈（bot / mcsmanager / openclaw）
# 3. 确认 4 个关键容器 Up
# 4. 等 MCSM API 就绪
# 5. 确保 MC 实例运行（没跑就 API 拉起）
# 6. 验证 5 个端口（5000/3081/23333/24444/25565）
# 7. 检查 LLBot 登录态（milky API OK = 正常）
```

日志打在 `/var/log/mc-selfheal.log`。实测了 3 次，运行全绿：

```
compose 拉起: /opt/bot
容器 OK: llbot / easybot / mcsmanager-daemon-1 / mcsmanager-web-1
MC 实例运行中 (status=3)
端口 OK: 5000/3081/23333/24444/25565
LLBot 登录态正常 (milky API OK)
```

弄完这个，VM 就算哪天真硬重启了也不慌，MC 服 + 面板 + 机器人 5 分钟内自己全拉回来，我也省得半夜爬起来手动开服。

## 监控体系

日常看服性能主要靠 spark，TPS、内存还有卡顿定位全指望它，真要崩服之前基本都能提前看到趋势。

真躺了就只能去翻 Fabric 自动生成的 `crash-reports/`。看了一眼历史一共 7 份崩溃报告：5 次是假人触发的实体区块迭代 bug，剩下 2 次全是迁移期 IO 搞出来的 tick 卡死。

网页实时地图挂的是 Dynmap（map.ydj001.xyz），配了 Let's Encrypt 正式证书，之前坏掉的玩家头像也顺手修完了。

## 经验总结

折腾完回头看：

1. 迁移的核心从来不是“搬数据”，而是“重建可维护性”。数据拿 tar 随手打包一下就能搬，但 API 鉴权、compose 归属、自愈脚本这些理顺了才是长期价值。
2. 遇到误导性报错先查链路。比如面板弹个“令牌失败”，先去看 nginx 端口、frp 隧道通不通，别一头扎进鉴权代码里。
3. 删容器前必须核对 compose 与实际配置。volumes、网络、env 哪怕差了一个，数据可能当场就没了。
4. 对 QQ 协议端要认命，接受它“硬重启掉登录”。能优雅停就优雅停，不能就做好检测报警。

服务器迁移至此告一段落。MC 服、面板、机器人、监控、自愈，全部就位。
