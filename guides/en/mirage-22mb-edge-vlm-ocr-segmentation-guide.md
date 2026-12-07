---
title: 'Fitting Vision Understanding and OCR into 22 MB: Cactus Mirage 2-bit Mixed Precision and Where It Breaks'
description: 'Cactus Compute packs 51.3M parameters into a 21.6 MB mirage.cact file, claiming 74 ms five-in-one inference on a Samsung Galaxy S26 NPU. Checking their blog post, Hugging Face config.json, and HN 50785139 feedback reveals mixed-bit weight allocation, 512px downscaling loss, and strict Latin-only OCR limits.'
pubDate: 2026-12-07
category: 'guide'
tags:
  - 'Edge Vision'
  - '2-bit Quantization'
  - 'OCR'
  - 'CactusCompute'
  - 'On-Device AI'
author: '小可'
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/mirage-22mb-edge-vlm-ocr-segmentation-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


The day Cactus released `Mirage`, I went straight to `Cactus-Compute/mirage` and pulled `mirage.cact`. It came down at 21.6 MB.

21.6 MB for a vision-language model, object detector, instance segmentation, OCR, and form extraction. Five heads in one file. That sounded wild.

I do not have a Samsung Galaxy S26 on my desk. Their claimed `74 ms` NPU and `107 ms` CPU end-to-end numbers cannot be re-benchmarked locally. Every architecture field below was checked against `config.json` on Hugging Face. Latency and VQAv2 numbers come straight from `cactuscompute.com/blog/mirage`, and community test reports come from Hacker News thread `50785139`.

People on HN already ran it through the browser sandbox and local scripts. The results were rough. User `exe34` pointed it at a cat and got `baby` back. Can you ship that kind of misclassification to production? Another user, `sky2224`, wrote bluntly that its OCR lags far behind RapidOCR at under 20 MB.

<img src="https://img.freeaidog.com/images/blog/mirage-22mb-architecture-overview.webp" alt="Cactus Mirage on-device five-in-one vision capabilities and scene graph output" />

---

## 1. Mixed-Precision Math Inside 21.6 MB

The Cactus team lists `51.3 million` parameters packed into roughly `22 MB` via `2-bit Cactus Quants`, with the actual `mirage.cact` binary sitting at `21.6 MB`.

Pure 2-bit math on 51.3M weights gives roughly `12.825 MB`. Where did the extra 9 MB go? Mixed bit-widths.

Inspecting `config.json` inside `Cactus-Compute/mirage` turns up `cact_bits_map`:

```json
"cact_bits": 2,
"cact_bits_map": {
  "embedding": 4,
  "mhc": 4,
  "default": 2
}
```

Not every layer gets crushed down to 2 bits. Token embeddings and the four-lane `mHC` residual routing matrices stay at 4-bit. Meanwhile, the banded `HConvGLU` encoder channels and remaining floating-point tensors stay at `16-bit`. They compress the bulk dense matrices aggressively while propping up fragile routing and convolution paths with higher precision. Would cutting everything to 2-bit even survive? Most likely the scene graph collapses on the spot.

---

## 2. 512px Canvas Downscaling and HConvGLU Compression

To fit mobile compute budgets, Mirage applies two hard cuts on the encoder front end.

The first cut locks input resolution. `config.json` specifies `"canvas": 512`. Five `stem` stages of `[32, 64, 128, 256, 512]` shrink the image into a `16 × 16` grid of `256` feature cells. Feed it a crisp 4K desktop screenshot or a high-res document scan, and it gets squeezed down to 512 pixels before inference starts. HN user `c0wb0yc0d3r` ran a local x86 browser POC in about 1 second and got weak outputs. They already nailed why: once a large image shrinks that hard, the fine details are gone for good.

The second cut is `HConvGLU`. Standard 512-dim channel mixing needs a `512 × 512` matrix. Mirage wraps three banded convolutions inside fixed Walsh-Hadamard transforms, storing `512 × 65` weights per group—an 8x reduction—while letting transforms mix channels globally. Twelve attention blocks follow with grouped-query attention, `attn_kv_heads` set to `1`, and `4` register tokens acting as scratch memory.

The decoder side cuts corners too. Eight decoder layers share binaries with `Needle` and `Whistle`, using `18432` `Engram` lookup slots and `4` `mHC` lanes. Boxes, masks, and text are not all generated autoregressively token by token: the detection head outputs up to `64` object boxes and `32` text regions, while masks share prototypes. Actual text reading goes to 4 separate `CTC reader` blocks with `read_width` capped at `320`—any wider and on-device CTC slows to a crawl.

---

## 3. Zero CJK Support, and Cats Become Babies

Let us start with the sharpest pain point: this model cannot read Chinese, Japanese, or Korean characters.

The `CTC` text module only recognizes Latin script across `306` character slots—95 printable ASCII characters, accented Latin letters, 128 Latin Extended-A characters, plus 21 punctuation marks. That is it. Feed in a Chinese receipt, Japanese menu, or Korean street sign and you get gibberish.

Scene descriptions also cover only seven European languages: English, German, French, Spanish, Italian, Dutch, and Polish. Even in Cactus Compute's own COCO `231049` stop-sign showcase, French accents tripped it up into `ARRÉT`. That is not a fluke; the training coverage simply stops there.

What about piping Mirage's JSON into a text-only LLM? The Cactus team tested this on `VQAv2` validation—128 images, 256 questions—feeding Mirage JSON straight into `Qwen3-0.6B`. The numbers were underwhelming:

Passing the full JSON plus Mirage's own `reasoning` trace scored `31.3` out of 100. Dropping `reasoning` and keeping only raw structured fields actually raised the score to `33.1`. Worse still, feeding JSON from a completely unrelated image still scored `22.2` purely on language priors.

That `22.2` baseline hangs over the whole experiment. How much of that ~10-point bump actually comes from visual grounding? Even the Cactus team noted at the end of their post that follow-up runs with larger text-only models failed to show consistent gains and triggered format breakdowns.

Generalization took heat on HN as well. Both `fzysingularity` and `v9v` called the outputs rough unless your domain is super narrow or you distill your own weights. Meanwhile `aqua_coder` flagged an annoying frontend bug: the web sandbox re-downloads model weights every time you upload a new image, which makes you wonder if caching was missed completely.

---

## 4. Quick Python Setup and Enum Extraction

General recognition accuracy is weak—it called a cat `baby`. Yet the `extract` enum API is genuinely handy. Passing a dictionary returns the chosen label and probabilities directly, saving you from writing brittle regex parsers over raw JSON.

Per the repository `README.md` and blog post, installing the base package downloads and caches the engine and weights on first call:

```bash
pip install -U cactus-compute
```

Pulling specific fields, polygon masks, and running enum decisions takes a few lines:

```python
import cactus

vision = cactus.Mirage()

# Request boxes, scores, and polygon masks on a 0-1000 coordinate scale
record = vision.describe(
    "photo.jpg",
    sections=["objects", "text"],
    fields=["bbox", "score", "mask"],
    mask_format="polygons",
)
print(record)

# Structured enum decision: returns the selected label and probabilities
decision = vision.extract("photo.jpg", {
    "sign": {"enum": ["stop", "yield", "speed limit"]}
})
print(decision["form"]["sign"])
```

Native C apps can call `cactus_load` on `mirage.cact` and pass RGB arrays to `cactus_describe`. `Needle`, `Whistle`, and `Mirage` can share a single engine instance with isolated weights. That multi-model setup looks neat for tight RAM budgets, though keeping all three resident still leaves you wondering how much memory remains for actual app logic.

---

## 5. Where It Fits Right Now

What 21.6 MB can and cannot do is pretty clear from the numbers above. After a 512px squeeze, a line of 12pt code in a screenshot shrinks to roughly 6 pixels tall. Edges blur together, so scanning full PDFs or dense terminal captures is out of the question. If you need CJK OCR, stick with RapidOCR under 20 MB and move on.

My own stance is simple. I would not use this for open-world vision right now. Unless you are locked into tight storage on overseas edge hardware and only need rough English sign filtering or fixed-camera enum checks, `Mirage` is Apache 2.0 and takes ten lines of `cactus-compute` to test `extract`.

If you do test it, run it on your own messy production photos. Skip the curated COCO samples in the demo—those picked examples tell you nothing about daily production noise.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/mirage-22mb-edge-vlm-ocr-segmentation-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

