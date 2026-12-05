---
title: "15B 总参只激活 2.5B：拆解 MiniCPM5-15B-A2.5B 的 8.49GB 量化账本与 12GB 显存实操"
description: "基于 Hugging Face 一手模型卡、config.json 与 GGUF 分片体积实测，拆解 openbmb/MiniCPM5-15B-A2.5B 的 160 路 MoE 架构、524K 上下文 KV Cache 显存算式、36 项榜单里的长文本短板与 llama.cpp b12847 投机采样避坑。"
pubDate: 2026-12-05
author: "小可 · FreeAI Dog 核心开发组"
category: "平民硬件"
tags: ["MiniCPM5", "MoE", "GGUF", "llama.cpp", "DSpark", "端侧部署"]
featured: true
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/minicpm5-15b-a2-5b-local-moe-12gb-vram-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


# 15B 总参只激活 2.5B：拆解 MiniCPM5-15B-A2.5B 的 8.49GB 量化账本与 12GB 显存实操

端侧小模型卷到 15B 级别，卡死消费级电脑的往往是显存容量和长文本掉链子。

今天扒完 `openbmb/MiniCPM5-15B-A2.5B` 的仓库文件列表、`config.json` 和 GGUF 仓，我也顺手翻了 `r/LocalLLaMA` 社区的吐槽。官方宣传很猛——总参数 `15B`、每词只激活 `2.5B`，CMO 2026 拿了 `123/126` 金牌，IMO 2026 自测 `32` 分。它还兼容 Claude Code 和 Codex 这类终端代理。

真把文件体积、配置参数和 36 项评测表拆开看，事情真有海报这么一边倒吗？其实未必。数学证明和部分代理榜单它确实靠前。长上下文和指令跟随的短板，同样白纸黑字印在自家对照表里。`8.49 GB` 的 `Q4_K_M` 权重往 8GB 显卡上硬塞，一样爆显存。

---

## 一、 config.json 里能翻出什么

打开 Hugging Face 仓库 API 拉下来的 `safetensors` 统计，全量权重一共 `15,002,556,640` 个参数。其中 `BF16` 占 `15,002,552,320`，`F32` 占 `4,320`，走 Apache-2.0 开源协议。

`config.json` 里的结构参数写得很直白：

- 总层数 `28` 层，`hidden_size` 为 `2,048`，词表 `130,560`。
- 第 `0` 层是稠密 MLP，中间维度 `8,192`。第 `1` 到第 `27` 层共 27 层全换成 MoE。
- MoE 层挂了 `160` 路路由专家。每个词激活 `16` 个路由专家加 `1` 个共享专家，单专家中间维度 `512`，路由缩放因子 `3.66`。
- 注意力走带门控的 GQA。查询头 `32` 个，键值 KV 头只有 `2` 个，单头维度 `128`。原生位置编码拉到 `524,288`，`rope_theta` 设在 `5,000,000`。

为什么 15B 模型敢标称 `524K` 上下文？先算一笔 KV Cache 物理账。

半精度 FP16 下，每个数字占 `2` 字节。单 token 走完 28 层要存的 KV 空间是：

$$2 \times 28 \text{ 层} \times 2 \text{ 头} \times 128 \text{ 维} \times 2 \text{ 字节} = 28,672 \text{ 字节}$$

折算下来，每个 token 只吃 `28 KB` 显存。跑 `8,192` 长度，FP16 缓存只要 `224 MiB`；拉到 `32,768` 大概 `896 MiB`；切到 `131,072` 也才 `3.5 GiB` 上下。顺手挂上 `Q8_0` 缓存，体积再砍近半，`32K` 窗口只吃四百多兆。

28KB 一个 token，看着挺唬人。省的是缓存，不是权重。KV 头砍到 2 个，才让它敢标 524K。可那 `8.49 GB` 的权重，一个字节都没少。

---

## 二、 GGUF 到底占多少显存

看到“端侧 3GB 内存跑 `30 tokens/s`”，很容易误以为桌面 8GB 卡也能全速跑。这两套根本不是一回事。

直接从 Hugging Face `blobs` 接口拉出几个官方量化仓的真实字节数：

| 仓库与量化文件名 | 真实体积 | 适用后端 | 消费级硬件落点 |
| :--- | :--- | :--- | :--- |
| `MiniCPM5-15B-A2.5B-BF16.gguf` | `27.97 GB` | `llama.cpp` | 32GB 以上显存或 64GB 统一内存主机 |
| `MiniCPM5-15B-A2.5B-Q8_0.gguf` | `14.87 GB` | `llama.cpp` | 24GB 显存卡或 24GB 内存 Mac |
| `MiniCPM5-15B-A2.5B-Q4_K_M.gguf` | `8.49 GB` | `llama.cpp` | 12GB 显存卡起步，8GB 卡全层驻留会 OOM |
| `MiniCPM5-15B-A2_5B-Q4_K_M-LCO.gguf` | `8.56 GB` | `llama.cpp-omni` | 手机或低内存端侧按需专家加载 |
| `MiniCPM5-15B-A2_5B-Q3_gud-LCO.gguf` | `6.35 GB` | `llama.cpp-omni` | 8GB 内存设备保底试水 |
| `MiniCPM5-15B-A2.5B-DSpark.gguf` | `822.5 MB` | `llama.cpp` | 配套投机解码草稿头，需额外预留近 0.8GB |

8GB 显卡在这里就很尴尬了。RTX 3060 8GB 或 RTX 4060 8GB 的可用物理显存只有 `8,192 MiB`。标准 `Q4_K_M` 光权重就已经 `8.49 GB`。这还没算 CUDA 底噪、`822.5 MB` 草稿头和推理临时缓冲。硬开 `-ngl 99` 全层卸载会出什么事？要么当场 OOM，要么把部分专家踢回系统内存。PCIe 带宽一拖，速度立刻掉下来。

手机端能跑起来又是另一套玩法。iPhone 18 Pro Max 在约 `3 GB` 内存下跑到 `30 tokens/s`，靠的是 `LES 1.0`、原生预取路由和 `llama.cpp-omni` 的 LCO 按需加载。不激活的专家留在闪存按需换入，预测准确率比上代提了约 `11%`。普通 PC 跑标准 `llama.cpp` 走这套机制吗？不走。

至少得上 `12GB` 显存卡或 `16GB` 统一内存主机。拿 RTX 3060 12GB 或 RTX 4070 来说，装下 `8.49 GB` 主权重、`822.5 MB` 草稿头和 `32K` 的 `Q8_0` 缓存，总占用压在 `10 GB` 出头。刚好留在安全线里。

---

## 三、 跑分好看的地方和它藏起来的短板

`README-cn.md` 里放了一张 36 项基准对比大图。多数传播文只截取前面数学和代理拿第一的数据，把后半张表直接略过去了。强项和短板都在同一张表里：

| 评测维度与基准 | MiniCPM5-15B-A2.5B | Qwen3.6-35B-A3B | Qwen3.5-35B-A3B | Gemma-4-26B-A4B-it |
| :--- | :--- | :--- | :--- | :--- |
| 36 项均值 | `64.4` | `59.9` | `58.7` | `55.1` |
| `AIME 2025` / `2026` | `97.3` / `95.8` | `92.3` / `89.2` | `91.9` / `91.7` | `88.3` / `87.5` |
| `IMO-ProofBench` | `64.1` | `28.0` | `30.7` | `19.5` |
| `LiveCodeBench v6` | `82.1` | `73.0` | `74.5` | `76.0` |
| `SWE-Bench Verified` | `68.4` | `67.8` | `66.4` | `58.4` |
| `SWE-Bench Pro Verified` | `52.2` | `47.3` | `41.7` | `20.9` |
| `τ³-Bench Telecom` | `96.9` | `97.4` | `84.0` | `39.5` |
| `LongBench v2 128K` | `51.1` | `59.4` | `60.6` | `58.5` |
| `MultiChallenge` | `53.5` | `56.1` | `59.4` | `58.8` |
| `IFBench` | `64.3` | `66.7` | `73.0` | `83.7` |
| `NL2Repo` | `27.3` | `29.2` | `25.9` | `22.2` |

数学竞赛证明和部分代码修补确实能打。`IMO-ProofBench` 拿到 `64.1`。它把 `Qwen3.6-35B-A3B` 的 `28.0` 和 `Qwen3.5-35B-A3B` 的 `30.7` 甩开一倍多。`SWE-Bench Pro Verified` 也有 `52.2`。OpenBMB 在后训练用 JustRL-II 跑长程强化学习。随后他们靠多教师在线策略蒸馏，把 22 个专家教师压进这一颗模型。代理基准均值抬了 `7.85` 分。

但长文本和指令跟随掉链子也掉在明处。标称 `524K` 上下文，`LongBench v2 128K` 却只有 `51.1`。对面两个 `Qwen` 都在 `59` 以上。为什么差这么多？`IFBench` 也只有 `64.3`，离 `Gemma-4-26B-A4B-it` 的 `83.7` 差了近二十分。`MultiChallenge` 同样没打过同组两个 35B MoE。

2.5B 激活，算力确实省。代价也是真的：`LongBench 128K` 只有 `51.1`。让它啃十几万字财报、抠死嵌套 JSON，它能稳得住吗？比大模型更容易掉链子。

去 `r/LocalLLaMA` 翻帖子，踩坑的声音不少。有哥们儿拿它跑象棋，思考区一绕就停不下来。接 JSON 工具调用的，schema 稍微复杂就开始吐废话。真有局部题库过拟合吗？帖子里确实有人猜，这事我没法证实。拿它接业务前，先拿自己的 prompt 跑十轮，肯定没坏处。

---

## 四、 b12847 部署踩坑实录

要用标准 `llama.cpp` 跑通 `MiniCPM5-15B-A2.5B`，第一步先看版本号。模型卡片写得很死：必须用 `llama.cpp b12847` 或更新版本。老版本二进制不认 `minicpm5_moe` 架构，拉起来直接报错退出。

下面是 12GB 显存卡跑 `Q4_K_M` 加 DSpark 投机采样的完整启动命令。为了避免内网扫描或本机不可信脚本白蹭无鉴权接口，监听地址锁死在 `127.0.0.1`：

```bash
# 拉取 Q4_K_M 主权重与 DSpark 草稿头
hf download openbmb/MiniCPM5-15B-A2.5B-GGUF MiniCPM5-15B-A2.5B-Q4_K_M.gguf --local-dir ./minicpm5
hf download openbmb/MiniCPM5-15B-A2.5B-DSpark-GGUF MiniCPM5-15B-A2.5B-DSpark.gguf --local-dir ./minicpm5

# 使用 llama.cpp b12847+ 启动服务并挂载 DSpark
./build/bin/llama-server \
  -m ./minicpm5/MiniCPM5-15B-A2.5B-Q4_K_M.gguf \
  -md ./minicpm5/MiniCPM5-15B-A2.5B-DSpark.gguf \
  -a MiniCPM5-15B-A2.5B \
  --spec-type draft-dspark \
  --spec-draft-n-max 2 \
  --spec-draft-p-min 0 \
  --n-gpu-layers-draft 99 \
  -ngl 99 -fa on -ctk q8_0 -ctv q8_0 \
  --min-p 0 -c 16384 --jinja \
  --host 127.0.0.1 --port 8080
```

对照官方 README，实操有三个地方容易翻车。

先说 `--min-p 0`，真别省。`llama.cpp` 默认 `min_p=0.05`，在 `MiniCPM5` 上会把思考链和工具调用搞成复读机。官方部署文档专门写了要关。

DSpark 那块，`--spec-draft-n-max` 别照抄 `7`。官方写最大 `7`，同一段后面自己补刀：`Q4_K_M` 这类量化权重上草稿接受率会掉。实际设 `2` 反而更快。

还有采样参数，思考和非思考千万别混。思考模式 `1.0 / 0.95 / 0.0`，复读就加 `repetition_penalty 1.05`；非思考模式换 `0.7 / 0.80 / 20` 加 `presence_penalty 1.5`。拿错参数跑长推导，输出很快变干。

---

## 五、 什么机器能用、什么场景别碰

手头有 12GB 到 16GB 显存桌面卡、或者 16GB 到 24GB 统一内存 Mac，这颗模型值得试。日常挂本地当代码助手，单文件重构、终端命令和中等脚本调试都够用。`2.5B` 激活配 DSpark 草稿头，吐字比 30B 级 MoE 轻快一截。

8GB 显存老卡还要硬扛吗？真不建议，混合卸载掉速很难受。要是主要啃十几万字财报审计、或者做严格嵌套 JSON 抽取，`LongBench v2 128K` 的 `51.1` 就摆在那儿。这种活直接切 `Qwen3.5-35B-A3B` 或云端 API 更省事。

---

你手头跑本地代码助手时，最常卡住你的是显存容量不够，还是长文本一过万字就开始丢指令？

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/minicpm5-15b-a2-5b-local-moe-12gb-vram-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

