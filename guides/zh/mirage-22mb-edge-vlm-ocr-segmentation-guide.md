---
title: '22 MB 塞下视觉理解与 OCR：拆解 Cactus Mirage 的 2-bit 混合位宽与边界'
description: '5130 万参数压缩进 21.6 MB 的 mirage.cact，官方标称在三星 Galaxy S26 NPU 跑出 74 ms 五合一视觉推理。对照 Cactus Compute 原文、Hugging Face config.json 与 HN 50785139 实测反馈，核对混合位宽体积组成、512 像素缩放损耗以及拉丁语系 OCR 的真实边界。'
pubDate: 2026-12-07
category: 'guide'
tags:
  - '端侧视觉'
  - '2-bit量化'
  - 'OCR'
  - 'CactusCompute'
  - '边缘推理'
author: '小可'
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/mirage-22mb-edge-vlm-ocr-segmentation-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


Cactus 放 `Mirage` 那天我去翻了 `Cactus-Compute/mirage`，`mirage.cact` 下下来是 21.6 MB。

21.6 MB 塞一个视觉语言模型，外加目标检测、实例分割、OCR 和表单抽取。五套头。有点离谱。

我手头没有三星 Galaxy S26。官方标称 `74 ms` NPU 与 `107 ms` CPU。这组耗时本地复测不了。下面提到的架构字段，全部对着 `config.json` 核过。延迟数据与 VQAv2 分数抄自官方博文；社区反馈来自 HN `50785139` 讨论串。

HN 那边已经有人拿浏览器沙盒和本地脚本跑过一轮了。结果不太好。用户 `exe34` 把镜头对准自家的猫，模型吐出来的标签是 `baby`。这种误判能直接进生产吗？另一位 `sky2224` 也直接吐槽，它的 OCR 远不如不到 20 MB 的 RapidOCR。

<img src="https://img.freeaidog.com/images/blog/mirage-22mb-architecture-overview.webp" alt="Cactus Mirage 端侧视觉模型五合一能力与场景图输出示意" />

---

## 一、 21.6 MB 里的混合位宽

Cactus 团队写的是 `51.3 million` 参数，靠 `2-bit Cactus Quants` 压进约 `22 MB`。实际部署文件 `mirage.cact` 占 `21.6 MB`。按全网 2-bit 裸算，理论体积只有 `12.825 MB`。多出来的将近 9 MB 去哪了？原因就在混合位宽。

打开 `Cactus-Compute/mirage` 里的 `config.json`，里面有个 `cact_bits_map` 字段：

```json
"cact_bits": 2,
"cact_bits_map": {
  "embedding": 4,
  "mhc": 4,
  "default": 2
}
```

整张网络并没有全压进 2-bit。Token 词表嵌入层与四路 `mHC` 残差路由矩阵死守在 4-bit。编码器里那批带状卷积 `HConvGLU` 通道和其余保留张量，干脆留在 `16-bit` 浮点精度。占参数大头的密集矩阵压下去，再用高位宽把脆弱的路由和卷积通道托住。这才是 `21.6 MB` 的真实账面构成。全切进 2-bit 能跑吗？大概率直接塌掉。

---

## 二、 512 像素画布与 HConvGLU 瘦身

为了把推理压进手机端侧，Mirage 在编码器前端做了两层硬裁剪。

第一层卡在输入分辨率。`config.json` 写明了 `"canvas": 512`。五级卷积主干 `stem` 依次为 `[32, 64, 128, 256, 512]`。最终输出 `16 × 16` 共 `256` 个特征格。不管原图是 4K 截图还是高分扫描件，进网络前统一缩到 512 像素。HN 用户 `c0wb0yc0d3r` 在 x86 浏览器跑本地 POC 约 1 秒。效果偏弱。原因他自己已经点透了：大图缩完以后细节已经糊了，后续怎么推理救得回来？

第二层瘦身靠 `HConvGLU`。常规 512 维全连接通道混合需要 `512 × 512` 矩阵。Mirage 改用固定 Walsh-Hadamard 变换包住三组带状卷积。每组只存 `512 × 65` 个权重，参数量砍掉约 8 倍。变换矩阵则负责维持通道间的全局交互。紧接着的 12 层注意力块采用分组查询注意力。`attn_kv_heads` 只留 `1` 个头，再塞进 `4` 个寄存器 token 充当临时草稿区。

解码端更省事。8 层解码器与 `Needle`、`Whistle` 共享底层二进制。里面内置 `18432` 个 `Engram` 槽位与 `4` 路 `mHC` 残差通道。框、掩码和文字识别并不全靠解码器逐字吐出：检测头最多出 `64` 个目标框与 `32` 个文本区；掩码头共享原型。文字识别交给 4 块 `CTC reader` 单独切图。`read_width` 卡在 `320`——再宽一点，端侧就会慢得没法用。

---

## 三、 不认汉字，也不怎么认识猫

先说最疼的一处：这模型不认识汉字。

`CTC` 文字识别模块只认拉丁字母。字符表一共 `306` 个槽位——95 个可打印 ASCII、一批带变音符号拉丁字符、128 个 Latin Extended-A，加 21 个标点。没了。中文发票、日文菜单、韩文路牌，喂进去全是乱码。

描述语言也只有七种：英、德、法、西、意、荷、波。连官方自己展示的 COCO `231049` 停车牌样张，法语重音都被识别歪了。`ARRÉT` 直接认错。这不是偶发失误，是字符集覆盖不够。

至于接纯文本大模型有没有增益？Cactus 团队自己做过对照实验。他们挑了 `VQAv2` 验证集 128 张图、256 道题，让 Mirage 输出 JSON 喂给 `Qwen3-0.6B`。结果挺反面：

完整 JSON 带 `reasoning` 推理轨迹，得分是 `31.3`。把 `reasoning` 删掉，只留基础结构化字段，得分反而涨到 `33.1`。最难看的是对照组：故意塞另一张无关图片的 JSON 进去，`Qwen3-0.6B` 靠语言先验硬猜，居然也能拿到 `22.2` 分。

22.2 这个数是悬在那里的。多出来的十分出头，到底有多少真正来自视觉感知？Cactus 团队自己在文末也承认。后续换用更大的纯文本模型复测，同样没有稳定提升。而且回答格式还会崩坏。

泛化这块 HN 上还有几个真实吐槽。`fzysingularity` 和 `v9v` 都反馈通用表现相当粗糙。业务要是不够狭窄，或者不愿自己拿大模型蒸馏微调，直接上线大概率要翻车。另外 `aqua_coder` 提了个很具体的工程坑：官方网页 demo 每次重传图片都会重新触发权重下载。试几次还真让人怀疑是缓存逻辑写漏了？

---

## 四、 本地 Python 上手与枚举抽取

识别精度确实不行。猫都能认成 `baby`。但 `extract` 那个枚举入参接口设计得是真顺手。传个字典进去就直接出选中项和概率分布，省掉写一堆正则去抠 JSON 的功夫。

仓库 `README.md` 与博文给出的 Python 接入方式如下。装完底座，首次调用会自动拉取引擎与权重缓存：

```bash
pip install -U cactus-compute
```

抽取指定字段、多边形掩码以及做枚举决策的调用逻辑很简单：

```python
import cactus

vision = cactus.Mirage()

# 只取目标框、置信度与多边形掩码，坐标归一化在 0 到 1000
record = vision.describe(
    "photo.jpg",
    sections=["objects", "text"],
    fields=["bbox", "score", "mask"],
    mask_format="polygons",
)
print(record)

# 结构化枚举决策：直接返回选中项与概率分布
decision = vision.extract("photo.jpg", {
    "sign": {"enum": ["stop", "yield", "speed limit"]}
})
print(decision["form"]["sign"])
```

C 端应用可以直接调用 `cactus_load` 加载 `mirage.cact`。配合 `cactus_describe` 传入 RGB 像素数组就行。`Needle`、`Whistle` 与 `Mirage` 能共存于同一个引擎实例，各自管理权重。多模型并存适合内存吃紧的终端。只是真要同时常驻三个权重，留给业务代码的空间还剩多少？

---

## 五、 现在能用在哪

21.6 MB 能干什么、不能干什么，上面这些数基本摊平了。512 画布压完，一行 12pt 的代码截图大概只剩 6 个像素高。字形边缘糊成一片。指望它扫整页 PDF 或者高清终端截图，肯定不现实。需要中文、日文、韩文 OCR 的场景，老老实实换回不到 20 MB 的 RapidOCR，没必要跟通用小模型硬耗。

我自己的态度很明确。这模型我现在不会拿来做通用识别。除非你手里有卡死存储的海外硬件，只做英文标牌粗筛，或者限域表单打分。`Mirage` 遵循 Apache 2.0 开源。十来行代码就能跑通一个 `extract` 流程。

真打算试的话，拿你自己的真实照片去跑边界。别用 demo 里那些 COCO 样张。那些挑过的图能代表日常生产环境吗？

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/mirage-22mb-edge-vlm-ocr-segmentation-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

