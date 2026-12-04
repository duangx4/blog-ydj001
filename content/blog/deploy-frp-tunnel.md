---
title: "用 FRP 隧道打通 0 号机的 Web 管理面板"
date: 2026-07-23
draft: false
tags: ["frp", "运维", "内网穿透"]
categories: ["个人项目"]
---

## 背景

我手里有台 0 号服务器，在山东枣庄，走的是 NAT 内网。平时上面挂着 MC 服务器、QQ 机器人，外加几个 Docker 管理面板。因为是 NAT，端口受限，人在外面根本直接摸不到管理后台。

之前图省事用过 Cloudflare Tunnel。延迟偏高就算了，关键是每个服务都得单独拉一条隧道，太折腾。

## 方案：FRP 双机隧道

思路没啥花样。1 号机在香港、有公网 IP，直接拿去做 FRP 服务端；0 号机跑 FRP 客户端，中间拉一条内网穿透隧道。

## 部署

### 1号机（服务端）

服务端直接在 1 号机上装：

```bash
# 下载安装
wget https://github.com/fatedier/frp/releases/download/v0.61.2/frp_0.61.2_linux_amd64.tar.gz
tar xzf frp_0.61.2_linux_amd64.tar.gz
cp frp_0.61.2_linux_amd64/frps /usr/local/bin/frps

# 配置 /etc/frp/frps.toml
bindPort = 7000
auth.token = "your-token"
webServer.port = 7500

# systemd 服务
systemctl enable --now frps
```

### 0号机（客户端）

0 号机这边配好客户端跑起来就行：

```bash
# 配置 /etc/frp/frpc.toml
serverAddr = "1号机IP"
serverPort = 7000
auth.token = "your-token"

[[proxies]]
name = "mcsm"
type = "tcp"
localIP = "127.0.0.1"
localPort = 23333
remotePort = 7233
```

### Nginx 反代到子域名

剩下的就是在 1 号机的 Nginx 上做反代，把 `mcsm.ydj001.xyz` 反代到 `127.0.0.1:7233`，`easybot.ydj001.xyz` 反代到 `127.0.0.1:7050`，等等。

## 效果

现在所有管理后台直接走 `*.ydj001.xyz` 子域名访问，再也不用记那些乱七八糟的端口号，运营商端口也根本不用开。而且开销小得离谱，挂着 4 条隧道，内存占用居然还不到 3MB。
