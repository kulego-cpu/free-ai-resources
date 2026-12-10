---
title: weight-quant-audit 架构笔记：拆开一个 0 star 仓库的落盘数据，把 llama.cpp 挑档的流行招逐条证伪
description: 12 月 7 号建仓，只 commit 一次，0 star。名字挂着 audit，打开是 11,868 行 Python，连整个 results 目录都提交进了仓。我 clone 下来、拆开落盘 JSON 重算了一遍。社区那三条量化挑档的流行招，在它自己的数据上没站住。剩下两条在 Mac 上真能跑的，我放在第三节。
pubDate: 2026-12-10
author: FreeAI Hub 站长
category: 架构剖析
tags:
  - llama-cpp
  - GGUF
  - 量化挑档
  - 负结果审计
  - 源码拆解
  - 架构剖析
featured: false
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/weight-quant-audit-llama-cpp-quant-tier-falsification-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


先给个定位。weight-quant-audit 不是一个能装的 CLI，是一份带代码附录的负结果集。它把 llama.cpp 圈子里几个传得最广的量化挑档招，一个一个跑，跑输的写下来，跑赢的也写下来，同一份 README 里平铺。

这个姿态本身就值得拆。所以我把它 clone 下来，源码读了，pyproject 撞了，results 的 JSON 拆开重算一遍。下面每个数都能在仓里对上号。

<img src="https://img.freeaidog.com/images/blog/weight-quant-audit-architecture.webp" alt="weight-quant-audit 数据来源、审计管线与裁决三段图" />

## 一、这是个什么仓库，我怎么核的

12 月 7 号建，8 号最后一次 push，0 star、1 个 watcher、0 issue、1 个 commit。0 star，凭什么值得点开？往下看。想查这些数，我习惯敲 gh api，结果这台没装 GitHub CLI，zsh 直接 command not found。绕路，改 curl 打 api.github.com，拿回 star 0、fork 0、created 12-07。

打开看体量。名字挂着 audit，其实 16 个顶层 Python 文件，我逐个数下来 11,868 行。外加整个 results 目录，json、csv、png、三份 RESULTS.md 全 commit 进仓。它没放模型权重，放的是原始落盘数据。这点关键：不碰 N 卡，也能复核。

源码第一处让我放心的是 part_a_audit.py。第 3 行注释写死 Strictly CPU-only。第 15 行把 `CUDA_VISIBLE_DEVICES` 置空。第 152 行是一条 `assert not torch.cuda.is_available` 的硬断言。三行叠一起，Part A 跑不偏。Part A 是故意做成只能在 CPU 跑的。

最坑的地方在 pyproject.toml。第 20 到 24 行把 torch 源钉死在 `download.pytorch.org/whl/cu128`。照 README 直接 uv sync，Mac 上去拉 CUDA 轮子会崩。想跑 Part A，得先把 torch 换成 CPU 或 MPS 构建——README 没提这茬，是我读依赖读撞上的。

## 二、三条被它自己证伪的流行招

第一条，Hessian 加权的 SVD-LoRA。作者主推过这个思路，想把低秩补丁加到高误差张量上换质量。我打开 part_c_part3_pareto.json，看 Llama IQ3_S 那张 pareto_table。底座 3.6823 GB，wiki Mean KLD 0.09733。top6 r=16 加 3.376 MiB，重算下来 Mean KLD 变 0.097345，只动 **0.015%**。等于没动。全层 r=16 更狠，加 18 MiB，Mean KLD 反涨 **3.1%**。花了字节，质量还倒退，这补丁到底图什么？README 自己只含糊写了 flat/worse。这两个百分比，是我从表里抠出来的。

第二条，attention 的 gauge rebalancing。作者把每层 QK 和 VO 的 Frobenius 范数用精确 GQA 拉平。qwen25_7b_rebalance_audit.json 的 equivalence 那段，FP32 mean_kl_nats 只有 8.85e-12。top1_agreement 100%。看着纯无损、白捡。可一旦过 k-quant，原形毕露。Q4_K_M 和 Q2_K 的 Mean KLD 差异只有 -1.05% 到 +0.54%。全落在一倍标准误内。为什么翻车？因为 k-quant 每 32 元素一个独立 scale，你做的标量重排被每个子块各自吞掉了。再算占比。Qwen2.5-7B 里 q/k/v/o 只占 10.79% 参数，SwiGLU MLP 占 87.40%。你在一个一成不到的地方做无损重排，撬得动整体吗？撬不动。

第三条，QuaRot 那套 Hadamard 残差旋转。社区口碑里它近乎无损、随便上。这仓库拿 weight-only 的 k-quants 一跑，**48/48 全部更差**。Llama 涨 11.5% 到 199.1%，Qwen 涨 13.8% 到 115.0%。机制它挖清楚了。旋转抹平了 imatrix 的对角各向异性。Qwen 的 ffn_gate/up max/median 从 42,994 掉到 8.4。这等于把所有张量都推到高斯噪声地板上。它又把无损的 FP32 RMSNorm 折进量化权重，噪声能量翻 1.31 到 1.91 倍。它管这叫 Gaussian Noise-Floor Trap。一条被写进无数教程、近乎无损的招牌招，怎么就在 weight-only 上翻了车？

## 三、绕了一大圈，Mac 上真能落地的只有两条

第一条，诊断引导的原生 `--tensor-type`，别整体升档。作者用 part_c_g3_layer_ablation.json 定位误差集中在深层。把最后一层 blk.31 的 ffn_down 单独提到 q6_K。结果是整层 down_l2_eq 降幅的 153.2% 和 215.8%，被一层复现了。拿第一层 blk.0 做对照呢？同样字节，反而差 12.33%。那误差到底压在哪儿？深层。top6 层就吃掉了整层误差和的 73.15%。配方就一句：IQ3_S 上把 1 到 3 个高误差 ffn_down 手动升到 q4_K。只加 7.4 到 22.3 MiB，零额外 GPU 开销。却打赢整档升 IQ3_M 的 71 到 98 MiB。同样收益，省 4 到 8 倍字节。Qwen 那组 L27/26=q4_K，wiki KLD 做到 -4.83%、Code -10.95%。整档升的 IQ3_M 呢？只有 -1.80% 到 +3.19%。这条 M1 就能自己验，llama-quantize 在 Metal 上跑得动，不用 3090。

第二条，选档别看 PPL，要看 KLD。Track 1 拿 Qwen4-35B-A3B 跑了一整条量化梯。BF16 的 wiki PPL 7.4062，UD-Q2_K_XL 反而更低，6.9497。PPL 掉了该高兴？不该。同一档 Top-1 agreement 从 100% 掉到 86.04%。Mean KLD 从 0 涨到 0.1223 nats。量化把 logits 分布拉扁，把小概率 token 抬上来。log-likelihood 好看了，top-1 却早跑偏。只看 PPL 挑档，基本会被骗一次——而社区很多排行榜，偏偏就是拿 PPL 排的。

## 四、那个上游 bug，按作者报告引

README 报了一个 llama-quantize 的内部 bug。用 `--tensor-type` 只覆盖单个 ffn_down 层时，llama-quantize 一个 `i_ffn_down % 3` 的计数器会错位。后果是下游本该 Q6_K 的层被静默降回 Q4_K。绕法是所有 ffn_down 一起 pin。

这 bug 现在还在不在 master？我做了力所能及的核查。我拉了 llama.cpp master 的 tools/quantize/quantize.cpp，980 行。`--tensor-type` 确认是按张量名子串匹配。但那个模 3 计数器，我在当前 master 没直接定位到。作者钉的是 server-cuda-v1.1.1。这个 bug 大概率只针对那个版本的调度。所以这条按作者的报告引，口径说清：master 未见、v1.1.1 作者复现。你在 Air 上动 ffn_down，保险起见还是全 pin，代价为零。

## 五、口径、边界与判断

先把测量口径交代清楚，这是这套数据敢用的原因。所有 eval 走作者 Docker 里那版 llama.cpp。镜像 tag 叫 server-cuda-v1.1.1。注意这不是 llama.cpp 的发布版本号，是他镜像的标签。所以你去官方 releases 页搜不到它。命令固定是 `llama-perplexity --chunks 64 -c 512 --kl-divergence`。每份语料 64 × 255 = 16,320 个被打分 token。对的是精确的 BF16 参考 logits。语料两路，WikiText-2 加一段生产 Python 代码。硬件一张 RTX 3090。README 明写正面发现、被证伪的假设、负结果一律同等篇幅。

源码、元数据、results 的 JSON，我全拉下来对过一遍。第二、三节那几个百分比，是我按落盘张量重算的，不是抄 README。README 正文只含糊写了 flat/worse。具体到 0.015% 和 +3.1% 这种反向幅度，得自己抠表才算得出。你 clone 下来照着走，数能对上。至于 Track 2b 和 Track 1 的 GPU 跑分，本文按 commit 的 JSON 引，不是我在 3090 上重跑的。边界就这么划。

我的判断。这仓库挑档的活儿做透了，却没做成能装的 CLI。它更像一份逐个验尸流行招的报告。负结果它没藏。48/48 全挂，照写。光这点就比它 0 star 的位置值钱。那它值不值得你花一小时啃 JSON？我啃完了，只把能落地的挑给你。

我自己下一步要试的，是拿 IQ3_S 把最后几层 ffn_down 提到 q4_K。字节省四到八倍，KLD 还更低。这条不用 3090，M1 就能验。至于 Hadamard 一键无损、只看 PPL 排行那两套，坑已经被这仓的落盘数据替我踩过了。挑档我现在只认 KLD。PPL 我信不过。

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/weight-quant-audit-llama-cpp-quant-tier-falsification-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

