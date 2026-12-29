---
title: "Stem Fission 把分轨器接到了自监督基座上，我 clone 下来想跑，结果卡在了第一步"
description: "Meta 开源的 Stem Fission 说自己在 MUSDB18-HQ 四轨基准做到 14.97 dB 平均 cSDR、每个声部都压过以往公开的学术基线和商业产品。我把它的 README、HF 模型卡、arXiv 摘要和源码逐条对过：核心其实是一个叫 PupuM2D 的自监督基座，小模型 444M 号称 4GB 显存就能端侧拆人声。"
author: "FreeAI Hub 站长"
category: "架构剖析"
pubDate: 2026-12-29
tags: ["Stem-Fission", "Music-Source-Separation", "Meta", "Open-Weights", "Local-AI", "PupuM2D"]
featured: true
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/stem-fission-meta-open-weights-4gb-vram-music-separation-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


<img src="https://img.freeaidog.com/images/blog/stem-fission-self-supervised-architecture.webp" alt="Stem Fission 管线、MUSDB18-HQ cSDR 对比与三档检查点" />

Meta 这几天开源了 Stem Fission，摆明了要重定义「本地拆人声」。它把论文摘要写得很满：MUSDB18-HQ 四轨基准上平均 14.97 dB cSDR，四个声部全压过以往公开的学术基线和商业产品，人耳盲评下来，分出来的和真实分轨几乎同分。很狂。但代码、权重、连编码器都 MIT，小模型才 444M，号称 4GB 显存就能在本地跑。这组数我从论文、HF 模型卡、它的源码和作者 HN 回复里一条条对过。能查。

## 关键卡在 PupuM2D

普通音乐分轨走的是纯监督那套，拿一堆混音配干净分轨的成对数据去训。堵点很实在：带分轨的高质量母带太稀缺，数量被网上随便就能抓到的混音甩了几条街。这道墙一直横在那。

Stem Fission 没硬撞。它绕过去了。先拿一个自监督音乐基座 PupuM2D，在没有分轨标注的海量歌上预训练，再把分轨器 condition 到这个基座抽出来的特征上。听着绕，其实一句话能说白：一个听过很多歌、却没人教过怎么拆的表征，去带一个会拆、但没见过多少歌的分轨头。

它还真做了消融，骨干、编码器规模、频带数、时间上下文，一项项换着测。附录那几张表拉得老长，我扫到一半就跳了。但方向看得清，SOTA 的底气在这条「自监督表征喂监督任务」的路线上，不在把模型堆大。凭什么叫新状态？因为标注分轨金贵、海量混音谁都能抓，它把力气花在了抓得到那半边。

## cSDR 那几个数，我逐条核过

摘要给的是 MUSDB18-HQ 四轨。数我原样抄，免得被二次传播的水字数带跑：

```text
平均 cSDR：14.97 dB
人声 15.30 ／ 鼓组 16.84 ／ 贝斯 15.68 ／ 其他 12.05
最严的 joint museval 口径下仍有 14.48 dB
作者称每个声部都超过以往公开的学术基线与商业产品
```

贝斯 15.68 看着比人声低，是它做得差？不是。`other` 那轨在 MUSDB 里本来就最难，只给了 12.05。四个声部横着比没多少意思，真该盯的是它跟同基准上别人报的数比、抬高了几个点。署名 Reuben Dunn 等五人，论文标题 `Source Separation Using Pre-learned Embeddings`。我在 HF 卡确认过一行：编码器权重源自 PupuM2D，也一并 MIT。

## 落到端侧，那张小卡跑得动吗

这才是我真正关心的。HF 把三档的显存账列得很清楚：

```text
v1-Large   1034M  存储 4.1GB  bf16 显存约 7GB   默认档
v1-Small    444M  存储 1.8GB  bf16 显存约 4GB   官方称比 Large 约快 40 倍
dereverb    909M  存储 3.6GB  吃已分离人声，再剥混响
```

用法就一条命令。我用 `uv`，没装的话 README 那条 `pip install git+` 也行：

```bash
# 需要 Python 3.11 以上，README 明确强烈建议有 GPU
uv tool install --python 3.12 git+https://github.com/facebookresearch/stem-fission

stem-fission song.wav                              # 拆成人声/鼓/贝斯/其他
stem-fission one.flac --stems vocals --quality medium
stem-fission song.wav --model v1-Small --device cuda --output-dir stems
```

翻源码，入口是 `stem_fission.cli:main`。`--stems`、`--quality`、`--model`、`--device`、`--output-dir` 都对得上。有 `--device`，说明它默认往 CUDA 摆、但留了改设备的口子。

这儿有个坑，得点名。README 写「WAV 直接能用，Flac、Mp3 才要按 TorchCodec 装系统库」。可它 `pyproject.toml` 里 `torchcodec>=1.0` 是写死在基础依赖的。哪怕你只喂 WAV，装的时候也躲不开它。README 那句「开箱即用」说得太干净。这种文档和依赖清单打架的地方，光读 README 看不见。

还有一处别误读。显存是 bf16 下的标称值，论文没附逐卡曲线。权重 1.8GB、推理标 4GB，账面留得下余量，可你真要挤更小的卡、或者拿 CPU、MPS 去跑，能不能通、一首多久，作者没给数。这块得你自己摸 batch 和精度。我不替你编。

## 它还不拆什么，我为什么留着它

四个声部大类。就这些。kick 归在鼓组那一轨，没给你拆底鼓、军鼓、踩镲，这点作者在 HN 亲口认了。有人追问能不能 per-instrument、能不能像社区常魔改的 Roformer 那样好微调，作者回的是「更细的声部下一版考虑」，留了个口子，没给时间。另外仓库放的是能跑通的参考实现，极致 kernel 没附上——所以它报的数是「能用的下限」，你拿它对标后面的社区优化版，先把这条记住。

那值不值得现在就上？看你的卡。手里是 6GB 往上、又老想本地拆人声做翻唱或素材的，可以试，门槛实打实掉下来了。说白了，一块没人要的 4GB 卡现在也能把歌拆干净，就这么简单，挺好。

至于还能压多低，我押一个：三个月内有人把 v1-Small 量化进 2GB，而且大概率不是 Meta 自己干的——Roformer 那圈人动手一向比官方快。不信？过阵子回来翻这条。你现在手上是哪张卡？说出来我对着这张表帮你算跑 Small 够不够。

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/stem-fission-meta-open-weights-4gb-vram-music-separation-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

