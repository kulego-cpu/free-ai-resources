---
title: '5.93 GB 跑 27B 端侧 Agent：Ternary-Bonsai-2.5-27B-GGUF 文件选型、b11556 乱码坑与 -np 1 显存线'
description: '基于 Qwen3.8-27B 做 1.76 bpw 三值量化，包体压到 5.93 GB，白皮书记录 AppWorld 达 90.5、SWE-bench Verified 达 75.6。本文核对 prism-ml/Ternary-Bonsai-2.5-27B-GGUF 文件树大小、llama.cpp b11556 Hadamard 兼容门槛与 kotyKD 反馈的 RTX 3080 10GB 实测显存坑。'
pubDate: 2026-12-06
category: 'guide'
tags:
  - 'Ternary-Bonsai'
  - '三值量化'
  - 'GGUF'
  - 'llama.cpp'
  - '端侧Agent'
author: '小可'
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/ternary-bonsai-2-5-27b-gguf-agent-local-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


5.93 GB。

原版 FP16 权重足足 53.8 GB。压到近九分之一后，按 Prism ML 模型卡记录，`SWE-bench Verified` 还能留在 `75.6`。

最近 Hugging Face 趋势榜上，`prism-ml/Ternary-Bonsai-2.5-27B-GGUF` 挂了挺久。下载量？那个接口重复计数严重，我一般不记具体数字。底座沿用 `Qwen3.8-27B` 混合注意力架构，位宽压到 `1.76 bpw`。五项工具调用均值是 `77.2`，FP16 原版是 `77.7`。差 0.5 分——放在评测种子抖动里，我不敢说这不是噪声。

我手头没把八个 GGUF 全拖回本地逐卡重测。下面所有包体大小、内核分支与基准数字，全部核对自 HF 模型树 API、`README.md`、`PrismML-Eng/Bonsai-demo` 以及讨论区 `kotyKD` 的帖子。真正让 `8 GB` 到 `12 GB` 显卡用户翻车的，往往不在量化算法。坑藏在仓库里那三套长得极像的后缀：`PTQ1_0`、`PQ2_0`、`Q2_0`。

---

## 三套后缀对应两套内核，下错直接吐乱码

翻开 Hugging Face 文件列表，同款 27B 模型挂着六个主权重加两个视觉投影。占用差得不多，运行门槛却完全两码事：

| 文件后缀 | 仓库实测大小 | 适用后端 | 关键前提 |
| :--- | :--- | :--- | :--- |
| `PTQ1_0` | 5.99 GB / 5.58 GiB | PrismML `llama.cpp` 分支 | CUDA 最快，主线 PR `#29672` 与 `#29676` 仍在审 |
| `PQ2_0` | 7.25 GB / 6.76 GiB | PrismML `llama.cpp` 分支 | Apple Metal 基准主力，主线不支持 |
| `Q2_0` | 7.67 GB / 7.15 GiB | 上游原版 `llama.cpp` | 必须 `b11556` 及以上版本 |
| `*-mtp.gguf` | 多出约 0.24 GB | 对应后端加草稿头 | 附带多 Token 预测头 |
| `mmproj-Q8_0` | 0.63 GB / 0.59 GiB | 多模态视觉分支 | 纯文本对话无需下载 |

最大的暗坑卡在 `Q2_0` 版本号上。据模型卡警告，只有 `llama.cpp` `b11556` 及更新版本才合入了 PR `#29600` 的 Fast Walsh-Hadamard 变换核。老版本加载 `Q2_0` 会报错退出吗？不会。它会直接静默吐出一堆乱码……看着像正常推理，其实全废了。

用自带内置引擎的客户端？先敲 `llama-cli --version` 看版本号。N 卡想跑 `5.99 GB` 的 `PTQ1_0`，原版 `llama.cpp` 直接拒认。去拉 `PrismML-Eng/llama.cpp` 预编译包，或者自己 `cmake` 编一版。

```bash
llama-cli -hf prism-ml/Ternary-Bonsai-2.5-27B-GGUF:Q2_0 \
  -ngl 99 -fa on -c 32768 \
  --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0 \
  -p "Explain quantum computing in simple terms." -n 16384
```

两条参数不能省。第一是 `--min-p 0`，盖掉 `llama.cpp` 默认的 `0.05` 截断。第二是 `-n 16384`。模型默认开 `xhigh` 思考强度，`low` 档被禁了。要是顺手写个 `-n 256`，思考链没吐完就截断，正经答案一个字都出不来。

---

## 为什么 6 GB 包体会在 10 GB 显卡上爆显存

包体才 `5.99 GB`，买张 `10 GB` 卡难道还装不下？

HF 讨论区 `discussions/1` 里，用户 `kotyKD` 发了个 KV Cache Tip 帖，在 RTX 3080 10 GB 上撞过墙。我自己手上没有 3080。4090 上试不出这毛病——下面这段算转述。开启 `llama-server` 自动模式后，服务端默认一次开 4 个并发槽，共享统一 KV Cache。叠加上桌面渲染占用，他那张 10 GB 卡总占用冲到约 `9.5 GB`。这谁顶得住？直接摸到溢出边缘。

单人自用，启动时把并发槽位锁成 1：

```bash
./build/bin/llama-server \
  -m Ternary-Bonsai-2.5-27B-PTQ1_0.gguf \
  -ngl 99 -fa on -c 32768 -np 1 --min-p 0 --port 8080
```

按 `kotyKD` 同帖回传的数字，加上 `-np 1` 后，那台 RTX 3080 10 GB 占用回落到约 `7.8 GB`。要是只有 `8 GB` 显存还想拉 32K 上下文呢？光靠 `-np 1` 照样悬。该砍上下文长度就得砍。

---

## 1.76 bpw 对比常规 2-bit GGUF

下表数字全部抄自 Prism ML 模型卡白皮书评测表，我自己一台机器也没法重跑这七个配置——`GSQ-RCO` 与 `Unsloth UD-IQ2_XS` 也来自同张白皮书表，均在 `xhigh` 思考模式下测出。环境与采样卡死在官方口径，别直接当成本机绝对值看：

| 评测维度 | Qwen3.8 FP16 | GSQ-RCO IQ3_XXS | GSQ-RCO IQ2_XS | Unsloth UD-IQ2_XS | Bonsai 2 27B | Bonsai 2.5 27B |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| 包体 GB | 53.8 | 10.1 | 8.4 | 7.6 | 5.93 | 5.93 |
| 每权重位数 | 16.0 | 3.00 | 2.50 | 2.27 | 1.76 | 1.76 |
| 五项工具均值 | 77.7 | 75.3 | 65.6 | 75.3 | 67.0 | 77.2 |
| AppWorld | 93.2 | 86.1 | 46.5 | 89.6 | 51.2 | 90.5 |
| SWE-bench Verified | 80.6 | 73.2 | 74.4 | 71.8 | 60.8 | 75.6 |
| Terminal-Bench 2.1 | 70.8 | 66.3 | 53.4 | 53.9 | 52.8 | 60.1 |
| DeepSWE | 30.1 | 27.0 | 17.7 | 17.7 | 0.0 | 27.0 |

这组数里最扎眼的是 `GSQ-RCO IQ2_XS`。包体比 Bonsai 2.5 大 1.4 倍，`τ²-Bench` 能拿 `79.5`。一到 `AppWorld` 却崩成 `46.5`。白皮书归因很具体：约五分之一任务里，常规低位宽量化会一口气瞎编完所有 API 脚本。还没等任何返回就宣称完工，这能用吗？

Bonsai 2.5 把 `AppWorld` 从上代 `51.2` 拉到 `90.5`，`DeepSWE` 从 `0` 提到 `27.0`。短板也摆在明面上。`BFCL v4` 只拿了 `67.2`，比 FP16 掉 `3.6` 分。`Terminal-Bench 2.1` 拿到 `60.1`，还是追不上大 `1.7` 倍的 `IQ3_XXS` `66.3`。16 项通用能力均值，模型卡记录为 `82.1` 对 FP16 的 `84.3`。

---

## Mac 与 N 卡各自的运行选型

选错打包格式和运行时，吞吐能差出一大截。按仓库实测记录：

- **NVIDIA 独显**：优先下 `Ternary-Bonsai-2.5-27B-PTQ1_0-mtp.gguf` 配 `PrismML-Eng/llama.cpp`。打开 MTP 草稿头后，N 卡解码能提速 `1.5 - 1.8x`。H200 与 B200 可到约 `300 tok/s`。RTX 5090 超过 `280 tok/s`。
- **Apple Silicon Mac**：优先下 `PQ2_0` 配 `PrismML-Eng/llama.cpp` Metal。MLX 导出权重先别急着拉。同机测 M5 Pro，MLX 预填充 `348 tok/s`、解码 `21.7 tok/s`。`llama.cpp` Metal 版则是 `416 tok/s` 与 `30.2 tok/s`。M4 Pro 上 MTP 头也基本没加速。
- **不想编译分支**：直接拉 `Q2_0`。确认原版 `llama.cpp` 升到 `b11556` 以上。H200 上原版跑 `Q2_0` 是 `109 tok/s`，比 PrismML 分支 `150 tok/s` 慢一截。图省事的话够用了。

日常只做快速短问答？把推理强度从 `xhigh` 切到 `medium`。默认深思考的 27B 拿去单轮闲聊，等十几秒 `<think>` 才蹦两句话，换谁都受不了吧。

这篇只核对了 HF 仓库文件树、Prism ML 文档和 `kotyKD` 的原帖，没在 M5 Pro 或 RTX 5090 上实机跑过 `PQ2_0`。谁在自己卡上跑出不一样的数，欢迎来拆台。

---

### 参考与一手信源

1. HF 模型卡与文件列表：`https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF`
2. 官方演示与脚本：`https://github.com/PrismML-Eng/Bonsai-demo`

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/ternary-bonsai-2-5-27b-gguf-agent-local-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

