---
title: "chonk.cpp 说能在 24GB 3090 上跑 95B，先别激动：那 49.7 GiB 一个字节都没进显存"
description: "有人发了个 chonk.cpp，标题写单张 24GB RTX 3090 跑 49.7 GiB 的 95B MoE 达 108 tok/s，自称是 llama.cpp 的 drop-in 升级。我把 README、benchmark 表、它挂的 SHA-256 receipts 和补丁栈全读了一遍，又核了模型权重体积。结论：那 49.7 GiB 装不进 24GB 显存，靠的是热专家缓存加大内存 offload；而提速的大头，上游 llama.cpp 已经合并了关键那块，作者自己也在对照表里承认对已 fitted 的原生版本只剩 5.2%。"
author: "FreeAI Hub 站长"
pubDate: 2026-12-19
category: 架构剖析
tags: ["chonk-cpp", "llama-cpp", "moe", "offload", "rtx-3090"]
lang: zh
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/chonk-cpp-single-gpu-95b-moe-expert-cache-offload-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


## 先算一笔对不上的账

12 月 18 号，有人发了 chonk.cpp，MIT 协议。开场数字很唬人。单张 24GB 的 RTX 3090，跑 NemoChonk-Nano-95B-A7B。一个 95B、权重 49.7 GiB 的 MoE，diverse 4K 散文 108.2 tok/s。定位写着：llama.cpp 的 drop-in 升级。

我先不接这个数。49.7 GiB 是 24GB 的两倍多。整个模型连一半都装不进那张显存。所以「24GB 跑 95B」这句只要是真的，就一定不是字面意思。

那真相在哪？

在 README 那张 What Fits My GPU 表里。我一格格看完。从 12GB 的 3060 到 48GB 的 A6000，模式那栏竟是同一句——GPU hot cache plus Host RAM offload。主机内存呢？64GB 起。意思是：显存里只搁这一轮被点亮的那一小撮专家做热缓存，其余权重躺在内存条上，靠 PCIe 一趟趟往里搬。只有那张 96GB 的 PRO 6000，模式才第一次变成 100% VRAM-resident，峰值 55.4 GiB，因为那张卡真装得下。

108.2 要的是两样东西凑齐：一张 3090，加一台插满 64GB 内存的机器。这条它写在表里，没写进标题。这一条，得点出来。稀疏 MoE 这么跑确实要搬内存，我不挑这个；我挑的是标题只字不提，让不知情的人以为单张 24GB 就够。

<img src="https://img.freeaidog.com/images/blog/chonk-cpp-single-gpu-95b-moe-expert-cache-offload-guide.webp" alt="热专家进显存余量进内存的两层调度示意" />

## 它能跑，是因为每步只激活七个参数

下一个数才是关键。95B 总参，激活只有 7B。

NemoChonk 是 Mixture-of-Experts。一个 token 进来，路由只点亮全部专家里的一小撮去算，其余这轮根本不参与。chonk 干的事，是把点亮的专家尽量留在显存，没点亮的丢内存。再配一个 mtp 草稿模型做 MTP-2 投机，一次猜好几个 token 再验。README 管这套叫动态专家缓存、重叠 PCIe 预取、选择性 prefill 流。它在这类模型上转得动，是因为每步要搬要算的量被激活比例压住了。

稠密模型呢？作者自己写了。稠密模型每个 token 都要激活全部权重，专家缓存一层都跳不过，只能回原生 llama.cpp 老路。它能动的，只有稀疏 MoE。

那 49.7 又是怎么凑出来的？我跑去 Hugging Face 核了 NemoChonk 预览仓的体量。四个 safetensors 分片，BF16 加起来约 63.3 GB。README 报的 49.7 GiB，是 Q8 主权重配 MXFP4 混合量化之后的档。两笔账对得上。它先拿量化把模型从 63 压到 49.7，再靠 offload 把这 49.7 摊到显存和内存两层。量化省的是搬运量，offload 省的是显存，谁都没违反物理。

## 最有意思的一处：作者把最难看的那版对照也贴了

光自己快没用，得跟原生比。它有一节 Controlled Same-Host，同机、同权重、跑三次取中位。NemoChonk 在 3090 上。原生 llama.cpp 的 decode 是 37.2，chonk v1.1 拉到 91.3，2.45 倍。prefill 从 764 窜到 1532。

这数够漂亮。但紧跟着第二组，作者主动补了一个对自己不利的基线。上游 llama.cpp 已经把 `--moe-cache-fit` 合进主干了。他把开了这个特性的原生版也当基线重跑一遍，结果是 chonk 的 warm decode 只剩 +5.2%，还保住 6/6 逐 token 一致。

那个 4.39 倍怎么来的？对着没开新特性的老原生版比的。对着已经吃到这块上游优化的当前版，增量掉到个位数百分比。一个作者愿意把对自己不利的那一版也贴进 README。我读到的同类项目里，这样做的很少。

他还有一处处理我留意到了。README 末尾还单列一段 External references，把别人用不同 prompt、不同机器跑出的独立数字附上。并写明：这些不是受控头对头，别跟自己的直接比。Sniper 那节更细。ngram-mod 试到 157.8 tok/s，很高，可在输出第 52 个 token 就跟主路线分叉了。作者怎么处理？修好之前，这条不进 bit-exact 的可信清单。

我没法验那个 5.2% 到底准不准，因为我跑不了。但它每个数都挂在 docs/receipts 里带 SHA-256 的回执文件，我点开过 3090 那条和它打的 patch，都能访问。可读性和可核对性这块，它做得比满屏跑赢几倍的项目扎实。

## 真要上手，先过这几道门

装法是一行。curl 管道跑 install.sh，Windows 走 PowerShell。预编译带 CUDA 12.8 和 Vulkan，附 fail-closed 的 SHA256SUMS，出错能分阶段回滚。起来后 chonk_launch.py 自动探显存档位、内存余量、CPU 核数、GGUF 架构，再决定怎么摆。

可你真跑得动吗？门在后头。

最卡的是内存。64GB 起步，缺这条，12GB 那档实测只有 18.3 tok/s，慢得没法用。

再一个是版本。它本质是一摞 patch，三个补丁按序打在一个 pinned 的 llama.cpp commit 上，作者锁的是 80ca635e，外带回推上游的 PR 队列。主干一动，你就得重打。这跟装个独立二进制不是一回事。

最后是权重。NemoChonk 是 Mistral 侧 12 月 16 号才挂的预览仓。license 写的是 other，不是宽松的 Apache 或 MIT。商务用之前自己点进 LICENSE 读。

仓库 137 星，12 月 18 号刚建，open issue 一只手数得过来，目前多是构建脚本类、不是质疑类。项目太新，社区还没大规模质疑过那套数字。

我手上没 3090，那 49.7 GiB 也没下。下面每个数都是读出来的，一个都不是我复现的。要不要跟着把稀疏 MoE 挪到单卡，先掂量你那台机器的内存够不够——够，再谈装不装。

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/chonk-cpp-single-gpu-95b-moe-expert-cache-offload-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

