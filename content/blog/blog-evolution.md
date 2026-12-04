---
title: "博客进化论：从零评论区到 Twikoo 留言板"
slug: "blog-evolution"
date: 2026-07-29
description: "一天之内，一个个人博客从裸奔到拥有 Umami 统计 + 免登录评论系统，中间踩了哪些坑。"
tags: ["博客", "运维", "Hugo", "Giscus", "Twikoo", "Umami"]
categories: ["技术向"]
---

距离上次发文过去了一周。这整整一周我基本没写什么新东西，**全在折腾博客本身**。大概每个建站的人都得走这一遭——站点刚搭好，手就闲不住，总琢磨着怎么让它更完整一点。

这篇权当是今天的折腾实录，顺便留个索引。

---

## 一、早晨的 P0 轮改进

早上 8 点爬起来，对着博客修了一圈基础问题：

### 1. SSH 密钥代替密码登录

原先 deploy-blog.ps1 里还在用 sshpass 塞明文密码，换成 SSH 密钥认证：

```bash
ssh-keygen -t ed25519 -C 'blog-deploy'
```

公钥扔进 1 号机的 `~/.ssh/authorized_keys`。

然后死活连不上。翻了半天日志和配置，才发现 `/etc/ssh/sshd_config` 里面赫然写着 `PubkeyAuthentication no`——Ubuntu 默认镜像装的，也不知道啥时候被关了。改回 `yes` 顺手重启 sshd：

```bash
sed -i 's/^PubkeyAuthentication no/PubkeyAuthentication yes/' /etc/ssh/sshd_config
systemctl restart sshd
```

这才连上。

### 2. author 配置统一

之前作者信息两头塞，`params.toml` 和 `languages.zh-cn.toml` 里各有一块。把它们统统收归到 `[author]` 块，`languages.zh-cn.toml` 只留纯语言文本。

### 3. QR 弹窗修复

文章页分享按钮里，点微信/QQ 弹不出二维码。排查了下，调用的 `qrcode.js` 根本没丢进去，补齐文件搞定。

### 4. SVG 资源 + 头像缩放

手搓了 `background.svg` 和 `featured.svg` 用来顶替默认背景和封面。顺便把文章页头像被 CSS 撑得过大的问题修了。

### 5. deploy-blog.ps1 修 bug

脚本里 `# 跳过精细清理` 后面的注释带了 `<>()`，导致 PowerShell 直接报语法错误，改掉后总算正常跑了。

## 二、给博客插上统计——Umami

统计选了 Umami，主要就是图它能自托管、够轻量、没广告，而且隐私友好。搭起来也是老一套：Docker + PostgreSQL。

直接塞在 1 号机（香港 VPS），开了 `--network host` 跑在 3000 端口。外层用 Nginx 反代到 `umami.ydj001.xyz`，顺手用 Certbot 自动配了 SSL。

顺便记个坑。进去后台想加站点，结果那个界面有个 UI bug，按钮死活点不了。懒得跟前端较劲，最后直接用 Python 脚本调 API 强行把站点建了，拿到 Website ID 扔进 `params.toml`：

```toml
[umamiAnalytics]
  domain = "umami.ydj001.xyz"
  websiteid = "75aa75e3-a861-4492-91bb-a74666bd0f3c"
```

现在每篇文章的访问数据都能正常统计了。

## 三、评论系统的两轮尝试

### 第一轮：Giscus（已弃用）

一开始选了 Giscus。它基于 GitHub Discussions，但要求访客必须有 GitHub 账号才能留言。

部署的时候卡在一个很离谱的地方：GitHub 设置里的 Discussions 复选框死活勾不上。在浏览器里点了 30 多次毫无反应，换 CDP WebSocket 操作直接被 403 拒绝，本地又没装 Playwright 模块。费了半天劲，最后硬发了个 PATCH 请求去提交表单才算完事：

```javascript
// 用 fetch 直接提交表单
fetch('/settings/update', {
  method: 'PATCH',
  headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
  body: `authenticity_token=${token}&discussions_enabled=true`
});
```

结果搞完才反应过来：这个仓库之前压根没开启 Discussions 功能，勾选提交之后才真正创建出来。

虽然 Giscus 最终跑起来了，但有人提醒了一句：留言必须先登 GitHub，对个人博客来说门槛确实有点高。想了想，决定推倒重来。

### 第二轮：Twikoo（目前方案）

换成了 Twikoo。不用登录，读者随手填个昵称就能发评论，放个人博客更合适。

服务端跑在 Docker 上：

```bash
# Docker 一行启动
docker run -d --name twikoo \
  -e TWIKOO_THROTTLE=1000 \
  -p 127.0.0.1:8181:8080 \
  -v /opt/twikoo/data:/app/data \
  --restart unless-stopped \
  imaegoo/twikoo:latest
```

拉镜像时 Docker Hub 直连超时（香港 VPS 老毛病了），改用 DaoCloud 镜像 `docker.m.daocloud.io/imaegoo/twikoo` 搞定。

接着用 Nginx 反代到 `twikoo.ydj001.xyz`，顺手配上 HTTPS 证书：

```bash
certbot --nginx -d twikoo.ydj001.xyz
```

前端部分，改动 `layouts/partials/comments.html`：

```html
<div id="twikoo"></div>
<script src="https://cdn.jsdelivr.net/npm/twikoo@1.7.15/dist/twikoo.all.min.js"></script>
<script>
twikoo.init({
  envId: "https://twikoo.ydj001.xyz",
  el: "#twikoo",
});
</script>
```

中间碰了个坑：最初引的是 `cdn.staticfile.org` 的 CDN 链接，一直 404，查了下才发现他们源里根本没有 1.7.15 这个版本，换回 `cdn.jsdelivr.net` 才加载出来。

顺手把之前 Giscus 的配置和模板全删了，配置文件清爽不少：

```toml
# 现在的 params.toml 评论配置
[comments]
  enable = true
```

### 留言板独立页面

文章评论区搞好后，我又单独弄了个 `/message/` 页面当留言板，塞进同一个 Twikoo，挂到博客导航栏上。平时如果想聊点跟具体文章没关系的事，可以直接去那边留。

## 四、现在博客的架构

忙活完一圈，目前整套东西跑起来大概是这么个结构：

```text
ydj001.xyz（Cloudflare 橙色云 → 香港 VPS）
├── Nginx（反代所有子域名）
│   ├── ydj001.xyz → Hugo 静态文件
│   ├── umami.ydj001.xyz → Umami (Docker :3000)
│   └── twikoo.ydj001.xyz → Twikoo (Docker :8181)
├── SSH 密钥认证（deploy-blog.ps1）
├── Let's Encrypt SSL（Certbot 自动续期）
└── GitHub → 博客源码仓库
```

## 五、学到了什么

1. 踩得最大的坑：GitHub Settings 页面的复选框全是 React 控制的，鼠标点上去根本触发不了真正的提交，搞了半天还得直接调 API。以后任何 GitHub 设置页面的操作，我都优先想 API 方案了。
2. 香港 VPS 连 Docker Hub 经常超时，备一个国内镜像源（如 `docker.m.daocloud.io`）是必要的。
3. CDN 资源真不能想当然抓来就用 staticfile.org，踩了坑才知道得先 verify 一下该版本是否存在。相比之下，jsDelivr 和 unpkg 更靠谱。
4. `PubkeyAuthentication no`——要是哪天 SSH 密钥死活不生效，先怀疑这个。
5. 免登录 > 需登录。对个人博客来说，访客少一个步骤就多一分留下评论的可能。

---

今天这套“基建”成果先记到这里。下一篇回到技术分享本身，可能写写 Twikoo 部署细节，或者前段时间的优班答辩 PPT 自动化。
