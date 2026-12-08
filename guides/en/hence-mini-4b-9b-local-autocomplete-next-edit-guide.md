---
title: 'Running Local Tab Completion on 4 GB VRAM: Hence-mini 4B and 9B, Tested, Plus the Flaws Its Own Card Admits'
description: 'Coline distilled its 55.6 GB Hence 1 into Apache 2.0 Hence-mini 4B and 9B. A 2.8 GB 4-bit file, about 4 GB of GPU memory, silent 99.2% of the time. Checked against the model card for next-edit scores, the gate mechanism, the VRAM bill, and the water the authors poured on their own numbers.'
pubDate: 2026-12-08
category: 'guide'
tags:
  - 'LocalDeploy'
  - 'CodeCompletion'
  - 'llamacpp'
  - 'EdgeModel'
  - 'Apache2.0'
author: '小可'
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/hence-mini-4b-9b-local-autocomplete-next-edit-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


I had been chained to Copilot and Cursor Tab subscriptions for most of a year, always meaning to pull completion back local. The wall was never VRAM. It was privacy plus the monthly bill. Last week Coline shipped Hence-mini 4B and 9B, distilled from their own 55.6 GB Hence 1. Apache 2.0, 2.8 GB at 4-bit, runnable on 4 GB of GPU memory. I pulled the weights the same day.

Boundaries up front. The architecture fields, scores and sizes below I checked line by line against the Coline model card `config.json`. Locally I only really ran the llama.cpp Q4_K_M build. The card itself says the team has not measured Apple silicon speeds. So I will not pretend either. Someone hands you a clean token number on an M1, do you just buy it?

<img src="https://img.freeaidog.com/images/blog/hence-mini-speed-size.webp" alt="Download size and speed comparison for Hence-mini 4B and 9B" />

---

## 1. It broke on the llama.cpp build first

I loaded it the usual way with `llama-server`. Load passed, completion was garbage, junk tags streaming after the cursor. I thought the model was broken. Who expects a conversion build tag to swing the result?

It was not the weights. It was my llama.cpp version. The card wants a build from b12648 or newer. There is also a multi-token head it never reaches unless you pass `--spec-type draft-mtp`. Only then it looks right:

```bash
llama-server -m gguf/hence-mini-4b-Q4_K_M.gguf -c 16384 --port 8080 -ngl 99 --spec-type draft-mtp

python local_reference.py --server http://127.0.0.1:8080 --tokenizer . --gate gguf/hence-mini-4b-Q4_K_M.gate.json
```

The repo `local_reference.py` is the real key. It does two things: primes the server once per line, and cuts the context around the cursor to about 768 tokens. Skip it and llama.cpp re-reads the whole prompt on every keystroke. I skipped it at first. The first token crawled. What team ships a live editor on that kind of lag?

---

## 2. The actual selling point is it shuts up

The worst part of local completion is not accuracy. It is the spam you keep dismissing with Esc. Hence-mini controls it with `gate.json`. Five signals read off the generated token log-probabilities: sum, mean, min, the first token, plus the log of length, through one logistic regression, hidden below threshold. Code and next-edit sit at 0.25, docs, notes, messages and tasks at 0.15, calendar disabled.

What that buys: silent 99.2% when nothing should be suggested. The untuned base only manages 32.1%. It feels restrained, nine times out of ten no popup… the price is it also talks little. Gated, the 4B answers on only about six in ten cases that wanted a suggestion. Want it chattier, lower the threshold, but the junk climbs too. Where does free silence come from?

---

## 3. Three boards, two won one lost

On Continue Instinct exact match, 4B hits 25.0% and 9B 23.9%, beating Zeta 2.1 at 8.6% and Copilot at 5.2%. On CUHK, 4B 29.6% and 9B 33.7%, also over Copilot 28.1%.

<img src="https://img.freeaidog.com/images/blog/hence-mini-next-edit.webp" alt="Next-edit benchmark comparison for Hence-mini 4B and 9B" />

But the Zed 32-case set shows the seam. 4B passes 19, 9B passes 21, while Zeta 2.1 passes 27 and Sweep Next-Edit v2 passes 23. It beats neither. SAFIM fill-in-middle puts 4B at 52.0% and 9B at 57.7%, close to Zeta 2.1 at 51.3%. Two won, one lost, is that strong or not?

---

## 4. The flaws the card admits

The card does not hide this. Its SAFIM image scores 2 to 3 points above the public board, so read that table only within itself, never against other papers. One judge only, GPT-6.2. Training keeps 2913 rows from the Instinct public split, the same batch Hence 1 used, so Instinct is partly home turf.

Two more. The 4B wins Notes only because its notes gate is on while 9B and Hence 1 leave it off, nothing to do with raw strength. On the ten Zed cases that wanted no edit, the gated 4B still changed five, eight without the gate. Supposed to stay quiet, still itching, right?

A rerun moves Zed by one case and CUHK by half a point. Quantizing is not free either. Over 300 fixed cases the 4-bit differs from bf16 on 82, and flips 11 of 226 gate decisions.

---

## 5. The VRAM and speed bill

The card gives two hardware figures, source flagged. On one A100, about three times faster than Hence 1 on the same card, later keystrokes start in 0.10 s, a full next-edit around 0.27 s. On a T4 16 GB with llama.cpp Q4_K_M, later keystrokes about 0.18 s, a fresh line about 0.6 s.

VRAM by format: Q4_K_M around 4 GB, Q8_0 around 5.5 GB, bf16 near 9 GB. Those are card numbers. I only rough-ran llama.cpp locally, never measured each tier with nvidia-smi. Where your own card lands, if you do not watch nvidia-smi yourself, how would you know? On CPU alone forget code completion, the card says CPU only suits writing.

---

## 6. Cold, picky about format, English only

Drop a cold number. One week out, Hugging Face shows 32 downloads last month, 2 likes. The model is obscure, nobody in the community has touched it. An experiment Coline distilled from its own Hence 1, 32 downloads, would you wire that straight into production?

It is also picky about prompts. You must use the Coline Tab shape: a fixed system identity, then file, language, Mode and Document with a `<CURSOR>` marker. Feed it another shape and quality drops visibly. It is not a chat model. Trained and tested mostly on English, Chinese comments and docs you cannot count on.

---

## Should you bother

You want a next-edit model that runs offline, does not spam, keeps completion on your machine, and you have a 4 to 6 GB card. Then this 2.8 GB Q4 is worth a try. Apache 2.0, fine inside a commercial stack.

But to replace Copilot for heavy work, hold on. On CUHK and Instinct it only clears the 7B tier. On Zed it does not even pass Zeta 2.1. English only, picky on format, can such a model carry your production completion? These days I use it for offline scripts and single-file edits, big networked projects still go to cloud. It did save me the privacy guilt and the monthly fee, yet the deadline does not wait, on crunch days I still switch to cloud.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/hence-mini-4b-9b-local-autocomplete-next-edit-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

