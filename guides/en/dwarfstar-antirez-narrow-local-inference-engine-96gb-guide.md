---
title: "antirez's DwarfStar Is Not for Cheap Hardware: 96 GB to Start, Only Its Own GGUF, and It Ships as Beta"
description: "Salvatore Sanfilippo, the author of Redis, pushed a local inference engine called ds4, or DwarfStar, onto GitHub trending, billed as running DeepSeek V4 Flash, GLM 5.3 and Qwen on consumer hardware. I did not run it. I read the whole README, the three-machine benchmark table, the download scripts and its own positioning line by line, and the ledger is clear: it is deliberately narrow, refuses community GGUF, needs 64 GB on Metal for small builds and 96 GB+ to keep the big ones resident, and the author states plainly it is beta and largely written with AI coding agents. It is fast because it serves only a few models. It is brittle for the same reason."
author: "FreeAI Hub 站长"
pubDate: 2026-12-20
category: 架构剖析
tags: ["dwarfstar", "antirez", "ds4", "local-llm", "inference-engine"]
lang: en
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/dwarfstar-antirez-narrow-local-inference-engine-96gb-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


## I assumed another universal runner, then the first paragraph walked me into a wall

I spotted `antirez/ds4` on the daily GitHub trending page, and my first thought was cheap: the Redis guy is reinventing another wheel. antirez is the handle of Salvatore Sanfilippo. A person who has written an in-memory database for decades showing up to build a local inference engine — I assumed it would be another llama.cpp-style universal runner that swallows any weights you feed it. I clicked in because of the phrase consumer hardware.

Then the tail of the first README paragraph pinned me. It says, roughly: the code is self-contained and deliberately narrow, not a general GGUF runner, you have to use the GGUF files this project produces, they are part of the project.

I stopped and re-read it twice. This runs opposite to the picture in my head. Everyone else competes on compatibility, whoever eats more formats wins. ds4, externally called DwarfStar, has no intention of eating a buffet. It only optimizes the few it picked. DeepSeek V4 Flash including the experimental vision variant. V4.1 Flash on Metal, text also on CUDA. Mistral 5 Nano and Flash. GLM 5.2, 5.3 and 5.3 Flash. V4 PRO. Qwen3.8 Flash Next. Plus a snappy Qwen4-35B-A3B. The author is blunt that model support is intentionally opportunistic, chasing the best current open weights, pinned to machine sizes you can actually afford. When a better model arrives, an older one may be dropped.

So the first judgment lands here: this is not built for someone holding an 8 GB old card. My bargain-hardware savior assumption was wrong.

<img src="https://img.freeaidog.com/images/blog/dwarfstar-antirez-narrow-local-inference-engine-96gb-guide.webp" alt="narrow-engine ledger and three-machine baseline" />

## The phrase consumer hardware, its ledger says 96 GB to start

I copied out the hardware section and did the arithmetic. DwarfStar treats Metal as the primary target. Qwen Flash Next needs 64 GB of unified memory. DeepSeek and GLM need 96 GB or more. Only when memory falls short does it fall back to SSD streaming. On the NVIDIA side the main goal is DGX Spark, but it casually does something other backends refuse: DeepSeek V4 Flash runs on Ada Lovelace cards. README gives a figure. Eight L40S on a Flash setup, sixteen sessions, aggregate generation around 126 tokens per second. AMD goes through ROCm, aimed at Strix Halo and Framework Desktop machines.

What is this "hardware people can own"? In plain words, a high-spec MacBook. A Mac Studio. A DGX Spark. Or, failing that, a drawer full of L40S. Not the 4060 sitting on my desk. The author calls it hardware that people can actually own — ownable, but not necessarily cheap. This demystification has to be said flat. Otherwise you read it as bargain hardware, get turned off on day one by an 81 GiB download and a 96 GB floor, and blame your own machine.

The clever part is trading memory for disk. Look at the Qwen4-35B-A3B Q4 build. README says the whole GGUF is 62 GiB, of which 38 GiB is the n-gram table. That table stays on the SSD by default and is read row by row at runtime. Only the 22 to 23 GiB of weights go into memory, which is how it ran on those three dev machines. Want it faster, add `--ngrams-in-ram`? Then it swallows that 38 GiB too, loading the whole table into host memory at startup. Disk mode and memory mode give identical logits at the sampled positions. That is the verification method from its own docs — the reading strategy changed, the output did not, only the speed. Is that SSD-for-RAM trade actually worth it on your box?

And the DeepSeek V4 Flash Q2? About 81 GiB; re-run `./download_model.sh ds4f-q2` and it resumes an interrupted download. 81 GiB over an ordinary connection takes a while. Disk plus build artifacts plus KV cache, I mentally cleared over 100 GiB of free space before daring to touch it. I have not actually mounted this disk yet, I just did the arithmetic from its directory layout. Looking at that number alone, who still calls this meant for ordinary players?

## How I read that three-machine benchmark table

The only table in the README with a full measurement spec is the Qwen4-35B-A3B Q4 one. The author spells out the conditions, I copy them verbatim. Feed the first 8192 tokens of the Italian novel I promessi sposi as a prefix. Greedy-decode 96 new tokens. Warm disk cache. Model load time excluded. Units are tokens per second.

| Machine | Read the prompt | Generate | Generate with `--mtp` |
| --- | ---: | ---: | ---: |
| M5 Max, 40 GPU cores, Metal | 1,832 | 69.2 | 79.3 |
| DGX Spark, CUDA | 2,300 | 35.7 | 40.5 |
| Gorgon Halo, Radeon 8065S, ROCm | 1,445 | 25.5 | 30.1 |

I stared at this table for a long time. The point is not which number is bigger. The three rows stand for three backends, Apple, NVIDIA, AMD. An engine that calls itself narrow, yet maintains all three platform lines to the point of publishing comparison numbers — that is where the real engineering weight is. More than the 69.2 itself, that depth is what I respect.

`--mtp` is speculative decoding. README separately notes it is luck-dependent on the text. Swap in a 1024-token chunk of C from the Redis source: the Mac jumps from 71 to 105, the Spark from 36 to 50, Gorgon from 26 to 38. Same machine, prose versus C code, different speedup. The author does not package it as a stable doubling button; he says clearly it depends on the text. I think that admission is more solid than any figure in the table. Would you, on your own front page, publish that a speedup swings this much?

## Narrow is where its speed comes from, and where its shackle is

Reading "not a general GGUF runner" as a flaw was my first reaction. The truth inverts it. Because it only serves a few fixed paths for a few models, model loading, prompt rendering, tool calls, KV state, the HTTP server and that native coding agent can be built and tested as one whole. Specialization traded for generality, a classic exchange. llama.cpp wins on breadth. DwarfStar bets on squeezing a handful of models to the limit. But this lock — isn't it the very price of daring to call itself narrow?

The shackle is real too. GGUF from elsewhere will most likely mismatch on tensor layout, metadata fields or quant combos, and error out at load. The only way around it is to go back to `./download_model.sh` and pull the project's file. It hosts weights in its own Hugging Face repo, which locks what you can run to what it converted for you. For someone who just wants `./ds4 -p "Explain Redis streams in one paragraph"` in one shot, this is smooth. For someone who wants to drop in their own quant, this door is welded shut.

It does not hide the rest either. The Status section says the software changes extremely fast, treat it as beta, a big QA run happens before each release but regressions and jitter are certain. Believe it. Before you bolt it to production, accept that you are a test volunteer for an engine still under heavy construction. Something like this — would you really wire it straight into your daily loop for long tasks? I would sit out two release cycles first.

## AI-written code — it confesses at the front door

What I most want to discuss is the AI full disclosure. Breaking apart the author's own words. This software was developed with strong assistance from AI coding agents. Humans lead the ideas, the testing and the debugging. He puts this on the table because it genuinely shaped how the project was built. Then he adds one line: if you are not happy with AI-developed code, this software is not for you.

That line, "not for you," is harder than any disclaimer. The same split shows in the acknowledgements. On one hand it borrows heavily from AI to write code; on the other it bows deeply to Georgi Gerganov's llama.cpp and GGML. `ds4.c` does not link GGML. Yet the author states plainly that without the path llama.cpp opened, its kernels and the GGUF ecosystem, this project would not exist. It even keeps some quant layouts and CPU dot logic under MIT, copyright left in the LICENSE.

One more layer took me a while to taste. In the How to use section Salvatore says outright: since you have a coding agent, use it as an interface to explore and modify the project. Have it tune the speed to the top for your exact hardware, and run a full QA pass at the same time. This stance of "I hand you a half-finished scaffold, you finish it with an agent" — is it sincerity or laziness? I lean to the former. A distribution philosophy of software-as-scaffolding says more about how this man thinks AI-era software should ship than the engine itself.

As for me — I read it as source material, I do not copy its conclusions. It self-reports beta, self-reports AI assistance, self-reports narrowness. Those three honest lines make it more trustworthy than a pile of projects that talk smooth and absolute.

## So who is this for, and who should keep away

Where is the line?

For you: if you have a Mac with 96 GB or 128 GB of unified memory and want code and long text to stay on your machine. If you have a DGX Spark, or eight L40S you can pool. Or if you are an engine developer who genuinely wants to see what a specialized inference implementation serving a few models looks like. The density of trade-offs in this code is worth reading more than how fast it runs.

Keep away: if you expect an 8 to 16 GB consumer card to run big models, it is not tuned for you, Metal starts at 64 GB. If you want to toss in some community quant GGUF to try, load will block you. If you cannot stand the author changing an interface mid-run, the beta status says as much.

One last thing, the easiest to trip on and the least said: its quantization is aggressive. DeepSeek V4 Flash and GLM 5.2 were chosen because they tolerate aggressive routed-expert quantization. The Q2 build mainly crushes the routed experts, gate and up projections go IQ2_XXS, down projections Q2_K, the rest keeps higher precision. Its bundled `ds4-eval` is only internal integration regression, and the official wording is that these are not leaderboard scores. How much quality you lose on your task is only knowable by running your own file through `./ds4 -m ... --perplexity-file your-file -n 1000`. That perplexity tool reads the first 32 tokens of your code as context, then scores every real token that follows. The lower `ppl`, the more predictable your code felt to the model. I have not measured this number on this machine yet, but it is the one unwatered quality self-check it leaves you.

Want speed, it hands you a few real commands. Want stability, it first makes you admit one sentence: this is something still growing, that only trusts its own GGUF, and that openly says it was written with AI. Nod to those three, and only then does it come time to clone. But your disk at hand, that machine with barely enough memory — can they actually catch this half-finished thing?

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/dwarfstar-antirez-narrow-local-inference-engine-96gb-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

