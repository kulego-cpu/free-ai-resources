---
title: 'OpenRouter 零元编码 MoE 通道实查：recursive/flint-v1.1:free 接口字段与客户端挂载'
description: '2026-12-03 上线 OpenRouter 的 recursive/flint-v1.1:free 提供 262,144 上下文与 BF16 原生精度，总参数 39.8B、单步激活约 2.5B。对照 OpenRouter 模型端点实时 JSON，拆清工具调用参数、隐式缓存关闭的代价，以及 Cherry Studio 与 Cline 的真实挂载配置。'
pubDate: 2026-12-07
category: 'guide'
tags:
  - 'OpenRouter'
  - '免费API'
  - 'MoE'
  - 'Cline'
  - 'CherryStudio'
author: '小可'
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/openrouter-recursive-flint-v1-1-free-coding-moe-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


2026-12-03 上午，OpenRouter 上新了两个零费用编码通道：`recursive/flint-v1.1:free` 与跳转别名 `~recursive/flint-latest:free`。

我拉了一遍 `/api/v1/models` 和 `endpoints` 接口。没拿个人密钥压测吞吐。接口返回的 `latency_last_30m` 与 `throughput_last_30m` 目前也都是 `null`。下面用到的字段规格，全部对着实时 JSON 核对。

免费池跑 `bf16` 原精度，挺少见。多数免费端点早被压到 4-bit 了。代价是 `supports_implicit_caching` 给成了 `false`。真丢进 Cline 跑几十轮长对话，后面八成要卡。

---

## 一、 先看 endpoints JSON 的四个字段

`Flint 1.1` 来自 Recursive，采用 Apache 2.0 开源协议，总参数 39.8B，单步激活约 2.5B。MoE 每步只激活 2.5B，推理开销本身就低。上游敢在免费池开 `bf16`，账大概是这么算的。

对照 `openrouter.ai/api/v1/models/recursive/flint-v1.1:free/endpoints` 返回的载荷，四个字段最关键：

- 上下文与输出上限：`context_length` 为 262,144。`max_completion_tokens` 给到 235,929。中型仓库目录树加报错栈塞进去，窗口足够宽。
- 工具调用能力：`supports_tool_choice` 下四个开关全为 `true`。包含 `none`、`auto`、`required` 与 `function`。`supported_parameters` 同步覆盖 `tools`、`response_format` 与 `reasoning`。
- 精度与审查策略：上游提供方标为 `Recursive`，标签 `recursive/bf16`。`is_moderated` 为 `false`。过去一天可用率维持在 100。
- 隐式缓存开关：`supports_implicit_caching` 为 `false`。前缀 KV Cache 不会自动复用。这真的够用吗？长对话下开销很快会暴露。

网上流传的 `SWE-bench` 与 `Terminal-Bench` 高分，我本地没跑过验证集。这里只认接口字段。第三方分数不背书。

---

## 二、 频控叠无缓存，账不好算

接进桌面工具前，先算清频控账。OpenRouter 对 `:free` 后缀设了硬限制：每分钟最多 20 次请求。账户累计充值不满 10 美元，日上限只有 50 次。充够 10 美元才放宽到 1,000 次。

麻烦出在限流叠上无缓存。

在 Cline 或 OpenCode 里改几行代码，Agent 动辄读文件、跑单测、看日志。一个需求走七八个来回很常见。没充过 10 美元的号，刷完六七个小任务就见底了。更要命的是没有隐式缓存。每轮就算只多两千 token 终端输出，前面十万 token 上下文也得重算 prefill。账单不扣美元，高峰期排队照样卡死节奏——这种等待你忍得了？

拿它跑单轮脚本生成、报错栈排查，或者当主力 429 时的备胎，确实顺手。指望靠零元号顶替全天重度订阅？50 次日限额根本扛不住。

---

## 三、 Cherry Studio 和 Cline 怎么填

该端点走标准 OpenAI 兼容协议。不用在本地架反代网关，桌面端填好 `base_url` 和模型 ID 就能通。

以 Cherry Studio 或 Cline 自定义节点为例：

```json
{
  "provider": "openai-compatible",
  "base_url": "https://openrouter.ai/api/v1",
  "api_key": "sk-or-v1-替换为你的OpenRouter密钥",
  "model": "recursive/flint-v1.1:free",
  "fallback_model": "~recursive/flint-latest:free",
  "max_tokens": 8192
}
```

这里顺手配了兜底写法。支持备选线路的话，建议把 `~recursive/flint-latest:free` 填在 fallback 位。`recursive/flint-v1.1:free` 锁死 2026-12-02 这版权重。行为稳定。而 `~recursive/flint-latest:free` 是跳转别名——新版发布会自动切换，旧节点波动时能少改一次配置。

想先用 `curl` 测通链路再往编辑器里填密钥？一行命令就够了：

```bash
curl -sS https://openrouter.ai/api/v1/chat/completions \
  -H "Authorization: Bearer $OPENROUTER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "recursive/flint-v1.1:free",
    "messages": [{"role": "user", "content": "Output only HTTP 200 OK."}],
    "max_tokens": 32
  }'
```

记得别把 `max_tokens` 留空。端点默认允许吐出接近 23.6 万 token。提示词一旦把模型绕进长推理死循环，单次响应就能吃满整分钟超时窗口。手动锁在 8192 到 16384 之间，稳妥得多。

---

## 四、 这端点适合当备胎

比起免费池里另一批 1M 窗口的封闭测试路由，这套通道胜在 Apache 2.0 开源底座、未做 4-bit 降质的 `bf16` 部署，以及完整的四态 `tool_choice`。

短板也直接：未充值账户 50 RPD，连续编排根本不够。无隐式缓存会让长上下文首字偏慢。`input_modalities` 只有纯文本 `text`，截图报错直接报错。至于高并发能不能扛？官方 `latency_last_30m` 现在还是 `null`，没数据，不下结论。

把 `recursive/flint-v1.1:free` 放进备用路由表。主力报错 429 时切过去写单文件函数或查终端日志，这是最合理的用法。全天候多文件重构，先测完首字延迟再说。

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/openrouter-recursive-flint-v1-1-free-coding-moe-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

