---
title: "Benchmarking Local Models on a Single RTX 5090: Qwen4 Scores 100/100 on Gaokao Math, How Much Survives 40 Olympiad Problems?"
description: "Based on RTX 5090 benchmark data from V2EX and Juejin developer weiweilin, breaking down Qwen4-35B-A3B UD-Q4_K_XL, Inkling 2 Mini IQ4_NL, and Qwen3.8-27B across five Gaokao subsets, 40 Olympiad calibration problems, and 14 historical 220-problem runs, plus 64K Q8 KV Cache gaps and reasoning budget tuning."
pubDate: 2026-12-05
author: "Xiaoke · FreeAI Dog Core Dev Team"
category: "Hardware Benchmarks"
tags: ["RTX5090", "Qwen4", "Inkling2Mini", "llama.cpp", "MathReasoning", "HardwareBenchmarks"]
featured: true
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/rtx-5090-local-llm-gaokao-math-olympiad-benchmark/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


# Benchmarking Local Models on a Single RTX 5090: Qwen4 Scores 100/100 on Gaokao Math, How Much Survives 40 Olympiad Problems?

Seeing "100/100 on Gaokao math" for a local model makes it way too easy to get carried away.

Today I came across a benchmark post from `weiweilin` on V2EX, followed the link over to his long-form Juejin writeup, and went through every single table across 15 local deployment configs. He ran `llama.cpp b12977` on a single RTX 5090 with `CUDA 12.8`, `64K` context, single slot, and `Q8` KV Cache.

The headline number is eye-catching. `Qwen4-35B-A3B UD-Q4_K_XL` scored `100/100` on the base Gaokao sample. Switch to 40 Olympiad calibration problems, though, and it dropped to `33/40`. On the exact same run, `Inkling 2 Mini IQ4_NL` got `28/40`, and `Qwen3.8-27B Q4_K_M + MTP` got `26/40`.

Yet the total score is not even the sharpest signal. Dig into the trailing logs and you see what actually separates these runs: whether a model finishes writing an answer before hitting the `3,072`-token ceiling, or burns its entire budget stuck inside a thinking loop.

---

## 1. Which Gaokao Paper Actually Scored 100/100?

The original post split Gaokao math into five separate subsets drawn from `GAOKAO-Bench`. Laying all five out keeps the headline number in perspective:

| Gaokao Subset | Format and Item Count | Qwen4 Score | Other Configs and Notes |
| :--- | :--- | :--- | :--- |
| Base sample paper | 12 single-choice + 8 fill-in-the-blank | `100/100` | All correct; this is the headline full score |
| Independent bonus set | 4 standalone objective items | `20/20` | 4 out of 4 correct |
| Extended objective set | 36 single-choice + 12 fill-in-the-blank | `48/48` | `Qwen3.8 + MTP` also `48/48`; `Inkling` and `Coder390 + MTP` each `47/48` |
| Option-order swap check | 8 objective items with shuffled options | `8/8` | Still all correct after shuffling |
| Extended solution items | 4 proof/solution items, 4 step points each | `12/16` | Full step credit on first 3; 0 visible body on item 4 |

Across the 48 extended objective items, the leading quantized setups were separated by a single question. The author also shuffled the option order on 8 items and re-queried them; `Qwen4` still hit `8/8`, so it was not just memorizing option letters.

Still, the author is upfront about the caveat. `GAOKAO-Bench` is a public benchmark. Whether a model saw those items during pretraining cannot be ruled out locally.

The 4th extended solution problem tells a different story. `Qwen4` cleared the first three with full step credit, then burned all `3,072` output tokens on item 4 without producing a single line of visible solution text. The author reran that single item with the cap doubled to `6,144` tokens. Same result: zero visible text, two zeros in a row. The logs only prove the budget ran out, not whether an even higher cap would solve it.

---

## 2. 40 Olympiad Calibration Problems: 33 vs. 28, Not Statistically Separated

The December 5 matched rerun jumped straight to competition difficulty.

Those 40 calibration problems sampled 10 each from algebra, geometry, combinatorics, and number theory, mixing Chinese contest items, AIME, and numerically modified AMC questions. All three configs saw identical prompts in the same order, fresh session per item, temperature `0`, no external tools, total output capped at `3,072` tokens, and a `1,536`-token thinking cap per request using each model's native template:

| Dec 5 Config | Draft Head and Quant Details | Correct | Hit Output Cap | No Visible Body | Median First Body Text |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Qwen4-35B-A3B UD-Q4_K_XL` | Built-in MTP depth `1` | `33 / 40` | `1` | `0` | `4.372s` |
| `Inkling 2 Mini IQ4_NL` | No standalone draft model | `28 / 40` | `2` | `2` | `10.512s` |
| `Qwen3.8-27B Q4_K_M + MTP` | `Q4_0` compatible draft depth `2` | `26 / 40` | `4` | `0` | `10.922s` |

On raw accuracy, `Qwen4` beat `Inkling 2 Mini` by 5 questions and reached first visible body text in `4.372s` median time, over twice as fast as the other two.

Is that a decisive win? The author ran an exact two-sided McNemar test. Item by item, both models got `28` right and both missed `7`. Only `5` items separated them, all solved by `Qwen4` and missed by `Inkling`, giving `p = 0.0625`.

At a 40-question sample size, `p = 0.0625` still sits short of standard statistical significance. Betting heavily on a 5-item margin generalizing to unseen test sets is risky on just 40 problems.

More revealing are the **"Hit Output Cap"** and **"No Visible Body"** columns. On `Qwen4`'s single truncated item, it had already written out a candidate array and stopped mid-construction before stating a conclusion. `Inkling`'s two capped items produced zero body characters at all. Both score zero on grading. During debugging, though, a partial array tells you where reasoning stalled; a blank sheet forces you to trace where the entire token budget vanished.

---

## 3. Historical 220-Item Official Runs: Top Solver Falls Behind on Proofs

Earlier on, the author evaluated 14 configs on a larger 220-problem set: `200` solve items — 112 Chinese contest, 56 AIME, 32 modified AMC — graded on exact final values or equivalent expressions, plus `20` proof items with 4 rubric points each for `80` points total.

Here is the full table on the frozen original paper, where toggling MTP or DFlash counts as separate rows and `Qwen4` is absent since it only ran the later 40-item calibration set:

| Historical Config | Solve /200 | Proof Steps /80 | Notes |
| :--- | :--- | :--- | :--- |
| `Gemma 4` official 31B QAT | `150` | `53` | First in solving, mid-pack in proofs |
| `Inkling 2 Mini` | `138` | `66` | Highest proof step score overall |
| `Gemma Balanced` | `137` | `47` | — |
| `Gemma Balanced + MTP` | `133` | `47` | Enabling MTP dropped solve count by 4 |
| `Qwen3.8 HauhauCS` | `131` | `46` | — |
| `Qwen3.8 + MTP` | `128` | `41` | Only `4/20` on combinatorics proofs |
| `Coder390 + MTP` | `128` | `39` | — |
| `Muse + DFlash` | `126` | `52` | — |
| `Muse` | `124` | `55` | Disabling DFlash raised proof score by 3 |
| `Coder390` | `123` | `49` | — |
| `Qwen3.8` | `123` | `49` | — |
| `Qwen3.8 HauhauCS + MTP` | `118` | `43` | — |
| `Strata Flash Next` | `115` | `50` | — |
| `Laguna XS 2.1` | `74` | `40` | — |

Two things stand out immediately in that table.

First, quality cleanup did not flip the gap, yet the paired margin stays tight. After freezing the paper, the author found 8 flawed items in conditions, reference solutions, or wording and swapped in backup questions. `Inkling` moved from `138/200` to `143/200`, while `Qwen3.8 + MTP` moved from `128/200` to `133/200` — still 10 apart. On the cleaned set, `Inkling` uniquely solved 19 items vs. 9 for `Qwen3.8 + MTP`, giving an exact two-sided paired `p = 0.08716`. Keeping both the frozen and cleaned tallies makes sure a handful of bad questions is not driving the narrative.

Second, solving and proving are two different leaderboards. `Gemma 4` led solving at `150/200` but scored `53/80` on proofs. `Inkling` solved 12 fewer items yet climbed to `66/80` on proofs. In combinatorics proofs specifically, `Inkling` scored `19/20` against `4/20` for `Qwen3.8 + MTP`.

The difference shows up right in the scratchpad. Take this Chinese Olympiad combinatorics proof: partition `1` through `19` into two groups so the product of one equals the sum of the other.

`Inkling` did not wander. It picked `1, 2, 7, 12`:

- Product group: `1 × 2 × 7 × 12 = 168`;
- Sum of `1` through `19` is `190`; subtract `1 + 2 + 7 + 12 = 22`, and the remaining 15 numbers sum to `168`.

Both sides close at `168`, done. On the same problem, `Qwen3.8 + MTP` kept brute-forcing candidate combinations inside its thinking block until it slammed into the `3,072`-token wall with zero visible body text.

---

## 4. Does Doubling the Token Budget Fix It?

When a model outputs zero visible text, the reflex is to double `--predict`. Does that actually work? The author tested both directions.

On an earlier `Qwen4` run of the 40 calibration problems, the initial pass scored `27/40`, leaving 13 items without a gradable final conclusion. Rerunning just those 13 items with a `2,048` thinking cap inside the same `3,072` total cap forced all 13 to emit visible answers and recovered 5 correct solutions, bringing the selective-rerun total to `32/40` — tracked separately from the full December 5 rerun of `33/40`.

In the historical formal suite, widening total output from `3,072` to `6,144` on 6 fixed solve items split cleanly:

- `Inkling` climbed from `4/6` to `5/6`, using the extra room to finish a derivation;
- `Qwen3.8 + MTP` stayed stuck at `3/6` on both caps, burning twice the tokens in the same loop.

Extra output tokens only rescue runs that were almost ready to wrap up. Once a model enters a state loop, higher caps just spin your GPU fans longer.

---

## 5. 64K Context Settings, Missing VRAM Numbers, and Repro Command

Running `64K` context on a single 32GB RTX 5090 makes it tempting to assume plenty of headroom remains. Hold on and check what is actually documented.

Ask the concrete accounting questions first: how many GB is the `Qwen4-35B-A3B UD-Q4_K_XL` GGUF file on disk? How much of the 20B static Engram table stays mapped into VRAM via `mmap`? With 40 layers, 2 KV heads, and `Q8_0`, how many bytes per token per layer does KV cache take? At full `65,536` tokens on a single slot, how many MiB is the total KV cache, plus the embedded MTP head, and how much of 32GB is left?

The source post gives the runtime flags — RTX 5090, `llama.cpp b12977`, `CUDA 12.8`, `64K`, single slot, `Q8` KV — without publishing those four breakdown numbers. Since the ledger is incomplete, I am not going to pretend we know the exact remaining headroom. If you replicate this setup, watch `nvidia-smi` live before cranking `-c` all the way up.

To reproduce the "cap thinking, preserve final text" workflow on a 24GB or 32GB card with `llama.cpp`, use the `llama-server` flags below. Keep `--host 127.0.0.1` locked to loopback so LAN scanners or untrusted local scripts cannot hit an unauthenticated inference port:

```bash
# Ensure llama.cpp includes current architecture support and reasoning budget flags
./build/bin/llama-server \
  -m ./models/Qwen4-35B-A3B-UD-Q4_K_XL.gguf \
  -ngl 99 \
  -fa on \
  -c 65536 \
  -np 1 \
  -ctk q8_0 -ctv q8_0 \
  --temp 0 \
  -n 3072 \
  --reasoning-budget 1536 \
  --host 127.0.0.1 \
  --port 8080
```

Two practical snags to watch before kicking off a batch run.

First, `--reasoning-budget` depends heavily on the model's chat template. Some models hit the thinking limit and still fail to pivot cleanly into the final answer unless your system prompt explicitly instructs them to output the conclusion immediately after cutoff.

Second, never log only final accuracy on local math or code runs. Keep at least three columns in your logs: final score, full derivation trace, and whatever fragment spilled out on truncation. Whenever "no visible body" starts showing up, hold off on buying more VRAM. Trim the thinking budget first and rerun the failed item — it is usually cheaper than new hardware.

---

When your local reasoning model hits the token ceiling with zero visible output on code or math tasks, do you raise `-n` or cut the thinking budget?

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/rtx-5090-local-llm-gaokao-math-olympiad-benchmark/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

