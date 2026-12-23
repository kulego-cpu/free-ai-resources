---
title: "OpenRouter split zero-retention into layers you can check, the same week Anthropic defaulted self-serve to 30-day logs"
description: "On 12-21 OpenRouter launched Verified ZDR, covering 127 models on day one, lifting what used to be a mere provider self-declaration up to a quarterly independent audit plus continuous canary testing. I read the whole official blog post, the 56-comment HN thread, and Anthropic's own Opus 5.6 retention changelog, number by number. This piece breaks down what Verified ZDR actually verifies, which of the six definitions are hardest to self-prove, how the audit runs, and the soft spots nobody answered well, from does legal retention still count as zero, to who audits the auditor, to the giants who never open their serving code."
author: "FreeAI Hub 站长"
category: "架构剖析"
pubDate: 2026-12-23
lang: en
featured: true
tags: ["openrouter", "verified-zdr", "zero-data-retention", "provider-audit", "privacy", "inference-supply-chain", "tee"]
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/openrouter-verified-zdr-audit-vs-anthropic-default-retention-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


# OpenRouter split zero-retention into layers you can check, the same week Anthropic defaulted self-serve to 30-day logs

Let me fix the evidence boundary first. This is a config toggle, not a benchmark. I will not claim I ran it.

What I did is read, line by line, OpenRouter's full blog post, the 487-point 56-comment HN thread, and Anthropic's Opus 5.6 data-retention changelog from the same week. Every judgment here is mine, and I mark the conditions.

The timeline is pointed. On 12-21 OpenRouter launched Verified ZDR, covering 127 models on day one. That same week, Anthropic set self-serve API calls to Opus 5.6 to keep data for 30 days by default. And Cloudflare quietly deleted the line on its Responsible AI page that said it does not train models on your data.

One side tightening, the other loosening. Is that not worth taking apart?

<img src="https://img.freeaidog.com/images/blog/openrouter-verified-zdr-audit-vs-anthropic-default-retention-guide.webp" alt="the four-tier ladder and two qualification paths" />

## What Verified ZDR actually adds on top of the old layer

Start with the hole it means to plug, in the blog's own words. A prompt passes through a provider's load balancer, gateway, proxy, inference engine, and monitoring stack. Any one of them can keep a copy.

An access log left on, a debug mode, a crash dump, a cache that never expires, a traffic mirror. The author is blunt: a provider can attest to ZDR in good faith and still retain data by accident.

So a contract only tells you what a provider promised. It does not tell you what the systems do. Verified ZDR stacks a checkable layer on top of the contract.

It lays out four tiers. Let me copy them through.

Provisional. New or unverified, never ZDR, off unless you opt in.

Safety Retention. May keep your prompts and responses, but only to detect, investigate, and prevent abuse, never for training. You choose whether your ZDR requests use it.

Standard ZDR. Self-attested, no retention, no training. OpenRouter tests it continuously with canaries and fingerprinting.

Verified ZDR. Standard ZDR, plus a quarterly independent audit.

## The six definitions, and which ones are hardest to self-prove

OpenRouter's ZDR definition is six points. The first two are easy to read.

Content is not written to persistent storage. Disk, object storage, databases, warehouses, backups, all counted. Nor to logs, traces, metrics, or error reports.

Crash dumps and observability tools are on the list too. Third-party ones are not an exception.

The real hard one is point three. Content held in memory and caches, including prompt caches and KV caches, may live only as long as it takes to serve the request.

Think about MoE's KV offload, prefix reuse, expert caches. All of it is engineering that keeps content somewhere to save recomputation. Zero retention demands they burn it on the spot.

Why is that the hardest? Because it fights performance optimization by nature.

Point four: not used for training, evaluation, fine-tuning, or human review. Point five: not sent to any party not disclosed to OpenRouter. Point six: allowed exceptions, like legally required abuse retention, must list the retention period and show on the endpoint.

## Two ways to qualify, and the asymmetry hidden in the second

Path one, independent audit. To reach Verified ZDR you pass a quarterly audit against OpenRouter's ZDR definition. Modal is the first to clear it.

Path two, pass Stripe's stringent vendor security assessment. The named ones are Google Vertex, Amazon Bedrock, OpenAI. These self-infra giants generally do not open their serving code to outside audit, so they take this other door.

See the asymmetry?

For a smaller provider that opens source, Verified means someone actually read your inference path. For a giant that does not, the same word means it cleared a Stripe assessment. One badge, two different strengths.

Either way, every Verified provider also gets OpenRouter's own continuous canary and fingerprinting tests, and publishes its security details on the providers page. For hardware-level isolation, the `:tee` endpoints run inside enclaves, where even the host administrator cannot read plaintext.

## What the audit checks — a list you can lift into your own review

The blog is unusually detailed here. Let me pull the parts that land.

Only approved independent auditors. Re-audited every quarter, because an audit is a snapshot and systems change. One definition for everyone, so a pass means the same thing whichever firm did it.

The provider pays the auditor directly. OpenRouter takes no fee, "you cannot buy Verified from us". The full report reaches OpenRouter at the same time as the provider, unedited. Any other paid relationship within 24 months must be disclosed.

The audit runs in six steps, all engineering work.

Step one, scope from the provider's ZDR commitments, architecture diagrams, retention policies, and documented exceptions. Step two, trace every request edge to engine and back, inventorying every component that touches user data.

Step three is the brutal one, component-by-component source review, hunting every path data could leave memory: application, access, and debug logs, exception trackers and core dumps, databases, caches, queues, and object storage with their expiry settings.

Then the labels in metrics and traces that could carry content. Mirroring, replay, analytics, training pipelines. And derived data you can reverse back to source: hashes, fingerprints, embeddings, token counts.

Step four, with read-only cloud access, confirm deployed state matches the code, touching no customer data. Step five, where code cannot settle it, request evidence, or push unique canary values through and search for them after.

Step six, rate every component Compliant, Non-Compliant, or Not Determined.

Any operator running a self-built inference gateway could take this list as a checklist. That is the most valuable by-product of the whole piece.

## But the word itself leaks: does legal retention still count as zero

I read all 56 comments, and the sharpest thing was not praise, it was arguing.

The loudest thread: if legally required abuse retention is an allowed exception, is it still Zero?

Some joked this is ZDR Lite and ZDR Pro. Sorta ZDR, and This Time For Real ZDR.

Others wanted a rename. If it sometimes keeps data, stop calling it zero, call it Minimal Data Retention, or just Training Prohibited.

The CSAM point bit harder. OpenRouter admits in another post that it scans. One commenter put it flatly: if you are scanning and keeping hits, it is not zero. You cannot scan user inputs and still hold up a zero-retention card.

OpenRouter half concedes this in the definition. It splits safety retention and zero retention into two independent switches. Safety Retention controls whether you can tolerate a provider that keeps data only to fight abuse and never trains. Verified ZDR controls audit strength.

Logically consistent. But once the emotional weight of "zero" gets pried open by a legal exception, marketing and engineering stop lining up. Did you buy zero, or "zero except the few cases we named"?

## The other punch nobody landed: who audits the auditor

A quarterly snapshot, so what covers the three months between audits? Canaries.

But canaries only probe sampled traffic and components. Someone in the thread was cutting: remember to switch off that log-everything flag before the auditors arrive.

Harsh, but it hits the soft spot. Audits are snapshots, behavior is continuous.

Then, the provider pays the auditor. One reply says this is standard, normal in the field. Another counters well: standard does not mean it is not a conflict of interest.

The Big-Four reputation balance has fallen before, Enron, Wirecard. An audit is not zero risk. It just swaps trusting one vendor for trusting one third party and its quarterly snapshot.

And the Stripe jab. Letting a payment firm with its own controversies be the yardstick for how strict others are — is that not absurd?

## For free-API users, should this toggle stay on all the time

Back to our reader. You route through free or cheap relays, and the thing you dread is one throwaway line sitting in several provider logs, someday fed into a training set. Can you really guard against that?

Verified ZDR is the knob that raises how checkable that line is, one notch up.

So set it as default-on? I answer by scenario.

For chat, public material, disposable code, Standard ZDR plus canaries is enough. Turning on Verified only shrinks the model list from everything to 127, and can cost more, so why bother.

But when your prompt holds an unpublished contract, medical notes, customer data, or a real codebase, that "Verified ZDR only" switch should be on. It sits in privacy settings, and enterprise admins can enforce it org-wide. For the extremely sensitive, go straight to `:tee`.

One thing it does not solve, I will say plainly. Verified ZDR verifies whether data is kept, not which country runs it. A pile of comments asked which jurisdiction the request lands in; this feature does not answer. For geography you need the eu subdomain or enterprise routing.

So what is it, really?

It does not delete trust. It breaks trust into four layers you can check one by one: contract, quarterly audit, continuous canary, hardware enclave. Then you pay, on demand, for fewer unknowns.

That is more honest than a slogan saying "we never touch your data". And clearer than the illusion of "I ran it, so it is safe". In a season where everyone bends "zero" into an adjective, and Anthropic defaulted self-serve to 30-day retention the same week, someone turning a promise into an auditable checklist is itself worth putting in your route filter.

Everything is re-checkable at source: OpenRouter blog `openrouter.ai/blog/announcements/verified-zdr/`, Anthropic changelog `claude.com/changelog/claude-opus-5-6-data-retention`, HN thread `news.ycombinator.com/item?id=51012951`.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/openrouter-verified-zdr-audit-vs-anthropic-default-retention-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

