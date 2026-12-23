---
title: "OpenRouter 把'零留存'拆成能审计的四层，同一周 Anthropic 却在给自服务默认开 30 天留底"
description: "12-21 起，OpenRouter 上线 Verified ZDR，第一天覆盖 127 个模型，把原来只有'提供商自己声明'的标准零留存，抬到'每季独立审计加持续金丝雀'。我把官方 blog 全文、HN 那 56 条争议、以及 Anthropic 同周的 Opus 5.6 留存 changelog 逐行数过。这篇拆清楚 Verified ZDR 到底验的是什么、六条定义哪几条最难做、审计怎么审、以及一堆没被回答好的软肋——从'合法留存还算不算 zero'，到'谁来审审计者'，再到'自营大厂根本不开源码'。"
author: "FreeAI Hub 站长"
category: "架构剖析"
pubDate: 2026-12-23
lang: zh
featured: true
tags: ["openrouter", "verified-zdr", "zero-data-retention", "provider-audit", "privacy", "inference-supply-chain", "tee"]
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/openrouter-verified-zdr-audit-vs-anthropic-default-retention-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


# OpenRouter 把"零留存"拆成能审计的四层，同一周 Anthropic 却在给自服务默认开 30 天留底

先把证据边界说死。这是个配置开关，不是跑分。我不吹"我实测过它"。

我做的，是把 OpenRouter 官方 blog 全文、HN 那条 487 分 56 回复的原帖、还有 Anthropic 同周发的 Opus 5.6 数据留存 changelog，一行一行读下来。凡我下的判断，都标清成立条件。

时间线有意思。12-21，OpenRouter 上线 Verified ZDR。第一天覆盖 127 个模型。同一周，Anthropic 给自服务跑 Opus 5.6，默认留 30 天。Cloudflare 的 AI 页，还悄悄删掉了那句"不拿你的数据训模型"。

一边在收紧，一边在放宽。这不值得拆一下？

<img src="https://img.freeaidog.com/images/blog/openrouter-verified-zdr-audit-vs-anthropic-default-retention-guide.webp" alt="四层信任阶梯与达标路径" />

## Verified ZDR 到底在原来那层之上加了什么

先讲它要补的洞，这是 blog 原话。一条 prompt 穿过提供商的负载均衡、网关、代理、推理引擎、监控栈。任何一环都可能留一份底。

没关的访问日志，开着的 debug，一份 crash dump，一个不过期的缓存，一次流量镜像。作者写得很直白：提供商可以善意地声明 ZDR，却还是因为一次事故把数据留下。

所以合同只说明"提供商答应了什么"。它说明不了"系统实际在干什么"。Verified ZDR 就是在合同之上，再压一层能核验的东西。

它给了四条阶梯。我逐条抄。

Provisional。新来的或未验证的，默认不是 ZDR，也不开，除非你 opt in。

Safety Retention。可以留你的 prompt，但只用于发现、调查、阻止滥用，绝不训练。走不走它由你选。

Standard ZDR。自声明不留不训。OpenRouter 用金丝雀和指纹持续测。

Verified ZDR。标准零留存，再加一份每季独立审计。

## 那六条零留存定义，哪几条最难自证

OpenRouter 的 ZDR 定义是六条。前两条好理解。

内容不写进持久存储。磁盘、对象存储、数据库、数仓、备份，全算。也不写进日志、trace、指标、错误上报。

crash dump 和可观测性工具也在名单里。第三方的不算例外。

真正硬核的是第三条。内存和缓存里的东西，包括 prompt 缓存和 KV 缓存，只能活到服务完这次请求为止。

你想想 MoE 那套 KV offload、前缀复用、专家缓存。它们全是"把内容留在某处省重算"的工程。零留存却要求这些到点即焚。

这条为什么最难？因为它和性能优化天生打架。

第四条：不用于训练、评估、微调、人工审阅。第五条：不发给没向 OpenRouter 披露过的第三方。第六条：法定要求的滥用留存这类例外，必须明列留存时长、显示在线路页上。

## 达标有两条路，第二条藏着一个不对称

第一条，独立审计。想过 Verified ZDR，就得对着那份定义过一次季度独立审计。Modal 是第一个。

第二条，过 Stripe 那套供应商安全评估。点名的有 Google Vertex、Amazon Bedrock、OpenAI。这些自营基础设施的大厂，一般不把 serving 代码对外开审计，所以走这道门槛。

看出那个不对称了吗？

对能开源码的中小提供商，Verified 意味着有人读过你的推理链路。对不开码的自营巨头，同一个词意味着过了一道 Stripe 评估。同一个徽章，两套强度。

不管哪条，所有 Verified 提供商还叠上 OpenRouter 自己的持续金丝雀和指纹测试，并把安全细节公布在提供商页。真要硬件级隔离，走 `:tee` 端点，请求跑在硬件飞地里，连宿主管理员都读不到明文。

## 审计到底审什么，这段能直接抄进你的自查单

åblog 把工艺写得少见的细。我挑能落地的。

只认获批的独立审计机构。每季度重审一次。因为审计是时点快照，系统会变。所有人用同一份定义，换审计方结果含义要一致。

提供商直接付钱给审计方。OpenRouter 不收中介费，你没法从它这儿买到 Verified。完整报告发给提供商的同时也发给 OpenRouter，不经删改。24 个月内跟这家提供商有别的付费关系，必须披露。

审计范围六步，全是工程活。

第一步，从提供商的 ZDR 承诺、架构图、留存策略、文档化例外起步，定范围。第二步，把每条请求从边缘追到引擎再回来，清点每个碰过用户数据的部件。

第三步最狠，逐部件读源码。专门找数据能离开内存的路径：应用日志、访问日志、debug 日志、异常上报和 core dump、数据库缓存队列和对象存储连同过期设置。

还有指标和 trace 里可能夹带内容的 label。镜像、回放、分析、训练管道。以及 hash、fingerprint、embedding、token 计数这类能反推原文的派生数据。

第四步，用只读云权限核线上真实配置，确认部署态和代码一致，不碰任何客户数据。第五步，代码说不清的就索要证据，或塞唯一金丝雀值进去再回头找。

第六步，每个部件打 Compliant、Non-Compliant、还是 Not Determined。

这套东西，任何一个自建推理网关的运维都能拿去当自查单。这才是这篇对你最值钱的副产物。

## 可这词儿本身就漏风：合法留存还算不算零

我把 HN 那 56 条读完，最扎的不是夸，是吵。

吵得最凶的一条：既然说"法定要求的滥用留存"是允许的例外，那还叫 Zero 吗？

有人讽刺说这是 ZDR Lite 和 ZDR Pro。是 Sorta ZDR，和这回是真的 ZDR。

有人干脆要求改名。既然有时确实留，就别叫 zero，叫 Minimal Data Retention，或者叫 Training Prohibited。

CSAM 扫描那条更狠。OpenRouter 另一篇 blog 承认会扫。有评论直接说：只要你在扫、命中还留着，那就不是零留存。你总不能一边扫用户输入，一边端着张零留存的牌。

这裂缝 OpenRouter 在定义里其实承认了。它把安全留存和零留存拆成两个独立开关。Safety Retention 管你能不能容忍一个只做滥用拦截、绝不训练的提供商。Verified ZDR 管审计强度。

逻辑自洽。但 zero 这个词的情感重量，一旦被法定例外撑开一道口子，营销和工程就对不齐了。你买到的到底是零，还是除了明说那几类之外都零？

## 另一记没答好的拳：谁来审审计者

季度快照，那两次审计中间三个月靠什么兜底？靠 canary。

可 canary 只探得到被抽样的流量和部件。有人在帖里损了一句：审计来之前，记得先把那个全量记日志的开关关了。

狠，但点中了软肋。审计是快照，行为是连续的。

再一层，提供商直接付审计方的钱。有人反驳说这是行业标准、正常得很。可另一句顶得也对：是标准，不代表它就不是利益关系。

四大会计所那套声誉制衡，历史上 Enron、Wirecard 也照样塌过。审计不是零风险。它只是把信一家，换成信一家第三方和它的季度快照。这算进步，还是换了个信法？

还有那句吐槽 Stripe 的。让一个自己争议不断的支付商，去当评估别人严不严的标尺，这画面不荒诞吗？

## 对免费 API 的人，这开关到底该不该常开

回到本站读者。你走的多半是免费或廉价中转。最怕的就是随手一句话，同时躺在几家提供商的日志里，哪天喂进训练集。这种事，你防得住吗？

Verified ZDR 给的，正是把这句话的可核验程度往上拧一档。

那要不要设成默认开？我分场景给判断。

闲聊、公开资料、能重造的代码，Standard ZDR 加 canary 这层就够。开 Verified 只是让可选型号从全量缩到 127，还可能更贵，何必。

但你的 prompt 里躺着未发布的合同、病历、客户数据、真代码库时，那个 Verified ZDR only 开关就该开。它藏在隐私设置里，企业管理员还能全组织强制。敏感到极致，直接挑 `:tee`。

还有一件事它没解决，我也说清楚。Verified ZDR 验的是留不留，不是落到哪个国家。评论区一堆人追问请求路由到哪个司法辖区，这功能不答。地域这条线，你得另找 eu 子域或企业路由。

所以它到底是什么？

它没消灭信任，它把信任拆成你能逐层核验的四块：合同、季度审计、持续 canary、硬件飞地。你按需加钱加约束，去买更少的未知。

这比"我们绝不碰你数据"的一句口号诚实。也比"我跑过了所以安全"的幻觉清醒。在一个满屏把 zero 用成形容词、Anthropic 那周还把自服务默认留底开到 30 天的档口，有人肯把承诺变成一张能查的清单——这本身，就值得你把它放进线路筛选器。

凭证都能自行复核：OpenRouter 官方 blog `openrouter.ai/blog/announcements/verified-zdr/`，Anthropic 同周 changelog `claude.com/changelog/claude-opus-5-6-data-retention`，HN 原帖 `news.ycombinator.com/item?id=51012951`。

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/openrouter-verified-zdr-audit-vs-anthropic-default-retention-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

