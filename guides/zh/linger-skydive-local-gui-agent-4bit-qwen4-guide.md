---
title: "Linger-Skydive 本地甩开 Freefall 二十倍，可同框架换上云端模型只剩七个点，那张云端表才是真话"
description: "Linger 团队开源了 macOS 上的全本地 GUI Agent 引擎 Linger-Skydive，MIT，听看想做说全跑本地——Qwen4 ASR 加 Qwen4-35B-A3B 4-bit 视觉加 Kokoro TTS，0 云端 API。我没实跑，但把 README、同模型对照 Freefall 的两张表和命令逐行抠了一遍。本地档它把 4-bit 弱模型从点不准救到 ScreenSpot-Pro 4K 上 48.9% 对 Freefall 2.2%、OSWorld-G 全集 35.1% 对 9.2%。可换前沿云端模型，同一张表里差距缩到 76.7 对 70.0。它解决的是地基，不是天花板。"
author: "FreeAI Hub 站长"
pubDate: 2026-12-21
category: 架构剖析
tags: ["linger-skydive", "gui-agent", "qwen4", "local-llm", "macos"]
lang: zh
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/linger-skydive-local-gui-agent-4bit-qwen4-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


## 我以为是又一个云端套壳，读到全本地那行才回神

Linger 团队把他们的 GUI Agent 引擎开源了，叫 Linger-Skydive，MIT。我第一反应是麻木的。又一个桌面智能体，多半还是把截图传上云、让大模型看图点坐标那套。冲着 macOS 点开，被第二行摁住。

它写的是听、看、想、做、说全跑本地，0 云端 API。语音输入是本地 Qwen4 ASR。视觉理解和桌面规划是本地那颗 Qwen4-35B-A3B 的 4-bit 版。语音回复走本地 Kokoro TTS。一个 Option+Space 召出的胶囊，盯着你的屏幕，在你旁边驱动 app。

本地 4-bit 真能把鼠标点准？我信一半。这玩意的难点从来不在能不能跑，在另一处——一个又小又糙的本地视觉模型，面对一张 4K 屏。作者自己在帖子里交底。市面上大多数 GUI Agent 框架只对着云端大模型调，换成本地 4-bit，在 4K 屏上基本点不准。所以这项目真正在啃的，是怎么把一个点不准的弱模型，喂成能在高分屏上办事的操作手。

## 真动手拆，提速和提准几乎都来自模型外面那层

第一块是 4K 屏这个坑。整屏塞进视觉模型，token 不就当场爆了？它没这么干。改法是先用 ScreenCaptureKit 按预算切块。巡航态每帧最多 768 块，要细看才升到 2,048，再对目标区域做 1:1 放大。粗扫找区域，放大抠细节。省下来的全是上下文。

另一件事更土。它不靠截图认界面，走 macOS 的 AXUIElement，把元素一次性抓成结构化快照，绕开"看图猜按钮"那种来回。为什么不直接看图？因为一张 4K 截图喂进小模型，贵且不准，读结构树反而又省又稳。再配 CGEventPostToPid 往指定进程投事件，Background 模式下你光标不动，它也能改东西。

语音这块 24 kHz 采集，边说边打断，扬声器回声自己门控掉。单看不起眼。可你要真想让一个常驻桌面、随时听你插话的 Agent 落地，这条你绕得开吗。

三块加起来，没有一块是在换更大的模型。上下文切小，界面读成结构，语音做干净。为一个 35B、激活才 3B 量级的 4-bit 模型搭这么一层脚手架，这套东西比它跑分多少更值得读。

<img src="https://img.freeaidog.com/images/blog/linger-skydive-local-gui-agent-4bit-qwen4-guide.webp" alt="换模型两种命对照与全本地账本" />

## 那张同模型对照表，我一条条核了口径

它拿自己跟一个同类项目 Freefall 硬碰。同一台机器：Apple M5 Pro、64GB 内存、macOS 26.6、Retina 1512×982 @2x。相同的模型端点、相同的归一化坐标，用官方 OSWorld-G、ScreenSpot-Pro、MacArena 评测器，对照的 Freefall 锁在 commit 38935eb。两边都是同一颗 Qwen4-35B-A3B 4-bit。口径给到这份上，我照着核了一遍。

本地档四场全赢。ScreenSpot-Pro 4K macOS，90 条样本，Skydive 48.9%，44 比 90，中位 1.84 秒。Freefall 2.2%，2 比 90，中位 4.04 秒。OSWorld-G 全量 564 条 1080p，Skydive 35.1%、198 比 564、p50 310.5 毫秒。Freefall 9.2%、52 比 564、806.2 毫秒。MacArena Stage A1 只有十个任务，Skydive 50.0%，Freefall 30.0%。

标题那句"准确率 3.8 倍"是 OSWorld-G 那栏算出来的。可 ScreenSpot-Pro 一栏 48.9 对 2.2，二十多倍。同一份 README 摆着两个差这么远的倍数，它偏偏挑了 3.8 当标题，剩下那二十倍去哪了？也许是多套件折中，也许是怕单项太夸张没人信。顺带一句，90 条和 10 条这两个分母本就不厚，2 比 90、5 比 10 这种事，样本抖动能小到哪去。真正扎实的是那 564 条的 OSWorld-G。

## 我一度被 48.9 唬住，翻到第二张表才回过味

只讲本地赢二十倍，这就是一篇普通跑分稿。让我把它当回事的，是作者没拿去当标题的第二张表。

同一套框架，接上前沿云端模型再测。ScreenSpot-Pro 4K，Skydive 76.7%、69 比 90，Freefall 70.0%、63 比 90。本地 4-bit 时还甩开对手二十倍，换成 gpt-6.2-sol 这种云端大模型，优势还剩几分？塌到七个点，几乎贴身。MacArena 也一样，云端下 80% 对 70%，没有本地那种碾压。

这就是关键。Linger-Skydive 论跟云端大模型比谁更强，它比不过，76.7 也没比谁离谱。它吃的是另一段活：把一个本来点不准的弱本地模型，拉到勉强能用的区间，顺带把数据锁在你机器里。天花板还是云端的，它的功劳全在地基那一段。

讲道理，一个项目肯把云端那张也贴出来，不多。大部分只放最炸的那一栏。这一点我认它。

## 一个能替你动鼠标的东西，安全面它想在了前头

四个模式分得清楚。Drive 跟你共用光标和键盘。Guide 只画指引不动手。Background 在后台投事件，不碰你的指针。Dry-run 零系统输入，纯演练。

物理接管走三条通道——指针、点击、键盘，人一碰它立刻让。Esc 按两下，它报 170 毫秒内中止、松开所有 AI 按住的键。密码框 AXSecureTextField 自动剥离。它还会把自己窗口从截屏里剔掉，免得自己看自己。风险动作有确认门。

这些比同类默认要激进，我不夸。但有一条真敏感面你躲不掉。它能读你整屏，本机跑意味着不出门。可一旦你给它接上云端端点，屏幕内容就又上外网了。把一个能一直在后台看你屏幕的东西常驻起来，到底图什么？想明白这句，再开 Drive。

## 今天能跑的是源码，一键版还挂着 coming soon

Option 1 那个零编译的 Linger 桌面集成，README 里还是 coming soon。那今天能上手的不就只剩从源码这一条？macOS 14 以上、Node 22 以上、pnpm、Swift，自己先 xcode-select 把工具链装上。

```bash
git clone https://github.com/simplexai-labs/linger-skydive.git
cd linger-skydive
pnpm install --frozen-lockfile && pnpm check
swift build -c release --package-path native/macos
bash scripts/e2e-macos-smoke.sh
```

起来之后接一个本地视觉端点，比如它配套的 PolyStrata：

```bash
pnpm open-skydive serve \
  --provider openai-compatible \
  --base-url http://127.0.0.1:18100/v1 \
  --model qwen4-35b-a3b \
  --mode drive --print-token
```

许可别混着读。Skydive 这层纯 MIT，宿主 Linger 桌面是 Apache-2.0，后面缀了托管与品牌的附加条件。

近几代 Apple Silicon、内存 64GB、想在离线状态下让本地模型帮忙点屏幕的，这值得上手。可只有 16GB 级内存呢？4-bit 35B 也塞不下，跑不动别怪它没写。

我自己没装，把它当架构样本读，48.9 这个数字不搬进我自己的结论。真要 clone 之前替自己想三条：这台 Mac 内存够不够，屏是不是 4K，一个能常驻后台看你屏幕的东西你到底敢不敢开。这三条答不利索，就先等一键版放出来，不差这几天。

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/linger-skydive-local-gui-agent-4bit-qwen4-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

