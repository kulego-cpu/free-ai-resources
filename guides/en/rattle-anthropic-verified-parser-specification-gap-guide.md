---
title: "Anthropic's Rattle claims an end-to-end verified parser, and three bugs turned up the next day — what does verified actually verify"
description: "Anthropic open-sourced Rattle on December 17, a Rust-like dependently-typed language whose pitch is end-to-end correctness verification, even a self-hosted verified O3 backend; it hit 13k stars in a day. The next day someone posted three bugs in its syntax that get valid-looking files rejected. I read Rattle's README, worked through that post, and went through the 644-point HN thread. The most interesting part is not whether it has bugs — it is that the README itself says the source-to-IR step is trusted."
author: "Admin"
pubDate: 2026-12-19
category: 架构剖析
tags: ["rattle", "anthropic", "formal-verification", "dependently-typed", "parser"]
lang: en
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/rattle-anthropic-verified-parser-specification-gap-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


## 13k stars in a day, three bugs the next

On December 17, Anthropic open-sourced Rattle. Apache-2.0, 13406 stars and 781 forks in a day. Its first line of positioning: a Rust-like, dependently-typed language.

The pitch is hard. Functions carry requires and ensures contracts, and the compiler proves all the way down to the executable bytes. Even the O3 backend is self-hosted and verified, aimed at LLVM O3. The stated goal: debug builds 10× faster than Rust, edit-to-binary under 100 ms in incremental mode.

Why is this worth taking apart? Because Anthropic wrote its ambition big, and it lands right on the most sensitive point of an old question: can something that says "verified" still have bugs?

Yes. Someone found some the next day.

modulovalue, who works on specification-derived compiler development, posted on December 18 with a blunt title — three bugs in Anthropic's verified Rattle parser. I read each one. Here are the three:

- An allow hint attribute placed before a character literal breaks a whole match arm. The same hint before a number is fine.
- A trait named spec. The word spec is an ordinary name elsewhere and a contract keyword only in a leading slot. Put it as the last bound, with another bound after it, and the trait declaration breaks.
- A for-prefixed target contract clause written after a list of bounds. The parser swallows it as another higher-ranked bound, and the file is rejected. Move it to a spot with no bounds, and it works.

Each one ships with a control: change a few tokens and the file flips from rejected to accepted. That kind of detail cannot be invented — someone actually pushed real syntax through it.

<img src="https://img.freeaidog.com/images/blog/rattle-anthropic-verified-parser-specification-gap-guide.webp" alt="verified locks code to spec, not spec to intent" />

## A verified parser with bugs — is that a contradiction

Hold off on the "gotcha." There is something here worth more than the bugs.

What exactly does "verified" verify? I read the README against that post until it clicked. modulovalue puts it plainly: Rattle proves the parser agrees with its specification, and that specification is a grammar written as an executable program. The proof holds, and the parser really does follow the spec. But what the spec says, and what its authors meant, are off by a little. The rejected programs are, by definition, "not Rattle."

So whose fault is it — the parser's, or the spec's? Strictly, the parser is not wrong. The spec just did not fully write down the syntax boundary the author wanted.

He quotes the old mathematician's lion-hunting joke. Build a small cage, step inside it, then define the rest of the world to be outside the cage. Now the lion is in, and you are out. Rattle's correctness proof has a bit of that flavor — the parts it must prove are fenced into a closed definition; it says nothing about what is outside the fence.

And Rattle itself, in the README, is honest about exactly this. I paused on one line. It says: the surface language has no defined semantics yet, so **the compilation from Rattle source to the intermediate representation MIR is trusted**. It wrote that itself. It never claims every link is proved. There is even a threat model doc listing the trusted base and known holes.

That is the thing worth laying straight. Anthropic did not lie; it marked the boundary, in plain text in the README. What misleads is the label "formally verified parser" itself. An ordinary reader sees "verified" and thinks no bugs. What it actually delivers is only — the code matches the spec I wrote down.

How far apart are those two? Verification guarantees you do what you said. It cannot guarantee you said what you meant.

## Then why not just use what already exists

Fair is fair — the other side has to come in, or this turns into a one-sided dogpile.

In that 644-point, three-hundred-comment HN thread, pjmlp asked bluntly. He said if they were really sharp, Anthropic would use none of it — just Lean, Dafny, Idris, FStar, which do dependently-typed verification far earlier than Rattle. But that would miss the hype. He added that the existing tools each have gaps: some skip bigint, some emit code through a C or C++ backend. So this move is partly riding the Rust wave.

I cannot decide whether that charge lands. But the opposite read belongs here too. saagarjha's take runs the other way: this is a good sign, it shows Anthropic finds Rust's correctness guarantees not strong enough and wants to build more on top. And the repo's scale is no slideware. The AnTT side claims to have ported almost all of Lean's Mathlib into its library, over 230,000 theorems translated and checked. The x86-model side can run Linux, GCC, nginx and Doom on a formal model.

There is one commercial motive I find more explanatory than the technical mud-slinging. Cornell's abirich summed it up: if Claude does not have to sit and wait on the Rust compiler, it can spend more tokens writing more code; a compiler idling in the way is bad for Anthropic's math.

Is that a conspiracy theory? I will not call it for them. But it wires up "why is a company building frontier models making a verified language." The README states the vision itself: when LLMs write most code, formal verification is a critical technology for correct and secure software.

One small detail. They named the type theory and proof assistant AnTT, ant as in the Anthropic ant. That little flourish made me squint a bit at whether this was a carefully packaged launch.

## My read

I do not think Rattle is marketing vapor, and I do not think it got framed. It is a language with real substance. Pushing LLM-written code into a frame a machine can grade against is the right direction now that AI writes a lot of code — more grounded than most hype-chasing projects.

But it is also the best possible cautionary tale about the word "verified." modulovalue's three bugs disprove no theorem. They disprove the reader's assumption about what "verified" promises.

Verification can pin down "the program meets the spec." It cannot pin down "the spec meets the intent." Rattle itself marks the source-to-MIR step as trusted. A project honest enough to write its trusted base into the docs is itself proof of how hard full end-to-end verification is — hard enough that even the people building it do not dare claim they proved everything.

As for pjmlp's hype-riding charge against saagarjha's "guarantees aren't enough" defense, I will not force a compromise. My judgment, one line: the direction is right and the scale is real, but treating "verified" as a free pass is a misreading, and half that misreading is the hint its own title gives. If you want to chase this kind of thing, do not stop at the "end-to-end correctness" line. Go straight to line 38, where the frontend compilation is marked trusted. That is where the real sentence lives.

The full shape of those three bugs is in modulovalue's post, more detailed than I can retell, and line 38 of the README is right where it is. If you want to press the point — did Rattle prove everything, or quietly hand one stage to trust — the answer is in the repo. Reading it there beats reading me.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/rattle-anthropic-verified-parser-specification-gap-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

