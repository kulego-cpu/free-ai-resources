---
title: "Full-parameter 1.5B fine-tuning on a 16GB Mac: ZipSR-MLX's 6.79 GB is steady-state, peak is 10.262 GiB"
description: "ZipSR-MLX holds the Qwen2.5-1.5B trunk resident at 6.784 GiB while end-to-end peak reaches 10.262 GiB. I ran the tests and smallest benchmark tier on PyPI 0.1.4 and checked parameter and version math for this checklist."
pubDate: 2026-12-27
author: "Admin"
category: "架构剖析"
lang: en
tags: ["ZipSR-MLX", "MLX", "Apple Silicon", "AdamW", "Qwen2.5", "Fine-tuning"]
featured: true
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/zipsr-mlx-masterless-4bit-adamw-16gb-mac-full-ft-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


<img src="https://img.freeaidog.com/images/blog/zipsr-mlx-architecture.webp" alt="ZipSR-MLX memory routing and 16 GB M4 peak benchmark chart" />

Full-parameter fine-tuning of a 1.5B model on a 16GB Mac rarely dies on the weight file itself. Qwen2.5-1.5B in BF16 is only around 3 GB on disk. Official FP32 AdamW keeps a master copy plus two moment buffers. Those three alone take 12 bytes per parameter, and gradients push it toward 16. Add forward and backward activations, and memory pressure pins to the ceiling.

Last night a project called `zipsr-mlx` showed up on GitHub. Its Show HN pitch was hard to ignore: masterless 4-bit AdamW fitting 1.5B into 6.79 GB on an M4. The headline looks good. License is Apache-2.0. Implementation is pure Python plus Metal shaders. Wheels went straight to PyPI. The repo was created at 18:22 Beijing time yesterday, and 0.1.0 hit PyPI twenty minutes later. Fast shipping. Does it actually save memory?

Release tags moved fast from last night into this morning. PyPI upload timestamps tell the story. 0.1.0 landed at 18:43, `0.1.0.post1` followed 42 minutes later, and 0.1.1 shipped at 21:57 that night. Then 0.1.2 at 03:20 AM, 0.1.3 at 07:06 AM, and 0.1.4 at 10:34 AM. Six releases in under 16 hours, with 14 commits on main. Memory-peak patches were still landing after 3 AM.

With a cadence like that, is someone doing careful accounting or patching under fire?

I set up an isolated virtual environment and installed `zipsr-mlx==0.1.4` from PyPI. The interpreter was Python 3.12.12. pip resolved `mlx` to the current `0.33.0`, well above the 0.30.1 floor suggested by the README. After installation I ran the full `tests/cpu` suite, and all 50 tests passed. I also picked 12 small-tensor Metal parity and convergence tests; they all passed in 2.60 seconds, including the SHA-256 bit-exact checks. The bundled 124M CLI benchmark ran on my machine too.

The 1.5B full-training peak and step timings come from the author's benchmark table in section 3 of the README. The environment listed there is a Mac mini M4 with 16.0 GiB of RAM. It runs macOS 15.3.2, Python 3.9.6, and MLX 0.29.3. Reading the numbers next to those version strings clears up a lot of confusion.

## Searching the README for 6.79 GB returns nothing; it matches another column

Take 6.79 GB and grep the README for it. The body contains `6.79` zero times. What matches is the Active column in the section 3 table: 6.784 GiB, with a few rows at 6.785 GiB. Rounded to two decimals, that lands right around 6.78 to 6.79. The Peak column right beside it reads **10.262 GiB**.

The unit does not match either. The table works in binary GiB; 6.784 GiB converts to 7.28 decimal GB. That is roughly 0.5 GB off. Writing 6.79 GB in the headline pairs a steady-state number with a decimal label. That is where the trap sits.

What separates steady state from peak? Anyone who has trained models knows. Gradients, temporary activations, and intermediate buffers do not all retire at the same instant. The spike halfway through a step decides whether you hit swap. A pretty resting balance says nothing about peak survival.

Put a few rows from that table side by side:

| Version and flags | Steady Active | Peak | Median step time |
| :--- | ---: | ---: | :---: |
| Official `stock_adamw_bf16_rtn` | 8.626 GiB | 11.921 GiB | 1404.4 ms |
| `v0.1.0` nocautious | 6.784 GiB | 14.876 GiB | 8328.8 ms |
| `v0.1.2` nocautious | 6.784 GiB | 13.572 GiB | 2438.2 ms |
| `v0.1.3` nocautious with consume_grads | 6.784 GiB | **10.262 GiB** | **1055.1 ms** |

Row one and the last row both look good. Now look at `v0.1.0`: steady state 6.784 GiB, peak **14.876 GiB**, nearly 3 GB above official BF16. Median step time is 8328.8 ms against 1404.4 ms on the official row — 5.9 times the step cost. Saving on steady state traded away peak memory and speed.

Which threshold blocks the peak? 10.67 GiB. The README says a 16GB M4 has a Metal working-set threshold near 10.67 GiB, and crossing it starts disk pressure. I checked that ratio on my 8GB Apple Silicon machine. Querying `max_recommended_working_set_size` through `mx.device_info` returned 5.333 GiB. That is exactly two-thirds of physical RAM. Two-thirds of 16 GB is 10.67 GiB, so the formula lines up.

Matching this against version history makes the progression plain. `v0.1.0` cut steady-state memory while temporary buffers still pushed to 14.88 GiB; the overnight releases all targeted peak. 0.1.3 finally got down to 10.262 GiB at 07:06 AM. Above the 10.67 GiB line, memory pressure kicks in and step time bounces from 1055 ms back to 2400 ms.

The author credits three changes: clearing gradients, chunked writeback, and operator fusion. Concretely, `consume_grads=True` frees gradients early and `eval_chunk_size=8` writes weights back chunk by chunk. The third piece fuses kernels in the large FP32 island. Miss one and peaks slip. Why weren't they all enabled in the first release? Commit history shows a staggered rollout: 0.1.1 hardened policies and checkpoints; 0.1.2 added island-last scheduling and fusion; chunked settings landed alongside the updated CLI.

## Local benchmark numbers match, but chained syntax blew up on screen

The author's table alone is not enough, so I ran the CLI myself. I picked only the light `124m` preset, which is safe on an 8GB machine:

```bash
python3 -m pip install "zipsr-mlx[lm]" "mlx>=0.30.1"
zipsr-mlx-bench --scales 124m --cache-limit-mb 512 --emit-leaderboard-row
```

The saved JSON is tidy. Active is `0.586`, Peak is `0.615`, and Cache is `0.308`, all in GiB. Those three numbers are identical to the M4 leaderboard row's `0.586 / 0.615 / 0.308` down to the third decimal place. Fixed tensor shapes and chunk sizes reproduce the same resident footprint across chips.

Speed differs. My test machine is an Apple M1 with 8GB of RAM on macOS 15.7.9. Median step time for the same command is **194.05 ms**. The author's M4 row is **106.94 ms**. M4 is about 1.81 times faster — is that expected? Very much so. M1 memory bandwidth is roughly 68 GB/s, and M4 sits around 120 GB/s. A 1.76x ratio tracks the workload. Also note the CLI runs one warmup step and takes the median of five; it measures pure 2D trunk weight updates with no forward or backward graph. Budgeting a real training step around 194 ms would mislead you.

Reading `src/zipsr_mlx/cli/bench.py` turned up two small blemishes. The file is only around 270 lines. Inside the timing helper `_timed_step_ms`, the call to `step_model` omits `consume_grads=True`. Unit labels are sloppy too. JSON keys are named `active_gb` and `peak_gb`, yet `_mlx_mem_gb` divides bytes by `1024.0**3`. The value is GiB and gets printed as GB. Keep that in mind. So the CLI's 1.5b row with a 6.884 GiB peak and the end-to-end 10.262 GiB figure measure different scopes — the CLI omits token embeddings and forward activations.

What actually stopped me at the keyboard was an error I hit myself.

Following common builder habits, I chained `set_dtype` onto the constructor and assigned the result. The very first gradient step crashed, with the top stack frame in `mlx/nn/utils.py` line 35:

```text
AttributeError: 'NoneType' object has no attribute 'trainable_parameters'
```

The model had just been constructed, so how did the variable become None? Reading `set_dtype` in MLX answers it immediately. It mutates parameter dtypes in place and returns `None` instead of returning self. Chained assignment stored `None` into `m`, so asking for trainable parameters blew up. Splitting model creation and dtype conversion into two separate lines fixed it at once. On mlx 0.33.0, chained assignment is a real hazard. Who connects this stack trace to dtype casting right away? I suspected my toy model class first. Only tracing `model.trainable_parameters` backward from the stack pointed to the return value of `set_dtype`. The class definition was fine.

I also checked an upstream API boundary mentioned in the README. The README says `mx.fast.metal_kernel` cannot reuse input buffers in place, citing upstream issue 2547 in `ml-explore/mlx`. Opening that issue page shows it marked Closed with `stateReason` set to `COMPLETED`. If upstream closed the issue, was the argument added? I passed a `donate` dictionary in mlx 0.33.0 and hit a type error on the spot:

```text
TypeError: metal_kernel(): incompatible function arguments
```

The printed signature still has no `donate` parameter. Closing an issue and shipping a keyword argument are separate things. This external limitation still holds on current MLX.

## When model weights stay in default float32, compression silently switches off

The second trap costs far more than chained syntax. I built a small model with four 256×256 linear layers plus an embedding layer and ran real optimizer steps under three dtypes. Then I read `q_state` and `fp32_state` stats directly. The results are blunt:

| Weight dtype | Params in 4-bit | Params in FP32 island | Warning printed? |
| :--- | ---: | ---: | :--- |
| `mx.bfloat16` | 262,144 | 262,144 | None |
| `mx.float32` | 0 | 524,288 | **Not a single one** |
| `mx.float16` | 0 | 524,288 | One UserWarning |

Line 452 of `optim/adamw.py` makes the rule rigid. `_is_group_island` checks the parameter dtype first: anything other than `mx.bfloat16` returns true immediately. The entire tensor goes into the FP32 branch with no negotiation. float16 at least triggers `warnings.warn` at line 194. What about float32? It skips even that notice and quietly runs in FP32. No alert by default.

Is the cost real? In the BF16 run, the toy model's 4-bit moment state occupies just `278,528` bytes. That is **1.0625 bytes** per parameter on average. Once everything falls into the FP32 island, state bytes jump to `6,291,456`. That is 12 bytes per parameter. What happens with a real model carrying a large vocabulary? Weights, moments, and gradients pile on, and your 4-bit optimizer uses more memory than stock. The worst part is that the terminal stays silent.

The 3.0625 B/p figure has its own scope. It combines a 2-byte BF16 weight with 1.0625 bytes of 4-bit moments and block scales. Only parameters entering the trunk get that 3.0625-byte treatment. Everything else sits in the FP32 island at 12 bytes per parameter.

How much of Qwen2.5-1.5B lands in the island? I pulled the official `config.json` from Hugging Face to calculate. The key fields are clean: `hidden_size` 1536, `intermediate_size` 8960, `num_hidden_layers` 28. Vocabulary size is 151936, and `tie_word_embeddings` is true. Embedding and output head share one tensor; QKV carries bias, and norms and biases stay in the island by policy.

I ran the math and compared it with the `memory_summary` values printed in the README:

```text
Per-layer trunk weights = QKV three matrices + O matrix + SwiGLU three matrices
                        = 1536*1536 + 2*1536*256 + 1536*1536 + 3*1536*8960
                        = 46,792,704
28-layer trunk total    = 1,310,195,712   — matches README zipsr_params

FP32 island = vocab embedding 151936*1536 = 233,373,696
            + QKV bias 28*2048 = 57,344
            + layer and final norm weights 87,552
            = 233,518,592          — matches README fp32_island_params

Trunk at 3.0625 bytes per param: 3.737 GiB
Island states at 12 bytes per param: 2.610 GiB
Static floor sum: 6.347 GiB; remaining gap is gradients and activations
```

Matching to the last digit means the author's parameter accounting is clean. The floor also exposes the tight margin: static weights and states already consume 6.35 GiB. Only 4.3 GiB remains below 10.67 GiB before subtracting activations. Once forward and backward graphs press in, sequence length has nowhere to grow. The author's 512-token row stays at 10.401 GiB by enabling gradient checkpointing on a short sequence. Can that budget hold at 2048 or 4096 tokens? The README gives no measured answer...

One more detail in `is_fp32_island`: matching works on parameter path strings. The hardcoded list in `core/policy.py` covers common names like `embed_tokens`, `wte`, and `lm_head`. There is also a block-128 alignment check; a column dimension not divisible by 128 falls back to FP32. If a custom model names its embedding layer differently or uses a vocab width misaligned to 128, could embeddings get compressed unintentionally? The author exposes `fp32_island_fn` for overrides, but you have to pass it yourself.

Leave `cautious_max_scale` alone too. It defaults to `None`. The class docstring in `core/policy.py` warns that setting it to `2.0` wrongly clips **46.5%** of healthy blocks. For bounded scaling, use the tested `4.0`.

## 0.5B uses more memory, and the upgrade advice hides a version gate

Look at the four arms for 0.5B first. Official `stock_adamw_bf16_rtn` peaks at just **4.084 GiB** with a **504.3 ms** step time; both ZipSR arms sit at **6.763 GiB** and 708 to 725 ms. Smaller model, higher cost: peak is **65.6%** higher and steps are over 40 percent slower. The author explains it under the table: on 0.5B the vocabulary is wide relative to hidden size, pushing 136.2 million parameters into the FP32 island — 27.6 percent of all parameters. FP32 states cost 12 bytes per parameter, double a pure BF16 state.

The `mlx>=0.30.1` upgrade advice needs its wording read closely too. The README claims the upgrade fixes the `is_constant` check bug and saves another 2.61 to 3.04 GiB, putting expected peak at `7.2 to 7.8 GiB`. The original word is `expected` — a formula projection, not a measured row. The last measured row in the 1.5B table still comes from 0.1.3 on `mlx 0.29.3`.

Why didn't the author run 0.30.1 himself? The bottleneck is the Python version on his M4. The table header states the interpreter is **Python 3.9.6**. PyPI metadata for mlx 0.29.3 allows `>=3.9`; **0.30.1 changed `requires_python` to `>=3.10`**. Official v0.30.1 release notes corroborate this: PR #2891 raised the minimum Python version, and PR #2897 is the commit fixing input buffer donation in compile. A Python 3.9 environment cannot install 0.30.1; typing the upgrade command there just makes pip report no matching distribution.

For the **74.6x** speedup in the isolated trunk table, check the denominator before believing it. At 500M, official FP32 takes 10847 ms per step while ZipSR takes 145 ms. Yet the official row's effective bandwidth is only 1.29 GB/s — a result of peak memory hitting 14.262 GiB and crashing into SSD swap, not an operator seventy times faster. On the 124M tier where both sides fit in physical RAM, the real speedup is **3.90x**. Avoiding swap collapse is genuine value; mixing the baselines is sloppy.

Don't over-read the training quality section either. Section 3 runs only 20 steps at `seq_len=64`. Every arm starts at loss 4.3767. By step 20, official BF16 bounces from 1.02 at step 10 back to 2.42. ZipSR cautious lands at 2.06, and nocautious at 2.55. Twenty steps only show absence of NaN. Can anyone claim a smarter model from 20 memorization steps? Long-horizon annealing comparisons are explicitly deferred to v0.2 in the README.

## Use this minimal workflow instead of half-copied commands

If you have a 16GB Mac and want to fine-tune a 1–3B model, save this minimal setup. Three rules are non-negotiable: Python 3.10 or newer, weights cast in place to bfloat16, and printing `memory_summary` on step zero to confirm the 4-bit parameter count exceeds zero.

```python
# Run inside a clean Python 3.10 or 3.12 virtual environment
# pip install -U "zipsr-mlx[lm]" "mlx>=0.30.1"

import mlx.core as mx
import mlx.nn as nn
from zipsr_mlx import ZipSRAdamW

mx.set_cache_limit(512 * 1024 * 1024)

# Cast model dtype in place on a separate line
# model = load_your_model()
# model.set_dtype(mx.bfloat16)

def make_optimizer():
    return ZipSRAdamW(
        learning_rate=5e-5,
        betas=(0.9, 0.999),
        eps=1e-8,
        weight_decay=0.01,
        use_cautious=True,
        eval_chunk_size=8,
    )

def run_steps(model, batches):
    opt = make_optimizer()
    for idx, batch in enumerate(batches):
        def loss_fn(x):
            logits = model(x)
            return mx.mean(logits.astype(mx.float32) ** 2)
        loss, grads = nn.value_and_grad(model, loss_fn)(batch)
        mx.eval(loss, grads)
        opt.step_model(model, grads, consume_grads=True)
        del grads
        if idx == 0:
            info = opt.memory_summary()
            print("zipsr params:", info["zipsr_params"])
            print("fp32 island params:", info["fp32_island_params"])
            assert info["zipsr_params"] > 0, "weights fell back to FP32 island"
        assert not mx.isnan(loss).item(), f"step {idx} got NaN"
    return opt
```

The mean-square loss inside `loss_fn` is only a placeholder; swap in next-token cross entropy when hooking up `mlx-lm`. Keep the `assert` on step zero — it catches weights that never entered 4-bit mode. For sequence lengths of 512 and above, the author's setup wraps the first layer in `grad_checkpoint` to hold peak at 10.401 GiB. Use it for longer contexts.

Before submitting rows to the community leaderboard with `zipsr-mlx-bench`, check what `--cpu-selftest` actually does. The flag name sounds like pure CPU mode. Line 254 of `bench.py` runs a 256-element NumPy selftest and static shader check on top of whatever `--scales` presets you pass. Those presets still allocate tensors on the Metal GPU. The README's leaderboard command passes all three presets straight through, so copying it on an 8GB machine pushes the 1.5B preset onto the GPU too. Can an 8GB machine handle that? The estimation guard is loose. `_estimate_scale_gb` warns only when estimated memory exceeds 90 percent of physical RAM. On 8GB, 90 percent is 7.2 GB, and the 1.5b estimate around 6.7 GiB slips right under. Yet the Metal working-set limit is just **5.33 GiB**. On an 8GB machine, stick to `124m` or `124m,500m`.

Compatibility has one more gate. `ZipSRAdamW` does not inherit from `mlx.optimizers.Optimizer`. You cannot pass it to the `train` function in `mlx_lm.tuner.trainer`, so you write the loop yourself — a limitation the README admits in its collapsible notes. Checkpoint saving is clean, though. It uses `mx.save_safetensors` plus JSON metadata and avoids pickle entirely. Restore validation is strict on shape and dtype; test restoring with a small model before crossing version upgrades.

## Spend memory budget here or stay on stock optimizers

Back to the buying decision. You already own a 16GB Mac and genuinely want full-parameter fine-tuning on 1.5B to 3B. When official FP32 won't fit and BF16 peaks near 11.9 GiB, the combination added in 0.1.3 and later offers a working path. All 62 tests and the 124M benchmark I ran matched the underlying memory math, and that math holds up.

In these cases, closing the tab saves time.

Is your model only 0.5B? Official compiled BF16 AdamW peaks at 4.08 GiB with 504 ms steps — faster and smaller. Does your machine have 24GB or more, leaving the 1.5B peak of 11.92 GiB far below the 16 GiB working-set line? The author admits stock single-graph compilation has lower step latency there. If you just want a drop-in option for an existing trainer, wait for the `v0.2.0` C++ extension.

Here is where the repo stands today. Star count is still single digits, the Issues list is empty, and all three community leaderboard rows come from the author's M4. The memory math adds up and checkpoint format is clean. What lacks certainty is interface stability — six releases in 16 hours means behavior can shift by next week. If you run training with it, pin your wheel version first. Then exercise checkpoint save and restore on a small model. Will cross-version restore throw an error? Skip that check, and you pay in debugging time later.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/zipsr-mlx-masterless-4bit-adamw-16gb-mac-full-ft-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

