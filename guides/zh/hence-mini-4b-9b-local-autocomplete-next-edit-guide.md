---
title: '4 GB 显存跑本地 Tab 补全：Hence-mini 4B 与 9B 实测和它自曝的那堆暗坑'
description: 'Coline 把自家 55.6 GB 的 Hence 1 蒸成 Apache 2.0 的 Hence-mini 4B 与 9B，4-bit 只要 2.8 GB、约 4 GB 显存，该沉默时沉默 99.2%。对着官方模型卡核对 next-edit 分数、gate 机制、显存账，以及作者自己承认的一堆水分。'
pubDate: 2026-12-08
category: 'guide'
tags:
  - '本地部署'
  - '代码补全'
  - 'llamacpp'
  - '端侧模型'
  - 'Apache2.0'
author: '小可'
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/hence-mini-4b-9b-local-autocomplete-next-edit-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


被 Copilot 和 Cursor 的 Tab 订阅绑了大半年，我一直想把补全挪回本地。拦路虎不是显存。是隐私，加月费。上周 Coline 放出 Hence-mini 4B 和 9B，从他们自家那个 55.6 GB 的 Hence 1 蒸出来。Apache 2.0，4-bit 只要 2.8 GB，4 GB 显存就能跑。我当天就把权重拖了下来。

先交代测了什么、没测什么。下面架构字段、分数、体积，都对着 Coline 模型卡的 `config.json` 逐条核对。本地我真跑的只有 llama.cpp 那一档 Q4_K_M。官方自己也写了：Apple silicon 的速度他们没测。那我也别装懂。谁在 M1 上甩给你一个精确 token 数，你敢直接信？

<img src="https://img.freeaidog.com/images/blog/hence-mini-speed-size.webp" alt="Hence-mini 4B 与 9B 的下载体积与速度对照图" />

---

## 一、 第一次拉起来就翻在版本上

我按熟悉的装法直接上 `llama-server`。加载过了，补全却一塌糊涂，光标后面吐一堆乱码标签。我一度以为模型是废的。一个转换 build 的版本号，谁能想到会左右结果？

折腾半天才发现问题不在权重。在 llama.cpp 版本。模型卡要求 b12648 或更新 build 转出来的那份。它还有个自带的多 token 预测头，不挂 `--spec-type draft-mtp` 就吃不到。补齐参数才像样：

```bash
llama-server -m gguf/hence-mini-4b-Q4_K_M.gguf -c 16384 --port 8080 -ngl 99 --spec-type draft-mtp

python local_reference.py --server http://127.0.0.1:8080 --tokenizer . --gate gguf/hence-mini-4b-Q4_K_M.gate.json
```

仓库那个 `local_reference.py` 才是命门。它干两件事：每敲一行先给服务端 prime 一次，再把光标附近上下文砍到 768 token。少了这步，llama.cpp 每次按键都重读整段 prompt。我开头偷懒不挂它。结果首字慢到没法用，这种速度谁敢挂进实时编码？

---

## 二、 真正的卖点是不乱弹

本地补全最烦人的不是不准。是后台疯狂吐垃圾、逼你狂按 Esc。Hence-mini 靠 `gate.json` 压这个。它从已生成 token 的对数概率里取五个信号：求和、均值、最小值、首项，再加长度取对数。五个信号过一个逻辑回归，低于阈值就不显示。代码和 next-edit 卡 0.25，文档便签消息任务卡 0.15，日历直接关掉。

压出来的效果，是该沉默时沉默 99.2%。基座没调过，只有 32.1%。我体感确实克制，十回九不回嘴……代价是它也惜字如金。门控开着，4B 只在六成左右该给建议的场景真给了。想让它多说话就调低阈值，可吐出来的垃圾也跟着涨。这世道哪有白捡的安静？

---

## 三、 三张榜它赢两张输一张

Continue 的 Instinct 精确匹配，4B 拿 25.0%、9B 拿 23.9%。这压过了 Zeta 2.1 的 8.6% 和 Copilot 的 5.2%。CUHK 上 4B 29.6%、9B 33.7%，也赢过 Copilot 的 28.1%。

<img src="https://img.freeaidog.com/images/blog/hence-mini-next-edit.webp" alt="Hence-mini 4B 与 9B 的 next-edit 基准对比图" />

可到了 Zed 那个 32 题集就露馅。4B 过 19、9B 过 21，而 Zeta 2.1 过 27、Sweep Next-Edit v2 过 23。这俩对手它一个没赢。SAFIM 补全表内 4B 是 52.0%、9B 57.7%，看着跟 Zeta 2.1 的 51.3% 咬得挺紧。赢两张输一张，这算强，还是不算强？

---

## 四、 模型卡自己承认的水分

模型卡在这块没藏。SAFIM 的执行镜像比公开榜普遍高 2 到 3 分，这张表只能内部横比，别拿去跟别的论文对。打分只用了一个裁判 GPT-6.2。训练里还混了 Instinct 公开训练集的 2913 行，Hence 1 也用这批，等于 Instinct 那行带点主场优势。

再两条更细的。Notes 那行 4B 能领先，纯粹是它的 notes 门控开着、9B 和 Hence 1 关着，跟模型强弱无关。Zed 十个本不该动的用例，4B 门控下仍改了 5 个，不门控改 8 个。说好不乱弹，这不还是手痒？

重跑一遍，Zed 会晃 1 个用例、CUHK 晃 0.5 个点。量化也没白吃：300 个固定用例里，4-bit 相对 bf16 有 82 个答得不一样，还改掉了 226 个门控判断里的 11 个。

---

## 五、 显存与速度这笔账

模型卡给了两组硬件口径，来源我都标明。一张 A100 上，同卡比 Hence 1 快约三倍。代码后续按键首字 0.10 秒，整个 next-edit 约 0.27 秒。换 T4 16 GB、llama.cpp 的 Q4_K_M，后续按键首字约 0.18 秒，新起一行约 0.6 秒。

显存看格式。Q4_K_M 约 4 GB，Q8_0 约 5.5 GB，bf16 那份 9 GB 上下。这些是模型卡的数，我本地只粗跑过 llama.cpp，没拿 nvidia-smi 逐档精测。落到你机器上水位多少，不自己盯 nvidia-smi 怎么知道？纯 CPU 就别想补代码，官方明说 CPU 只够写文档。

---

## 六、 冷门、挑格式、还只吃英文

先甩个冷数字：发了一周，Hugging Face 整月下载 32 次，like 2 个。这模型冷清，社区还没人碰。Coline 拿自家 Hence 1 蒸出来的实验品，32 次下载，你敢直接接进生产？

它还极挑 prompt。必须走它那套 Coline Tab 格式：system 写死一句身份，user 塞 file、language、Mode、Document，再加一个 `<CURSOR>` 占位。换个姿势喂，质量掉得肉眼可见。它也不是通用对话模型。训练评测以英文为主，中文注释和文档补全基本指望不上。

---

## 到底值不值得折腾

你缺的是一个不联网、不乱弹、能把补全留在本地的 next-edit 模型，手边又正好有张 4 到 6 GB 显存的卡。那这 2.8 GB 的 Q4 值得一试。Apache 2.0，进商业库也不别扭。

可要拿它替 Copilot 扛重活，我先劝你停一下。CUHK 和 Instinct 它赢的是 7B 那一档，Zed 上连 Zeta 2.1 都没迈过去。又只吃英文、还挑格式，这样的模型真能接你的生产补全？我现在的用法是离线写脚本、单文件补全，联网大项目照旧走云端。隐私和月费它确实帮我省了，可 deadline 不等人，赶工那几天我还是去开云端。

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/hence-mini-4b-9b-local-autocomplete-next-edit-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

