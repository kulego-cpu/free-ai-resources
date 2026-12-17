---
title: "TokenDot：别再数总 token 了，把「1% 额度能换多少」拉出来，Codex 缩没缩水自己就能验"
description: "V2EX 上有人被 Codex 那种额度不经用的感觉憋了很久，最后靠一个自研开源桌面件 TokenDot 把它量化了——按模型、按周，算每消耗 1% 周额度实际换到多少 token。我读了原帖和 TokenDot 的 GitHub README，扒了它读哪些目录、跟 ccusage 和 CodexBar 比在哪、又有哪些必须交代的盲区。这方法灵在哪、又会在哪儿骗你，拆开说。"
author: "FreeAI Hub 站长"
category: "实操测评"
pubDate: 2026-12-17
tags:
  - "Codex"
  - "Claude Code"
  - "token accounting"
  - "quota"
  - "TokenDot"
  - "open source"
featured: true
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/tokendot-codex-quota-shrink-self-verify-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


<img src="https://img.freeaidog.com/images/blog/tokendot-codex-quota-shrink-self-verify-guide.webp" alt="TokenDot 把 1% 周额度换算成 token 收益的对比逻辑" />

订阅了 200 刀的 Codex 或 Claude Code，用着用着觉得额度不经用。这感觉很多人有，能说明白的没几个。你翻账单只有一个总 token 数——说不出这月是不是被悄悄降了，也答不上同样的钱哪个模型更扛造。V2EX 上 ID 叫 luckyning 的作者被这事憋着。他想了个办法：把每消耗 1% 周额度实际换到多少 token 统计出来，按模型、按周对比。顺手开源了做这事的桌面件，叫 TokenDot。

先把我自己的边界摆前头。我读了他 12-17 那篇原帖，README 也逐字扒了一遍。但我没装 TokenDot，没跑出自己的额度数。下面 6.3 比 6.2 抗用、不如 Claude Code 这些，全是 luckyning 自己贴的。我没验。我只拆方法，不背书。连这篇你也当一手转述看，行吗？

## 为什么总 token 数不顶用，1% 收益率才见真章

最直觉的做法是盯总量。可总量至少被三个变量搅着。这个月项目多不多，每轮 prompt 上下文拖多长，有没有挂几个停不下来的子 agent。用得多，token 走得快。这里头你分不清——是用猛了，还是平台给少了。

TokenDot 换了个分母。它算的是每扣掉 1% 周额度，你这个周期实际到手几个 token。把额度当尺子、token 当读数，周对周比。上个周期 1% 换三万，这个周期只换得动两万，用法却没怎么动。这就不是一句「最近活多」能糊过去的了。

说白了，它把绝对用量换算成了额度收益率。一个说不清的「不经用」，落到一个能横比纵追的具体数上。这一步我觉得值。它把玄学逼成了算术。

## TokenDot 到底接了哪些东西进来

README 写它是个 Apache-2.0 桌面应用。macOS、Windows 10+、Linux AppImage 都有。它直接读本机各 agent 落盘的会话文件。Codex 是 `~/.codex/sessions/`，Claude Code 是 `~/.claude/projects/`。这俩我在别家也常见。剩下的我读时留了个心眼。Kimi Code、OpenCode、DeepSeek Harness，还有个叫 Antigravity 的。它的路径挂在 `~/.gemini/antigravity-cli/conversations/`。陌生名字配这么精确的路径，我凭什么直接替它背书？装机前自己 `ls` 一眼再信。一共六个 agent，改过目录就用环境变量指回去。少接一个，那栏就空给你看。这算 bug，还是就这么设计的？

统计分几层。Usage 按 agent、模型、项目、来源分开算 token 流向。手动敲的、脚本的、子 agent 各归各，再按 API 单价折成估算成本。它自己也存一份历史，免得各 agent 把会话文件滚没了、曲线跟着断。Speed 记 turn time、请求时间、首字时间，拉成 P50 和 P90。Quality 挑中断轮次、API 报错、工具失败，每条链回出事那个 session。Plan limits 盯 5 小时限和周限，Codex 或 Gemini 要全局重置会弹提醒。可重置一放，这周期的对比就断了。

luckyning 贴出来的结论就几句。6.3 Astra 比 6.2 Sol 额度紧一点，却比 6.2 Astra 抗用得多。整体还是不如 Claude Code 扛造。他 Codex 和 Claude Code 都是 200 刀套餐。单人单机一个周期窗口。我拿它当样例，证明这量法跑得通。没当榜单。

它 README 主动摆出 ccusage 和 CodexBar 来对比，省得我当自己捡了宝。ccusage 是命令行工具，号称覆盖约二十个 coding agent。天周月出 token 和成本，还能吐 JSON 喂别的工具。CodexBar 是菜单栏那种，铺到约一百个 provider。可它主要就报限额和重置时间。TokenDot 只接六个 agent。但一条会话，它能翻出用量、成本、速度、报错和限额，赌的是单 agent 挖得深。覆盖面那俩我没装过。可真要装上，我会为一个「1% 换多少」专门换工具吗？

```bash
# Linux 走 AppImage，macOS 拖 .dmg，Windows 跑 installer
# 数据全从本机会话文件读，指错目录就设环境变量顶回去
export CODEX_HOME="$HOME/.codex"
```

## 绕不过去的几条坎

方法再巧也有硬边界。

它只看得见这台机器。这条最坑。作者自己在帖里认了——账号在别的机器或网页用过的，本机记的数就偏低。你要本地加云端混着跑，那张「1% 换多少」的图就是歪的。而且歪得你还看不出来。这条不解决，别拿它当审计铁证。

成本那栏也别当真账。它按 API 单价折，你付的是包月。两个数对不上是常事，可到底差多少算正常？README 没给。它给的是「这堆 token 走 API 值多少」，横向比用得。拿去报销，用不得。

装完可能有一栏是空的，你不点进去它就一直空着。Claude Code 额度要点一步 setup 才显示，Kimi 的限额开关默认关着。这种小门槛 README 写在一角，你会想到去翻吗？开箱不全有数。

隐私这头我给它记一分。README 的 Your data 说库只存数字。token、成本、时长、错误类型，再加会话标题、工作目录和文件路径。它不把 prompt 和回复抄进库。你点开一个会话，它现从 agent 原文件读出来给你看，把看着像密钥的串打码，读完不留。唯一的口子是主动开模型分析。那时评审和报告会引你 prompt 片段当证据，每条最多 120 字符。评审 14 天删，报告按保留期清。默认关着、删得掉，开不开你自己掂量。

## 谁该用、谁别指望它

它是给天天拿这些 agent 干活、都挂在订阅套餐上、又嫌「token 总数」太糙的人用的。你想搞清楚额度流去哪、这周期有没有被暗降、手边模型哪个更扛造，它至少给得出一个能比的数。可你要的是能拿去报销的账单呢？或者用量横跨好几台机器和网页？那它分母就不准，趁早别指望。

真要试，先把几个会话目录指对，Claude Code 那步 setup 别跳。然后让它安安静静记满一个周限的来回，上个周期对这个周期，你才有可比的东西。能收拢到一台机上测，最干净。省得被「只算本机」这条坑了。

6.3 Astra 比 6.2 Sol 紧多少，你的 Claude Code 扛不扛，我这儿没数。那是 luckyning 一个人一台机测的。TokenDot 开源，能装，读的是你自己的会话文件。剩下的账，得在你机器上跑出来才算。只盯总量的人，和盯着 1% 收益率的人，凑一块争「到底缩没缩水」，谁更有底气？

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/tokendot-codex-quota-shrink-self-verify-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

