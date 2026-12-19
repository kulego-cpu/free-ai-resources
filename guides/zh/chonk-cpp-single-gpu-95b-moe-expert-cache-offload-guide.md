---
title: "chonk.cpp 说能在 24GB 3090 上跑 95B，我把它这笔账拆开：那 49.7 GiB 一个字节都没进显存"
description: "12 月 18 号有人发了 chonk.cpp，MIT，标题写单张 24GB RTX 3090 跑 49.7 GiB 的 95B MoE 达 108 tok/s，自称 llama.cpp 的 drop-in 升级。我把它 README、benchmark 表、挂出来的 SHA-256 receipts、补丁栈全抠了一遍，又核了 NemoChonk 的权重体积。账很清楚：49.7 GiB 物理上装不进 24GB 显存，靠的是热专家缓存加内存 offload；而它最值钱的提速，上游 llama.cpp 已经合并了关键那块——作者自己那张受控对照表也认，对已 fitted 的原生版本只剩 5.2%。"
author: "FreeAI Hub 站长"
pubDate: 2026-12-19
category: 架构剖析
tags: ["chonk-cpp", "llama-cpp", "moe", "offload", "rtx-3090"]
lang: zh
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/chonk-cpp-single-gpu-95b-moe-expert-cache-offload-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


## 先算这笔对不上的账

12 月 18 号，有人发了 chonk.cpp，MIT。标题很唬人。单张 24GB 的 RTX 3090，跑 NemoChonk-Nano-95B-A7B——一个 95B、权重 49.7 GiB 的 MoE，diverse 4K 散文 108.2 tok/s。定位写着：llama.cpp 的 drop-in 升级。

我没急着接这个数。49.7 GiB 是 24GB 的两倍多。整个模型连一半都装不进那张显存。所以「24GB 跑 95B」只要是真的，就一定不是字面意思。

那真相在哪？

在 README 那张 What Fits My GPU 表里。我一格格抠完。从 12GB 的 3060 到 48GB 的 A6000，模式那栏全是同一句——GPU hot cache plus Host RAM offload。主机内存呢？64GB 起。意思是显存只搁这一轮点亮的那一小撮专家做热缓存，其余权重躺在内存条上，靠 PCIe 一趟趟搬。只有那张 96GB 的 PRO 6000，模式才翻成 100% VRAM-resident，峰值 55.4 GiB。因为只有那张卡真装得下整份。

所以 108.2 要成立，得两样凑齐。一张 3090，外加一台插满 64GB 内存的机器。这条它写在表里，没写进标题。稀疏 MoE 这么跑要搬内存，我不挑这个。我挑的是标题一字不提，让人以为单张 24GB 就够开干。这算不算误导？我觉得算。

<img src="https://img.freeaidog.com/images/blog/chonk-cpp-single-gpu-95b-moe-expert-cache-offload-guide.webp" alt="热专家进显存余量进内存的两层调度示意" />

## 它能跑，是因为每步只点七个参数

下一个数才是关键。95B 总参，激活只有 7B。

NemoChonk 是 Mixture-of-Experts。一个 token 进来，路由只点亮全部专家里的一小撮去算。其余这轮根本不参与。这就是它能动的根。

chonk 干的事，是把点亮的专家尽量留在显存，没点亮的丢内存。再配一个 mtp 草稿模型做 MTP-2 投机，一次猜好几个 token 再验。README 管这套叫动态专家缓存、重叠 PCIe 预取、选择性 prefill 流。每步要搬要算的量被激活比例压住，所以转得动。

稠密模型呢？作者自己在 README 写了。稠密每个 token 都激活全部权重，专家缓存一层都跳不过，只能回原生 llama.cpp 老路。它能 offload 的，只有稀疏 MoE。

那 49.7 又是怎么来的？我跑去 Hugging Face 把 NemoChonk 预览仓翻了一遍。四个 safetensors 分片，BF16 全下来约 63.3 GB。README 报的 49.7 GiB，是 Q8 主权重配 MXFP4 混合量化之后的档。两笔账对得上。先拿量化把模型从 63 压到 49.7，再靠 offload 摊到显存和内存两层。量化省的是搬运量，offload 省的是显存。谁都没违反物理。

## 最有意思的一处：它把对自己最难看的那版对照也贴了

光自己快不算数，得跟原生比。我把 README 里那节 Controlled Same-Host 抠出来。同机、同权重、跑三次取中位。NemoChonk 在 3090 上。原生 llama.cpp 的 decode 是 37.2，chonk v1.1 拉到 91.3，2.45 倍。prefill 从 764 窜到 1532。这数够漂亮。

但紧跟着第二组，作者主动补了个对自己不利的基线。为什么自打脸？因为上游 llama.cpp 已经把 `--moe-cache-fit` 合进主干了。他把开了这特性的原生版也当基线重跑。结果 chonk 的 warm decode 只剩 +5.2%，还保住 6/6 逐 token 一致。

那个吓人的 4.39 倍怎么来的？对着没开新特性的老原生版比的。对着已经吃到这块上游优化的现行版，增量掉到个位数百分比。一个作者愿意把对自己不利的那版也贴进 README。这种做法，我读过的同类仓里很少见。

还有一处我留意到了。README 末尾单列一段 External references。别人用不同 prompt、不同机器跑出的独立数字，他也附上，还写明这些不是受控头对头、别跟自己的直接比。Sniper 那节更细。ngram-mod 试到 157.8 tok/s 很高，可在输出第 52 个 token 就跟主路线分叉了。作者怎么处理？修好之前，这条不进 bit-exact 的可信清单。

每个数都挂在 docs/receipts 里带 SHA-256 的回执上。我把 3090 那条 receipt 和它打的 patch 都点开核过。能访问，也对得上。敢把不利基线、把不可比的外部数分开放——光这一手，它的可信度就压过满屏挂着跑赢几倍的项目。

## 真要上手，先过这几道门

装法是一行。curl 管道跑 install.sh，Windows 走 PowerShell。预编译带 CUDA 12.8 和 Vulkan，附 fail-closed 的 SHA256SUMS，出错能分阶段回滚。起来后 chonk_launch.py 自动探显存档位、内存余量、CPU 核数、GGUF 架构，再决定怎么摆。

可你真跑得动吗？门在后头。我按坑的程度排。

最卡的是内存。64GB 起步，缺这条，那张表里 12GB 的 3060 实测只有 18.3 tok/s，慢得没法用。这条比什么补丁都硬。

再一个是版本。它本质是一摞 patch，不是独立二进制。三个补丁按序打，pinned 在某个 llama.cpp commit 上，作者锁的是 80ca635e。后面还带一串往上游回推的 PR。主干一动，你就得重打。这跟装个独立二进制不是一回事。

最后是权重。NemoChonk 是 Mistral 侧 12 月 16 号才挂的预览仓。license 写的是 other，不是宽松的 Apache 或 MIT。商务用之前自己点进 LICENSE 读。这条它替不了你。

仓库 137 星，12 月 18 号刚建，open issue 一只手数得过来，多是构建脚本类，不是质疑类。项目太新，社区还没大规模质疑过那套数字。

所以它的定位，我给一句话。一条专给稀疏 MoE 的显存调度补丁。它把「一张消费卡啃大 MoE」从吹牛做成了有 receipts 能核的工程，前提是你内存够、且不嫌 patch 跟版本绑死。要不要上，先掂量自己插了多少内存。这是第一道门，比那张 3090 还关键。

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/chonk-cpp-single-gpu-95b-moe-expert-cache-offload-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

