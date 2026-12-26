---
title: "Fitting 422B into a 48 GB Mac for 100 prompts pulled 62.94 TB off the SSD"
description: "Re-scoring Chatporteur v0.3.0's raw per-question JSONL with its own quality.py and checking source constants: how a 48 GB M4 Pro splits memory for Mistral 5 Nano 95B and Flash 422B, LFRU expert caching, F_NOCACHE reads, FP8 context math, and real client limits."
pubDate: 2026-12-26
author: "Admin"
category: "架构剖析"
lang: en
tags: ["chatporteur", "mistral-5", "apple-silicon", "moe", "expert-offload", "metal"]
featured: true
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/chatporteur-48gb-mac-mistral5-flash-ssd-expert-streaming-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


Chatporteur published v0.3.0 on December 26 at 06:28 Beijing time. Its pitch is one sentence. A Mac with 48 GB of memory can run 422B. Flash takes 99.4 GiB installed. That is bigger than the machine's entire memory. Author blaneart used an M4 Pro with 48 GB of RAM on macOS 27.2.1. Mistral's own card starts Flash on 8 H100s, or 4 H200s, or 2 B200s. How does a 48 GB Mac squeeze onto that list? The answer is the SSD.

I pulled the core docs and Swift sources at tag v0.3.0. Pinning the tag matters, because a default clone of main drifts with new commits. This is the exact snapshot I checked:

```bash
git clone --branch v0.3.0 https://github.com/blaneart/chatporteur.git
```

I went through the design doc, server doc, and benchmark tables section by section. The author also published raw answers and per-question telemetry JSONL. I copied those files locally, re-scored them with his own quality.py, and summed read bytes and decode seconds line by line. All speeds and latencies below come from the author's M4 Pro measurements. My work was checking source constants, recomputing config math, and re-grading the raw answers. It took one pass to hit a documentation trap.

Fix the baseline first.

Two stale tables sit in the middle of BENCHMARKS.md. They print longform 12 items at 611 s, 2,417 GB read, and 9/12 passed. They print short 50 items at 30/50 passed. The bottom of the same file gives another set. After changing the expert cache policy, the 12 long prompts rerun in 437 s and read 1,488 GB. The author updated the bottom note and forgot to pull the old tables. I summed the read bytes across the 12 rows of flash-longform.jsonl. The total is 1,487.90 GB. Summed elapsed time is 437.1 s. The files in the repo's final directory belong to the new policy.

The scores disagree too.

Re-scoring that file with quality.py gives 33/50 on short answers and 8/12 on long ones. That matches the 76/102 total in the opening summary, and clashes with the 30/50 in the stale middle table. GPU peak differs slightly as well. The old table lists Nano at 34.80 GiB and Flash at 31.05 GiB. Taking row maxima from the raw JSONL gave me 34.65 and 30.62 GiB. Write from the top half of the file alone and your numbers mix two runs. The 14.52 GB in the old short-answer table is easy to misread too. That is the per-item median scale, not the 50-item total. In the current files, 50 short prompts read 814.40 GB in total. Mean per item is 16.29 GB, median 14.32 GB. The smallest read 8.41 GB and the largest 46.89 GB. How does a short question of a few dozen characters pull five times the disk reads?

<img src="https://img.freeaidog.com/images/blog/chatporteur-48gb-mac-mistral5-flash-ssd-expert-streaming-guide.webp" alt="Chatporteur SSD expert streaming and LFRU cache architecture" />

## Breaking down 99.4 GiB — only 11.6 GiB lives in RAM

Start with Mistral's official model cards. Flash is NemoChonk-Flash-422B-A24B-Preview. Total parameters 422.1B, active 24.1B per token. Advertised context window 1M. Nano is NemoChonk-Nano-95B-A7B-Preview. Total parameters 95.2B, active just 6.7B. Both have a vocabulary size of 262,144. In config.json that field is vocab_size. It is the vocabulary count. Context window is a separate field. Mixing the two off by a factor of four.

Chatporteur does not download Mistral's original weights either. The download list lives in CheckpointCatalog.swift. URLs point to two community quant repos with commit hashes pinned. Nano uses dsif2012's oQ2e-mtp package at revision starting 580a2273. Flash uses MrKingLollipop's oQh2 package at revision starting 6d6216c9. Exact byte sizes and SHA-256 values are hardcoded in source. Interrupted downloads resume by byte range, and a model enters the library only once complete. What does pinning hashes buy a user? The bytes you download today match the sizes I verified, so a fresh install never fights version drift.

Both packages compress the expert layers. Flash has 512 routed experts per MoE layer and picks 10 per token, plus 1 shared expert. oQh2 applies a Walsh–Hadamard rotation to routed experts and compresses them to 2-bit. The shared trunk stays at 4-bit. Routers and norms keep higher precision. The upstream quant card lists 106.4 GiB. Why does it install to 99.4 GiB? Chatporteur repacks during download, and installed size uses its own layout. The experts take 87.8 GiB split across 36 files, one per layer. The remaining 11.6 GiB holds shared weights and the draft head. That portion stays in RAM permanently. 87.8 plus 11.6 is 99.4 GiB.

Do the layer counts line up? Flash's config has 52 layers. 40 linear-attention and 12 full-attention. The feed-forward list has 36 MoE layers, matching the 36 expert files. Nano has 40 text layers: 32 linear-attention, 8 full-attention, and 28 MoE layers. Both carry a Pixtral vision encoder. Flash needs a separate 3.2 GiB vision download to read images. Send an image without it and the server returns HTTP 400.

Why does 24.1B active parameters produce only about 9 tokens a second? Nano's card targets a single H100 because it touches 6.7B parameters per token. Flash touches 24.1B per token, and most of those bytes sit on SSD. How many bytes the drive moves per second puts a hard ceiling on token rate.

The author gives a per-token byte estimate for Nano computed from file sizes. Shared weights 3.655 GB, output head 0.856 GB, and 10 experts together 0.551 GB. Roughly 5.06 GB per token. The author labels this an estimate from file dimensions, not a hardware traffic measurement. Shared weights are over 70% of it, experts about a tenth. What about that 0.856 GB output head? Scoring all 262,144 tokens on every generated token adds nearly a gigabyte of projection reads. Can that cost be cut?

Chatporteur cuts it in three ways. First, prune the output head. A small rough head scores the full vocabulary, then a Cauchy–Schwarz bound rules out candidates that cannot win. Only surviving candidates get exact scores. The winner matches full scoring, and sampling uses min_p to filter. Second, speculative decoding. The model's depth-3 MTP head drafts the next tokens, switching to an n-gram drafter that copies spans from context on repetitive text. Here is how one round flows: the small head proposes several candidates cheaply, the full model packs them into one small matrix batch and scores every position at once, compares from the front until the first mismatch, keeps all accepted drafts plus the model's own next token, and replays the saved recurrent-state snapshot through the accepted steps — one weight read cycle produces several tokens. Third, long-chunk prompt reads. Nano processes 256 tokens per chunk so an expert is shared across a batch of tokens and read fewer times.

Parallel verification truncates a KV cache on standard models, but here rollback is trickier. The layer_types list says most layers are linear attention. Those layers carry recurrent state — one current value, not a history you can slice. Dropping a rejected draft token cannot be done like popping an array item. The engine snapshots the state before each verification round and replays accepted tokens from it. Generation.swift tunes draft length from recent survival rate. Does output change? Parallel float order shifts the last bits. The author checked ten 192-token Nano replies: nine identical, one splitting on two near-tied tokens.

The repo also ships a self-test that needs no weights download:

```bash
git clone --branch v0.3.0 https://github.com/blaneart/chatporteur.git
cd chatporteur
swift build --package-path swift -c release

# Verify identical token IDs with synthetic weights and speculation off and on
swift/.build/release/chatporteur-swift synthetic-generate 16

# Smoke test: expected answer is 1610
swift/.build/release/chatporteur-swift generate models/nemochonk-nano-oq2e \
  --prompt 'What is 37 * 43 + 19? Return only the integer, no punctuation.' \
  --modes opt --direct --effort low --max-tokens 64
```

## LFRU caching and prefetch keep the SSD from wasted trips

Only 11.6 GiB of Flash lives resident in RAM. So how is a 32 GiB budget divided? The planner does not hand every spare byte to hot experts. The effective budget gets cut first. Source takes the smaller of your budget and Metal's recommended maximum working set minus 2 GiB. That 2 GiB is reserved for context caches, scratch buffers, and WindowServer. What happens if you skimp on it? Metal command buffers hit an out-of-memory failure whose exact constant is named in the source comment.

```text
Effective budget = min(--ram-budget GiB, Metal recommendedMaxWorkingSetSize GiB - 2.0)
Error constant cited in comment: kIOGPUCommandBufferCallbackErrorOutOfMemory
headroom = max(2 GiB, context cache bytes + prompt chunk activation bytes + 1 GiB)
```

Inside that budget, three fixed deductions come first. Non-streamed weights are summed as tensor shape times dtype byte size, which differs slightly from the rough 11.6 GiB figure. Headroom floors at 2 GiB and climbs when context or prompt chunks grow. The shared cold slab uses 104 slots — about 575 MB by the source comment — allocated once globally. Only what remains buys LFRU hot slots per layer. Each layer has a hard floor of 16 hot slots, capped by its expert count. The early-boost 1.5 flag in the run command weights extra slots toward earlier layers. If fixed costs plus floor hot slots exceed budget, the planner declares it infeasible. It refuses to load instead of limping halfway into a crash.

Eviction lives in LFRUExpertCache.swift. I expected plain least-recently-used, but found decay scoring instead. The constant is blunt: static let fade = 0.98. Every round, past scores lose 2% and a use adds 1 point. Code stores scores divided by useValue. Each round only divides useValue by 0.98, skipping hundreds of individual multiplications. Without that normalization, how much work would rescaling the whole table every round cost?

The series has a neat property. An expert used every round converges toward 1 divided by 0.02, which is exactly 50 points. That is where the comment about roughly 50 comes from. Try a three-round example. Suppose A and B are each used in round one, and only A is used in round two. At round three settlement, A holds 1 from this round plus 0.98 from last round — 1.98 total. B's value has decayed for two rounds to 0.98 times 0.98, or 0.9604. When slots run tight, B at less than half of A's score is evicted first. The comment also notes changing fade from 0.95 to 0.99 barely moves total disk reads. An expert used once gets 1 point and multiplies by 0.98 each round, sinking to the bottom after a dozen rounds. Slots used in the current round are pinned and cannot be evicted before that token finishes.

The real speed jump came from admission policy. The old rule made newcomers earn their slot. What happened? Many experts read from SSD were not kept, and the router asked for them again a few rounds later, forcing another disk read. The new rule is blunt: admit every read expert, evict the lowest score, except slots pinned this round. The author's comment states the economics plainly: re-reading an expert you just discarded and need again costs more than evicting a cold one.

These numbers come from the Expert cache policy section of the benchmark doc, all at a 32 GiB budget:

| Scenario | Old policy speed | New policy speed | SSD reads |
| --- | --- | --- | --- |
| Four topics in a row | 5.7 tok/s | 8.6 tok/s | 351 GB down to 224 GB |
| Five turns in one chat | 7.1 tok/s | 8.3 tok/s | 481 GB down to 379 GB |
| Fresh prompt, first run | 5.4 tok/s | 7.7 tok/s | 106 GB down to 74 GB |
| Same prompt run again | 8.8 tok/s | 8.8 tok/s | 97 GB down to 91 GB |

Look at the last row. Run the same prompt twice back to back and speed stays flat at 8.8 tok/s. Disk reads only drop from 97 GB to 91 GB. A cache policy cannot manufacture memory capacity. It wins on topic switches and multi-turn history.

Cache alone is not enough — waiting on the SSD stalls the GPU. Flash adds a self-speculative prefetch path. It drafts up to 4 tokens using only RAM-resident experts. This step touches zero SSD. The draft sees only a subset of experts, yet its picks overlap heavily with what full verification needs. While the draft runs, the engine starts pulling predicted experts from disk. The author reports 97.4% arrive on time. What about the remaining 2.6% missed by prediction? Full verification still runs all 10 true experts and reads misses on demand. Output content does not change with caching, only speed.

Low-level reads live in PreadExpertStreamer.swift. It issues concurrent pread calls on GCD against per-layer bin files. Data lands straight into page-aligned Metal shared memory slots. RDAdvice.swift in the same folder wraps three syscalls:

```text
fcntl(fd, F_NOCACHE, 1)     # bypass unified page cache, read straight into expert slots
fcntl(fd, F_RDAHEAD, 0)     # disable kernel sequential read-ahead on random expert access
fcntl(fd, F_RDADVISE, ...)  # ask kernel for asynchronous read-ahead on a byte range
```

The critical one is F_NOCACHE on by default. Normal file reads go through page cache, so part of what looks like disk traffic is memory being passed around. With F_NOCACHE, bytes bypass the page cache and enter expert slots directly. Every read hits the storage stack. Why also kill sequential read-ahead? Expert access jumps around. Linear read-ahead would just drag neighboring experts into RAM and waste bandwidth. The code also has SharedColdSlab, one shared staging block for cold experts. All streaming layers take turns on that memory. The author notes it saves about 3.5 GiB while expanding per-layer cold slots from 20 to 64. Wider cold slots keep verification of 4 to 8 draft tokens from falling back to serial one-by-one steps.

## 62.94 TB in the public benchmark and 3.75 GB/s read bandwidth

Here is my aggregation of the raw JSONL. Each row is one question. streamedBytes is total bytes read for that question, decodeSeconds is pure decode time, and elapsedSeconds is end-to-end time. Totals, means, and medians below are computed row by row from those files.

| Dataset | Total engine reads | Mean per item | Median per item | Min to max per item | Weighted decode speed |
| --- | --- | --- | --- | --- | --- |
| Nano short 50 | 0 GB | 0 GB | 0 GB | 0 to 0 GB | 63.58 tok/s |
| Flash short 50 | 814.40 GB | 16.29 GB | 14.32 GB | 8.41 to 46.89 GB | 8.86 tok/s |
| Nano long 12 | 0 GB | 0 GB | 0 GB | 0 to 0 GB | 65.04 tok/s |
| Flash long 12 | 1,487.90 GB | 123.99 GB | 107.98 GB | 62.82 to 226.78 GB | 10.24 tok/s |
| Flash public 100 | 62,941.9 GB | 629.42 GB | 402.25 GB | 79.14 to 5,084.40 GB | 8.72 tok/s |

That last row deserves a pause.

Across 100 public prompts, Flash read 62,941.9 GB from SSD. That is 62.94 TB in decimal. In binary units, 58,619.2 GiB. On average, 629 GB of expert bytes streamed past for a single question. How much did the heaviest item read? One row hit 5,084.40 GB in streamedBytes — 5.08 TB for one question. Now look at Nano on the same 100 questions: zero read bytes everywhere. It never touches the drive.

How long did reading that volume take? Summed elapsed time is 19,183.7 seconds. That is 319.73 minutes, roughly 5 hours 20 minutes. Summed decode time is 17,879.8 seconds, or 93.2% of the total. Prefill adds up to only about 1,303.5 seconds. Over 90% of the time goes into pulling experts off the drive one token at a time.

How fast was the drive running during that? Divide per-question read bytes by decode seconds and you get an effective bandwidth proxy. For the public 100, the median is 3.75 GB/s. Interquartile range sits between 3.46 and 4.20 GB/s. Lowest item 3.02 GB/s, highest 5.58 GB/s. With bandwidth already near 4 GB/s, would a pricier SSD double token rate? Look at how many expert bytes each token pulls first. Longform 12 items run tens of seconds each, with median 4.36 GB/s and range 3.56 to 4.96 GB/s, confirming the large sample. Short answers hit up to 64.46 GB/s on this ratio. Can an SSD really read at 64 GB/s? Of course not. The numerator mixes both prefill and decode bytes inside streamedBytes, while the denominator counts only the few decode seconds. Short answers decode for three or four seconds, so tens of GB of prompt-read traffic divided by three seconds produces an inflated number.

The drive is not slacking. In the public 100, median per-item reads are 402 GB. Moving 402 GB at 3.75 GB/s takes about 107 seconds just for data transfer. Median total item time for Flash is 114.20 seconds. Those two numbers sit right on top of each other. Faster GPU compute cannot push out more tokens when the pipeline waits on a hundred-second data move. The M4 Pro's internal NVMe is already moving 3.75 GB/s along this engine path.

I dug one level deeper on read bytes. Correlating generated token count against streamedBytes across the 100 public items gives a correlation of 0.987. The two variables ride an almost straight line. More generated tokens mean proportionally more SSD traffic. How much SSD is read per generated token? Dividing each item's bytes by its generated tokens and taking the median gives 0.431 GB, with the middle interquartile band between 0.351 and 0.516 GB. Multiply that median by 8.72 tok/s and you get 3.76 GB/s — matching the 3.75 GB/s computed independently from the bandwidth ratio.

Two routes arrive at the same number. Both cross-check each other.

What is the question that read 5.08 TB? Sorting all 100 rows by streamedBytes descending gives a clear ranking. First is mmlu-pro/7978: it generated 12,466 tokens and spent 1,562.7 seconds in decode alone, about 26 minutes. Its prompt was only 217 tokens and prefill took 15.5 seconds. Second is mmlu-pro/9633. It generated 9,340 tokens and read 3,758.1 GB. Third is humaneval-plus/47 with 8,242 generated tokens, reading 3,623.6 GB. Their per-token reads are ordinary. The three come to 0.408, 0.402, and 0.44 GB per token. The only reason totals explode is that the model falls into ultra-long reasoning chains of over ten thousand tokens. A large chunk of 62.94 TB is a tail pulled up by a handful of massive reasoning runs — ordinary short prompts do not need half a TB each. Even taking the full-set median, though, 402 GB per item is anything but frugal.

Sort out the three speed figures too. The author writes about 58 tok/s for Nano and 8.7 for Flash. Dividing total generated tokens by total decode seconds on the public 100 gives 58.05 and 8.72. That is totals divided by total time. Average the per-item speeds arithmetically instead and Flash becomes 9.01. The release note's roughly 54 and 9 come from a separate single-prompt benchmark: a fixed 31-token prompt generating 128 tokens, median of five runs after warmup. Without speculation Nano is 38.1 and Flash 7.5; with it, Nano 53.8 and Flash 9.6. Three scopes, three numbers. Each holds in its own setup; mixing them creates fake contradictions.

## Cutting prompt reads from 804 GB to 138 GB

Prefill is where streaming MoE hurts most. Decode touches 10 experts per token. Chop prefill into 32-token blocks and block one finishes with an expert right before block two asks for it again. Hauling the same weights back and forth piles up fast.

The author tested a 2,345-token prompt across chunk sizes. Every version then wrote the same 48 tokens:

| Tokens per chunk | Prompt read time | Bytes read from SSD |
| --- | --- | --- |
| 32, earlier version | 193.1 s | 804 GB |
| 256 | 87.9 s | 360 GB |
| 512 | 64.8 s | 250 GB |
| 1,024 | 52.5 s | 181 GB |
| 1,024, paired current build | 45.4 s | 138 GB |

Why do bigger chunks cut reads? Each layer finishes the whole chunk before moving on. Every expert that chunk needs is read once per layer. Expand chunk size from 32 to 1,024 and one expert read serves far more positions, so repeat fetches drop. Can activation memory absorb bigger chunks? MistralModelConfig.swift has a longChunkBytes estimator for this. The comment puts Flash activation memory around 1.2 MB per chunk token. Double chunk size and working memory climbs with it.

The last row processes two 1,024-token chunks as a pair. Both finish a layer before the next layer starts, so experts shared by both chunks are read once. Reads drop from 181 GB to 138 GB. The author flags the measurement scope: the bottom two rows come from different builds. Compared side by side on one build, pairing cuts time from 54 s to 45.4 s and costs 1.4 GB extra memory.

The price is coarser cancellation granularity. A pair of chunks can take about 40 seconds. Click Stop in the UI and the engine checks the flag only between layers. A started pair cannot be aborted halfway and rewinds to its beginning. If a client disconnects, up to 2,048 unfinished tokens of work are dropped — tens of seconds wasted. Dropping from over three minutes to 45 seconds for three pages is real progress. Yet Nano reads 2,269 tokens in 6.3 seconds at 358 tok/s. Facing a pasted document in a live session, who wants to sit through 45 seconds?

Flash also has a --flash-turbo CLI flag with no App button. During reply generation it keeps the top experts covering 92% of router weight, minimum 6 instead of all 10. Prompt prefill still uses 10. On 90 short prompts, Turbo scores the same 65 as standard Flash. 83 answers match word for word and 7 change wording. On long answers it saves only about 9% time while rewording 11 of 12. How much does dropping four experts cost?

An older Turbo went further: use only experts already in RAM and skip SSD prefetch entirely. It was faster, but passed only 4 of 12 long prompts. From a fresh start, asked to add 12 plus 17 plus 6, it answered 33. The right answer is 35. Casual chat hides it; reasoning chains expose it. All three result sets sit on the dev branch under resident, prior, and previous for inspection.

## Re-scoring locally: long answers burn through the 512-token cap

Here are my local re-score results. The repo's quality.py grades published answers without loading model weights:

```bash
python3 benchmarks/quality.py \
  --score benchmarks/results/final --mode nano --mode flash

python3 benchmarks/quality.py \
  --score benchmarks/results/final --longform --mode nano --mode flash
```

This machine's system Python is 3.9.6, and the script uses zip's strict keyword added in Python 3.10. The first run threw an error right away:

```text
TypeError: zip() takes no keyword arguments
```

I removed that keyword in a temporary copy and ran it again without touching scoring logic. Code grading runs inside macOS sandbox-exec, blocking home-folder reads and capping child CPU time at 5 seconds. Results below match the per-row passed field in every file:

| Suite | Nano passed | Flash passed | Breakdown |
| --- | --- | --- | --- |
| Short 50 | 36/50 | 33/50 | Nano code 10/10, Flash code 8/10, both math 5/10 |
| Longform 12 | 11/12 | 8/12 | Nano long code 4/4, Flash long code 3/4, facts 3/3 vs 1/3 |
| Extra validation | 19/20 | 19/20 | One miss each, Flash median read 16.03 GB, Nano 0 |

Digging into failed rows tells more than totals.

Among Flash's four longform misses, both longmath-04 and longcode-02 have finish set to maxTokens. Neither ended naturally; generation stopped at exactly 512 tokens. The suite caps output at 512. The math item was still listing multiples of 6 up to 500. The code item's Roman-numeral function cut off mid-body. Reasoning ate the whole 512-token budget before the final answer could start. SERVER.md warned about this earlier: max_tokens counts reasoning and reply together. Set it low and output truncates. This 512-cap test is a live example. Nano's single miss was also longmath-04 with the same maxTokens finish.

The other two Flash misses are plain factual errors. It writes 71 protons in a hafnium nucleus and derives atomic number 71 — hafnium is element 72. It also dates the Treaty of Tordesillas to 1484 instead of 1494. One right out of three fact items.

Public 100 flips the ranking: Nano 87, Flash 89. Subscores are MMLU-Pro 32 vs 33, HumanEval+ 36 vs 37, and IFEval 19 vs 19. Is 2 points a win? The models differ on only four answers. At least two of the 100 items have faulty ground truth — one wrong example and one answer key the author could not reproduce. The author notes that 32 out of 40 maps to a population interval from 65% to 90%. On his own 102 regression prompts, Nano scores 81 and Flash 76. Announcing 422B as stronger from 89 versus 87 is over-reading a small sample.

Grading strictness has a concrete case. Flash's short answer on math-02 is stored verbatim in JSONL as 101 * 99 = 9999. 9999 - 201 = 9798. It got 9,798 right and printed the intermediate equation too. Short-answer grading wants one exact result and fails extra steps. Three other short items hit the 64-token cap with finish maxTokens. Why do some stall when reasoning is supposedly off? Look at the start of their output: internal deliberation is leaking into the answer text. Lower reasoning_effort tames part of it, but an explicit answer-only instruction still belongs in the prompt.

## What 2-bit experts cost, and why greedy is the default

Nano runs 2-bit experts against Mistral's 4-bit originals. A few passes difference cannot isolate damage, so the author compared token-level distributions. Using 4-bit as reference across 71 texts totaling 30,712 tokens, he computed KL divergence — zero means identical distributions:

| Text type | Mean KL, nats | Same top token | 4-bit perplexity | 2-bit perplexity |
| --- | --- | --- | --- | --- |
| French prose | 0.293 | 75.3% | 6.05 | 7.64 |
| English prose | 0.282 | 75.6% | 6.37 | 8.55 |
| Chat | 0.245 | 83.2% | 1.82 | 2.30 |
| Code | 0.160 | 89.1% | 2.26 | 2.60 |
| Long documents | 0.138 | 87.9% | 2.59 | 2.94 |
| Tool calls | 0.084 | 91.4% | 2.35 | 2.33 |
| Math | 0.074 | 91.5% | 2.04 | 2.18 |
| All combined | 0.187 | 84.8% | 2.93 | 3.46 |

This table exposes 2-bit's weak spot clearly. French and English prose perplexity jumps from just over 6 to 7.64 and 8.55, with top-token agreement near three quarters. Math and tool calls barely move. Tool calls at 2.35 versus 2.33 prove nothing — intervals overlap, so do not read it as 2-bit being stronger. The 95% interval around overall mean KL of 0.187 spans 0.167 to 0.208.

The author also lists biases in his own setup. KL only says distributions shifted, not that every changed token is worse. Both models share the compressed output head, so its quantization error is excluded. Chat reference replies were written by the 4-bit model, favoring it. Test prose, math, and tool-call texts were written by Claude. Grading against an original-style author's text inflates prose divergence for part of the gap.

Default sampling also runs opposite to vendor advice. Mistral recommends temperature 1.0, top_p 1.0, and min_p 0.005. Chatporteur defaults to greedy and only samples when temperature is explicitly above 0. The author compared both on Nano. For long answers with reasoning on, greedy gets 11/12 and five sampled runs average 11.4, range 11 to 12. Why do they draw even with reasoning on? Five times twelve is sixty generations — noise covers a gap that size. Short answers with reasoning off tell a different story: greedy holds 36/50 while 20 sampled runs average 28.8, bottoming at 23 and peaking at 33. One unlucky token ruins an exact short answer. For stable coding tools locally, leave temperature alone. If you use Mistral's sampling recipe, include min_p 0.005 — server logic applies min_p before top_p.

## FP8 context and the reserve line — memory math by the byte

Official cards advertise 1M context, yet serve defaults to 131,072 for Nano and 32,768 for streamed Flash. Is the author stingy? Spread out the source constants and the answer writes itself.

Context cache bytes are defined in kvCacheBytes. Every full-attention layer stores a KV row plus an index row, and the MTP draft layer keeps an extra FP32 cache. FP8Cache.swift hardcodes row widths: kvRowBytes is 528 bytes — 256 bytes K, 256 bytes V, and 16 bytes of FP32 scales. indexerRowBytes is 132 bytes — a 128-byte key plus 4-byte scale. The MTP layer takes 256 plus 256 plus 128 dimensions at 4 bytes each, fixed at 2,560 bytes. Why keep MTP in FP32? The source comment states only that MTP caches stay FP32 without explaining why. Numerical stability for draft alignment is a reasonable engineering inference, not the author's stated reason.

Nano has 8 full-attention layers. Eight times 660 plus 2,560 lands on exactly 7,840 bytes per token. That matches DESIGN.md to the byte. Multiplied by 1,048,576, it gives about 7.66 GiB — the server doc rounds to 7.7 GiB. Flash has 12 full-attention layers, giving about 10,480 bytes per token by the same formula. Its default 32,768 window uses only around 328 MiB. What caps Flash's window is prompt activation memory and the 32 GiB expert budget; 328 MiB of context cache is the small part. Can you force the advertised 1M window on a 48 GB machine? Push to 1M and activation buffers blow memory before the KV cache does.

Resident and streamed context allocation also differ. Resident Nano uses ContextRowBuffer and grows on demand, so expanding has to fit old and new buffers at once. Streamed Flash reserves the full window up front and recomputes remaining capacity before each reply. Why reserve conservatively up front? macOS punishes overshooting Metal's limit harshly. MistralEngine.swift carries a measured comment dated December 23: at a 37.44 GiB limit, first reply allocates 0.47 GiB of extra buffers. At 0.35 GiB below the limit, replies run 40% slower. At 0.17 GiB below, execution fails outright. So the engine keeps a roughly 512 MiB reserve margin. The author estimates about 270,000 tokens fit Nano on a 48 GB Mac. Reading that much takes roughly 13 minutes, during which the server sends a ping every 10 seconds to keep streaming alive.

A subtler pitfall hides in macOS memory management. macOS only protects memory actively used by the GPU. Leave it idle a few seconds and the system may push parts of model weights into swap. Send the next turn and first text can stall over a minute. The author's fix sits in MemoryKeeper.swift: during dictation and for three minutes after each reply, touch model memory every two seconds so the OS keeps it resident. When a second turn on your Mac suddenly slows to a crawl, check whether switching windows let the OS page weights out before blaming the model.

Do not add two memory fields together either. In the JSONL, Flash peakRSSBytes peaks near 19 GiB and gpuBytes at 30.62 GiB. Adding them gives over 50 GiB — so why did a 48 GB machine not explode? PreadExpertStreamer allocates storageModeShared buffers. On unified memory, CPU and GPU point to the same physical pages. Process RSS and Metal allocation stats overlap heavily. Watch system memory pressure and swap instead of summing those two columns. In the JSONL, system swap under Nano drifts around 3.4 down to 3.0 GiB while Flash runs hold steady near 0.47 GiB. Keeping experts on SSD instead of all in RAM did not blow up system swap.

## Wiring into Claude Code and Codex — what works and what hits a wall

Chatporteur speaks three wire formats: OpenAI Chat Completions, OpenAI Responses, and Anthropic Messages. Default address is http://127.0.0.1:8766, picking a nearby port if busy. General clients can use these fields:

```json
{
  "base_url": "http://127.0.0.1:8766/v1",
  "model": "nemochonk-nano-oq2e",
  "max_tokens": 4096
}
```

Fetch model IDs from GET /v1/models. Streaming replies include usage by default. Local listening needs no API key — convenient, and risky. What if an untrusted third-party script runs on the same Mac? It can curl that port just as easily and consume your model and queue. Pass --host 0.0.0.0 on the CLI? Anyone on the network can call it with zero authentication and no access control lists. Use SSH local port forwarding for another machine, not a wildcard bind.

Official Claude Code wiring is below — change the context variable whenever you change the server window:

```bash
CLAUDE_CODE_MAX_CONTEXT_TOKENS=131072 \
ANTHROPIC_BASE_URL=http://127.0.0.1:8766 \
ANTHROPIC_API_KEY=[REDACTED] \
claude --model nemochonk-nano-oq2e
```

Why is CLAUDE_CODE_MAX_CONTEXT_TOKENS mandatory? Without it, Claude Code plans around a 1M window and keeps packing history past the real server limit. Flash streaming defaults to 32,768, so set this variable to the server's actual window. The server strips x-anthropic-billing-header, which changes per conversation, so prompts share cached prefixes. Tools marked defer_loading are kept out of the initial prompt. Anthropic's hosted tool search does not run locally, though — requests relying on it get every tool up front and a longer first prompt.

The author verified Codex with Codex CLI 0.172.0 on Nano. Add this to ~/.codex/config.toml:

```toml
model = "nemochonk-nano-oq2e"
model_provider = "chatporteur"
model_context_window = 131072
model_reasoning_effort = "high"
web_search = "disabled"

[model_providers.chatporteur]
name = "Chatporteur"
base_url = "http://127.0.0.1:8766/v1"
wire_api = "responses"

[features]
multi_agent = false
goals = false
```

Web search, multi-agent, and goals are disabled to keep the first prompt short. model_context_window must match the server. To isolate this setup, put the file in its own directory and launch codex with CODEX_HOME pointing there. Codex warns about missing model metadata — ignore it. Responses mode on this server is stateless, so send full conversation history each time. previous_response_id or conversation return HTTP 400. Structured output is unsupported too: codex exec with --output-schema returns 400 directly. Custom tool grammars are described in prompt text without enforcement, and parallel_tool_calls set to false is ignored.

What happens when two clients send requests at once? Do not treat this as a concurrent server. Requests queue one at a time with no continuous batching — later callers wait for the previous full generation. The author lists four related runtimes — oMLX, ds4, Sushi, and TurboFieldfare — and notes he did not benchmark speed or quality against them. LoRA supports PEFT-format LoRA and rsLoRA trained for these two models. DoRA is unsupported, along with changes to routed experts, embeddings, or the output head. Switching an adapter rereads the whole conversation on the next message, invalidating prefix cache. With Breadchonk attached, Nano drops from 67 to 56 tok/s. CLI serve ignores --lora — adapters only work in the App. If adapter loading fails, already-queued requests fail and later new requests run on the bare model. When output style suddenly shifts, check whether the adapter dropped.

Speech uses a separate Voxtral Mini 4B Realtime model under Apache-2.0, taking 3.0 GiB converted. Audio stays at 8-bit rather than 4-bit because French speech drifted into English at 4-bit. A 15.5-second synthesized English clip transcribed in 5.5 seconds with one wrong word — the app's own name. Audio embedded directly in chat returns HTTP 400. Transcribe first through /v1/audio/transcriptions. That endpoint exists only on the App server, not CLI serve, which uses the transcribe subcommand in terminal. It offers no timestamps, subtitles, streaming, or translation, and ignores language, prompt, and temperature. Reasoning effort accepts low, high, and max. medium maps to high and minimal to low. Anthropic thinking budgets under 4,096 tokens map to low, others to high.

Do not read only the Apache-2.0 badge on the code repo. Code is Apache-2.0, but weights use a different license: the Mistral 5 Ecosystem Open-Weight License. The bundled LICENSE.md states it is a modified MIT license: free for ordinary use, with two red lines. Operating a Model as a Service that exposes inference or fine-tuning access, or exceeding 1 billion US dollars of aggregate revenue over any consecutive 12 months including affiliates, requires a separate commercial agreement. The MaaS definition covers API or hosted endpoints giving third parties meaningful control over inputs and parameters. Embedding model capabilities inside specific end-user features or merely relaying requests to another hosted model is not MaaS. Internal temporary evaluation and benchmarking are exempt provided nothing is made available to third parties. Would an individual building an internal coding helper hit that clause? The text exempts internal testing and places embedded features outside MaaS. One small metadata trap too: the Nano quant repo's Hugging Face sidebar labels license mistral-research. Do not trust the sidebar over bytes — the pinned LICENSE.md in the download manifest has the exact byte count and SHA-256 of Flash's 3,010-byte license. Follow the local license text.

## Repacking burns the fallback copy — final checks before deploy

Flash repacks while downloading. The upside is needing only 110 GiB of free disk with no double copy. The cost is that packed_experts/ becomes the only copy of expert weights. What happens if you delete it? You download nearly 100 GiB again. On every load the engine verifies pack layout and model identity, rejecting packs built from other weights. A Flash pack must live inside the model folder or declare that folder as its source in metadata. Nano keeps original safetensors, so streaming packing adds 26.25 GiB of files that can be rebuilt. README budgets 67 GiB total disk for that mode.

CLI downloading is asymmetric too. README's app-free hf download command works cleanly only for Nano. Flash depends on the desktop App to repack while downloading; headless servers point to older Python scripts on the dev branch. Pinned commits make today's downloads reproducible. What if an old revision becomes unavailable upstream someday? Keep your local model folders instead of cleaning them casually — the packed directory sits inside the same folder. The installer is not Apple-notarized, so first launch is stopped by Gatekeeper and needs Open Anyway in Privacy & Security. Verify v0.3.0's SHA-256 first:

```text
34a001c56f249c0ca02a79d13788672a43ab88d9d8eca15c1a14cf9b4d23fbe8  Chatporteur-arm64.dmg
```

Hardware baseline is Apple Silicon, macOS 15 or newer, and Swift 6.1 or newer to build from source. Public testing covers one 48 GB machine. Repo Issues count is 0, forks 0, and the HN post has 4 points and 0 comments. Independent external reproduction is still basically blank. Whether 32 or 36 GB machines hold up at smaller budgets has only a qualitative note in the repo, no measurement table.

Unload the model in the App before starting a terminal server. Skip that and two model copies enter memory at once. For Flash, --ram-budget is in GiB:

```bash
# Nano resident server, default context 131,072
swift/.build/release/chatporteur-swift serve models/nemochonk-nano-oq2e

# Flash SSD streaming server, 32 GiB expert budget and explicit 16K context
swift/.build/release/chatporteur-swift serve models/nemochonk-flash-oqh2 \
  --ram-budget 32 --early-boost 1.5 --max-context 16384
```

Find App-downloaded paths via Show in Finder rather than assuming models/. When weights sit on an exFAT external drive, disk session cache does not reuse prefixes after restart. That rule is stated in the docs without a root cause; moving weights back to internal APFS avoids it. Deleting a chat in the App deletes its saved cache copy, and turning disk cache off deletes all saved copies.

## What to install on a 48 GB Mac — my verdict is plain

Put the numbers together and the decision is straightforward. On a 48 GB unified-memory Mac that needs a daily local model, install Nano. 95.2B total parameters, 6.7B active. GPU peak around 34.65 GiB and fifty to sixty tokens per second. Prompts of a few thousand characters read in seconds. It ties 422B on public 100 and beats it by 5 on the author's 102. Its 2-bit experts lose ground on prose but shift very little on code, tools, and math. Want 4-bit experts? The oQ4e package needs 54.5 GiB on disk and about 58.4 GB running memory. Too big for 48 GB — start at 64 GB, comfortably at 96 GB.

What does spending 110 GiB of disk on Flash buy? A way to test 422B behavior boundaries on your own hardware and run a rare SSD expert-streaming implementation hands-on. It proves 2-bit experts plus LFRU and prefetch can fit 99.4 GiB into 48 GB of RAM and finish 100 prompts. The cost is equally clear: 629 GB read on average per item, median time to first visible content near 100 seconds, and 8.7 tokens per second. Hook that to a coding agent running multi-step tool loops, when the server handles one request at a time? If the model thinks for tens of seconds before speaking, can your loop afford the wait? H100 clusters were never ahead on one or two extra correct answers per single prompt — they win on concurrent throughput.

Two blanks remain for later testers. With memory raised to 64 GB and expert budget widened to 40 GiB — or a Mac Studio chip with higher memory bandwidth — can throughput jump a tier? And what happens to the 0.95-to-0.99 decay insensitivity when expert budget halves to 20 GiB? Current public records do not answer either. The author leaves a call for results at the end of the benchmark doc: chip, RAM, macOS version, commit, and speeds in an Issue. Until a second wave of cross-machine telemetry lands, install Nano on a 48 GB Mac and run Flash for a handful of offline comparisons. For production Flash workloads, follow the official card to an H200 cluster and save yourself the wait.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/chatporteur-48gb-mac-mistral5-flash-ssd-expert-streaming-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

