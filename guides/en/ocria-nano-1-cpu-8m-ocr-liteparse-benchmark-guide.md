---
title: "8.1M Parameters at 426ms per Page on Pure CPU: OCRia-nano-1 Local Document Parsing & License Pitfalls"
description: "Need to parse scanned PDFs and tables without a GPU? A breakdown of LlamaIndex's 8.1M CPU pipeline OCRia-nano-1, ParseBench-2 six-dimension scoring, why three CPU parsers hit the exact 3.1 chart floor, and commercial caps inside LICENSE Attachment A."
pubDate: 2026-12-01
author: "FreeAI Dog Editorial Team"
category: "Hands-On Advanced"
tags: ["OCRia-nano-1", "LiteParse", "CPU Inference", "OCR", "Document Parsing", "ONNX", "WASM", "Budget Hardware"]
featured: true
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/ocria-nano-1-cpu-8m-ocr-liteparse-benchmark-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


# 8.1M Parameters at 426ms per Page on Pure CPU: OCRia-nano-1 Local Document Parsing & License Pitfalls

Chewing through scanned PDFs on an old CPU-only box has long been frustrating.

Bundled Tesseract averages 751ms per page, with P90 tail latency dragging out to 2420ms on merged tables while producing broken Markdown pipes. Switching to a vision-language model brings its own pain: local RAM struggles to hold 4B weights, and single-page image rendering stalls under CPU compute.

LlamaIndex recently published `OCRia-nano-1` weights on Hugging Face, compressing parameters down to 8.1M. Distilled from their 4B document teacher `OCRia-1` at 1/500th the parameter budget, the full weights plus ONNX Runtime weigh roughly 60 to 75MB combined.

After pulling the repo, checking `ParseBench-2` dataset specs, and reading the `LICENSE` attachments end to end, the actual scope and hidden traps of this pipeline become straightforward.

---

## 1. No Standalone Script: You Must Run It Through LiteParse

Cloning the Hugging Face repository reveals no `modeling_*.py` file and no standalone Python entrypoint. As the model card clarifies, these files cannot run independently—they serve exclusively as the OCR and layout backend for the open-source `LiteParse` parser.

LiteParse parses born-digital PDF spatial text via PDFium in roughly 2 to 5ms per page. Only scanned pages trigger rendering and OCR execution. Installing the CLI and pulling `ocria-nano` downloads the weights with pinned sha256 verification and promotes it to the default backend:

```bash
pip install liteparse
lit models pull ocria-nano
lit parse scan.pdf --format markdown
```

To benchmark against legacy OCR, pass `--ocr-backend tesseract`; add `--extract-blocks` to emit bounding-box JSON layout items.

---

## 2. Inside the 8.1M Breakdown: Seven Specialized Modules

Listing every model file in the pipeline shows how the architecture splits text recognition from structural recovery:

```text
det.onnx         -> Depthwise-separable line segmentation detector, 0.08M
router.onnx      -> Script and upside-down line router, 0.04M
rec_latin.onnx   -> Latin int8 CTC recognizer covering 791 characters, 0.80M
rec_world.onnx   -> World-script CTC recognizer covering ~17 scripts, 0.98M
rec_rtl.onnx     -> Right-to-left recognizer for Arabic and Hebrew, 0.71M
rec_cjk.onnx     -> CJK recognizer for Chinese, Japanese, and Korean, 1.27M
tablenet.bin     -> LayoutNet: 6-layer transformer over text units + CNN branch, 4.27M
```

The six detection and OCR weights total just 3.9M parameters. The remaining 4.27M sits inside `LayoutNet`, pairing CNN visual features with a 6-layer transformer across text units to classify 13 layout block types and emit HTML tables with full `colspan` and `rowspan` structure.

<img src="https://img.freeaidog.com/images/blog/ocria-nano-routing.webp" alt="OCRia-nano-1 detected text lines colored by multi-script router" />

Server and desktop builds run on native ONNX Runtime, while browser and edge targets switch to `@llamaindex/liteparse-wasm` powered by Rust `tract`. Restricting WASM downloads to Latin text without layout prediction via `{ scripts: ["latin"], layout: false }` shrinks total asset weight to 1.5MB:

```typescript
import init, { LiteParse, OcriaNano } from "@llamaindex/liteparse-wasm";

await init();
const ocria = await OcriaNano.fromUrl();
const parser = LiteParse.withOcriaNano({ ocrEnabled: true, outputFormat: "markdown" }, ocria);
const result = await parser.parse(pdfBytes);
```

---

## 3. Auditing ParseBench-2 Scores and the 3.1 Chart Anomaly

LlamaIndex's technical report `ocria-nano-1-report.pdf` compares CPU parsers inside uniform 16-vCPU containers running one worker per core, averaging throughput over five hosts across 300 random ParseBench pages:

| CPU Pipeline | ParseBench-2 Overall | Tables | Layout | Charts | 16-vCPU pages/s | 1-Core Mean / P90 ms |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| LiteParse + Tesseract | 48.7 | 36.2 | 49.4 | 1.2 | 14.2 | 751 / 2420 |
| Marker 2.2.0 fast | 52.5 | 43.6 | 61.0 | 3.1 | 24.7 | 578 / 1111 |
| Indra 1.1.2 | 55.1 | 47.6 | 65.2 | 3.1 | 29.6 | 440 / 871 |
| LiteParse + OCRia-nano-1 | 59.2 | 59.5 | 72.4 | 3.1 | 27.8 | 426 / 862 |
| OCRia-1 4B GPU Teacher | 87.0 | 89.9 | 89.2 | 77.4 | N/A | N/A |

<img src="https://img.freeaidog.com/images/blog/ocria-nano-accuracy-cost.webp" alt="ParseBench-2 accuracy vs CPU throughput comparison for OCRia-nano-1" />

One number stands out immediately: `Marker 2.2.0 fast`, `Indra 1.1.2`, and `LiteParse + OCRia-nano-1` all hit the exact same `3.1` score on `Charts`.

Three unrelated architectures hitting an identical decimal score rarely happens by chance.

Inspecting `run-llama/ParseBench` reveals why. `ParseBench-2` evaluates 4,317 page cases from 2,645 real documents across six unweighted dimensions—Text, Formatting, Tables, Charts, Layout, and Forms—using severity-capped scoring where swapped headers or flipped numbers cap page scores. Crucially, the 568-page `charts` subset scores parsed output against full underlying data tables.

Pure CPU OCR pipelines have no vision decoder capable of reading bar heights or line plots back into raw numerical tables. On chart pages, they simply extract axis labels and stray legend strings, hitting nearly identical floor overlap scores around 3.1. To reproduce this benchmark locally, run:

```bash
uv run parse-bench run liteparse_ocria_nano --dataset parsebench-2
```

Where the 8.1M weights truly shine is table and layout parsing: table accuracy jumps from 36.2 with Tesseract to 59.5, layout climbs from 49.4 to 72.4, and single-core latency drops to 426ms mean with 862ms P90. Disabling LayoutNet boosts throughput to 37.2 pages/s, though overall score drops back to 51.2.

Keep two measurement caveats in mind. First, 426ms comes from native server ONNX Runtime; running single-threaded in browser WASM takes 1000 to 4000ms per scanned page on a laptop. Second, handwritten annotations and heavily degraded scans remain explicit weak spots in LiteParse's own documentation, so expect wider real-world P90 variance than the 300-page benchmark sample.

---

## 4. Separating Apache-2.0 Shells from Open RAIL-M License Caps

Seeing the blue `Apache 2.0` badge atop `LiteParse` misleads many teams into assuming the weights carry no strings. Reading to the end of `LICENSE` reveals two completely separate legal tracks.

Under **Attachment B**, the runtime stack stays permissively open: `LiteParse` is Apache-2.0, `ONNX Runtime` is MIT, and `tract` is Apache-2.0 or MIT.

However, `OCRia-nano-1` weights use a modified **Open RAIL-M** license whose teeth sit inside **Attachment A, Section 2 — Commercial**. Free commercial use terminates if your organization generated over $2M in prior-year gross revenue, raised over $2M in total equity or debt funding, or—at any company size—uses the weights in a Competing Service against LlamaParse outside research.

Personal knowledge bases and small internal RAG pipelines generally fall within those exemptions. Where internal batch automation borders on competing-service interpretations remains ambiguous from text alone—check directly with LlamaIndex or legal counsel before commercial deployment.

---

## 5. Practical Tiered Routing for Local Pipelines

Expecting an 8.1M CPU pipeline to solve statistical plots, dense formulas, or messy handwriting misses its sweet spot. Use `LiteParse` plus `ocria-nano` as a zero-GPU first filter to process standard printed pages and routine financial tables cheaply, then route flagged chart pages or difficult scans to a 4B VLM or cloud fallback. What heuristics are you using to decide which pages get escalated to heavy VLMs?

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/ocria-nano-1-cpu-8m-ocr-liteparse-benchmark-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

