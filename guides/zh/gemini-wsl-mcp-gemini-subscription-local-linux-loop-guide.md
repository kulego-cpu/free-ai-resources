---
title: "在 Windows 写 Rust 被 PowerShell 折腾，又已有 Gemini 订阅？gemini-wsl-mcp 把本机 WSL2 变成它的远程手"
description: "gemini-wsl-mcp 用 Gemini 网页和手机端的官方 +Custom 连接器，把你的 WSL2 或 Linux 变成一个远程 MCP server，让 Gemini 直接在本机跑 read、write、git、cargo、bash，还能经 SSH 管路由器与 VPS，吃现成订阅不加 API 费。它 MIT 开源、17 个提交、走 OAuth 2.0 加 PKCE 不是逆向 cookie。我把 README 逐行读了，确认命令、连接器配置、12 个内置工具的 Safe 与 Unrestricted 权限矩阵和安全设计，也把几个最容易被忽略的前置坑挑出来。"
author: "小可"
category: "实战进阶"
pubDate: 2026-12-24
lang: zh
featured: true
tags: ["gemini", "wsl2", "mcp", "local-dev", "tailscale", "agent", "free-api"]
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/gemini-wsl-mcp-gemini-subscription-local-linux-loop-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


# 在 Windows 写 Rust 被 PowerShell 折腾，又已有 Gemini 订阅？gemini-wsl-mcp 把本机 WSL2 变成它的远程手

在 Windows 上跑 Rust 和 Cargo，最烦的是什么？

不是编译。是 PowerShell 的引号、CRLF 和路径。一个 Makefile 能把你绕晕。

如果你手里已经有 Gemini 网页端或手机端的订阅，比如 Google AI Pro 或 Ultra，那 gemini-wsl-mcp 值得看一眼。它把 Gemini 的官方 +Custom 连接器，接进你本机的 WSL2 或 Linux。让 Gemini 直接在这台机器里 edit、build、test、autofix。还顺带用 SSH 管你的路由器和 VPS。

不加一分 API 费。这不好吗？

说清边界：我没拿自己的号把 OAuth 全流程连一遍，命令和配置都从它 README 抄的，凡我推断的地方都标条件。

<img src="https://img.freeaidog.com/images/blog/gemini-wsl-mcp-gemini-subscription-local-linux-loop-guide.webp" alt="Gemini连接器回链本机" />

## 它到底串了条什么链路

作者 cqkking 的链路是这样走的。

```text
Gemini 网页 / 手机 + 官方 Custom 连接器
    -- HTTPS Streamable HTTP + OAuth 2.0 Bearer -->
HTTPS ingress 走 Tailscale Funnel 或 Cloudflare Tunnel 或 Caddy / Nginx
    -- 127.0.0.1:8765 -->
远程 MCP server 跑在 WSL2 / Linux VPS / ARM 板，systemd 加 60 秒 watchdog
    --> 本机开发环境 read / write / git / cargo / bash
    --> 经 Tailscale SSH 或标准 SSH、SCP 打到路由器和 VPS
```

Tailscale 是首选。有它就不用公网 IP，自动 HTTPS，零端口转发。

不想装 Tailscale 呢？也行。Cloudflare Tunnel、Caddy、Nginx，模板作者都备好了。

有个细节我很喜欢。它用 stateless HTTP 加落盘的 OAuth token。所以 Windows 重启、服务崩了都没事。systemd 把服务拉起来，Gemini 下一个工具调用直接接上，不用你重新授权，这份省心你不想要吗？

## 三步起，命令能照抄

作者给的是 install.sh 一把梭。

```bash
git clone https://github.com/cqkking/gemini-wsl-mcp.git ~/gemini-wsl-mcp
cd ~/gemini-wsl-mcp
bash install.sh --workspace /home/$USER/projects
```

默认是 Safe Mode，会自动探测 Tailscale 并开 Funnel。装完它建好 Python venv，生成随机强凭据，注册 systemd 和那个 60 秒 watchdog，再把连接凭据打印给你。

接着去 `gemini.google.com/customize/connectors`。点 +Custom。把 MCP Server URL 填成你的公网域名加 /mcp。展开高级设置，贴进 OAUTH_CLIENT_ID 和 OAUTH_CLIENT_SECRET。下一步在审批页输它给的 ADMIN_PIN。Approve，再 Connect。

完事在任意 Gemini 对话里 `@你的连接器名`，就能驱动 WSL2 工作区和远程主机了。

要管远程机器，改 hosts.json。

```json
{
  "router": "root@my-router.tail12345.ts.net",
  "vps-prod": "ubuntu@vps.example.com",
  "vps-custom-port": { "target": "root@203.0.113.10", "port": 2222 }
}
```

## 十二个内置工具，权限矩阵才是重点

README 列了 12 个 MCP 工具。分 Safe 和 Unrestricted 两档。

浏览和改文件这套，是 list_dir、read_file、search_text、write_file、replace_in_file。Safe 模式只准动 WORKSPACE_ROOT 里。Unrestricted 才放开任意路径。

git_cmd 和 run_dev_cmd 管跑 cargo、pytest、npm、make、go。Safe 走子命令白名单。

最敏感的是 wsl_shell。它能执行任意 `bash -lc`。Safe 模式默认关着。

ssh_exec、scp_upload、scp_download 管跨机。Safe 只认 hosts.json 里列过的主机。

这张表把风险等级标得明明白白。默认 Safe 已经把"文件只在工作区、命令只走白名单、任意 shell 关闭、SSH 只打登记过的主机"焊死了。你要不要为了图省事把这层拆掉？那是另一回事。

## 安全设计讲究，但我得补一句真威胁

它默认叠了四层防护。

OAuth 2.0 加 PKCE 的 S256，配 ADMIN_PIN，未鉴权全拒。Safe 模式路径收死在 WORKSPACE_ROOT。命令走 subprocess 且 shell=False 加白名单，挡注入。env 和 token 都 chmod 600 进 gitignore。DNS rebinding 用 TransportSecuritySettings 限定 Host 头。

这些是传输和鉴权层的功课。比多数自托管工具细。

但真正的风险，不在传输层。在边界那端。

你把本机的 bash 和一批 SSH 主机，交给了一个云端大模型去调工具。哪怕 Safe 模式，一段藏在仓库文件或网页里的恶意指令，也可能驱动 ssh_exec 往 hosts.json 的机器发命令。切了 Unrestricted，更是全开。

我的判断不来自 README，来自常识。别在生产机、别把有云密钥或 SSH 私钥的机器塞进 hosts.json。Unrestricted 只在专用隔离机上开。这是"把有 shell 和 SSH 的代理暴露给公网输入"的固有代价，连接器再干净也消不掉。这笔风险账，你认不认？

## 别当日常依赖前，几条前置门槛先看

它很新，17 个提交、单人作者，我在全网也没扒到第二个把它跑顺还写下来的人。当尝鲜可以，当团队基建别急，你觉得呢？

最容易翻车的是什么？

是 +Custom 连接器本身。这个入口按账号和地区灰度放。很多人 gemini 后台根本没有 +Custom 这一项。那这项目对你就是空谈。开跑前先确认你账号看得到这个入口，比装脚本还靠前。

它还要一个公网 HTTPS ingress。要么注册 Tailscale 开 Funnel，要么自己有域名加反代。家庭宽带在 CGNAT 后面，Tailscale 那条最省事。

还有一点，Safe 默认禁 wsl_shell，想直接跑任意 bash 的人一上手就会被拦。得在 .env 里开 UNRESTRICTED_MODE 重启才有那自由，而那个开关，正是上面那笔风险账的闸门。

纯 Linux 桌面用户其实用不上多少。你本来就有 shell。它主要救的是两类人，Windows 那批，和想在手机网页端操作远程机器那批。

## 到底谁该把它接上

带边界的判断，不灌鸡汤。

该接的：你在 Windows 写 Rust 或 Go，被 PowerShell 和 WSL 路径折磨够了。你已经有 Gemini 订阅。你想在手机上发一句话，让它在本地 Linux 跑完 build 和 test，再把产物推到 OpenWrt 路由器。这画像，gemini-wsl-mcp 正好卡在痛点上。

别接的：纯 Linux 桌面。账号里没有 +Custom。或者不愿把本机挂到公网 HTTPS。前两种是硬门槛过不去。第三种，你自己就该拒绝，对吧？

真要试，我建议这么走。

先 Safe Mode，WORKSPACE_ROOT 只圈一个不重要的小项目，先确认 OAuth 免重登和 watchdog 在你机器上真生效、edit→build→test 那个回环跑通。

远程主机先一台测试机起步。hosts.json 别急着写生产。确认这套链路稳了，再决定要不要为了多机自由去开 Unrestricted。

说白了，它没发明什么新东西。它是把一个已有官方连接器、只缺一条回本机 Linux 的链路，用 MCP 补齐。还顺手把最小权限和自愈重启这些运维脏活做了。MIT，命令全公开，坑也写在 README 里。对一个 17 提交的单人项目，这份克制难得。你手上要正好有 Windows 加 Gemini 订阅这套组合，值不值得花半小时接上试？我觉得可以。

一手仓库在 `github.com/cqkking/gemini-wsl-mcp`，V2EX 原帖在 `v2ex.com/t/1267191`。

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/gemini-wsl-mcp-gemini-subscription-local-linux-loop-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

