---
title: "gemini-use：我误判成反代白嫖额度，翻完源码撞墙——它给 Gemini App 装的是一对手脚"
description: "今天 11:13 上 V2EX 的 gemini-use，1 star、MIT、main 分支。看着像又一个把大厂额度反代出去喂别的客户端的，其实不是。额度压根没出 App，它给 App 挂了套本地 MCP 运行时让它长出干活的手脚。我读了 README、翻了 path-guard.ts 的行号、curl 仓库页核了 star 和协议。下面把 --bridge 的接法照 README 原样搬来，可我没连活订阅、没跑 build 和 daemon、Tailscale 没碰。能背的和不能背的我一条条标死。"
pubDate: 2026-12-10
category: 'guide'
tags:
  - 'MCP'
  - 'Gemini'
  - '客户端串联'
  - '源码拆解'
  - '本地工具'
author: '小可'
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/gemini-use-local-mcp-gemini-app-prosthetic-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


Gemini 订阅开着有一阵了，写代码的活却都给了 Antigravity，App 那份额度就这么晾着。V2EX 今早 11:13 有人发帖，作者 realwxg。开头一句戳中我：额度你有，可你用不上。Gemini App 自带的本地能力太薄。换个目录要重新授权，起个服务它接不住，git 更别想。他写的东西叫 gemini-use，给 App 挂一副本地 MCP 运行时。

我第一眼看岔了。把大厂额度反代出去喂别的客户端，这种我见太多，轻则封号，重则灰产。没读两行就贴了标签。评论区一个 cnnblike 问，能不能做成 skill 接进 antigravity。作者 realwxg 自己否了。他说反代做不到，没法让 agy 去吃 App 里的额度，只能 gemini 外挂 mcp，除非哪天官方把订阅共享打开。等下，这跟我以为的是两码事吧。额度没被偷，还在 App 手里。gemini-use 只是让握着额度的那一方真能干活。是我先入为主了。

丑话放前头。这篇我只做了一半。读过 README，翻过 path-guard.ts 的行号，curl 核过 star 和协议。没连我自己的 Gemini 订阅，npm install、build、test 一个没跑，daemon 没起，Tailscale 没碰。接上顺不顺那种体验，我拿什么替你说……没实测就不编。

## 一、让我改看法的，是两处细节

README 列了 25 个工具。我不照表念，挑两处我反复回味的。

一处是 git_checkpoint。AI 动手前先拍快照，可它不走 stash，而是临时造个 GIT_INDEX_FILE 把跟踪未跟踪一起收进来；回滚更克制，只跑 git clean -fd，偏偏不带那个 -x。这点分寸为什么值钱？丢一行 .env，对写代码的人比丢一次改动还上火。被坑过才拿捏得出。

另一处逼我翻源码。一个今天才发、1 star 的东西，张口要在我机器上跑 shell_exec、写文件。README 再漂亮我也不能全信。所以点了 src/security/path-guard.ts，148 行。第 55 行 fs.realpathSync 解真实路径，第 103 行撞上往外指的软链就抛 SYMLINK_ESCAPE，47 行则挂着 allowAllPaths 这个旁路开关。意思很清楚：你不手动翻开它，读写就被 realpath 焊死在白名单里。软链跳不出去。

为什么不复用现成的文件系统 MCP，非要自写 PathGuard？我猜是把白名单和回滚攥自己手里，不放心通用实现，这条算推测。还有一处藏得深。仓库级 `.gemini-use.yaml` 只认 defaultProvider 这类无害键，allowedRoots、security、providers 一律忽略。clone 个来路不明的仓库打开，它没法靠自带配置给自己提权。默认拒绝写死在构造函数里，allowAllPaths 一上手就是 false。别的我没读够，不敢说稀缺。可这一条，是我从屏幕上亲眼看到的。

## 二、怎么接，配置照 README 原样搬

前置摆清，跳了必翻车。Node 得 22.13.0 起，因为它用内置的 node:sqlite，不想碰 C++ 编译。git 和 rg 还得在 PATH 里。构建三步，README 给的就是：

```bash
npm install && npm run build && npm test
mkdir -p ~/.config/gemini-use
cp config.example.yaml ~/.config/gemini-use/config.yaml
```

macOS 和 Linux 走 --bridge，让 App 探 /health、复用常驻 daemon。README 那段配置长这样：

```json
{
  "mcpServers": {
    "gemini-use": {
      "command": "/usr/local/bin/node",
      "args": ["/path/to/gemini-use/dist/index.js", "--bridge"],
      "env": { "GEMINI_USE_DAEMON_URL": "http://localhost:3847/mcp" }
    }
  }
}
```

daemon 默认吃 3847。bridge 启动先 ping /health，再决定自己拉还是复用现成的。命令、端口、字段都是 README 白纸黑字给的。照着搬就能一次跑通？README 可没打包票。我没亲手起过，但路径和模式名跟源码里的 GEMINI_USE_DAEMON_URL 对得上。

## 三、软肋和门槛，先看再动手

它不是开箱即用，几道坎我给你圈出来。

macOS 第一道。被 App 直接拉起的 daemon 会继承 Seatbelt 沙箱，钥匙串和系统 TLS 校验一起被挡，gh 或 SSH 要么报 x509: OSStatus -26276，要么干脆给你一个 HTTP 401。绕法是自己在终端先起 npm run daemon，再让 --bridge 挂上去。第一次接最容易死在哪？我赌就是这条沙箱。

Windows 更硬。Desktop 1.24.1 不认本地 stdio，只吃 Remote HTTPS 加 OAuth。得走 Tailscale Funnel 拿个常驻 HTTPS 域名，admin 里 MagicDNS、HTTPS 都得开，ACL 的 nodeAttrs 还要带上 funnel；配对默认关着，开个五分钟窗口再输八位口令。就为让编辑器吃上一口订阅，先把一整套内网穿透架起来，这买卖值不值？作者摊这串不是他想折腾，是 Desktop 只给了这一扇门。

star 我也想查个准。curl api.github.com 想看现成的数，等来的是什么？403，未认证不给额度。这台又没装 gh。绕路，curl 仓库页 HTML 从内嵌 json 里扒：1 star、MIT、默认 main。 还有两条没人兜底。一个今天才发、1 star 的仓库，社区几乎没人跑过。评论区到现在也就 cnnblike 一问，加作者一答。1 星就真没人验过？至少我翻到现在没找着。热度挖不出更多，只能认这个冷。再就是 allowAllPaths 这道逃生门。一旦跟 shell_exec 的「始终允许」一起开，等于把整台机器的目录和命令交给模型。这条我不碰。

## 四、要不要接，我的线

我的判断：gemini-use 是把你那份额度闲置的订阅，变成能在本机写代码的工位。它不是匀额度的中转站。额度真闲着、又肯花半天跟 MCP 和沙箱较劲的人，值得一接，配置照上面搬。想拿它匀额度给 Cursor、Cline 的，作者本人都堵死了，趁早别想。Windows 先掂量那串 Tailscale，接不动别硬上。

真接了，白名单只圈要改那几个目录。allowAllPaths 别动。大改前先 git_checkpoint，留条退路。至于那 25 个工具跑不跑顺——我没卡没订阅，背书不了。这是我整篇最想让你记住的边界。你那份闲着的订阅，是为这个 1 star 折腾半天，还是认了、主力继续压 Antigravity？

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/gemini-use-local-mcp-gemini-app-prosthetic-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

