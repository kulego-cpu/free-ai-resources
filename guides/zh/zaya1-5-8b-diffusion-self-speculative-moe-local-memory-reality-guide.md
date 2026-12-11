---
title: "ZAYA1.5-8B-Diffusion 架构笔记：写着 1.3B 激活，却让你把 9.5B 全塞进显存"
description: "把 Zyphra 官网长文、HF model card、llama.cpp 那个 PR 和 HN 讨论对着过了一遍。一个 8.8B/1.3B 激活的自投机扩散 MoE，SWE-bench Verified 报 61.1%。数据中心很香，本地这张账另有说法。"
pubDate: 2026-12-11
author: FreeAI Hub 站长
category: 架构剖析
tags:
  - 扩散语言模型
  - ZAYA1.5
  - MoE
  - 推测解码
  - 显存
  - 架构剖析
featured: false
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/zaya1-5-8b-diffusion-self-speculative-moe-local-memory-reality-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


Zyphra 在 12 月 10 号放了 ZAYA1.5-8B-Diffusion。HN 走到 145 分。

标题很响：61.1% SWE-bench Verified，比同尺寸快 2.1 倍。

我把官网长文逐段读了，又把 HF model card、prithivMLmods 的 GGUF 仓、还有 llama.cpp 那个 PR 对着过了一遍。先给结论。这篇我不打算夸跑分，我要拆的是它 card 里同时摆着的两个数。1.3B 激活，9.5B checkpoint。对本地的人来说，这俩指向完全相反的东西。

<img src="https://img.freeaidog.com/images/blog/zaya1-5-8b-diffusion-architecture.webp" alt="ZAYA1.5-8B-Diffusion 单前向自投机与激活对常驻显存对比图" />

## 它凭什么叫扩散语言模型

先别急着看跑分，机制没吃透，那些数字都是空的。它和常见的推测解码，根本不是一回事。

普通推测解码，比如官网点名的 DFlash，会另养一个小模型先草拟一串 token、再丢给大模型逐个验；两个模型、两次前向、两套显存。ZAYA1.5 偏不这样——它就一套权重，自己草、自己验，省掉了那个旁观的草稿手。

一个前向里干两件事。当前这批草稿，按自回归方式验一遍。下一批，顺手算好一张共享的 mask canvas。

那 16 个 mask 位是干嘛的？它们是下一轮草稿的底板。这轮接受了几个，canvas 前面就定下来几个，跳过它们，从后面接着取。一张 canvas 喂所有接受长度。官网说这就是比早期单前向设计新的地方，那些设计要为每个长度各备一份草稿。

具体数字我照 card 抄。每轮带 8 个因果验证位、16 个 mask 位，草拟 7 个 token。用他们的 prompt packet 实测，平均每轮只接受 2.2 个。所以一轮真正落定 3.2 个。

还有个 Markov head。一步扩散是各位置独立采样的，canvas 又是在还不知道哪些 token 会被落定之前算的。靠后的草稿位怎么办？会过期。那个 rank-256 的小 head 就在采样时，按前一个 token 修一下 logits，把局部相关性补回来。官网特意提，它在 temperature 1 下也稳得住接受率，不只是贪心时好看。

真正让我停下来的是这句：自投机只落定自回归路径验证过的 token，所以输出分布和纯自回归一模一样。

它赌的是无损提速，不是拿质量换速度。这个取向，我认。

## 跑分这一摊，是厂商自测的，口径他们写了

下面的数全来自 Zyphra 官网和 model card。是他们在 B200 上跑的，不是我这边复现的。口径我一并带出来，你才知道怎么读。

评测 16 项，coding、agentic、reasoning 混着，平均 49.5%。SWE-bench Verified 61.1%。官网摆了对标，Laguna XS 2.1 是 60.2%，而那是它三到四倍大的模型。听着越级？

可 SWE-bench Pro v2 它只有 58.3%，同项 Laguna 77.4。这一局它落后。Terminal-Bench 2.1 它 27.7，和 Ling-3.0-Tiny 打平，这种持平项它没藏，写出来了，加分。

吞吐也交代了。478 条 agentic 和 reasoning prompt，最长 32k。B200 上 FP8，每条最多 4096 输出，关前缀缓存，temperature 1。单请求约 1215 token 每秒。1 到 64 并发，比同权重走自回归快 1.7 到 2.1 倍。128 并发超 25000。

三个批量 demo 最抓眼。100 道仿真，它解 87，对标的 Qwen3.5-4B 加 DFlash 解 38、Ling 解 22。171 个真实 Python bug 复现，它成 132、18 分钟跑完。20 次月底关账，它 17，另两个 9 和 3。

我读到这心里犯嘀咕：它挑的都是谁当对手？Qwen3.5-4B、Ling-3.0-Tiny，清一色子 agent 定位的同门小模型；Laguna 和 Nemotron，它只把不输的那几项摆上桌。数字我信是真跑出来的——可怎么框这些数字、把哪几列留白，是另一回事。这不代表它造假，但它替你预置了第一印象。

## 现在说本地这张账

card 第一行写 8.8B total, 1.3B active。多少人只看了前半句就划走。

这俩数对显存是反的。1.3B 激活，说的是每个 token 只动这么多算力，所以快。可 MoE 要全权重常驻。你没法让专家参数躺在硬盘上按需捡。card 拆得很清楚：核心 8.8B，draft heads 单独再算 0.67B，加进去 9.5B。BF16 下来 41 个分片。

prithivMLmods 量好了：

```text
Zyphra-ZAYA1.5-8B-Diffusion.Q3_K_S.gguf   4.17 GB
Zyphra-ZAYA1.5-8B-Diffusion.Q4_K_M.gguf   5.61 GB   card 标 recommended
Zyphra-ZAYA1.5-8B-Diffusion.Q5_K_M.gguf   6.48 GB
Zyphra-ZAYA1.5-8B-Diffusion.Q8_0.gguf     9.53 GB
Zyphra-ZAYA1.5-8B-Diffusion.BF16.gguf    17.8 GB
```

8GB 消费卡塞 Q4_K_M 的 5.61GB，看着还剩点。可它上下文是 131,072。你真跑长会话，KV cache 涨起来会把那点余量吃干。涨的是注意力全层，不是 1.3B 激活那部分。

HN 里 solarkraft 戳得准：这尺寸搞 MoE 有点浪费，本地最疼的从来是权重得整个待在内存里。bee_rider 更直接，个位数显存能不能跑？文本扩散吃量化吃得怎么样？

这俩我没法替厂商答。card 没给消费卡上的 KV 实测曲线，也没给 8GB 卡挂长上下文的 OOM 边界。舒不舒服，得等有人真去量。

更要紧的一件事：你这张卡真跑起来的，多半压根不是它宣传的那个扩散解码。你信吗？我先把证据摆出来。

我查了 llama.cpp 那个加 ZAYA 的 PR #32071。11 月 18 号合进 master。标题是 model: add Zaya1 8B。正文只落了 base 跑通，顺手修了 SSM_CONV 在 CUDA 上 abort 的坑。它还写明白：先落地 base，GPU 和 speculator 留给后续。

llama.cpp 这条线，目前是自回归在跑 ZAYA1。

那被吹上天的 2.1 倍，到底活在哪？官方给的落地路径，是 vLLM 的一套定制镜像。

```bash
docker run ... vllm/vllm-openai:zaya Zyphra/ZAYA1.5-8B-Diffusion \
  --speculative-config '{"method": "single_forward"}'
# AMD 版 vllm/vllm-openai-rocm:zaya
# DGX Spark 要限流，并发压到 32 以内
```

把这份目标硬件清单从头念一遍：Blackwell、H200、DGX Spark、MI355X。有几张是你机箱里插着的卡？一张都没有。

## 这篇到底想给你什么

要你是数据中心级的卡，或者就想搭个批量跑的子 agent，这模型值得盯。Apache 2.0。官网说训练全程只用开源加自产合成数据，没买数据商任务。权重和 prompt packet 都在 HF。vLLM day-0 支持。那条无损自投机的路子设计得漂亮。接受率靠重复文本撑起来，这个洞察也对。agent 会话里 17% 到 65% 的 token，都落在八 token 以上的重复片段。这正好是它能省的地方。

要你是想在 8GB 卡、或者 16GB 的 Mac 上薅个小而快的编码模型，这篇别当验收单。你现在装得动的，是量化 base 走 llama.cpp 自回归。那 2.1 倍还压在 vLLM 那一侧，到不了你这张消费卡。那它对你就一文不值吗？也不是——一个肯把 5.61GB 的 Apache 2.0 权重摊开、还老实标出持平项的模型，本地值得先拉下来摸两把，只是别冲着那个 2.1 倍去。

等 llama.cpp 把 speculator 补进来，或者有人真去量一把 8GB 卡挂长上下文会不会爆，我会把这篇翻回来重改。

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/zaya1-5-8b-diffusion-self-speculative-moe-local-memory-reality-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

