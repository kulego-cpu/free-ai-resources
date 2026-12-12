---
title: "拆开 Nanbeige4.3-3B：一个 3B 循环变压器，凭什么把权重压到 2.60 GiB 还嘴硬 512K"
description: "官方 GGUF 标 Q4_K_M 2.60 GiB、支持 512K 上下文。我把它的 config 拉下来亲手算了 KV cache 账——8GB 可跑的真正代价，藏在 KV 那一栏，不在权重。"
author: "FreeAI Hub 站长"
category: "架构剖析"
pubDate: 2026-12-12
tags:
  - "Nanbeige"
  - "GGUF"
  - "QAT"
  - "KV cache"
  - "llama.cpp"
  - "looped transformer"
featured: true
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/nanbeige43-3b-qat-gguf-looped-transformer-8gb-kv-reality-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


<img src="https://img.freeaidog.com/images/blog/nanbeige43-3b-architecture.webp" alt="Nanbeige4.3-3B 架构与显存账" />

同一张 HF 卡片上，并排写着两个数。`Q4_K_M` 权重 2.60 GiB，上下文最高 512K。我第一眼就犯嘀咕。3B 的小身子骨，敢报 512K？还想塞进 8GB 卡？这俩数摆一块，要么真有东西，要么文案在赌你没算过账。

我把它的三份 README 和 `config.json` 都拉了下来。没下载那 2.6G 权重去起服务。我核的不是它跑多快，是它报的这套数自不自洽。结论先撂这儿：能站住。但「8GB 可跑」的水分，藏在 KV cache 那一栏，不在权重大小。

## 它怎么把 3B 撑大

先讲结构，这是它敢越级的根。`config.json` 里，`num_hidden_layers` 写 22。旁边另起一行，`num_loops` 写 2。这是 Looped Transformer——同一组 22 层，推理时绕着走两遍，拿循环的深度换掉堆参数的深度。等效走 44 层，权重只存一份。3B 非嵌入参数，凭什么敢跟 9B、15B 一档掰手腕？靠的不是参数量，是这个 loop。

注意力那栏也对得上省字儿的思路。48 个 query 头，`num_key_value_heads` 只给了 8，标准 GQA，KV 直接砍到六分之一。`rope_theta` 拉到 1.2e8。这是给超长上下文备的旋转频率，不是 4K 小模型会用的数。

训练侧官方给的是 OPD，On-Policy Distillation。从它自己那个 33B 蒸下来，卡在 SFT 和 RL 中间那一段。跑分全是官方自报、thinking 模式，覆盖 41 个 benchmark。我专门盯着几项长程的看。Terminal-Bench 2.1 报 68.57。SWE-bench Pro 报 67.85。DeepSWE 报 21.24。再扫它摆在同一行的 ≤4B 基线，DeepSWE 那栏多半在 0 到 0.88 之间爬。这差距……确实扎眼。

有一点我得说白。对手那一列，官方卡用的是脱敏化名，我不替它坐实到底是哪几款在售型号，只引用它给的相对位置。数字我信是它们自己跑出来的。可怎么框、留白哪几列，那是厂商的手笔。

## 我算的那笔 KV 账才是重点

权重大小是明面上的账。真吃显存的，是上下文那段 KV。我拿它 config 里的真值手算了一遍。22 层，8 个 KV 头，`head_dim` 128。FP16 每数算 2 字节。结果摆这儿：65K 上下文，KV cache 约 5.50 GiB。拉满 512K，约 44.0 GiB。

看明白了吗？Q4_K_M 权重才 2.60 GiB。可你要真开 65K 上下文、KV 还留默认 FP16，光 cache 就 5.5G，加权重奔着 8.1G 去。你那张 8GB 卡，装完模型、扣掉系统留底，KV 一涨就顶穿。这跟「2.6G 小模型」给人的错觉，差着一整个数量级。

所以官方那套量化 KV cache，不是花架子。README 表里给 Q4_K_M 标的训练目标，就是 `K: q5_1, V: q5_1`。按我的算式折一下。65K 的 KV，从 5.5G 压到约 1.9G。加权重 2.6G，合起来 4.5G 上下。8GB 卡这才真够得着几万 token 的长会话。所谓 8GB 可跑，前提是它把 KV 也一起量了。你不照它那套 `-ctk q5_1 -ctv q5_1` 开，拿默认 FP16 硬怼长上下文……爆的是你自己。

那 512K 呢？FP16 单是 cache 就 44G，Q8 也得 22G。这不是笔记本的活，是数据中心显存的活。它报 512K 不算吹。可那是另一档硬件，和「2.60G 权重、8GB 能跑」根本不是一个场景。别脑补成在自己游戏本上吞 512K。

## 本地起它，和那条吃不到的加速

路径给得挺全。Ollama 四档都在，最省事的一条：

```bash
ollama run nanbeige/Nanbeige4.3-3B:q4_k_m
```

llama.cpp 走这套。要求 `llama.cpp >= v0.4.0`，且编进 nanbeige 架构支持：

```bash
llama-cli -hf Nanbeige/Nanbeige4.3-3B-GGUF:Q4_K_M \
  --jinja -ngl 99 -fa on -c 32768 \
  -ctk q5_1 -ctv q5_1 \
  --temp 0.6 --top-p 0.95 --top-k 20 \
  --chat-template-kwargs '{"enable_thinking": true, "preserve_thinking": true}'
```

`-fa on` 配 `-ctk`/`-ctv`，才让量化 KV 生效。上面那笔账，已经解释了为什么关键。工具调用官方推荐 `tool_call_format="xml"`。agentic 场景温度给到 1.0，纯问答才回到 0.6。

还有个叫 DFlash2 的东西，值得单拎。它不是普通的自回归草稿，是 block-diffusion 草稿。官方报每轮 1 个锚点，带 7 个候选。GSM8K 接受长度 6.15，MBPP 6.12，综合 4.49。它宣称无损，输出分布对齐原模型。听着很香，对吧？

坑就在接入上。DFlash2 只给了两条路。一条 SGLang，一条 vLLM。vLLM 那边是 `vllm serve` 加 `--speculative-config`，再配 `--gpu-memory-utilization 0.8`。说白了，llama.cpp 和 Ollama 这条个人机器最省事的道，根本吃不到它。这套扩散草稿的解码加速，暂时与你无关。想要那个速度，得把它架进 vLLM 或 SGLang，而那通常意味着一张像样的卡。这跟我在别的新架构上反复撞见的毛病一个样——论文里的加速数字，真要用的路径先把你筛一遍。

## 到底适合谁

手里一张 8GB 卡，想在本地跑个会写代码、会用工具的小 agent。它还得撑得住几万 token 的长会话。这档 Q4_K_M 配量化 KV，是真给了台阶，不是画饼。4.5G 上下的占用，留得住余量。

要是对着 512K 心动，指望笔记本一口吞下整本代码库？醒醒。那是 22G 到 44G KV 的量级。想薅 DFlash2 那几倍提速，先把 vLLM 或 SGLang 架起来。llama.cpp 这条路，暂时没它的份。

我这篇没下载权重去起服务，也没测真实 tok/s，不敢跟你报吞吐。我做的是另一件事。把 `config.json` 的真值，套进 KV 公式算了一遍，验它这套说法对不对得平——2.60G 权重、8GB 可跑、再加量化 KV。账，对得上。它报的长程跑分，我按厂商自报引用，没替它复现。

你要自己拍板，三件事照着核就行。Q4_K_M 是不是真 2.60 GiB？往上还有 Q6_K 3.47、Q8_0 4.13、BF16 7.77 三档，都标在那儿。`num_loops` 是不是真 2？开了 `-ctk q5_1 -ctv q5_1` 之后，你要的那个上下文长度，你那 8GB 卡扛不扛得住？前两件，在 HF 文件列表和 config 里明摆着。第三件，只有你的卡能答。

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/nanbeige43-3b-qat-gguf-looped-transformer-8gb-kv-reality-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

