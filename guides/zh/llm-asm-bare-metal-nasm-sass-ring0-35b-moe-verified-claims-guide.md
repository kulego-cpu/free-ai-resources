---
title: "llm.asm：一个 8422 星的裸机汇编 AI OS，代码是真的，可那些 Verified 数字只有作者自己验过"
description: "有人用纯 x86-64 汇编加手搓 Ampere SASS，写了个零 Linux、零 CUDA 的 Ring-0 系统，号称单张 3090 跑 Qwen4-35B-A3B 到 145 到 150 tok/s。我把仓库扒了一遍——文件、贡献者、今天的 commit，还有那条 HN。能亲眼核的硬料和只能信作者的自报数，这篇分开摆。"
author: "FreeAI Hub 站长"
category: "架构剖析"
pubDate: 2026-12-15
tags:
  - "bare-metal"
  - "x86-64 assembly"
  - "NVIDIA SASS"
  - "llama.cpp"
  - "MoE"
  - "UEFI"
featured: true
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/llm-asm-bare-metal-nasm-sass-ring0-35b-moe-verified-claims-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


<img src="https://img.freeaidog.com/images/blog/llm-asm-architecture.webp" alt="llm.asm 裸机架构与可核边界" />

先摆一件反常识的事。这个项目的 HN 帖，只有 3 分，0 条评论。我 curl 了那条 item 确认过。可它的 GitHub 仓库，我同一时间扒出来是 8422 星、1258 fork、1054 个文件、MIT。一个号称纯汇编、裸机跑 35B MoE 的东西，围观的人几乎等于零。一个 8422 星的仓库，HN 冷成这样，正常吗？这个反差，比它任何一条性能数字都更值得先聊。

llm.asm 想干的，是把现代 AI 栈那几 G 的 Linux、Python、PyTorch、CUDA 运行时、内核驱动，全砍掉。换成一个纯 x86-64 NASM 写的 UEFI Ring-0 可执行文件。冷硅上直接点亮 GPU，跑一个大模型，还让模型能反过来改这个 OS、现场编本地 app。标语叫 Beyond Linux, Beyond CUDA, Beyond the Operating System。

我的态度很直接。这种「从零手搓一切」的东西，先别跪，也先别骂，扒一遍仓库再说。扒完你会发现它分两条线。一条我眼睛能对上——文件、贡献者、今天这些 commit。另一条只有作者自己跑过。这两条混一起摆，不就是被人牵着鼻子走？

## 我核到的硬料

先说眼睛能查的东西。这些不用跑它，你打开仓库就能对。

文件规模不假。我拉了 git tree——1054 个 blob。其中 167 个 .asm、166 个 .inc、272 个 .py、26 个 .c。最大那个 `kernels_sm120_decode.asm`，单文件 350 KB。这不是 README 配几张图的空壳，是上万行汇编堆出来的。

它也不是一个人在吹。contributors 拉出来八个往上。主作者 alesha-pro 151 次提交。往后 JayYun98 53、Afloat16 31、StephenGenusa 27、KevinGriffin-new 25、bschrib 25，还有 jpr5、qsb300。一个手搓 SASS 的项目能养住十来个持续署名的贡献者，这很少见。

最让我改看法的是 commit 内容。我翻了今天 12-15 的记录，连着十几条全是这种粒度——

```text
fix(math): reconstruct exp_f64 across the finite range
fix(sampling): recover stable softmax at tiny temperatures
fix(export): quantize subnormal FP32 Q8 scales without overflow
fix(verify): honor FP32 Qwen3.5 block scales
fix(verify): reject failed Qwen3.5 emulator runs
```

这种提交，刷 star 的项目写得出吗？写不出来。它在抠什么？subnormal 浮点、有限域、低温 softmax 数值稳定。全是别人根本懒得碰的边角。就这一条，我倾向于信它底层真在跑、真在算。

仓库还横跨七个模块，每个标了精确字节。01 是 33,248 B 的 Qwen3 CPU 引擎。02 是 50,668 B 的可启动 CPU 裸机 OS。04 是 75,424 B 的 AMD SVM Type-1 hypervisor。06 是 119,256 B、19,363 行 NASM 的零预装 app 系统。它给了 `make verify-static`，验零动态库、零 libc、栈不可执行。每个模块还配 scripts 和 tests 里的 differential parity、ISA 检查。这套自我校验的骨架，是摆出来给人跑的。

## 可那些数字，全是它自己验的

接下来这层，只能信作者。我一条条标清。

README 有节标题直接叫 Verified Bare-Metal Performance。下面一张表。单张 RTX 3090、显存 22,398 比 24,576 MiB，装 Qwen4-35B-A3B、64K 上下文。短上下文解码 145 到 150 tok/s，峰值 153.5。prefill 3,093 tok/s。还有一行 SASS Audit——26,641 个指令槽、0 violations，由它自带的 sass-toolchain 数出来。底下 Linux 静态 ELF 对比 llama.cpp CUDA，写解码 +46.3%、prefill +9.8%。CPU 那张表也写比 llama.cpp 快 18% 到 36%。

问题在哪？这个 Verified，是它自己那套 verifier 给的 Verified，不是第三方复核的。那个 0 violations，是它自己的工具数的。那个 +46%，是它自己的机器跑的。而这条仓库 HN 只有 3 分、没人讨论。意味着社区基本没有第二台机器、第二个人去跑它、去对它的数。README 甚至在第 18 行留着一句没填的占位注释，大意是以后把裸机 live coding 和热重载的演示视频放这儿——到现在还是空的。

还有个更根上的怀疑，得替读者问一句。一个仓库同时干七件硬核底层事。裸机 GPU 推理。Type-1 虚拟化里 live-patch Linux 内核错误。eBPF 里塞一个 INT8 循环网络做安全守卫。还要从零训 MiniGPT、self-evolving。这野心，是不是大得有点反常？单拎任何一件，都够一个团队啃半年。所以就算文件真、commit 真，「每项都做到 README 那个完成度」，是没有外部证据的。这个问号得留着。

## 它到底值不值得你花时间

先分清你最想验哪层。

最省的是 01 那条路。不用 3090，CPU 就能跑。把权重 export 成 `.asmbin`，再 `./build/asm-llm -m ... --chat -t 16`。README 说 Qwen3-0.6B 在 EPYC 上 126 tok/s。门槛最低，你对 llama.cpp 那个 +18% 到底信不信，撞一下就有数。

至于 3090 裸机跑 35B MoE 那句最唬人的——你手里有 24 GB 的卡吗？没有就先别谈。有的话，build 那个 UEFI ISO，q35 加 OVMF、VFIO 把显卡直通进虚拟机，RAM 给到模型体积的 1.5 倍以上。这套搭起来不轻。搭好之前，145 tok/s 就还只是表格里一行字。

星是不是刷的？别急着扣这顶帽子。1054 个文件，十几个署名贡献者，今天还在改 subnormal 溢出——这是真人堆出来的，不是买来的星。

但也别把那一排 Verified 当既成事实。性能、SASS 零违规、self-evolving、七个模块全对齐，全是作者自己证的。HN 那 3 分，就是没人来复现的证据。

最后交个底。我没 3090，没 build 那个 ISO，一条 bench 都没跑。上面这些性能数，全是我转述。

我的判断落在这儿。这大概率是真有人、真花大功夫，把一个吓人的底层库堆了起来，代码和提交历史撑得住。可它现在把没经第三方检验的性能和野心，当卖点喊。

8422 星，HN 那边却冷得像没人来过。这反差本身，不就该多问一句吗？

别管它革不革命。就问一句实在的——这台机器上，我今天能自己跑通哪一块？从 01 那条 CPU 路径撞起。跑通了，再回来聊 149。跑不通，那行数字就还只是数字。你说呢。

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/llm-asm-bare-metal-nasm-sass-ring0-35b-moe-verified-claims-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

