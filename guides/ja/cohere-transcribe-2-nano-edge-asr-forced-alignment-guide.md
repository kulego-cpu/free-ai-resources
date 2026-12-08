---
title: 'Cohere Transcribe 2 と Nano の分解：4.00 GiB と 870 MiB に 14 言語認識と単語レベル整列を詰め込んだ'
description: 'Cohere Labs が Apache 2.0 の Cohere Transcribe 2 と Nano を公開。1 回のエンコードで 10 ms の単語タイムスタンプを出力し、強制整列器としても動く。モデルページ、config.json、FLEURS の表と突き合わせ、エンコーダ設計と日本語・中国語の実情、いくつかの硬い制限を洗い出す。'
pubDate: 2026-12-08
category: 'guide'
tags:
  - '音声認識'
  - 'Cohere'
  - '強制整列'
  - 'エッジASR'
  - 'Apache2.0'
author: '小可'
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/cohere-transcribe-2-nano-edge-asr-forced-alignment-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


ローカルで会議の議事録や字幕を作る場合、昔は三段のはしごだった。Whisper で文字を起こす。Wav2Vec2 で整列する。最後に句読点を足す。これを繋ぐだけで環境構築が半日消える。依存、バージョン固定、API 変更の追跡、どれ一つ手を抜けない。

Cohere Labs は 2 つのモデルを Hugging Face に置いた。2B の `cohere-transcribe-2.0` と、450M の下位版 `cohere-transcribe-2.0-nano`。どちらも Apache 2.0 だ。両方のファイル一覧と `config.json` を読んだ。上位版の `model.safetensors` は 4.00 GiB。下位版は 870 MiB しかない。

先に線引きをする。そのまま写して失敗してほしくないからだ。手元に H100 は無いので `vLLM` のスループットは回せない。4.00 GiB の重みを落として FLEURS をローカルで回し直してもいない。この後の構造フィールド、サイズ、誤り率の数字は公式 `README.md` と `config.json` に一対一で写し、突き合わせた。ローカルで再現していないものは白書由来だと明記する。この数字が君の機械でそのまま出るか？大抵は割り引きで見るべきだ。

<img src="https://img.freeaidog.com/images/blog/cohere-transcribe-2-pareto-wer-rtfx.webp" alt="Open ASR Leaderboard における Cohere Transcribe 2 と Nano の語エラー率とスループットのパレート比較" />

---

## 一、 計算資源は全部エンコーダ側にかけている

`config.json` を開くと、クラス名は `CohereAsrV2ForConditionalGeneration`。

エンコーダは FastConformer を 48 層、隠れ次元 1280、アテンションヘッド 8、畳み込みカーネル幅 9。前端は 128 次元の log-mel を 8 倍ダウンサンプルして食う。デコーダは 8 層に縮み、隠れ次元 1024。Q ヘッド 8 に対して KV ヘッド 4、語彙は 16384。重みは明白に前側へ寄っている。

これは無駄ではない。単語タイミングはエンコーダの後ろにぶら下がる。10 ms の境界ヘッドはローカルの `transformers` に効き、80 ms の Bayes-risk CTC ヘッドは `vLLM` に渡す。リポジトリには 1.64 MB の alignment tokenizer も単体で入っている。

すでに文章があってタイムラインだけが欲しいなら？デコーダを飛ばせばいい。`model.model.encoder` で音響特徴を取り、`model.get_alignment_logits` を通せば軸は出る。あの 8 層の自己回帰を、まだ起動する必要があるだろうか？

---

## 二、 中国語は表ほど強くはない

英語の総合力ではこの 2 つは上位に並ぶ。Open ASR の 9 セット平均の英語 WER を並べると、上位版 4.97%、下位版 5.77%、`whisper-large-v3` は 8.24% で抜かれる。FLEURS の 14 言語平均は前者 2.99%、後者 4.51%。

その FLEURS の表を一番右の列、中国語 zh まで引くと、風向きが変わる。

上位版の中国語は 6.84% CER。まだ見られる。`Qwen3-ASR-1.7B` は 7.39%、whisper は 7.61%、両方抜いている。

本当の壁は中国語だ。上位版 6.84% に対し、下位版は 8.83% まで跳ぶ。`Qwen3-ASR-0.6B` は 7.73%、`thewhisper-large-v3-turbo` は 7.96% で、下位版は一つも勝てない。14 言語平均は、ギリシャ語・アラビア語・オランダ語で無理に引き下げている格好だ。中国語の書き起こしだけなら、この勘定は合うか？

---

## 三、 痛い順に並べたいくつかの制限

ストリーミングは無い。音声をまとめて入れて初めて文字が返る。35 秒を超えると無音点で自動分割し、`audio_chunk_index` でつなぎ直す。`vLLM` の道は VAD で刻んで WebSocket に流す疑似流で、本物のストリーミングだと思わない方がいい。

複数人の会議は一塊の文字になって出てくる。話者分離を足さないと、誰が喋ったか分かるか？単語タイムスタンプも鵜呑みはできない。評価は英語・フランス語・オランダ語の 3 言語のみ。中国語と日本語は単語単位でなく token 単位で時間を刻む。`vLLM` に載せると 80 ms に落ち、10 ms が出るのは素の `transformers` だけだ。

短い音声は別の落とし穴だ。3 秒未満なら自動検出を切って `language="zh"` に固定する方が穏当。Common Voice で自動検出は上位版の誤り率を 0.90 ポイント押し上げ、下位版は 2.29 まで跳ねる。

ホットワード表？これも無い。条件制御が受け付けるのは言語コードと `transcript_mode` の 2 つだけ。前者は言語を固定し、後者は二択。verbatim はフィラーと吃音を残し、clean は洗い落とす。

---

## 四、 transformers で強制整列を書く

モデルのコードはすでに `transformers` の main に入っている。Python 3.11 以上が要る。ローカルでデコーダを飛ばし、手持ちの文章に軸だけを付けたいなら、公式の形に従うといい：

```python
import torch
from transformers import AutoModelForSpeechSeq2Seq, AutoProcessor

model_id = "CohereLabs/cohere-transcribe-2.0-nano"
processor = AutoProcessor.from_pretrained(model_id)
model = AutoModelForSpeechSeq2Seq.from_pretrained(model_id, device_map="auto")

# 純粋な強制整列：デコーダを飛ばして既存の文字列に軸を当てる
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

一式の PyTorch を入れるのが億劫なら？モデルカードのエッジ環境に道がいくつか載っている。`mlx-audio` は Apple Silicon で素の MLX が動く。`CrispASR` は両方の GGUF 量子化重みを公開。Second State は Rust 移植版 `cohere_transcribe_rs` を出した。

---

## 五、 使うかどうかは、何を買うかで決まる

あなたが買うのは、あの整列ヘッドだ。英語、多言語混在、長い音声に、単語タイムスタンプと強制整列を重ねる。4.00 GiB のこの上位版なら、外部の整列モデルを一手に省ける。Apache 2.0 だから商用の在庫にもそのまま入れられる。

ただ普通話のオフライン書き起こしに限定し、体積を 1 GB に収めたいなら、下位版に手を出すのはやめた方がいい。8.83% の中国語 CER がそこにある。`Qwen3-ASR-0.6B` は 7.73% だ。複数人の会議も、diarization を載せていないので頼れない。外部分離のあの VRAM の勘定、試算する前に手を打つのか？

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/cohere-transcribe-2-nano-edge-asr-forced-alignment-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

