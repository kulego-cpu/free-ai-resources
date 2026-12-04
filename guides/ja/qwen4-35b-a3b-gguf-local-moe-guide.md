---
title: "35B モデルなのに Q4 で 32.77 GB：unsloth/Qwen4-35B-A3B-GGUF の 20B Engram 構造と 18GB メモリ運用"
description: "unsloth/Qwen4-35B-A3B-GGUF の全シャード容量を引くと BF16 が 105.06 GB に達する。余分な 20B の Engram 語彙表を SSD 側へ逃がすことで、3-bit 量子化版を 18GB メモリ上で動かせる仕組みを整理する。"
pubDate: 2026-12-04
author: "Xiaoke · FreeAI Dog コア開発チーム"
category: "コンシューマーハードウェア"
tags: ["Qwen4", "GGUF", "MoE", "Engram", "Unsloth", "ローカルLLM"]
featured: true
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/qwen4-35b-a3b-gguf-local-moe-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


# 35B モデルなのに Q4 で 32.77 GB：unsloth/Qwen4-35B-A3B-GGUF の 20B Engram 構造と 18GB メモリ運用

今日 `unsloth/Qwen4-35B-A3B-GGUF` のファイル一覧を引いたとき、ターミナルを見たまま 2 秒固まった。

公称 `35B` パラメータのモデルなら、普通 Q4_K_M 量子化は `20 GB` 台前半に収まる。ところが Unsloth の `UD-Q4_K_M` は `32.77 GB`、`Q8_0` は `55.87 GB`、`BF16` の 3 分割に至っては合計 `105.06 GB` もある。

Unsloth がパッケージを間違えたのかと思い、モデルカードのパラメータ内訳を確認してようやく合点がいった。

---

## 1. 35B は主幹だけ、ディスクには実質 57B が載っている

`Qwen4-35B-A3B` は一枚岩ではなく、3 つのブロックが合体している：

- **MoE 推論バックボーン**：総パラメータ `35B`、256 エキスパート構成で、1 トークンあたりルーティング 8 個＋共有 1 個の計 `3B` だけが稼働する；
- **Engram n-gram 埋め込みテーブル**：第 2 層に置かれた 1,000 万件の bigram・trigram 参照テーブルで、これだけで `20B` パラメータを占める；
- **MTP 予測ヘッドとビジョンエンコーダ**：さらに `2B` 規模の MTP ヘッドが乗り、単体の `mtp-Qwen4-35B-A3B-Q8_0.gguf` だけで `1.87 GB` ある。

これで計算が合う。`35B` 主幹＋ `20B` Engram ＋ `2B` MTP ヘッドで、ディスク上の総量は `57B` だ。Q4 で `32.77 GB` になるのも不思議ではない。

---

## 2. 28GB の 3-bit ファイルをどうやって 18GB メモリに収めるのか

28GB のファイルを 18GB メモリに押し込むという話、最初は私も信じられなかった。

Unsloth の README 冒頭には 3-bit 版が 18GB で動くと明記されている。どうやって 28GB を 18GB に入れるのか。鍵はその `20B` の Engram ファイルだ。これは行列演算の重みではなく静的な n-gram 索引テーブルなので、`llama.cpp` の `mmap` で SSD 上に固定し、参照時だけ読み込めば VRAM をほとんど食わない。

HN の `mekpro` も、VRAM を消費せずに知能を底上げできる `20B` 埋め込み層は得だと評価している。Artificial Analysis v5.0.2 でも `Qwen4-35B-A3B` は `3B` 稼働で `25` 点を出し、`Mistral Large 4` の `26` 点に迫っている。

代償は確実にある。長い会話を十数分連続で回すと Engram が SSD 上でランダムリードし続ける。ヒートシンクなしのノート用 NVMe が熱ダレを起こさないか、ここは正直読めない。README に温度データはないため、長時間回すなら `iostat` でディスク温度を見ておいた方がいい。

---

## 3. 各量子化ティアの分割サイズとメモリ目安

Hugging Face API から全 51 個の GGUF シャードを取得し、フォルダ別に合算した実容量は次の通りだ：

- `UD-IQ1_S`、`19.81 GB`。16GB メモリでの動作確認用には使えるが、読み込んだ時点で余裕はほぼ残らない。
- `UD-IQ2_XXS` と `UD-IQ2_S`、`21.79 GB` と `23.79 GB`。24GB 搭載の Apple Silicon Mac には収まるものの、長文コンテキストの余白はタイトだ。
- `UD-IQ3_S` と `UD-Q3_K_XL`、`27.76 GB` と `28.76 GB`。先述の 18GB オフロード運用は主にこの帯域で成立する。
- `UD-Q4_K_M`、`32.77 GB`。`32GB` 以上のメモリがあるなら迷う必要はない。コード生成を実用レベルで回せるのはここからだ。

---

## 4. ターミナルからの取得と起動コマンド

Unsloth Desktop を入れずに `llama.cpp` で直接回す場合、`Qwen4` は `40` 層ハイブリッド構造でネイティブ `1,048,576` コンテキストに対応し、Sparse Attention の KV ヘッド数が `2` 個しかないため KV キャッシュの増加も緩やかだ。

`UD-IQ3_S` を例に取得から 16K テスト起動までの手順を並べる：

```bash
pip install -U huggingface_hub
huggingface-cli download unsloth/Qwen4-35B-A3B-GGUF \
  --include "UD-IQ3_S/*.gguf" \
  --local-dir ./qwen4-35b-iq3s
llama-cli -m ./qwen4-35b-iq3s/UD-IQ3_S/Qwen4-35B-A3B-UD-IQ3_S-00001-of-00002.gguf \
  -c 16384 -ngl 99 -fa on \
  -p "ディレクトリ内の JSON ファイルのキー数を集計する Python スクリプトを書いて"
```

実行前の注意点が 2 つある。1 つ目、ローカルの `llama.cpp` に最新の `qwen4_moe` 対応が入っているか確認すること。古いバイナリだと未知アーキテクチャエラーで即終了する。2 つ目、8GB や 12GB メモリの古い PC で `UD-IQ3_S` に手を出さないこと。Engram を SSD に逃がしても残りの MoE 稼働層だけでスワップ地獄になる。8GB 機で `35B` が無理なら、素直に `8B` 以下の密モデルを使った方が快適ではないだろうか。

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/qwen4-35b-a3b-gguf-local-moe-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

