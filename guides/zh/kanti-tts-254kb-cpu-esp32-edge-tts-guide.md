---
title: "254KB 的英语 TTS 跑进 ESP32：Kanti Tiny 这条逐采样对得上的账"
description: "Kanti Tiny 把英文文本转语音连引擎压到 254KB，纯 C99、运行时不做内存分配、出 24kHz 单声道、Apache-2.0。它的 make test 拿固定种子给 50 句比采样数和校验和，桌面、模拟器与真机 C3/P4 输出逐采样一致。这篇拆它怎么做到这么小、三条命令怎么上手、板子矩阵里哪些是实测哪些只是估算、以及没 PSRAM 那条路真板还没跑过这个坑。"
author: "FreeAI Hub 站长"
category: "工程拆解"
pubDate: 2026-12-30
tags: ["Kanti-TTS", "Text-To-Speech", "ESP32", "Edge-AI", "Offline-AI", "C99"]
featured: false
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/kanti-tts-254kb-cpu-esp32-edge-tts-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


<img src="https://img.freeaidog.com/images/blog/kanti-tts-254kb-cpu-esp32-edge-tts-guide.webp" alt="Kanti Tiny 打字即合成，254KB 含引擎，桌面与浏览器试听" />

## 254KB，含引擎

Kanti Tiny 把英文文本转语音连引擎一起压到 254KB。纯 C99，运行时一次 malloc 都不做，出 24kHz 单声道，Apache-2.0。仓库 kantiai/kanti-tts 12 月 27 号才建，Show HN 挂出去两天两百多分。

我一开始不信。能把合成器压到几百 KB 的，要么牺牲音质，要么只能读音素。翻完它的实现和测试才留这篇。它没去啃「把神经网络塞进单片机」这块硬骨头，换了路子：重活提前算成表，运行时只查表加一点算术，再把随机种子定死。种子写死，每一步确定，结果就能逐采样校验。

## 小，而且不碰堆

拆成两块。g2p 管音素，kt 管合成，分开编。`kt_init()` 只跑一次，把那张约 238KB 的表展开进内存。之后 `kt_say()` 每调一次，喂给回调 `sink` 最多 192 个 16 位有符号采样点。写进 WAV 也行，直接丢声卡也行。

定长缓冲，原地写。没有 malloc，没有递归栈，libc 里会偷偷申请内存的路径也绕开。为什么在乎这个？Cortex-M、RISC-V、ESP32 这些芯片没 MMU，堆本就金贵。运行时行为能提前算，这比「模型量化到几个 G」更接近单片机的现实。

## 我真正看的是 make test

```sh
make test
```

拿种子 `0x5EED1234`，把 test/sentences.txt 里 50 句逐句合成，比对每句的采样点数和校验和，全过才打印 `50 of 50 sentences match, sample for sample`。

这条值钱在哪？桌面原生构建、S3 和老 ESP32 的一堆模拟器、真机上的 C3 和 P4，采样点完全一致。换芯片时能定位到具体采样，不用猜。对一个要塞进固件、以后可能换板子的语音件，这点比跑分实在。桌面调好的行为能不能原样搬到 ESP32？它的测试就是照着这个设计、也这么验的。

## 三条命令先听一句

macOS 或 Linux 先备好 C99 编译器，Clang 或 GCC 都行，再加 GNU Make。然后：

```sh
git clone https://github.com/kantiai/kanti-tts
cd kanti-tts
make kanti
./kanti "Your coffee is ready." kanti.wav
```

`kanti.wav` 丢播放器。想自动放，`make say` 会挨个试 `afplay`、`aplay`。官网 kantiai.com 首页有个浏览器试音框，先听再决定要不要 clone。

## 板子账：哪些实测，哪些只是估

BOARDS.md 写得直。真机跑过的只有 C3 和 P4，其余多是模拟器加指令计数估的。作者自己提醒，模拟器不等于芯片真实速度，上板后让你报板子、句子和耗时。别把估算当实测。

| 板子 | 装得下 | RAM 字节 | 每秒语音要花几秒算力 | 依据 |
|---|---:|---:|---|---|
| ESP32-P4 带 PSRAM | 是 | 531,696 | 0.50 | 真机实测，Olimex 板上 50 句全对 |
| ESP32-C3 | 是 | 293,580 | 6.0 | 真机实测，表放 flash，作者跑了 9 次都对 |
| ESP32-S3 N16R8 | 是 | 535,872 | 0.56 到 0.97 | 双核估算，8MB PSRAM 模拟 |
| ESP32-S3 N8R2 | 是 | 535,872 | 0.60 到 1.09 | 双核估算，2MB PSRAM |
| Teensy 4.1 | 是 | 518,384 | 1.4 到 7.2 | Cortex-M7 核级估算 |
| NUCLEO-H743ZI2 | 是 | 518,384 | 1.8 到 8.9 | Cortex-M7 核级估算 |
| Pico 2 Arm 核 | 是 | 518,384 | 7.9 到 33 | Cortex-M33 核级估算 |
| Pico 2 RISC-V 核 | 是 | 518,400 | 14 到 85 | RISC-V 核级估算 |
| 老 ESP32 WROVER | 是 | 518,400 | 5.0 到 23 | 单核，偏慢 |
| ESP8266 / STM32F407 / nRF52840 | 否 | | | 装不下 |

小于 1 是芯片比实时还快，双核 S3 就这档。P4 实测 0.50，头寸舒服。C3 单核低端，6.0 意思是合一段要花好几倍时长的算力，按个按钮慢半秒再念够用，连续对话不行。Pico 2 的 RISC-V 要 14 到 85，基本只能预生成长音频。

## 没有 PSRAM 怎么办

S3 N8 这种不带 PSRAM 的有单独路线。表在你电脑上预展开，烧进 flash 直接读，那块 RAM 就不占了。省约 238KB RAM，代价是多耗约 46KB flash。双核下 `kt.c` 预留 RAM 从约 513KB 掉到约 275KB。模拟器里这条路的 50 句也逐采样对上。

版本上有讲究。桌面和 S3 走 ESP-IDF v5.5.2 配它的 gcc 14.2.0，无 PSRAM 那条测试程序换成了 v6.1.1。坑也说前面：这条真板还没跑过，速度作者标的是 unknown。能编、能验行为，不等于能上真板。心里留个问号。

## 除了 C

Python 走 `pip install kanti-tts`，Node 或网页走 `npm install kanti-tts`，示例在 kanti-sdk。安卓有 Kanti Voice，能读网页也能当系统语音，代码在 kanti-android-voice。一致的是 API 和采样行为。性能也一致吗？没有。真机速度目前还只有 C3 和 P4 有数，别的板子自己跑。

## 别期待什么

只读英文。中文暂时不接。24kHz 单声道，是清楚的合成腔，别拿它跟云端大模型比自然度。官网那段早期 16kHz 版更糙，作者自己这么分。flash 在 257 到 281KB 量级，再叠上你自己的程序、Wi-Fi 和音频输出，别只盯着 254 这个标题数就下单最小 flash 那颗芯片。

要不要上产品？先过两道硬门槛：只读英文，还有你能不能接受它的自然度。速度真机只有 C3 和 P4，其余得自己上。都能接受，再收进工具箱。接受不了，就继续用云端。

## 参考来源

- 官网与浏览器试听 https://kantiai.com/
- 引擎与测试 https://github.com/kantiai/kanti-tts
- 板子适配 docs/BOARDS.md，无 PSRAM 路线 docs/ESP32-S3.md
- Python 与 Node SDK https://github.com/kantiai/kanti-sdk
- 安卓 https://github.com/kantiai/kanti-android-voice
- HN 讨论 https://news.ycombinator.com/item?id=51104266

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/kanti-tts-254kb-cpu-esp32-edge-tts-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

