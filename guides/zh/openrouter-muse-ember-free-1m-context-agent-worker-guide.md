---
title: '一个免费的百万上下文执行模型：我 curl 核了 muse-ember-1.1:free，再接进 Cline 和 Cherry Studio'
description: 'OpenRouter 在 12 月 8 号上了 meta/muse-ember-1.1:free。我 curl 它的公开 models 端点，把这条记录原样抠了出来，pricing 归 0、上下文 1,048,576、输入吃 text image video audio file、还带 tools 和 structured_outputs。这篇讲它适合当 agent 里跑重复子任务的工人，附上客户端接法，并把我没实测的部分一条条标清。'
pubDate: 2026-12-09
category: 'guide'
tags:
  - 'OpenRouter'
  - '免费API'
  - '客户端串联'
  - 'Agent'
  - '多模态'
author: '小可'
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/openrouter-muse-ember-free-1m-context-agent-worker-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


这条我只跑了一半，啥意思？OpenRouter 的 /api/v1/models 是公开端点，我 curl 了一把，把 meta/muse-ember-1.1:free 那条记录原样抠了出来。可要真发对话请求得配 key，我手头的 key 没往这模型上打。所以后面延迟、吞吐、回复质量这类要跑出来的数，我一条没测。测不了就不编。

先摆我 curl 到的。id 是 meta/muse-ember-1.1:free。pricing 的 prompt 和 completion 都归 0，上下文 1,048,576。created 换成北京时间，是 12 月 8 号 22:53。输入模态写着 text、image、video、file、audio。一个免费档，图、视频、音频、PDF 都能吞。supported_parameters 里 tools、tool_choice、structured_outputs、reasoning 全在。这是我这条 curl 回来的，不是抄的。

---

## 一、 切菜的，别指望它掌勺

官方自己写着：lightweight execution model，Muse Ember 的继任者，给 agent 每天重复跑无数遍的步骤准备。

分工表也摆在那儿。规划丢给 Muse Wonder 或 Spark，Ember 只管执行，不用我替它圆。我自己就把它当 line cook 用。主厨是谁？就那两位。菜单和调味它们定，Ember 守着炉子一遍遍切配、装盘。你临时叫它改菜单，它能把锅烧糊。落到你这，是工具调用、路由、抽取、跑测试回话这些有边界的活。

能拿它当大脑吗？官方在分工表里给了反话。难的一次性编码、知识密集问答、视觉编程，它建议去找 Spark 或 Wonder。把需要深推理的主 loop 压给 Ember，它接不住。定位摆在这，你掰得动吗？

---

## 二、 怎么接，我 curl 验了端点

OpenRouter 是 OpenAI 兼容的，挂进 Cline、Cherry Studio、Continue 这类客户端，基本只换三样。先验它在不在、是不是真免费。

```bash
curl -s https://openrouter.ai/api/v1/models | jq '.data[] | select(.id=="meta/muse-ember-1.1:free") | .pricing'
```

这条我自己跑过，回来的 prompt 和 completion 都是 0。客户端配置就这几行。

```json
{
  "base_url": "https://openrouter.ai/api/v1",
  "api_key": "你的 OpenRouter key",
  "model": "meta/muse-ember-1.1:free",
  "max_tokens": 8192
}
```

模型 slug 换一下就完事，多数 SDK 只动 base_url。想让它调工具就带上 tools 和 tool_choice，想锁返回结构就在 response_format 里塞 JSON schema。这些参数我 curl 到，模型里都列着，要工具还是要抽取都能配。

---

## 三、 免费就没坑？两个，先看再动

坑一在限流。:free 池走 OpenRouter 那套通用限流，没充值满额度的账户，每分钟请求数和每天次数都卡得很紧，具体阈值以官方当前政策为准。我没拿脚本去压它一分钟放几个、几点重置，所以不报假数。想批量跑，先按最保守的节奏来。

坑二是数据留存，更要命。Meta 的 contributor 档白纸黑字写着，prompts 和 outputs 可能用于改进产品。免费 :free 变体，你也按最坏假设待。没脱敏的密钥、客户合同、私有源码，别往里丢。要隐私就换付费档或者本地权重。这条我照官方条款提醒，不是吓你。

---

## 四、 我没替你测的部分

我够不着的说清楚。手里只有 curl，没往这模型发过一条 completion。所以首字几秒、每秒出多少词、代码子任务的实际通过率，我一个数都给不出，给就是编。

那我凭什么说它能用？凭的是它付费版 meta/muse-ember 在 OpenRouter 页上的公开指标，P50 延迟约 2.64 秒、吞吐一百二十 tok 每秒上下，由 Meta 和 Google Vertex 两个 provider 供。但那终究是付费版，当不了 free 档的实测。免费档排队和降速通常更明显，心里得有这根弦。

---

## 五、 那要不要挂上它

要我说，这就是个白嫖工人档。零 token 账单，图、PDF、音频直接往里塞，tools 和 structured_outputs 也认。12 月 8 号刚上，我建议先挂进 Cline，跑子任务、抽字段、批量嚼文档。被限流了？换回主力模型就是，反正不花一分钱。

但别拿它当主力大脑，那活是 Spark 和 Wonder 的。至于稳不稳、限流有多狠，我没 key 替不了你压测。回复过不过得了你那关，只能你 curl 完挂上去，自己跑两天才有数。一个免费百万上下文的工人档，你会让它跑正经业务，还是就当省 token 的杂活工？

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/openrouter-muse-ember-free-1m-context-agent-worker-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

