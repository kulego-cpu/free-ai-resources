---
title: 'Looped-Qwen4-35B-A3B 实话复盘：22.8 MB 循环侧载与多轮审计里的单样本幻觉'
description: 'Hugging Face 首页挂着 LiveCodeBench v6 暴涨 18.33 个百分点，往下翻到 2026-12-06 多随机种子审计才发现 v1.0 与原版 T=1 只有 0 到 2 pp 差距。对照 sliderforthewin/Looped-Qwen4-35B-A3B 仓库与社区实测，算清 Mac MLX、纯 CPU、16 GB 显卡跑 T=3 的掉速代价与真实去留。'
pubDate: 2026-12-07
category: 'guide'
tags:
  - 'Qwen4'
  - '循环推理'
  - 'MLX'
  - '平民硬件'
  - '端侧部署'
author: '小可'
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/looped-qwen4-35b-a3b-v1-audit-consumer-hardware-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


点开 `sliderforthewin/Looped-Qwen4-35B-A3B`，第一行大字写着 `LiveCodeBench v6` 暴涨 `+18.33 pp`。零 LoRA 权重。不改基座参数。

往下翻一百多行，计分卡上方多了一段 2026-12-06 补上去的加粗声明。这到底算什么水平？多随机种子与全量数据集复测证实，`v1.0` 和基座 `T=1` 的真实差距只有 0 到 2 个百分点。

我手头没有 80 GB H100。本地也没重跑 35B 全套跑分。下文提到的架构字段、吞吐实测与审计分数，全部对照该仓库 `README.md`、Hugging Face 讨论串 `#2` `#6` `#7` `#8`，以及 `jasontitus/loopedqwen#7` 核对。

---

## 一、 22.8 MB 循环到底改了什么

`Qwen/Qwen4-35B-A3B` 一共 40 层。结构是 10 组 `3 Gated DeltaNet + 1 Qwen Sparse Attention` 混合宏块。隐藏维 2048，带着 4 路 HyperConnection 残差高速路。

`Looped-Qwen4` 没动前 12 层和后 12 层。`L0..11` 与 `L28..39` 每个 token 只走一遍。真正反复转圈的只有中间 16 层 `L12..27`——也就是 4 个宏块，推理时循环 `T=2` 或 `T=3` 轮。

它几乎没训层内权重。`v1.0` 选中的是 Phase A 第 40 步的 `ckpt_best`。此时 `lora_frozen` 为 `True`；所有 Core 与 Coda 的 LoRA `B` 矩阵全为零。整个 `sushi/default_t3` 侧载包只有 22.8 MB。里面装了四路 `HCWorkspaceEntry` 和四个 QSA 边界 `HCCrossPassMixers`。

这就带来一个问题：既然 `gs` 门控绝对值均值只有 1.5%、峰值也才 3.55%，这么轻的扰动凭什么把代码跑分抬高十八个点？后面看到全量审计数据，我才明白这十八个点根本站不住。

---

## 二、 `+18.33 pp` 是怎么变成 `p = 1.000` 的

问题出在那张表本身。60 道题，单种子，跑一次。

原版 `T=1` 拿了 29/60，循环 `T=3` 拿了 40/60。但同一张表里 `d=1` 那组压根不循环，单靠采样波动都从 24/60 飘到了 29/60。五道题的漂移，就是这张表的噪声地板。40 对 29 这个 `+18.33 pp`，很大一块踩在噪声上。

十二月初社区几位开发者拿全量题库一验，泡沫直接破了：

- `@chenjiel` 在 `#8` 跑完 454 道 `LiveCodeBench`。`Looped T=3` 拿到 71.67%。基座 `T=1` 是 70.87%，只差 `+0.80 pp`。同一位测了 64 次采样的 `AIME 2025` 共 1,920 个样本。结果 93.23% 对 93.07%，差了 0.16 个百分点。
- `@LiRunGuo` 在 `jasontitus/loopedqwen#7` 做了 1,066 题成对审计。结果很干脆：`p = 1.000`，没有统计显著性。
- 原作者在 `REVIEW_2026-12-05.md` 补了 5 种子复测。一共 220 次运行。结果 62.73% 对 60.45%，`+2.27 pp` 落在 `[-3.18, +8.18]` 区间里。区间跨过零，就是不显著。

第 40 步早停出来的 `v1.0` 还没学出稳定跨步推理增益。原作者在更新说明里也挑明了：日常多文件编程和对话先用 `T=1` 默认速度，等带全门控演进的 `v2` 训完再说。

---

## 三、 平民硬件跑 `T=3` 的速度账本

精度没涨多少，硬开 `T=3` 要付出多少吞吐代价？把 `README.md` 和社区讨论里的实测数拉出来一比就清楚了。

在 4-bit Mac MLX 打包版 `netprojects/Looped-Qwen4` 实测里，`T=1` 能跑 90 tok/s。开到 `T=2` 掉到 68 tok/s；拉满 `T=3` 直接跌剩 54 tok/s。吞吐打了六折。这掉速能忍吗？看你跑什么任务。

纯 CPU 方案更吃力。`llama-modchip v3.4.0` 加载 `default_t3` 跑 32k 上下文，内存占去 11.7 GiB。速度停在 15.3 tok/s。

再看 16 GB 独显与统一内存主机。`@aiordanescu` 在 `Talus` 和 `Strata` 分支测了几组数：

- AMD Strix Halo 128 GB 配 `Talus` `UD-IQ4_XS`：代码从 97 tok/s 降到约 55 tok/s。散文从 73 掉到 43 tok/s。
- AMD RX 6900 XT 16 GB 配 `Strata` Balanced 包：原本 44 代码 / 54 散文。开 `T=3` 剩 34 / 30 tok/s。
- Windows RTX 5080 16 GB 跑 CUDA 13.4：`cobra91` 挂上 MTP 草稿解码器跑 Compact 包。实测拉到 84 到 95 tok/s；关掉 MTP 只剩 51 tok/s。
- 双卡 RTX 3080：`@BernardCribbins` 在 `#7` 开 `Strata` GGUF 加 MTP。接受率 83%，`T=3` 稳在 106 tok/s。

中间 16 层反复过三遍，KV 和残差都要多转两圈。时间不可能凭空省出来。花在 `v1.0` 上的这 40% 等待时间，换回来的大概率只是单样本噪声。

---

## 四、 还是想拉下来验一遍怎么跑

虽然 `v1.0` 不建议挂进日常主力流，你真想在 Apple Silicon 上对比 `T=1` 和 `T=3` 吗？只拉取 22.8 MB 的 `sushi/default_t3` 目录就行。不用重下整个 35B 权重：

```bash
# 拉取 22.8 MB 的 sushi T=3 侧载包
hf download sliderforthewin/Looped-Qwen4-35B-A3B --include "sushi/default_t3/*" --local-dir ./qwen4-35b-loop

# 挂载到现有 Qwen4-35B-A3B Cooler 包并指定循环深度 3
sushi serve --model <path-to-Qwen4-35B-A3B-STQ-or-BF16-pack> \
  --loop ./qwen4-35b-loop/sushi/default_t3 --loop-depth 3
```

跑 `mlx/default_t3` 之前，先看清 `README.md` 里的引擎约束。`sushi` 提交 `35dc854` 只对 `s_hat` 做了位精确对齐。低秩 `gm` 与 `gamma` 增量那项 `delta_rms_match: true` 还没合进主线，差着约 20 倍的 per-stream RMS 比值。这能直接用吗？不行。官方把二十多行的修改规格写在了 `docs/SUSHI_QWEN4_35B.md` 里——打算自己编译 `qwen4_loop.zig` 才值得去改；普通用户别拿老版 `sushi` 硬挂 `mlx` 包。

---

## 五、 结论：先别开 `T=3`

`v1.0` 没兑现那 18.33 个百分点。它验证通的是另一件事。

22.8 MB 的路由补丁挂上去，基座权重一个字节没动。MLX 能跑。`llama.cpp` 能跑。`Strata` 那边社区也挂起来了。至于 `vLLM` 那条线？我自己没有 Hopper 环境可试，不敢替它背书。MTP 草稿解码倒是能叠上去，只是 83% 接受率那组数据跑在双卡 3080 上。

结论很短：`v2` 训完之前，别开 `T=3`。

`T=1` 跑完该跑的东西，省下的四成时间拿去写测试。至于要不要现在拿它当主力？等全门控那版放出来，拿 454 题跑一遍配对检验再说……现在这个 `v1.0`，转三圈和转一圈的差别，还在噪声里。

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/looped-qwen4-35b-a3b-v1-audit-consumer-hardware-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

