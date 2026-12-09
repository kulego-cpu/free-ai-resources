---
title: '装 MFlashKV 卡在三个路径：社区在 Issue 里最想要的，是不要 RDMA 网卡那一版'
description: 'MiniMax 开源 MFlashKV，让加速器内核直接读写 NVMe 块，把 KV cache 与稀疏注意力 offload 到固态盘。我照 Ascend 那套装过一遍，第一关就卡在 shmem 与 hccp 三个路径，Issue #4 里不止我一个人。读完 README、DESIGN 和几个 Issue，讲讲它到底给谁用、社区在催什么、以及 V2EX 那句能不能搬到本地跑大模型的答案。'
pubDate: 2026-12-09
category: 'guide'
tags:
  - '推理架构'
  - 'KV缓存'
  - 'NVMe'
  - 'RDMA'
  - '昇腾'
author: '小可'
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/mflashkv-gpu-nvme-kv-offload-datacenter-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


M4 发布会刚过，V2EX 就有人发帖。他问，MiniMax 拿 MSA2 做了个 MFlashKV，用 SSD 缓存 KV、大幅省 HBM。那能不能搬到本地推理，跑更大的模型？我盯着这句看了半天。读完 README，又翻了一遍它的 Issue，答案比标题复杂。

先说我撞的墙。我照 Ascend 的说明装，在 950DT 上第一步编译就懵了。README 要你 export 三个变量：SHMEM_SRC、SHMEM_PREFIX、HCCP_INCLUDE。可到底往哪指，它没说清。我卡在这，翻 Issue 才发现不止我一个，#4 就是来问同样三个路径的。这算谁的锅？文档太省，还是尝鲜的人太急。维护者 Xseventh 后来补全了答案。SHMEM_SRC 是 ACLSHMEM 源码根，得跟装 libshmem.so 那份 revision 对上。PREFIX 指放 libshmem.so 的 install 目录。HCCP_INCLUDE 从 hicann/hcomm 的 v9.2.2 克隆，只取几个头。三个指对了，才谈得上往下编。

---

## 一、 它其实是哪一层东西

让 GPU 或 NPU 的 kernel 直接读写 SSD 上的 4 KiB 块，绕开文件系统和 page cache。绕开 OS 图什么？图把加速器发起存储那点往返开销压到最低。

DESIGN.md 里模型干净得有点过分。每条 IoLink 连一对 NVMe 的 I/O queue pair，批接口分两拍走。`submit_batches` 读每条链路的 device 侧计数，先把第一波发出去。这段 SSD 在干活时，加速器还能腾手做别的。`finish_batches` 再补完第一波，接着发剩下的、收剩下的。

波调度放在了加速端。你改一下 device 内存里的请求和计数，同一张 CUDA Graph 就能重放不同负载，根本不用重建。计数为 0 的链路直接空转。它给的是原语。离装完就能跑还隔着整整一层工程：调度、内存回收、错误路径，全得你自己接。

---

## 二、 可大多数人没 H100，只有没网卡的机器

社区真正上心的，是我这种。手里没 H100，也没 RDMA 网卡，就是一台单节点的普通消费级 GPU。

这事直接开进了 Issue。#3 有人求一个不要 RDMA 网卡的 DRAM-only 后端，理由很实在：单用户推理、VRAM 有限，KV cache 本来就装得进主机内存，干嘛还得为它插一张 RoCEv2。那条下面好几个人点了🎉，还有个追问 Ampere 笔记本 4GB 卡能不能当第一个目标。眼下这版呢？普通消费级机器基本进不去。

但维护者接了。Xseventh 回 #3 说，计划给 CUDA GPU 加一个 host DRAM 后端，接口尽量兼容现有的 IoBatch。社区在把它往消费级拖。FreeAI Dog 盯的就是这个。

---

## 三、 装之前，那条能把整盘写废的命令你得先认

README 用黑体单独警告的就是它。`write` 示例绕过文件系统，从 namespace 1 起点按 4 KiB 块计数直接裸写。一个块可能正压着分区表或文件系统元数据，一旦盖中，整盘直接挂不上。官方原话很重：rebind 驱动也救不回一次 write。所以它要你拿一块内容能随便覆盖的离线专用盘来跑写。

读则安全些。接管控制器保留盘上数据，模块起停只是重初始化控制器和内存队列，不格式化、不擦除。只读跑完，停 target、卸模块、rebind 驱动，Linux 还能重新发现原分区，把完好的文件系统挂回来。

权限面也不小。跑 `target_ctl` 要 `CAP_SYS_RAWIO`，要碰 `/dev/mflashkv_target`。endpoint 文件里装着 access key，README 让你丢进一个全新的私有目录。一套直接捅到裸设备和内核的接口。试它之前，先认这几条。

---

## 四、 回到那个问题：能不能本地跑更大模型

卡在一个数上。我按公开常见的 70B 级 GQA 配置算一笔。约 80 层、8 个 KV 头、head_dim 128、fp16。每 token 的 KV，2 乘 80 乘 8 乘 128 乘 2，约 0.32 MB。单条 128k 上下文的 KV cache，就是 0.32 乘 131072，大概 40 GB。

40 GB 的 KV，offload 到 NVMe 还想实时 decode？就得看那块盘。队列打满时，它能吐多少稳定的小块随机读？消费级盘的 4 KiB 随机读在这个量级上很吃力，延迟还抖。所以它更像给大集群省 HBM 的路子，不是给你笔记本开的后门。这个吞吐数 MFlashKV 的 README 没给，我也只能自己推。笔记本用户等得到吗？得等那个 DRAM 后端先落地。

---

## 五、 热度在哪，路铺到哪了

HN 那边它只有 36 分、一条评论都没有，讨论压根没起来。热度主要在 V2EX 和华语圈。真正的信号在移植。开源不到一周，PR 里已经有人往摩尔线程 MUSA、AMD HIP、AWS EFA 上铺后端，Issue 里还在问 ublk 块驱动。方向，大家是认的。

回到开头 V2EX 那个问题。我的答案很直白：现在别指望它救你的 16GB 笔记本，那台机器够不着它。等 #3 那条不要 RDMA 网卡的 DRAM 后端真合进主干，才是普通玩家该重新看它一次的时候。在那之前，你既没 Hopper 又没 RoCEv2 网卡，硬装除了撞一遍构建路径，还能剩下什么？大概只剩读懂 GPU 怎么直接开 SSD 队列这点收获。这趟不算白折腾。

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/mflashkv-gpu-nvme-kv-offload-datacenter-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

