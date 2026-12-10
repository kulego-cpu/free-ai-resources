---
title: "weight-quant-audit：我在 M1 Air 上审这个 0 star 仓库、把 llama.cpp 挑档的常见招证伪了一遍"
description: "12 月 7 号建、8 号 push、0 star、1 watcher、0 issue、1 commit。名字挂着工具，其实是 12,268 行 Python 加 15MB committed JSON。GPU 跑分我复现不了，模型评估整套挂在 llama.cpp 的 server-cuda 镜像、Track 1 的 35B 要 2×24GB。但审这个仓库不需要 N 卡。我在一台 M1 Air 上 clone 源码、读 part_a 的 CUDA assert、撞见 pyproject 把 torch 钉在 cu128、gh 没装改 curl 打 API、再用 python 拆开 results 的原始 JSON，把 SVD 那 0.015%、最后一层复现 153% 到 216% 这些数重新算了一遍。下面是我的实操过程、我亲手算出的证伪，和剩下两条 Mac 上真能用的配方。"
pubDate: 2026-12-10
category: 'guide'
tags:
  - 'llama-cpp'
  - 'GGUF'
  - '量化挑档'
  - '实操审计'
  - '负结果'
author: '小可'
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/weight-quant-audit-llama-cpp-quant-tier-falsification-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


12 月 7 号建，8 号 push。0 star，1 个 watcher，0 issue，1 个 commit。仓库叫 weight-quant-audit。0 star，凭什么还值得点开？往下看。

名字叫工具。拆开一看：12,268 行 Python，15MB JSON 直接 commit 进仓，测试文件只有 4 个。先别急着 star。

它的 GPU 跑分我复现不了。模型评估整套挂在 llama.cpp 的 server-cuda-v1.1.1 镜像里。Track 1 那个 Qwen4-35B-A3B，还要 2×24GB 显存。我手上就一台 M1 Air。

但审这仓库，要 N 卡吗？不用。clone、读源码、拆 JSON、重算，我在 Air 上全做了。先把过程摊开。

---

## 一、我在笔记本上做了什么

`git clone --depth 1` 拉下来。`wc -l *.py` 数出 12,268 行。`ls results/`，一堆 committed 的 json、csv、png，外加三份 RESULTS.md。光这一步就看得出，是个认真做过实验的人，不是套壳。

翻 `part_a_audit.py`。第 15 行就把 `CUDA_VISIBLE_DEVICES` 设成空。第 152 行还 assert 了 CUDA 不可用。Part A 是故意做成 CPU-only 的，那台 Air 真能跑这一节。

想查热度，我习惯敲 `gh api`。结果 `zsh: command not found: gh`，这台没装 GitHub CLI。绕路。改用 `curl` 打 `api.github.com`，拿回 star 0、fork 0、watcher 1、open_issues 0，created 12-07、pushed 12-08。一天多的个人仓库，社区还没看过它。

最劝退的坑在 `pyproject.toml`。它把 torch 源钉死在 download.pytorch.org 的 cu128 索引。照 README 跑 `uv sync`，Mac 上去拉 CUDA 轮子，直接崩。想跑 Part A，得先手动把 torch 换成 CPU 或 MPS 构建。README 提了这茬没？没有。我读依赖才撞见。

最后我没碰他们的模型。但 `results/` 里的原始 JSON，我用 python 拆开、把几个关键数重算了一遍。下面这些是抠数据抠出来的，不是抄 README。

---

## 二、我亲手重算的证伪

作者主推过 Hessian 加权 SVD-LoRA。我打开 `part_c_part3_pareto.json`，看 Llama IQ3_S 那张 pareto_table。底座 3.6823 GB，wiki Mean KLD 0.09733。

top6 r=16 的 SVD-LoRA，加 3.376 MiB。我算下来 Mean KLD 变 0.097345，差 **+0.015%**。等于没动。全层 r=16 更狠。我原以为顶多持平，它加了 18 MiB，Mean KLD 反涨 **3.1%**。18 MiB 白加，纯负收益。README 只含糊写"flat/worse"，这数是我从表里抠的。

再翻 `part_c_g3_layer_ablation.json`，验深度集中。作者把最后一层 blk.31 的 ffn_down 单独提到 q6_K，我算它复现了整层 down_l2_eq 降幅的 **153.2% 和 215.8%**。又拿第一层 blk.0 做对照，同样字节，**vs down_l2_eq +12.33%**，反而更差。误差全压在深层。这条我从原始 JSON 独立复现了。

那 attention 的 gauge rebalancing 呢？作者把每层 QK 和 VO 的 Frobenius 差用精确 GQA 拉平。FP32 KL 掉到 8.85e-12，Top-1 100%。看着纯无损。可 Q4_K_M 和 Q2_K 的 Mean KLD 差异只有 -1.05% 到 +0.54%。全在一倍标准误内。为什么翻车？k-quant 每 32 元素一个独立 scale，标量重排被 sub-block 一口吞掉。再算笔账，q/k/v/o 在 Qwen2.5-7B 里只占 10.79% 参数，SwiGLU MLP 占 87.40%。这点扰动，掀不起浪。

Hadamard 残差旋转更惨。作者的数据，48/48 全部更差。Llama 涨 11.5% 到 199.1%，Qwen 涨 13.8% 到 115.0%。他管这叫高斯噪声地板陷阱。旋转把 imatrix 的对角各向异性抹平，Qwen 的 ffn_gate/up max/median 从 42,994 掉到 8.4。又把无损的 FP32 RMSNorm 折进量化权重，噪声能量翻 1.31 到 1.91 倍。Hadamard 不是一直通吃的招牌吗？作者自己跑一遍就把它拍回去了。

绕了这一大圈，本地跑模型的人到底该记住什么？

---

## 三、剩下两条，Mac 上真能用

第一条，诊断引导的原生 `--tensor-type`。一句话：把 IQ3_S 顶格最后几层 ffn_down 手动提到 q4_K，别整体升一档。作者给 Llama 排了 top6，31、30、29、28、27、26。这 6 层占整层误差和的 73.15%。他给 Qwen 挑 L27/26=q4_K，只加 22.3 MiB，wiki KLD 掉 4.83%、Code 掉 10.95%。对照升一档到 IQ3_M，加 71 到 98 MiB，换来 -1.80% 到 +3.19%。

同样字节，一两层的提升打赢整档升级。这条 M1 能落地。`llama-quantize` 在 Metal 上就能跑，不需要 3090，自己就能复现 IQ3_S 加最后两层 q4_K。

第二条，选档别看 PPL，看 KLD。作者把 Qwen4-35B 从 BF16 一路量到 UD-Q2_K_XL。BF16 的 wiki PPL 7.4062，UD-Q2_K_XL 反而更低，6.9497。

PPL 掉了该高兴？不该。同一档 Top-1 agreement 从 100% 掉到 86.04%，Mean KLD 从 0 涨到 0.1223 nats。原因不复杂，量化把 logits 分布拉扁、把小概率 token 抬上来。log-likelihood 好看了，可 top-1 早跑偏。只看 PPL 挑档，基本会被骗一次。可社区很多排行，就是拿 PPL 排的……

---

## 四、那个上游 bug，我只能算半信

作者报告说，用 `--tensor-type` 单独覆盖某一层 ffn_down 时，llama-quantize 内部一个模 3 的计数器会错位，把下游本该 Q6_K 的层静默降级。绕法是别只 pin 一层，所有 ffn_down 一起 pin 完。

我拉了 llama.cpp master 的 `tools/quantize/quantize.cpp`，980 行。`--tensor-type` 确认是按张量名子串匹配。但那个模 3 计数器，我在当前 master 没直接定位到，估计针对的是他钉的 v1.1.1。所以这条我当作者的报告引，不替他背书。你在 Air 上动 ffn_down，保险起见还是全 pin。

---

## 五、我的边界和结论

范围划一下。源码我 clone 了，part_a 的 assert 读了，cu128 的坑撞了，API 用 curl 打了，results 的 JSON 也拆了重算。SVD 的 0.015%、深度那 153% 到 216%，都是在这台 Air 上算的，你照着能复现。

Part A 实跑？没换 torch 源，没跑。Part B 和 C？直接跳过。llama.cpp？也没编。所以 attention 和 Hadamard 那几组、PPL 那一组，是作者 committed 的结果，不是我复现的。JSON 能拆的我都重算了，GPU 上那几组我没卡，只能认作者的数。边界就划在这。

这仓库挑档的事他做完了，但没做成能装的 CLI。它更像一份带代码附录的负结果集。作者自己在 README 明写，正面发现、被证伪的假设、负结果一律同等篇幅。这份审计，值不值得你花一小时啃 JSON？

能把 Hadamard 和 SVD-LoRA 一个个跑输、还敢写下 R1 fails 48/48 的仓库不多。它 0 star 挂在那，按需拿去。你手里要是有台 M1，会先照那条 IQ3_S 加 q4_K 自己试一手，还是嫌折腾、直接上 unsloth 现成的 UD 档？

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/weight-quant-audit-llama-cpp-quant-tier-falsification-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

