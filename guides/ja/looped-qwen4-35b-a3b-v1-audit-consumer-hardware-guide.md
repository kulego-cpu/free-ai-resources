---
title: 'Looped-Qwen4-35B-A3B 実態検証：22.8 MB ループアダプタと単一シードの罠'
description: 'Hugging Face の冒頭では LiveCodeBench v6 が +18.33 pp と謳われているものの、2026-12-06 追記の複数シード監査では v1.0 と素の T=1 の差は 0〜2 pp に留まります。sliderforthewin/Looped-Qwen4-35B-A3B の README と Mac MLX・CPU・16 GB GPU の実測から T=3 の速度代償を整理します。'
pubDate: 2026-12-07
category: 'guide'
tags:
  - 'Qwen4'
  - 'ループ推論'
  - 'MLX'
  - 'コンシューマGPU'
  - 'ローカルLLM'
author: '小可'
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/looped-qwen4-35b-a3b-v1-audit-consumer-hardware-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


`sliderforthewin/Looped-Qwen4-35B-A3B` を開くと、先頭に `LiveCodeBench v6` で `+18.33 pp`、LoRA 重みゼロ、ベース重み無改変と書かれています。

ところが 100 行以上スクロールすると、スコア表の直前に 2026-12-06 付の太字の監査注記が置かれています。これを見落とすと危ないところです。複数シードおよび全データセットの再検証では、`v1.0` と素の `T=1` の差は 0〜2 ポイントに過ぎませんでした。

手元に 80 GB H100 はなく、35B の全ベンチマークをローカルで再実行もしていません。以下のアーキテクチャ数値、速度データ、監査結果はすべて同リポジトリの `README.md`、Hugging Face スレッド `#2` `#6` `#7` `#8`、および `jasontitus/loopedqwen#7` に基づいています。

---

## 1. 22.8 MB のループが実際に変えている箇所

`Qwen/Qwen4-35B-A3B` は全 40 層で、`3 Gated DeltaNet + 1 Qwen Sparse Attention` のハイブリッドマクロブロック 10 組、隠れ層次元 2048、4 レーン HyperConnection 残差経路で構成されています。

`Looped-Qwen4` は最初の 12 層と最後の 12 層を触りません。`L0..11` と `L28..39` はトークンごとに 1 回だけ通ります。推論時に `T=2` または `T=3` 回ループさせるのは、中間 16 層 `L12..27` の 4 ブロックだけです。

興味深いのは層内の重みをほぼ学習していない点です。`v1.0` は Phase A の Step 40 で早期終了した `ckpt_best` を使っており、`lora_frozen` が `True` のまま Core と Coda の LoRA `B` 行列はすべてゼロです。`sushi/default_t3` パッケージが 22.8 MB で済むのは、4 レーンの `HCWorkspaceEntry` と 4 つの QSA 境界 `HCCrossPassMixers` しか入っていないからです。

ここで疑問が残ります。`gs` ゲートの絶対値平均が約 1.5%、最大でも 3.55% しかないのに、なぜコードスコアが 18 ポイントも跳ね上がったのでしょうか。全量監査の結果が出て、その疑問はすぐ解けました。

---

## 2. `+18.33 pp` が `p = 1.000` に変わった理由

原因は元のスコア表そのものにありました。60 問、単一シード、1 回限りの測定です。

素の `T=1` が 29/60、ループ `T=3` が 40/60 でした。しかし同じ表のループなし対照群 `d=1` を見ると、サンプリング揺らぎだけで 24/60 から 29/60 まで 5 問も動いています。この 5 問の振れ幅が表のノイズフロアであり、40 対 29 の大差も相当部分がノイズに乗っていました。

12 月初旬にコミュニティが全問題セットで再検証したところ、数字は一気に縮みました：

- `@chenjiel` 氏が `#8` で `LiveCodeBench` 全 454 問を実行した結果、`Looped T=3` が 71.67%、素の `T=1` が 70.87% で差は `+0.80 pp` でした。同氏による `AIME 2025` の 64 サンプル計 1,920 回検証でも 93.23% 対 93.07% と 0.16 ポイント差です。
- `@LiRunGuo` 氏は `jasontitus/loopedqwen#7` で 1,066 問のペア監査を行い、統計的有意差なし `p = 1.000` を報告しました。
- 作者自身も `REVIEW_2026-12-05.md` で 5 シード計 220 回の再監査を実施し、62.73% 対 60.45%、`+2.27 pp` で 95% 信頼区間 `[-3.18, +8.18]` となりました。区間が 0 を跨いでいる以上、有意とは言えません。

Step 40 での早期停止により、`v1.0` はまだ安定した多段推論ゲインを獲得できていません。作者自身も日常のコーディングやチャットでは `v2` が完成するまで素の `T=1` を使うよう推奨を改めています。

---

## 3. コンシューマ環境で `T=3` を回す速度コスト

精度がほぼ変わらないなら、`T=3` を有効にしたときの速度低下はどれほどか。`README.md` とコミュニティ実測を並べるとはっきりします。

4-bit Mac MLX 版 `netprojects/Looped-Qwen4` では、`T=1` で 90 tok/s 出るところ、`T=2` で 68 tok/s、`T=3` では 54 tok/s まで落ちます。約 4 割のスループット低下です。この減速を許容できるかは用途次第です。

CPU のみの環境はさらに厳しく、`llama-modchip v3.4.0` で `default_t3` を 32k コンテキストで動かすとメモリを 11.7 GiB 消費し、速度は 15.3 tok/s に留まります。

16 GB GPU と統合メモリ環境では `@aiordanescu` 氏が `Talus` と `Strata` で実測を公開しています：

- AMD Strix Halo 128 GB・`Talus` `UD-IQ4_XS`：コード生成が 97 tok/s から約 55 tok/s、文章が 73 から 43 tok/s へ低下。
- AMD RX 6900 XT 16 GB・`Strata` Balanced：素の 44 / 54 tok/s が `T=3` で 34 / 30 tok/s に低下。
- Windows RTX 5080 16 GB・CUDA 13.4：`cobra91` 氏の報告では Compact パック＋MTP ドラフターで 84〜95 tok/s、MTP なしだと 51 tok/s。
- デュアル RTX 3080：`@BernardCribbins` 氏が `#7` で `Strata` GGUF＋MTP 受理率 83% により `T=3` で 106 tok/s を記録。

中間 16 層を 3 回通す以上、KV と残差計算は確実に増えます。`v1.0` で 4 割余計に待っても、返ってくるのはほぼサンプリング誤差です。

---

## 4. それでも手元で試す場合の手順

日常用途にはまだ向かないものの、Apple Silicon 上で `T=1` と `T=3` の出力差を確かめたい場合は、35B 本体を落とさず 22.8 MB の `sushi/default_t3` だけ取得できます：

```bash
# 22.8 MB の sushi T=3 サイドカーを取得
hf download sliderforthewin/Looped-Qwen4-35B-A3B --include "sushi/default_t3/*" --local-dir ./qwen4-35b-loop

# 既存の Qwen4-35B-A3B Cooler パックにループ深度 3 で接続
sushi serve --model <path-to-Qwen4-35B-A3B-STQ-or-BF16-pack> \
  --loop ./qwen4-35b-loop/sushi/default_t3 --loop-depth 3
```

なお `mlx/default_t3` を使う前に `README.md` の制約を確認してください。`sushi` コミット `35dc854` は `s_hat` のビット一致にのみ対応しており、低ランク `gm`/`gamma` 増分の `delta_rms_match: true` は未統合で約 20 倍の per-stream RMS 比率差が残ります。そのまま使えるわけではありません。約 25 行のパッチ仕様は `docs/SUSHI_QWEN4_35B.md` に書かれているため、自分で `qwen4_loop.zig` をビルドしない限り旧版 `sushi` へ `mlx` パックを無理に載せない方が無難です。

---

## 5. 結論：今は `T=3` をオフにしておく

`v1.0` は 18.33 ポイントの上昇を実証できませんでした。実証できたのは別のエンジニアリング手法です。

22.8 MB のルーティングパッチを横に添えるだけでベース重みを 1 バイトも変えず、MLX でも `llama.cpp` でも `Strata` でも動きます。`vLLM` については私自身 Hopper 環境を持っていないため動作保証はできません。MTP 投機的デコードも併用でき、デュアル 3080 では受理率 83% が出ています。

結論は単純です。`v2` が出るまで `T=3` は使わないこと。

普段は `T=1` で回し、浮いた 4 割の時間をテスト実行に充てる方が現実的です。ループが本当に効くかどうかは、全ゲート学習済みの `v2` が公開されてから 454 問のペア検定で確かめれば十分です。現行の `v1.0` では、3 周回しても 1 周と変わらない誤差の範囲に留まります。

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/looped-qwen4-35b-a3b-v1-audit-consumer-hardware-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

