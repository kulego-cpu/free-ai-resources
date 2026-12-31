---
title: "GTX 1650 变 RTX：老黄刀法被 UEFI 预驱动回退，我把 6.4k 星仓库连证据包一起扒了"
description: "nv-uefi-unlocker 在 NVIDIA 驱动加载前动手，把出厂切掉的 SM、TPC、GPC 和张量半速一路还原，免刷 VBIOS，断电即复原。今日实锤 GTX 1650 的 TU106 版开核 14→36 SM，僵死的 Tensor 路径复活到 45 TFLOPS 以上。我 clone 仓库逐层核过兼容矩阵与 #449 证据包：读回日志、10 份 Cyberpunk 逐帧 CSV、一份只换启动态的 PyTorch 训练 A/B，总耗时 663 秒对 162 秒。哪些是我核到的，哪些只能转述作者自报，这篇分开摆。"
author: "FreeAI Hub 站长"
category: "工程拆解"
pubDate: 2026-12-31
tags: ["nv-uefi-unlocker", "NVIDIA", "UEFI", "Consumer-GPU", "Local-AI", "Turing"]
featured: false
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/nv-uefi-unlocker-gtx1650-tu106-gpc-tpc-unlock-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


<img src="https://img.freeaidog.com/images/blog/nv-uefi-unlocker-3080-unlocked-proof.webp" alt="社区实拍 RTX 3080 解锁后设备信息与测试数据，仓库证据包原图重编码版" />

## 你的卡正在半速跑 AI

仓库 README 第一句话就这么写。12 月 31 号早上它又更新了一条：GTX 1650 的 TU106 版，设备号 `10de:1f0a`，用 v2.3.0-rc7 的 `gpc_unlock = all-off` 加 `tpc_unlock = all-off`，从 14 SM 开到 36 SM，7 到 18 TPC，3/3 GPC，零切口。CUDA 核心多 157%。Turing 把 Tensor 阵列和 RT core 塞在每个 SM 里，SM 全回来了，Tensor 和 RT 的硬件池也跟着回来。挂着 GTX 16 品牌的卡，第一次有了完整的 Tensor 与 RT 能力。

数字谁测的，怎么测的，能不能核。我带着这三个问题把这个 6.4k 星仓库 clone 了下来。工程主体是 Rust workspace，loader、romcore、sim、tools 各自成 crate。docs 下面躺着两百多个证据目录，今天中午 12 点还在往里提交，最新一条就是把 #449 的证据归档。我一篇一篇翻完才敢动笔。

## 原理：驱动加载前的那扇窗

NVIDIA 出厂用 fuse-shadow 把部分 SM 钳住，驱动一加载就按规矩跑半速。这个工具在 UEFI 阶段动手，赶在 NVIDIA 驱动加载之前把锁打开。不改 VBIOS，不写闪存，所有改动都是易失的：每次冷启动由 loader 在 U 盘上重放一遍，完全断电就回到出厂态。可试错，这是好处；每次开机都得走一次 U 盘或者持久化引导，这是代价。

为什么挑驱动加载前？驱动起来之后有签名校验和状态锁，很多寄存器路径就碰不了了。40 系那条路只能在系统内抓驱动启用的窗口打三阶段竞态，命令是 `ssdiag --ovr-race`，另一套玩法，账本里会说。

## 账本：四代能开什么

兼容矩阵是我照着 README 和 docs/compatibility.md 抄的：

| 系列 | 张量半速解除 | 开核 SM / TPC / GPC | 说明 |
|---|---|---|---|
| RTX 20 Turing | ✅ FP16·FP32acc 最高约 2× | ✅ 2080 Ti 34→36 TPC 即 68→72 SM；2060 移动 EFI 路径 30→34；TU104 版 2060 KO Ultra 整 GPC 复活 30→44 SM | BAR1 可扩到 64 GiB |
| RTX 30 Ampere | ✅ FP16/BF16/TF32 半速解除 | ❌ DSOV 封死 Row-0/1 re-sense，GA102 实验臂无实机成功 | 开核对 30 系死心 |
| RTX 40 Ada | ✅ FP8 也在列，最高约 2× | ⚠️ 仅系统内 OVR 三阶段，只回收 plain `[REC]`：4050 20→24、4080 76→80、4090 128→130 SM | 整 GPC 与 `[OPT]` 不可回收 |
| GTX 16 | Tensor 路径原本死 | ✅ 1650 14→16 SM，1650 SUPER 20→24 SM；TU106 版 1650 `1f0a` 特例全开 14→36 | 见下节 |

先说容易混的。它解的是出厂被 fuse 压成半速的 FP32 累加张量路径；FP16acc、INT8、FP32 本来全速，别往解锁里算。开核也不是见 TPC 就开，只回收健康的 `[OFF]`；`[DEF]` 和 DISABLE_CP 碰都别碰，强开就是驱动崩、非法地址。至于 Pascal 以前、GA100、Hopper、RTX 50，README 直接判死：Blackwell 引导链连 SEC2 段都没有，入口都没有。

矩阵里那个 30→44，我第一遍就记岔了。TU106 满血只有 36 SM，44 怎么放得下？我当时把它当成 TU106 桌面 2060 的成绩，越算越不对。翻回 turing-tpc-unlock-matrix.md 第九行才对上：这是 Palit RTX 2060 KO Ultra，设备号 `1e89`，die 是 TU104-150-A1，满血 24 TPC 即 48 SM，44 在 die 内。#415 的实机记录是 GPC0 整组禁用被两段式 PCIe FLR 复活，30→44 SM 加 22 TPC，WMMA 从 29.76 到 77.83 TFLOPS，OCCT 零错。2060 挂 TU104 die，跟 1650 挂 TU106 die 一样，都是品牌底下的身份错位。这一段查错的过程我自己也留了个底：仓库的 turing-tpc-unlock-matrix.md 第九行写着各代满血口径，TU106 是 18 TPC 对 36 SM，TU104 是 24 对 48，拿这行对 die 尺寸就不会被矩阵缩写骗到。

## 1650 那张卡：身份谎报的实锤

全仓库最有故事的就是它。挂着 GTX 16 的牌子，4GB 显存、90W 功耗墙、设备号 `10de:1f0a`，die 是完整的 TU106。出厂状态 11 个 TPC 被切：GPC0 整组禁用，另外 5 个 TPC 被 fuse-shadow 单独切掉，读回 `STATUS before=[0x3f,0x15,0x5]`。良率标记是零，`DEFECTIVE` 和 `DISABLE_CP` 都是 0。这一刀是人为切的。

开核之后张量路径从死到活。出厂态 HMMA 只有 0.79 TFLOPS，FP16 eager 比 FP32 还慢 3.3 倍，Tensor 阵列基本是摆设。解锁后仓库口径 HMMA 到 45.41 和 48.25，Secure Boot 开着复测 57.35 和 61.43。游戏侧 Cyberpunk DLSS Transformer2 从 20.19 帧到 71.39 帧，RT Medium 从 11.87 到 32.41。

这些数我信不信？我把证据包翻了一遍。`docs/evidence/issue449-1f0a-tu106-gpc-tpc-1230/` 有 35 个文件：10 份 Cyberpunk 逐帧 CSV、79KB 的 loader 日志、diag-readback.txt、SHA256SUMS.txt。报告人 ZuzeTt，12 月 30 号提交，Gentoo 加 620.85.02 GSP 驱动。读回链写在明处：`TPC-EDIT RESULT OK - active TPC 7 -> 18, SM 14 -> 36`，`active_gpcs=3`，8 个 PLM 门全 `OPEN`，进系统后 CUDA 的 `multiProcessorCount` 从 14 变 36。诊断脚本里两行 `[FAIL]` 作者也解释了，是阈值断言在 36/36 满血态下的误报。要说清楚的是，CSV 我没有逐帧复算，训练也没有在我的机器上重跑过，我核到的是文件齐全、日志口径一致、SHA-256 索引在仓库里可对，峰值数字本身仍然只能算作者与报告人的自报。

<img src="https://img.freeaidog.com/images/blog/nv-uefi-unlocker-3060-12gb-throughput.webp" alt="社区实拍 RTX 3060 12GB 解锁前后生图吞吐对比，仓库证据包原图重编码版" />

## 最有分量的一份：只换启动态的训练 A/B

证据包里那份 followup 训练报告，设计得比跑分干净。同一个 3M 参数的 byte-level Transformer，WikiText-103 原始字节，6000 步 49.15M token，AdamW，种子 1337。两次训练唯一动的是启动态：一次不插盘走 stock 14 SM，一次解锁 36 SM。代码没换，功耗墙还是 90W，LACT 曲线固定，精度是自动的——`--precision auto` 会跑一个 FP32/FP16/BF16 微基准自己挑 dtype。

对照先看同精度。FP32 eager 139.71 到 91.39 ms/step，1.53 倍；compile 模式 105.57 到 64.94，token 吞吐 76,499 到 126,148，1.65 倍。FP16 那行才是真正的大瓜：stock 态下 FP16 eager 要 461.15 ms/step，比 FP32 慢 3.3 倍，微基准自动挑了 FP32——Tensor 死没死，看这行就够了。我读到这行停了半分钟。解锁后同一个自动选择挑了 FP16，eager 快 8.6 倍，compile 后 25.55 对 FP32 的 64.94，反超约 2.5 倍。

整条 6000 步的全流程账，分母这次给全：总耗时从 663.18 秒降到 161.96 秒，4.09 倍；纯算力段 642.41 秒对 151.25 秒，4.25 倍；每步均值 107.086 对 25.213 ms。仓库自己在报告里做了分解提醒：这 4.09 由两件事叠成，同精度硬件解锁约 1.6 倍，再叠上 FP32 切 FP16 AMP 的收益——后者在 stock 态根本没法用，FP16 比 FP32 还慢。质量没崩，val_loss 只差 0.11%，这个差距可信吗？一个种子、49M token 的预算，仓库自己在 Limitations 里标了没有多种子误差棒，0.11% 只能算噪声量级，别当质量提升读。显存占用峰值反而从 685.3 MiB 降到 399.7 MiB。

这个 A/B 把张量路径活没活从玄学变成了可按工程变量看的东西。4GB 显存和 128-bit 位宽还是硬天花板，36 个 SM 的 Tensor 产能喂不满的瓶颈在带宽和容量上，但方向验证了。

社区侧还有别的复现：3060 12GB 在 v2.1.6 加 617.42 驱动下，不同分辨率生图吞吐提高约 62% 到 75%，功耗 147.9W 到 170.2W；3080 丐版有评论自述 50% 以上提升。仓库把 15 位观众的 22 张截图全归档了，每张带原链接和 SHA-256，上面两张就是从那份索引里来的，我洗成了本地重编码版，原图指纹去仓库 sources.json 对。

## 上手路径：从只读预检到 U 盘

```bash
# 只读预检，不改任何东西
# Windows: ssdiag-x86_64-windows.exe --inventory   免管理员
# Linux:   python3 tools/diag-unlock.py --inventory 免 root

# Turing 目标机若选 GSP 路径，先在管理员 PowerShell 跑一次并重启
.\enable-turing-unlock.ps1

# 在目标机的解压目录制盘，脚本自动识别显卡代际
.\make-usbroot.ps1          # Windows PowerShell
bash make-usbroot.sh        # Linux / WSL / Git Bash
# 跨代机器显式指定：-Family 40 / 30 / 20 / 16，多代逗号并列，-Family all 全覆盖
```

生成的 `usbroot/` 内容拷进 FAT32 U 盘根目录，保留 `v67-*.bin` 解锁文件。从主板一次性启动菜单进盘，版本屏按空格或回车运行，30 秒不操作自动中止交回系统。目标 GPU 黑屏或冻结末帧属于正常，日志在盘根 `loader.log`。进系统后用 release 页单独附带的 `ssdiag` 检查状态——它不打进主 zip，内含未签名内核驱动，单独分发就是为了躲开杀软整包误报。每次冷启动需要重放。

失败协议也写在 README 里：遇到 STOP 或黑屏卡死，同一会话不要重试，完全断电、拔盘、跳过那个启动项，再照恢复文档排查。Windows 起不来报 `0xc000009a` 的情况，仓库单独有 lowmem 交棒文档。

## 坑账本，逐条来自 FAQ

S3 睡眠不兼容，恢复路径不经过 loader，解锁会丢，用 S4 或干脆冷启。Secure Boot 要关，或者走 EFI 自签信任，文档给了 A/B/C 三条路线加 `make-secureboot-cert` 的自动化。强开 `[DEF]` 会崩驱动，老老实实只回收 `[OFF]`。OVR TPC 解锁后做普通的禁用再启用会 Code 43。雷电 eGPU 有专门章节。Linux 下日志全绿却没提升的排查路径也给了。内置盘持久化安装省掉 U 盘，但那份 FAT32 分区在系统内可写、不受完整性保护，文档明说别让不可信用户碰它，缩盘建区前先备好 BitLocker 恢复密钥。`pmxdrv.sys` 的安全模型有一节必读披露，内核驱动未签名这件事作者没有藏。

## 工程骨架与我审到哪一层

这仓库不像随手糊的脚本。Rust workspace 按 crate 拆开，loader、romcore、sim、tools 各管一摊；falcgen 是从协议层生成 payload 的工具，pe-sbat 是给 Secure Boot 路线 B 打补丁的原生实现，模拟器 smoke test 也有。两百多个证据目录按平台、代际、主板逐个归档，连失败案例都留档，GA10x 的 `ResenseBlocked` 就写死在矩阵里。12 月 29 号起还开了个 16/20/40 全系的开核大赛，官方口径就是抽硅彩票。

我没逐行审完 Rust 代码，py 侧的诊断脚本也只是通读。TFLOPS 和帧率全部是作者与社区自报，我核到的是证据链完整、原始 CSV 与日志在仓库、SHA-256 可对。1650 的隐藏品相只有 TU106 版有，TU116 和 TU117 是真的没有 RT 和 Tensor。4GB 显存决定了它能训 3M 的小模型、跑不动像样的大模型。

能回退，是真的。代价也是真的：每次冷启动重放，Secure Boot 要动，S3 睡眠还会丢。想试就找闲置卡，先跑只读预检。主力卡别碰。

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/nv-uefi-unlocker-gtx1650-tu106-gpc-tpc-unlock-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

