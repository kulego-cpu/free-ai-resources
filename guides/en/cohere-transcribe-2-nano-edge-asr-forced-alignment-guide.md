---
title: 'Cohere Transcribe 2 and Nano Teardown: 4.00 GiB and 870 MiB Ship 14-Language ASR With Word-Level Alignment'
description: 'Cohere Labs released the Apache 2.0 Cohere Transcribe 2 and Nano pair. One encoder pass outputs 10 ms word timestamps and doubles as a forced aligner. Checked against the model page, config.json and the FLEURS board, covering encoder layout, the real Chinese CER story and the hard limits.'
pubDate: 2026-12-08
category: 'guide'
tags:
  - 'SpeechRecognition'
  - 'Cohere'
  - 'ForcedAlignment'
  - 'EdgeASR'
  - 'Apache2.0'
author: '小可'
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/cohere-transcribe-2-nano-edge-asr-forced-alignment-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


For local meeting notes or a subtitle track, the old route was a three-stage chain. Whisper made the text. Wav2Vec2 did the alignment. Then you patched in punctuation. String that together and just wiring the environment eats an afternoon. Dependencies, version pinning, hunting API changes, which one does not grind you down?

Cohere Labs dropped two models on Hugging Face. One is the 2B `cohere-transcribe-2.0`, the other the 450M sibling `cohere-transcribe-2.0-nano`. Both Apache 2.0. I read the file trees and `config.json` for both repos. The flagship `model.safetensors` is 4.00 GiB. The little one is only 870 MiB.

Boundaries first, so you do not copy-paste into trouble. No H100 here, so I cannot run the `vLLM` throughput test, and I never pulled the 4.00 GiB weights down to re-run FLEURS locally. The architecture fields, sizes and error rates below I transcribed and checked line by line against the official `README.md` and `config.json`. Anything I did not reproduce locally, I mark as white-paper numbers. Will those hold on your machine? Count on some discount.

<img src="https://img.freeaidog.com/images/blog/cohere-transcribe-2-pareto-wer-rtfx.webp" alt="Cohere Transcribe 2 and Nano Pareto comparison of word error rate and throughput on the Open ASR Leaderboard" />

---

## 1. All the compute leans on the encoder

Open `config.json`, the class is named `CohereAsrV2ForConditionalGeneration`.

The encoder runs 48 FastConformer layers, hidden dim 1280, 8 attention heads, conv kernel width 9, feeding a 128-bin log-mel front end through 8x downsampling. The decoder shrinks to just 8 layers at hidden 1024, 8 Q heads over 4 KV heads, vocab 16384. The weight clearly sits forward.

That lean is deliberate. Word timing hangs off the encoder. A 10 ms boundary head serves local `transformers`, an 80 ms Bayes-risk CTC head serves `vLLM`. The repo even ships a standalone alignment tokenizer, 1.64 MB.

Got a transcript already and only want the timeline? Skip the decoder. Call `model.model.encoder` for acoustic features, run it through `model.get_alignment_logits`, and the timing is done. Why boot those 8 autoregressive layers at all?

---

## 2. Chinese is not as strong as the boards suggest

On the English boards these two sit near the top. Open ASR across nine sets, average English WER side by side: flagship 4.97%, sibling 5.77%, while `whisper-large-v3` sits at 8.24% and gets edged out. FLEURS fourteen-language mean, 2.99% against 4.51%.

Now pull that FLEURS table to the last column, the zh one, and the wind turns.

Flagship Chinese lands at 6.84% CER, still decent. `Qwen3-ASR-1.7B` is 7.39%, whisper 7.61%, both beaten.

The real wall is Chinese. Flagship sits at 6.84% while the little one jumps to 8.83%. `Qwen3-ASR-0.6B` is only 7.73%, `thewhisper-large-v3-turbo` 7.96%, and it beats neither. It leans on Greek, Arabic and Dutch to drag the fourteen-language average down. Do the math on pure Chinese dictation, is it worth it?

---

## 3. The limits, ranked by how much they sting

No streaming. You feed a whole clip and get text back. Past 35 seconds it splits on silence and rejoins via `audio_chunk_index`. The `vLLM` route only fakes it by segmenting with VAD over WebSockets, so do not treat that as true streaming.

Group meetings come out as one blob of text. Without clustering, how do you tell who spoke? And do not fully trust the word timing either. It was evaluated on English, French and Dutch only. Chinese and Japanese are cut token by token, not word by word. Over `vLLM` it falls back to 80 ms, only native `transformers` gives you 10 ms.

Short clips are their own trap. Under 3 seconds, turn off auto-detect and pin `language="zh"`. On Common Voice, auto-detect costs the flagship 0.90 points and pushes the sibling to 2.29.

Hotword lists? None. Conditioning accepts only the language code and `transcript_mode`. The first locks the language, the second is a pair: verbatim keeps fillers and stutters, clean scrubs them out.

---

## 4. How to write forced alignment in transformers

The model code is already on the `transformers` main branch, Python 3.11 or newer required. Want to skip the decoder and time an existing script locally? Follow the official shape:

```python
import torch
from transformers import AutoModelForSpeechSeq2Seq, AutoProcessor

model_id = "CohereLabs/cohere-transcribe-2.0-nano"
processor = AutoProcessor.from_pretrained(model_id)
model = AutoModelForSpeechSeq2Seq.from_pretrained(model_id, device_map="auto")

# Pure forced alignment: skip the decoder and align an existing transcript
inputs = processor.apply_transcription_request("meeting.wav", language="zh").to(model.device, dtype=model.dtype)
with torch.inference_mode():
    enc = model.model.encoder(inputs["input_features"], attention_mask=inputs["attention_mask"], output_hidden_states=True)
    logits = model.get_alignment_logits(enc, inputs["input_features"], inputs["attention_mask"])

aligned = processor.align_word_timestamps(
    "今天下午三点核对部署脚本",
    logits,
    inputs["attention_mask"],
    language="zh",
    audio_chunk_index=inputs["audio_chunk_index"],
)
print(aligned["chunks"])
```

Dreading a full PyTorch install? The model card lists on-device routes: `mlx-audio` runs native MLX on Apple Silicon; `CrispASR` publishes GGUF weights for both; Second State ships a Rust port, `cohere_transcribe_rs`.

---

## 5. Whether to use it depends on what you are buying

You are buying that alignment head. English, mixed languages, long audio, paired with word timestamps and forced alignment, the 4.00 GiB flagship feels great to run. It clears the external-aligner mess in one shot, and Apache 2.0 goes straight into a commercial stack.

Pure Mandarin dictation under a 1 GB budget, though, skip the little one. That 8.83% CER is sitting right there while `Qwen3-ASR-0.6B` is 7.73%. It will not rescue group meetings either, since diarization is simply absent. That external-separation VRAM bill, sign off before you even do the math?

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/cohere-transcribe-2-nano-edge-asr-forced-alignment-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

