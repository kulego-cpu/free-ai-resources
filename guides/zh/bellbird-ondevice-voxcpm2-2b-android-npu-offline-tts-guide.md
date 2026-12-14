---
title: "Bellbird：一个 2 星的 beta，敢把 2.0B 语音模型塞进手机 NPU 熄屏连读 2.3 小时"
description: "Bellbird 是个人开源的离线安卓听书引擎，把 VoxCPM2 2.0B 直接跑在手机 NPU 上，接 Legado 等阅读器，零 INTERNET 权限。我读完了它的 README 和 BENCHMARKS.md，作者贴了真机功耗、TTFA、峰值内存，还贴了 SHA256。它才 2 星、两天前建仓、首版只验了骁龙 8 至尊版。值不值得装，账摆在下面。"
author: "FreeAI Hub 站长"
category: "架构剖析"
pubDate: 2026-12-14
tags:
  - "on-device TTS"
  - "VoxCPM2"
  - "Android NPU"
  - "KleidiAI"
  - "offline"
  - "Legado"
featured: true
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/bellbird-ondevice-voxcpm2-2b-android-npu-offline-tts-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


<img src="https://img.freeaidog.com/images/blog/bellbird-architecture.webp" alt="Bellbird 手机 NPU 语音引擎与适配账" />

先给个不吹的定位。Bellbird 不是那种几十星、经过众人打磨的成熟工具。我 curl 了它的 GitHub API。2 颗星。2026-12-12 建仓，就两天前。当前挂的是 v0.1.0-beta.1。首版 APK 只认一颗芯片。

但它干的事，很值得看一眼。把 **2.0B 的 VoxCPM2 语音模型，直接塞进安卓手机的 NPU 里离线跑**。再注册成系统 TTS 引擎，喂给 Legado、静读天下、Moon+ 这些阅读器。熄屏连听，全程 **零 INTERNET 权限**。核心是 Rust 加 Arm KleidiAI 加 NPU ABI v3。

一个两天大的个人 beta，凭什么值得专门拆一篇？它 README 底下压着一张 BENCHMARKS.md。真机功耗、首字延迟、峰值内存、哪颗芯片还没验过，一条条列着。肯这么把数交出来，比光会包装的产品少见。

## 硬核的那本账，才是看点

作者给的是单台真机实测，单位标得很细。我原样转述。口径注明是**他自己在 Xiaomi 15 和 Redmi K60 上测的**。我手上没机，没复现。这数几分能信，你自己掂。

默认那条 Full-NPU、B=1 的路子，prefill 112 毫秒、首字音频 TTFA 232 毫秒，速度 RTF 0.625——小于 1，意味着比实时还快，折成 1.60 倍。峰值常驻内存 717 MB，整机拔电功率 4.41 瓦。

最贴近日常的是那条 Legado 熄屏连读。1.2 倍速，约 89% NPU 占空比，整机功耗 3.59 到 4.44 瓦。折成电量，每小时掉约 21%。机身从 37 度爬到 42.8 度，峰值 44.1 度，一口气跑了 2.3 小时。一暂停，立刻掉回 0.15 瓦、掉电归零。他给这起了个名，零背景泄漏。

然后是那条我看了两遍的设计。作者另开一条 B=4 批量路子。四句话攒一起，跨句摊薄权重加载。功耗压到 2.50 瓦，比 B=1 再降四成。播放时机身反而降温 0.3 度。代价？内存涨到 2.2 GB。

真正的架构狠活，藏在 Redmi K60 那行。它用的是骁龙 8+ Gen 1、对应 Hexagon v69，而作者偏偏标了一个硬事实——**这颗 NPU 没有原生的 W4A16 指令**。所以六步的 W8A16 方案撞在硬件算力地板上。最好也就 1.37 RTF，比纯 CPU 快 3.18 倍，可就是破不了 1.0。缺指令怎么办？他不硬把 W8 塞进 HTP 空转，而是走 2-step MeanFlow 蒸馏。这条「什么芯片缺什么指令、于是只能靠蒸馏而不是堆精度」的因果，是整篇 README 里最像工程师写的东西。

## 那两个 0.00%，到底在量什么

README 头条甩了 **0.00% CER、0.00% SER**，很唬人。可这俩数在量什么，得说清。

CER 是字错率，SER 是句错率，Pinyin SER 是拼音层。作者的测法，是把合成出来的语音，再拿一个 SenseVoice-Small 模型盲听转回文字，比对原文，看读错了几个字。DEL=0 是没漏字。它量的是「模型有没有把每个字念对念全」，不是「声音好不好听、像不像真人播音」。

这区别还不关键吗？CER 归零，说明它念字准、不吞字、不串音。可听感自不自然、音色合不合你口味，是另一码事，那没法用一个百分比盖章。作者也没越界——他给的是 studio-clean 48 kHz、无爆音无削波这种可验证的工程描述，没替你判「好听」。读的时候，别把 0.00% CER 自动脑补成完美音质。

适配面，他也画得清醒。有张 Device Map，按 SoC 标，不按品牌。骁龙 8 至尊版、也就是 SM8750，是 Verified。Redmi K60 那颗 8+ Gen 1 也 Verified。更新的 8 Elite Gen 5、8 Gen 3，只是 Compat。第一份真机回报，还没来。联发科天玑呢？麒麟、Exynos、谷歌 Tensor 呢？基本是 CPU 回退已就绪，插件槽敞开等社区。说白了，**NPU 加速真金白银只验了两三颗旗舰芯片**。别的机型，要么走 Arm KleidiAI 的纯 CPU 离线合成，要么还在等人填表。

## 要不要装，先把期望摆对

到底要不要装？先想清楚你要什么。手里正好是骁龙 8 至尊版的机器——小米 15、一加 13、iQOO 13 这一批。睡前想用 Legado 离线听书，又不愿把阅读数据交给任何云端。那它这套零 INTERNET 权限、纯本机 NPU 跑的路线，正中需求。你还能丢几秒音频进去做 zero-shot 音色克隆，或者用文字描述捏个新声线，存进本地音色库。

别的芯片先别急。不是骁龙 8 至尊版呢？装那个 2.5 MB、零权限的 Bellbird-Detect.apk，花一分钟验一下。看你的 SoC 是 Verified、Compat，还是只能走 CPU 回退。APK 本身 1.59 GB，你以为这是轻量货？2.0B 模型是整包塞进手机的，没做云端卸载那套。装之前，先腾地方。

三条我得摆在明面上。第一，这是两天前的 2 星个人 beta，不是社区验证过的成熟方案。作者自己也在征集机型数据，你装它，是在陪一个极早期项目跑。第二，license 有点拧巴。README 和 LICENSE 链接都写着 Apache 2.0，可 GitHub API 那边认成 NOASSERTION。多半是 LICENSE 文件没被自动识别。真要商用，先自己点进去看一眼。第三，功耗、延迟、0.00% 全是作者单两台机的自报数，我没能复现，你换台机器、换个温度，数会动。

我读完的判断，落在一处反差上。它很新，很个人，适配面还窄，这些是短板，我没打算替它遮。可一个两天前的 beta，愿意把 TTFA、峰值内存、瓦数、温度曲线全甩进仓库。连「哪颗芯片缺原生 W4A16、只能靠蒸馏」都写明，还有一张没验就标 Compat 的芯片表。下载包甚至配了 SHA256SUMS 让你校验。就这么个两天大的仓库，数、图、校验码都在，账先摆平了。它想干的也说得明白：2B 语音模型跑在手机上，听书全程不联网。这不是 PPT——真机上跑出了 2.3 小时熄屏连读。

真要上，照这几样核。先看 Device Map 里你那颗 SoC 到底是不是 Verified？不是，就先用 Detect.apk 测，预期落到 CPU 回退。装完在你的 Legado 上熄屏跑一段，自己摸 21%/h 在你机器上到底多少、烫不烫。听感这东西，能信 CER 那个零吗？去它的试听页拿耳朵收货。这三件，README 答了第一件，后两件得你手机和耳朵说了算。

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/bellbird-ondevice-voxcpm2-2b-android-npu-offline-tts-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

