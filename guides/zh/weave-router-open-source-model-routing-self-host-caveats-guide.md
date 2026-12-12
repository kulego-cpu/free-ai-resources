---
title: "Weave Router：想白嫖智能路由前，先看清你自托管默认起的那个 stub"
description: "六千星的逐请求选模型代理，npx 一条命令挂进 Claude Code、Codex、Copilot。我把 README 和自托管段翻到底，又扒了那条 216 分的 Show HN——白嫖能嫖到的，和嫖不到的，分别在哪儿。"
author: "FreeAI Hub 站长"
category: "架构剖析"
pubDate: 2026-12-12
tags:
  - "model routing"
  - "Claude Code"
  - "Codex"
  - "Cursor"
  - "prompt cache"
  - "self-hosted"
featured: true
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/weave-router-open-source-model-routing-self-host-caveats-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


<img src="https://img.freeaidog.com/images/blog/weave-router-architecture.webp" alt="Weave Router 架构与自托管边界" />

先把能白嫖的和嫖不到的，分开摆。

Weave Router 是个逐请求挑模型的代理。兼容 Anthropic、OpenAI、Gemini 三种 API，能直接挂进你手上的编码工具。仓库是真火。我 curl 了 GitHub API。6137 星，312 fork，还开着 534 个 issue。纯 Go，最近一次 push 就在今天。`npx @weave-os/router --claude` 跑一条命令，它就去改你的工具配置。

仓库描述自己挂着口号。每个 prompt 在 50 毫秒内路由到对的模型，端点一换，成本砍四到七成。这行话我按厂商自报引。我没 docker 起过它，没拿真 key 跑吞吐。那 50 毫秒、那四到七成，是它营销口径里的事。

我关心的是另一件更具体的。你真按它的文档自托管，会捞到什么？这才是「白嫖」二字成不成立的地方。

## 自托管那段，我读了三遍

它确实给了全自托管的路，不是空话。Docker、Go 1.26、一个你自己的 provider key、一份本地代码。四样齐了，跑 `make full-setup`。router 起在 `localhost:8080`，面板走同端口的 `/ui`。provider key 单独留在 `.env.local`，不进库明文。这条路上，路由这层软件是 Apache-2.0 开源、不要钱。

这是「白嫖」唯一站得住的那半句。可这半句到底值多少？翻到 self-hosted HMM 那节，我停下来了。

它挑模型，靠一个 HMM 分类器。可文档写得很直白：自托管那个可选 HMM，是个精简版、冻结版。不含托管服务里的训练，不含在线学习，也没有 registry。

更扎心的是下一句。本地 compose 起来时，默认挂的是一个 `smoke/hmmstub` 桩分类器。它把你每一轮对话，都塞进同一个路由组。

你品品这是什么意思。你自托管、默认状态、啥额外操作没做，它压根不智能路由。所有请求进一个组，等于套了个透明转发壳子。想要真路由，得手动 `make up-hmm` 换上那个 sidecar——而文档给这行命令也标了 `local dev only`，本地开发专用。

能白嫖到的，是一个能挂工具、走你自己 key 的开源代理壳。想白嫖到「每轮帮你挑对模型」那个核心卖点，自托管默认给你的是降级货。真引擎是冻结旧版，连跑都还挂在 local-dev 标签下面。

还有个尾巴，藏在架构图注释里。HMM sidecar 要配一个兼容的 embedding 服务，它默认配置直接去调 Google 的 embedding API。你以为纯本地的一整套，智能路由那半截，默认还在往外发请求。

## 这套账真正会炸的地方，是缓存

我去扒了那条 216 分的 Show HN。评论区最硬的一批质疑，全砸在同一个点上——prompt cache。

有人一句话点破：你这样来回换模型，缓存命中率就垮了。编码助手最吃的就是缓存，这玩意儿最后折成账单，是省还是亏？有人拿缓存的 5 分钟 TTL 说事，说一个对话里掺的模型越多，你主动吞下的缓存未命中就越多。做长链 agentic 编码的那个更直接。Claude Code 这类，是重度依赖 prompt cache 的长会话。你在 proxy 层中途切模型，代价压不住。还有人追问——有没有 A/B，有没有 benchmark？找不到。

这不是黑子挑刺。路由要频繁换模型，缓存要死死黏住同一个模型。俩目标天生打架，这是物理矛盾。

作者 adchurch 在帖子里被问急了，反复给同一个回答：我们是 cache-aware 的。一旦开始用某个模型，再切走的阈值会被抬得很高。得先让缓存未命中的代价，被省下来的钱盖过，才值得切。他给的典型数字是，一个主 agent 循环，通常落在 1 到 3 个模型之间。

我信他做了这层设计。可这也顺带戳了营销那句「每请求路由」的洞——真要做缓存友好，一个会话多半就锁在一两个模型上，压根没在你脑补的那样每轮横跳。这跟「无脑全开放路由」给人的画面，是两码事。那到底还算不算智能路由？

## 它省的到底是谁的钱

有条线必须说清楚，不然「白嫖」就成了误导。

它省钱，靠的不是绕开你的 Claude 或 Codex 订阅。作者答得很实：你有 Claude/Codex 订阅，它就用你的订阅，路由决策时把补贴价一并算进去。只有你没订阅、或额度用尽，才回退到 API 计费。有订阅、又判断该走 Claude 的时候呢？他说这层路由差不多就是个透明直通。按你平时的 claude 用法正常计费。

那钱省在哪？省在把简单的子任务、丢给子 agent 的活，路由到便宜的开源模型，而不是全程用顶配啃。它没把你的订阅白嫖成无限 API。

评论区就有人追问：程序化地经 Claude Code 路由，会不会被封号？作者强调走的是订阅正常通路。可这层风险到底怎么划，帖子里没个权威结论。我没法替他确认。

它自家的 hosted 版，才是明码标价的省事路线。我跟着 weavemax 那个链接跳过去，停在 weaveos 的 router/max 产品页，200 正常，挂着每月 10 美金、首月免费。自托管省的是路由软件这层的钱。hosted 卖的是「不用自己伺候 HMM、训练、registry」的省心。这两条路，它文档里没藏。

## 该不该上

想在编码工具里加一层能换模型、走自己 key、又不想把请求交给第三方的，自托管是条真路。Apache-2.0，四协议端点，`/v1/route` 还能只看不发地试路由决策。骨架是干净的。

冲着「免费白嫖智能路由」来的，得先接住三盆冷水。默认自托管的智能那部分是关的，stub 把所有请求塞一组。要开真 HMM，那是冻结旧版、还标着 local-dev。号称本地，embedding 默认照打 Google。这套缓存矛盾是物理的，它靠 cache-aware 压住——而压住的代价，就是别指望每轮真在多模型间横跳。

还有 Cursor 用户单独一条。Cursor 拿它自己服务器调你的 base URL，`localhost` 根本打不通。要么用 hosted，要么你自托管得有个公网可达的地址。而且 Cursor 的 BYOK，还要它的付费席位。这一条你踩了吗？

我翻到底的判断是这样：这是个架构诚实、工程也火的真项目，自托管的开源壳子确实给到了。可把「自托管」四个字，等同于「白嫖到它主打的智能路由」，那是营销读法，不是文档读法。文档自己写了默认是个 stub。这句话，比仓库描述里那四到七成实在得多。

真要动手，我下一步会先本地 `--codex --local` 挂起来，拿一个有订阅、一个没订阅的 key，各跑一段长会话。看它到底第几轮切模型，切完缓存掉多少。这个，只有你自己的账单能回答。

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/weave-router-open-source-model-routing-self-host-caveats-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

