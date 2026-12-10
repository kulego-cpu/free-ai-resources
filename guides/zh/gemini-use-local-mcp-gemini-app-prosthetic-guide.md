---
title: gemini-use 架构笔记：一个三天冲九版、给 Gemini App 接本地义肢的 1 star 运行时
description: 把 gemini-use 的 README、DESIGN.md、九个 release 和源码树对着拆了一遍。它不动额度，是给握着额度的 Gemini App 装一套跨平台 MCP 运行时。从 15 个工具长到 25 个，v0.1.0 评审自曝的 symlink 逃逸和仓库级 RCE 怎么逐个焊死，内置 OAuth 配对里 issue 三号、五号暴露了什么，以及这套东西适合谁。
pubDate: 2026-12-10
author: FreeAI Hub 站长
category: 架构剖析
tags:
  - MCP
  - Gemini
  - 智能体架构
  - OAuth
  - 源码拆解
  - 架构剖析
featured: false
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/gemini-use-local-mcp-gemini-app-prosthetic-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


这三天我盯上了一个才 1 star 的仓库，gemini-use。

V2EX 今早 11:13，作者 realwxg 发帖推它。我第一眼以为是老朋友。又一个把大厂额度反代出来、喂别的客户端的口子。这类我见太多，轻则封号，重则灰产。

读完 README、DESIGN.md、九个 release 和整棵源码树，方向是反的。

它不碰额度。package.json 里作者写得很直白，The local prosthetic body for Gemini App。给 App 装一副本地义肢。额度还在 App 那只手里。gemini-use 干的，是让这只手终于摸得到你本机的文件、终端和 git。

<img src="https://img.freeaidog.com/images/blog/gemini-use-architecture.webp" alt="gemini-use 运行时三段分层拓扑与 PathGuard 边界" />

## 一、版本速度才是它最值得说的地方

建仓 12-07，今天 12-10 已经推到 v0.7.3。三天，九个 release，十五次 commit。

挂着漂亮 README 圈星、三个月不动的坑位货，我刷过太多。这仓库不是。

工具数就是节奏。v0.4.0 内置 15 个。v0.6.0 涨到 21 个。v0.7.0 一口气到 25 个。每个版本的 changelog 都列清加了哪个工具、修了哪个洞、补了几条测试。作者是真拿它干自己的活，顺手开源。

DESIGN.md 让我把它当回事。那是作者手写的 P0 到 P2 规格。里面直接自曝 v0.1.0 原型评审揪出的七个洞：引擎硬编码、路径 symlink 逃逸、无界内存拼接、孤儿进程树泄漏、fs_edit 正则的美元符破坏、git stash create 漏未跟踪文件、还有仓库级配置 RCE。

敢把自家第一版的窟窿一条条写进设计文档，这种行为本身就值得拆。这七个里，哪个最费手？我赌是仓库级 RCE，那不在代码里，在配置边界上。

## 二、PathGuard：白名单焊死，逃生门只留一扇

src/security/path-guard.ts，148 行。

启动时对所有白名单目录跑 fs.realpathSync 归一化。已有文件直接取实化路径，新建文件向上回溯到最近存在的父目录再校验。软链想跳出白名单？第 103 行直接抛 SYMLINK_ESCAPE。

POSIX 根斜杠、Windows 盘符根、APFS 和 NTFS 的大小写不敏感，它都单独特判过。这不是照抄个 startsWith 就交差的护栏。

唯一的旁路是 allowAllPaths。构造函数里一上手就是 false，写死在第 49 行。你不手动翻开，每次读写都被 realpath 焊在白名单里。

仓库级 RCE 那个洞堵得更漂亮。clone 个来路不明的仓库打开，它自带的 .gemini-use.yaml 只准覆盖三个无害键：defaultProvider、defaultIsolation、maxOutputChars。

至于 allowedRoots、allowAllPaths、security、providers、mcpServers、stateDir，这些能提权或塞命令的字段，一律忽略，再记一条 stderr 警告。

我为什么单挑这条讲？因为恶意仓库没法靠自带配置给自己开权限。命根子始终在你那份全局配置里。

## 三、Git 安全网：三个反直觉的细节

git_checkpoint 不走 stash。

它临时造一个 GIT_INDEX_FILE，依次 read-tree HEAD、add -A、write-tree、commit-tree。已跟踪和未跟踪一起，拍进 refs/gemini-use/checkpoints/ 下一个 ref。全程不碰你自己的 stash 栈。

git_rollback 更克制。只跑 git clean -fd，偏偏不带 -x。

这点分寸为什么值得说？丢一行 .env，对写代码的人比丢一次改动还上火。这个不加 -x，是被坑过才拿捏得出的手感。

git_diff 挡参数注入，v0.7.1 专门修过。base ref 只要以短横线开头，直接 INVALID_INPUT 拒掉。同时强制带上 --no-ext-diff 和 --no-textconv，跟 git_inspect 对齐。这条被写进 release 的 Security Fix。

shell 那边同理。macOS 和 Linux 探 zsh、bash、sh，靠 EXIT trap 把当前目录写进一个 0600 的临时文件记 cwd。超时怎么办？process.kill 打负 pgid，连子进程一锅端。

Windows 换 pwsh 或 powershell。taskkill 带 /T /F 收整棵进程树，再开 windowsHide 防闪黑框。孤儿进程那个洞，就是这么填的。

无界内存落在日志缓冲上。内存只留 20% 头加 80% 尾，完整事件流落到 jsonl。重启时对账僵尸进程，类 Unix 查 ps、Windows 查 tasklist。任务状态压在 Node 自带的 node:sqlite 里，零 C++ 编译。代价是 Node 得 22.13.0 起。

## 四、内置 OAuth：社区的 issue 比 README 更说明问题

v0.7.0 塞进一整套内置 OAuth 2.0，为的是把远程 HTTPS 接上 Windows 桌面端。

标准名照 README 念一遍，就知道这不是玩具。RFC 9728 的 oauth-protected-resource。RFC 8414 的 authorization-server。/oauth/register 走 DCR。/oauth/authorize 强制 PKCE S256，加 RFC 8707 的 resource，再加 CSRF。token 和 revoke 齐活。

配对窗口默认关。要连，必须在终端手开一个 5 分钟临时窗。核一个 8 位一次性 passcode，Crockford Base32 编码。撞库就锁，审批通过立刻自关。Token 只存哈希进 oauth.db，明文不落盘。

真正让我信服的，是社区报出来的三个 issue。

issue 三号，@huaiyanchen 报的。Windows 桌面端 1.24.1 的 OAuth 配对死活过不去。

作者 v0.7.2 的修复很见功力。放行三个精确回调域：oauth-redirect、oauth-redirect-sandbox、oauth-redirect-test，全在 googleusercontent 下。但严格限定在非空的 /r/ 和 /a/ 路径里。

泛域 *.googleusercontent.com 呢？照旧拒。带 userinfo 或 fragment 的 URL？也拒。顺手把单客户端的 redirect_uris 上限从 5 提到 10。

我的判断：作者没图省事放开一个泛域。为什么不直接泛域一把梭？图快啊。可他在「让桌面端连得上」和「不给回调开野口子」之间，硬抠了精确边界。

issue 五号更细。OAuth 客户端分 confidential 和 public。v0.7.3 给了两套完全不同的刷新策略。

带 client_secret 的机密客户端，包括 Gemini Desktop App，refresh token 保持稳定，不再每次刷新都轮换。为什么？专治分布式后端并发重试时，误报 reuse_detected 把连接踢断。

public 的 PKCE 客户端反过来，保留严格单次轮换。一旦检测到重用，吊销整个 token 家族。再加一条 family_created_at，把刷新家族硬顶在 90 天。

public 和 confidential 分开处理。这不是抄 OAuth 教程抄得出来的。是他想明白了两类客户端各自的泄露面在哪。

## 五、真配置负载：macOS 一句话，Windows 一整套

macOS 最省事。App 原生连本地 MCP，推荐 --bridge。它会自动探本地 /health，没起就拉起常驻 daemon，多会话复用。

```json
{
  "mcpServers": {
    "gemini-use": {
      "command": "/usr/local/bin/node",
      "args": ["/path/to/gemini-use/dist/index.js", "--bridge"],
      "env": {
        "GEMINI_USE_DAEMON_URL": "http://localhost:3847/mcp"
      }
    }
  }
}
```

构建三步，README 原样。

```bash
npm install
npm run build
npm test
```

有个坎绕不开。daemon 要是被 App 直接拉起，会继承 macOS 的 Seatbelt 沙箱。拿不到登录钥匙串，也拿不到系统 TLS 信任库。跑 gh 或 SSH，报 x509: OSStatus -26276，或者干脆给你一个 HTTP 401。

作者给的解法：在自己终端先 npm run daemon，再让 --bridge 去复用。第一次接，我赌就卡在这。

Windows 才是重头戏。桌面端 1.24.1 只认远程 HTTPS MCP 加 OAuth，本地 stdio 门还没开。想用，就得把 Tailscale Funnel 拖出来拿常驻 HTTPS 域。

```text
node ./dist/index.js remote init
node ./dist/index.js oauth pair
node ./dist/index.js oauth status
node ./dist/index.js oauth revoke-all
```

remote init 一条命令，背后干四件事。起 tailscale funnel --bg 3847 拿固定域名。初始化只存哈希的 oauth.db，用 icacls 收紧 NTFS 权限。把登录静默自启的 GeminiUseDaemon 计划任务建好。443 被占，还能退到 8443。

运维面 oauth 和 service 两组子命令齐全。revoke-all 支持离线一键踢掉所有远端。

这买卖值不值？我算过。为了一口闲着的订阅，先把一整套内网穿透加 OAuth 加开机自启架起来。作者把 Windows 这串写这么长，不是他爱折腾。是官方桌面端只留了这一道门。

## 六、它适合谁，和一条你得记住的命令

先交代我这份判断的资料到哪。对着的是作者的 README、DESIGN.md、package.json 和九个 release 的 changelog，加 issue 三号到五号的正文。

release notes 里全是测试通过数和修复条目。v0.7.1 写测试从 70 涨到 79。v0.4.0 是 13 个 suite、32 条用例。

一个吞吐、延迟的压测基准呢？没贴过。这块目前真没数。谁也别拿我这篇当性能验收。

社区也几乎还没人接上。1 star，1 fork，issue 区只开到五号。一人狂推，三天冲九版，热度还在极早期。

适合谁？手里 Gemini 订阅确实闲着，想把 App 从「只能问一句话」变成本机工位的人。想让 App 直接调度 agy、Claude Code、Codex、Kimi、Aider、t3code 这堆本地 Agent 的人。给 App 接义肢，这才是它真正的定位。

谁趁早别想？拿它把额度反代出来喂 Cursor、Cline 的。作者在评论区亲自堵死这条。额度出不去 App，只能反过来让 gemini 外挂 MCP。

最后一句狠的。它不是白嫖接口的外挂，是一个「有钱没手」的客户端的本地义肢。设计密度，配得上一次认真的架构拆解。

但你要真把它接到公网，动手前先确认一件事。oauth revoke-all 这条命令，你记不记得住它在哪。三天长出来的 OAuth 配对面，敢开默认关的窗，也得留得了一键拔线的门。

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/gemini-use-local-mcp-gemini-app-prosthetic-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

