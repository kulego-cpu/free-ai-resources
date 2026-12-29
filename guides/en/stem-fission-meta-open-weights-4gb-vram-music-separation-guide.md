---
title: "Stem Fission wires a separator onto a self-supervised music backbone — and it fits 4GB of VRAM"
description: "Meta's open-source Stem Fission claims 14.97 dB average cSDR on the four-stem MUSDB18-HQ benchmark, beating every prior published academic baseline and commercial product on each stem. I cross-checked its README, HF model card, arXiv abstract and source: the real trick is a self-supervised backbone called PupuM2D, and the 444M small model is pitched at on-device separation."
pubDate: 2026-12-29
author: "Admin"
category: "架构剖析"
lang: en
tags: ["Stem-Fission", "Music-Source-Separation", "Meta", "Open-Weights", "Local-AI", "PupuM2D"]
featured: true
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/stem-fission-meta-open-weights-4gb-vram-music-separation-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


<img src="https://img.freeaidog.com/images/blog/stem-fission-self-supervised-architecture.webp" alt="Stem Fission pipeline, MUSDB18-HQ cSDR bars and the three checkpoint tiers" />

Meta open-sourced Stem Fission this week, and it reads like a shot across the bow of "local vocal splitting". The paper abstract is bold: 14.97 dB average cSDR on MUSDB18-HQ four-stem, ahead of every prior public academic baseline and commercial product, and listeners ranked its output roughly on par with the real isolated stems. Bold claim. Yet the code, weights and even the encoder are all MIT, and the small model is only 444M, pitched at 4GB of VRAM. I checked these numbers against the paper, the HF card, the source and the author's own replies on HN. All traceable.

## The hinge is PupuM2D

Ordinary music source separation is plain supervised: train on a pile of mixtures paired with their clean stems. The bottleneck is physical. High-quality multitrack masters with isolated stems are rare, while raw mixed songs are everywhere online. That wall just sits there.

Stem Fission does not slam into it. It walks around. First a self-supervised music backbone, PupuM2D, pretrained on millions of songs with no stems at all. Then the separator is conditioned on the features that backbone pulls out. Sounds abstract, but it is one sentence: a representation that has heard a lot of music but was never taught how to split it, steering a splitting head that knows how to split but has heard very little.

They actually ran ablations too: backbone, encoder scale, band count, temporal context, one variable at a time. The appendix tables are long, and I skimmed past the middle of them. The direction is clear though. The state-of-the-art claim rests on this "self-supervised features feeding a supervised task" route, not on simply making the model bigger. Why call it new state of the art? Because labelled stems are scarce and unlabeled mixes are free to grab, and it spent its effort on the half you can actually get.

## The cSDR numbers, line by line

The abstract uses MUSDB18-HQ four-stem. I copied the numbers straight, so they do not drift through retelling:

```text
average cSDR: 14.97 dB
vocals 15.30 / drums 16.84 / bass 15.68 / other 12.05
14.48 dB even under the strictest joint museval protocol
authors claim every stem beats prior published baselines and commercial tools
```

Bass at 15.68 looks low next to vocals — is that stem worse? No. The `other` bucket is the hardest in MUSDB and got only 12.05. Comparing the four stems against each other means little; what matters is how much higher each sits than what others reported on the same benchmark. Signed by Reuben Dunn and four others, titled `Source Separation Using Pre-learned Embeddings`. I confirmed one line on the HF card: the encoder weights derive from PupuM2D and ship MIT too.

## On-device — can a small card run it

This is the part I actually care about. The HF card lays out the three checkpoints plainly:

```text
v1-Large   1034M  4.1 GB disk  ~7 GB vRAM at bf16   default
v1-Small    444M  1.8 GB disk  ~4 GB vRAM at bf16   about 40x faster than Large
dereverb    909M  3.6 GB disk  input is already-split vocals, strips the reverb
```

Usage is a single command. I reach for `uv`; the README's `pip install git+` line works too:

```bash
# Python 3.11+, README strongly recommends a GPU
uv tool install --python 3.12 git+https://github.com/facebookresearch/stem-fission

stem-fission song.wav                              # split into vocals, drums, bass, other
stem-fission one.flac --stems vocals --quality medium
stem-fission song.wav --model v1-Small --device cuda --output-dir stems
```

Reading the source, the entry point is `stem_fission.cli:main`. The flags `--stems`, `--quality`, `--model`, `--device`, `--output-dir` all line up. There is a `--device`, so it defaults to CUDA but lets you point elsewhere.

One snag worth naming. The README says WAV works out of the box and only Flac or Mp3 need TorchCodec's system libraries. Yet in its `pyproject.toml`, `torchcodec>=1.0` is a hard base dependency. Even a pure WAV path cannot dodge it at install time. The "works out of the box" line is tidier than reality. You only spot that clash by reading past the README.

Read the VRAM numbers with care too. Those are bf16 figures, and the paper ships no per-card curves. 1.8 GB of weights, a 4 GB inference estimate, the margin looks fine on paper. But squeeze a smaller card, or try CPU or MPS, and whether it completes and how long a track takes, the authors simply did not measure. That part is yours to sweep with batch and precision. I will not invent a table for you.

## What it does not split, and why I keep it bookmarked

Four stem buckets. That is it. The kick rides inside the drums track; there is no separate kick, snare or hi-hat, and the author confirmed exactly this on HN. Someone asked whether per-instrument separation is coming, and whether it fine-tunes as readily as the community's beloved Roformer. The reply was that finer stems are "on the table for a follow-up", a door left open, no date. Also, the repo is a working reference implementation, not a kernel-tuned one, by their own admission. So the published speed is a floor; line it up against later community builds with that in mind.

Is it worth adopting now? Depends on your card. With 6GB or more and a real need to pull vocals locally for covers or sample work, go ahead — the barrier genuinely dropped. Plainly: a throwaway 4GB card can now split a song cleanly. That is the whole story, and it is good.

How much lower can this go? I will take a bet: within three months somebody ships a v1-Small quantized under 2GB, and it likely will not be Meta doing it — the Roformer crowd always moves faster than an official release. Skeptical? Come back and re-read this in a while. Which card are you holding right now? Say it, and I will run the small-tier math for your setup.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/stem-fission-meta-open-weights-4gb-vram-music-separation-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

