---
title: "从零搭个人博客：Hugo + 香港 VPS + Cloudflare + GitHub"
date: 2026-07-23
draft: false
tags: ["hugo", "运维", "建站"]
categories: ["个人项目"]
---

## 为什么整这个

大一那会儿琢磨着找工作，才发现 HR 根本不光看成绩单，手里总得有点拿得出手的东西。

光在 GitHub 上堆一堆代码其实不行，面试官哪有时间逐个翻。还不如弄个干净的技术博客，把竞赛、证书还有项目经历都串起来，这怎么也比在简历上干巴巴写一句“熟悉 Linux”有说服力。

正好手里有台闲着的香港 VPS（1 号机，2C2G，之前买来折腾的），放着也是放着，拿来跑博客刚刚好。

## 方案选型

选型这块我的核心决策就一句：纯静态，零维护，考试周服务器半年不开机都不会挂。

| 方案 | 选不选 | 理由 |
|------|--------|------|
| Halo / WordPress | ❌ | 2G 内存跑动态站浪费，还要操心数据库、更新、安全 |
| Hexo | ❌ | 依赖 Node.js，不想多装一套生态 |
| **Hugo** | **✅** | 一个二进制，构建 100ms，纯静态 = 零维护 |

Halo

## 架构

```
本地 PC (Windows)
Hugo 写文 + 构建
├─ git push → GitHub（源码备份）
└─ scp → 香港 VPS（web 服务）

VPS: Nginx 1.24 + Certbot SSL → Cloudflare（代理）→ ydj001.xyz
```

没选 GitHub Pages 或者 CF Pages，主要还是 VPS 捏在自己手里踏实。后面要是折腾评论区、统计、友链，也就是改个 `nginx.conf` 的事，不用看平台脸色。

## 部署过程

### 1. VPS 基础

上来先把依赖包和防火墙敲进去：

```bash
apt install nginx ufw certbot git unzip -y
ufw allow 22/tcp comment 'SSH'
ufw allow 80/tcp comment 'HTTP'
ufw allow 443/tcp comment 'HTTPS'
ufw --force enable
```

第一次装 UFW 时忘了先开 22，SSH 直接断连（血的教训：防火墙规则必须先加再开）。

### 2. DNS + SSL

域名 `ydj001.xyz` 托管在 Cloudflare。加一条 A 记录指向香港 VPS 公网 IP，开橙色云。

然后申请证书：

```bash
certbot --nginx -d ydj001.xyz -d www.ydj001.xyz
```

后面全自动续期，不用管。

### 3. Hugo 建站

本地用 winget 装环境：

```powershell
winget install Hugo.Hugo.Extended
```

主题选了 PaperMod。跑一遍 `hugo --minify`，112ms 生成 20 个页面，静态站的快乐就在这。

### 4. 自动化部署

懒得每次手动传，直接写个脚本：

```powershell
# deploy-blog.ps1 — 一行命令搞定
hugo --minify
sshpass scp -r public/* root@154.12.85.12:/var/www/ydj001.xyz/
git add -A && git commit -m "deploy" && git push
```

日常流程就变成了：写文章 → 跑脚本，完工。

## 顺手牵了条 FRP 隧道

反正 1 号机带公网 IP，而 0 号机（MC 服务器 / QQ 机器人）还在内网，干脆顺手打个洞。直接在 1 号机装 frps、0 号机装 frpc，把管理面板全穿透出来：

```
bot.ydj001.xyz     → LLBot 管理面板
easybot.ydj001.xyz → EasyBot 管理面板
mcsm.ydj001.xyz    → MC 服务器面板
```

4 条隧道加起来占了不到 3MB 内存。详见上一篇《FRP 隧道》文章。

## 写作流程

日常也就是这么一套流程，敲一行命令扔上去就行：

```
在 Obsidian 写 Markdown
  → powershell -File deploy-blog.ps1
  → 上线 + GitHub 同步 一次搞定
  → 面试官：这人从大一就开始写技术博客
```

## 优缺点

真要挑毛病，这套方案的缺点挺明显：没有后台，也没有手机端，写文章必须在本地编辑，还必须得懂一点 Linux 基础。

不过这些对我来说根本不叫缺点。VPS 本来就是现成的，零额外成本，机器自己完全可控，跑起来后零运行维护。再加上 GitHub commit 记录摆在那，全都是持续学习的证据。

电气 + CAAC 无人机证 + Linux 运维，这组合在同届里已经有区分度了。搭这个博客本身就是能力证明，不是什么额外负担。
