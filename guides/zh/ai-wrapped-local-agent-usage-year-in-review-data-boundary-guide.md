---
title: "ai-wrapped：把全年 AI 用量丢给本地 Agent 拼成卡片，本机只读是真，但出图那一下数据要出门"
description: "Z40 的这个 2026 AI 年鉴，扫你机器上 Claude Code、Cursor、Codex、Gemini CLI 一堆工具的使用日志，让本地 Agent 汇总、出一套卡片。我读完了它 125 行 skill.md，扒了那枚 14229 行的明文 run.js，也翻了作者自己的边界声明。哪些是真脱敏、哪一步数据其实上了云，这篇掰开说。"
author: "FreeAI Hub 站长"
category: "架构剖析"
pubDate: 2026-12-15
tags:
  - "AI usage stats"
  - "MCP"
  - "local-first"
  - "coding agent"
  - "data boundary"
  - "Z40"
featured: true
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/ai-wrapped-local-agent-usage-year-in-review-data-boundary-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


<img src="https://img.freeaidog.com/images/blog/ai-wrapped-architecture.webp" alt="ai-wrapped 数据流与本地只读边界" />

年底了，有个挺应景的东西叫 ai-wrapped。它把你这台机器上大大小小的 AI 工具留下的本地日志扒出来。Claude Code、Cursor、Codex、Antigravity、Gemini CLI、Ollama、LM Studio，都在列。拼成一份你这一年和 AI 并肩的年度卡片。免登录，网页出图。

它到底是个什么东西？说白。它不是 GitHub 上能 clone 的开源项目。我 curl 了 GitHub 的仓库搜索，z40 ai-wrapped、z40 wrapped，一个对应库都没搜到。它是这么个结构：一个 hosted 网页 `ai-wrapped.z40.io`，再加一枚能直接 curl 下来跑的命令行脚本 `cli/run.js`。

跑起来两条路。一条挂成 MCP server，交给 Agent 代劳：

```bash
claude mcp add z40-ai-wrapped -- sh -c 'f=$(mktemp) && curl -fsSL https://ai-wrapped.z40.io/cli/run.js -o "$f" && exec node "$f" --mcp'
```

另一条不想动全局配置的，走 CLI：

```bash
curl -fsSL https://ai-wrapped.z40.io/cli/run.js | node - --open
```

我 curl 了那枚 run.js。566 KB、14229 行。开头就是 `'use strict'`，再一句 Self-contained, unobfuscated, zero-install runner。没压缩，没混淆。这点得给它记一笔。它没让你闭着眼 pipe 给 node，而是给了你能先下下来审、确认没问题再跑的余地。这一万四千行，你愿意花几分钟先审吗？skill.md 里也写了审计优先、装 MCP 严格可选、随时 `claude mcp remove` 拆掉。比那种偷偷联网的玩具厚道。

## 出卡片那一下，数据得走一趟云

它最该被掰清的，是那句 local-first、read-only、本机只读，到底兑现到哪一步？

先说哪些它真守得住。skill.md 顶上的铁律写得具体。绝不读 `.env`、`auth.json`、`oauth_creds.json`，或任何 credential、secret 文件。绝不采集、存储、上传原始聊天 prompt。这部分我信。

负责读盘的那套，产出的是聚合后的东西。用了多少 token，哪些时间戳，哪些模型家族，还有 `package.json`、`pyproject.toml` 里的依赖名。网页那边它也写明，只提交匿名汇总指标用于文案和趋势基准。账单 csv 更只在浏览器本地解析。V2EX 作者自己帖子也复述了这套边界。所以「它不偷密钥、不搬你对话原文」这个结论，站得住。

可本机只读，不等于什么都留在本机。你最后要看到那套卡片，出图那一步得把匿名聚合后的 payload 交给它那个 hosted 网页去渲染。作者原话很坦白——只在网页生成卡片时，会发一份不含个人信息的匿名汇总，用来生成文案和趋势基准。注意「趋势基准」这四个字。要跟全站的人比谁用得猛、比出排名，就意味着你这份匿名统计得进到它服务端，去跟别人合流。这算不算数据出了门？

还有个设计值得多看。skill.md 专门立了一条 Anti-Cloning。绝不让 Agent 自己画卡片、生成 HTML/SVG，必须把数据 handoff 回官方网页渲染。这规矩名义上防伪造、防各家 Agent 画得乱七八糟。可它顺带也焊死了一件事：你没法纯本地把这份年鉴做出来。想出那四张图，就得回到 z40 的域名。说它防伪造，我信，Anti-Cloning 那条写得死死的。可它顺手也把渲染焊在了自家域名上。你想纯本地出图？出不了。这层我不替它洗。

## 工程上确实下了功夫，还有个好玩的递归

撇开边界，它扫得是真全。我对着 skill.md 数了下它点的日志源。Claude Code、Codex、OpenCode、Antigravity、Cursor Local、Gemini CLI、AI Studio、Pi。还有 Hermes 的 state.db、OpenClaw 的 sessions jsonl、GitHub Copilot CLI 的 session-store.db。

不光读日志。它翻本地 `.git` 的 commit author 和 trailer，把 Devin、Codex Cloud、Jules、Cursor Background 这类云端 agent 的痕迹认出来，再扫 git 分支前缀。要更全还能 `gh search prs`。不过它强调这一步只存匿名计数，repo 名、PR 标题、diff 一概不落。这套脱敏的分寸感，比多数号称本地统计的东西讲究，不是吗？

扫完它默认在 `~/z40-ai-wrapped/` 落四个文件。一个完整可重开的链接。一个匿名 JSON。一份能丢进 Obsidian 的 Markdown 年报。还有个权限 0600 的私有 recovery 文件，存 reportId 和同步码。跨设备、跨年累积就靠这几个。

最好玩的是作者自曝那段。他说 11 月底以来一直拿 Gemini 写这个工具本身，烧了太多 token。等跑自己年度报告时，Gemini 占 42%、Antigravity 占 39%，直接冲上榜首。为了统计年度用量，顺手完成一次递归式自我刷榜。这不正是它扒得太深的证据？还扒出他全年 137 个深夜、最晚到凌晨 04:59，以及一个 41 天没舍得 `/clear` 的窗口。这种自曝比官方卖点可信，也说明这套扫描确实扒得进你的真实使用痕迹。

## 要不要跑，几条摆明面

先认清定位。这是 z40 的一个 hosted 产品，不是你能自己 fork 自托管的开源件。跑它，等于用「本机读盘、只上传匿名聚合」换来的便利，去它家域名出图。它自己也带会员体系。skill.md 里让 Agent 去推断你是 free、Pro、Max 还是按量 API。所以这年鉴既是给用户的工具，也是 z40 往自己产品线上引的一次流。冲这两点，它还谈得上中立统计吗？

几条我摆这儿。你受得了「把不含聊天原文的匿名用量交给云端服务出图」，那它这套脱敏比同行细，脚本还能先下下来审，跑一次年底盘点不亏。你要数据一点不能出门呢？那出卡片必上传这步就够你 pass，去找纯本地渲染的——只是别指望它那套卡片和趋势基准。

还有我得交代。我 curl 了 skill.md、官网和 run.js，确认了 14229 行明文、GitHub 无仓库、作者那份边界声明。但我没真跑那枚 run.js，没生成自己的年鉴，也没逐行审完那一万四千行。脱敏逻辑我是照它的铁律转述，不是验完代码下的结论。这你得分清。

真要上手，安全起见的顺序是这样。别直接 pipe。先把脚本下下来，扫一眼它到底读哪些路径、往哪发，审完再跑。

```bash
curl -fsSL https://ai-wrapped.z40.io/cli/run.js -o /tmp/z40.js
node /tmp/z40.js --open
```

说穿了，它就是把散在一堆工具里、平时没人回头看的 AI 足迹，攒成一组能晒的卡片。这份方便值不值得拿匿名统计上云去换，你自己掂。它把脚本摊出来，能让你先审再跑，这点比一堆闷头联网的玩具强。但也仅此一点，别替它多夸。那一万四千行到底干不干净，下下来扫一眼，别替作者那句 read-only 背书。审完想要那四张图，就让它出门一趟；不放心，就别用。跑不跑、让它出不出这趟门，是你的事，我不替你下结论。

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/ai-wrapped-local-agent-usage-year-in-review-data-boundary-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

