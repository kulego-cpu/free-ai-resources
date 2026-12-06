---
title: '5.93 GB で動く 27B ローカル Agent：Ternary-Bonsai-2.5-27B-GGUF の形式選び、b11556 文字化け罠、-np 1 VRAM 線'
description: 'Qwen3.8-27B を 1.76 bpw で三値量子化し 5.93 GB に圧縮。AppWorld 90.5、SWE-bench Verified 75.6 を記録した prism-ml/Ternary-Bonsai-2.5-27B-GGUF の実ファイル容量、llama.cpp b11556 要件、kotyKD 報告の RTX 3080 10GB 制約を確認します。'
pubDate: 2026-12-06
category: 'guide'
tags:
  - 'Ternary-Bonsai'
  - '三値量子化'
  - 'GGUF'
  - 'llama.cpp'
  - 'ローカルAgent'
author: '小可'
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/ternary-bonsai-2-5-27b-gguf-agent-local-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


5.93 GB。

元の FP16 重みは 53.8 GB ある。約 9 分の 1 に縮めても、Prism ML のモデルカード上では `SWE-bench Verified` が `75.6` に残っている。

Hugging Face のトレンド欄に `prism-ml/Ternary-Bonsai-2.5-27B-GGUF` がしばらく居座っている。ダウンロード数は重複カウントが多いため具体値は追わない。ベースは `Qwen3.8-27B` のハイブリッドアテンションで、重み幅は `1.76 bpw`。ツール呼び出し 5 ベンチマーク平均は `77.2`、FP16 は `77.7`。0.5 ポイント差——シード揺らぎの範囲に収まる可能性もあり、誤差ではないと言い切る気はない。

手元で 8 本の GGUF をすべて落としてカード別に再計測したわけではない。以下のファイル容量、分岐要件、スコアは HF ツリー API、`README.md`、`PrismML-Eng/Bonsai-demo`、`discussions/1` の `kotyKD` 投稿を突合した内容になる。`8 GB`〜`12 GB` クラスの GPU でつまずきやすいのは量子化理論ではない。リポジトリに並ぶ 3 種類の似た接尾辞 `PTQ1_0`、`PQ2_0`、`Q2_0` だ。

---

## 3 つの接尾辞と 2 つのカーネル——取り違えると無言で文字化けする

Hugging Face のファイル一覧には 27B 本体 6 種とビジョン射影 2 種が置かれている。容量は近いが、動くランタイムは別物になる。

| 接尾辞 | 実ファイル容量 | 対応バックエンド | 必須条件 |
| :--- | :--- | :--- | :--- |
| `PTQ1_0` | 5.99 GB / 5.58 GiB | PrismML `llama.cpp` フォーク | CUDA 最速、本家 PR `#29672` `#29676` 審査中 |
| `PQ2_0` | 7.25 GB / 6.76 GiB | PrismML `llama.cpp` フォーク | Apple Metal 計測主体、本家非対応 |
| `Q2_0` | 7.67 GB / 7.15 GiB | 本家 `llama.cpp` | `b11556` 以降が必須 |
| `*-mtp.gguf` | 約 0.24 GB 増 | 各バックエンド + ドラフト頭 | MTP 投機デコード用ヘッド同梱 |
| `mmproj-Q8_0` | 0.63 GB / 0.59 GiB | マルチモーダル視覚用 | テキスト専用なら不要 |

最大の落とし穴は `Q2_0` のビルド番号だ。モデルカード記載の通り、本家 `llama.cpp` は PR `#29600` で Fast Walsh-Hadamard 変換を取り込んだ `b11556` 以降でないと動かない。古いビルドで `Q2_0` を開くとエラーで止まるのか。止まらない。警告ゼロのまま読み込み、崩れた意味不明な文字列を吐き続ける……動くように見えて中身が全壊する。

内蔵ランタイム付きアプリを使うなら、まず `llama-cli --version` を見るべきだ。NVIDIA 環境で最小の `5.99 GB` `PTQ1_0` を使う場合も、本家は形式を弾くため `PrismML-Eng/llama.cpp` のバイナリかソースビルドが必要になる。

```bash
llama-cli -hf prism-ml/Ternary-Bonsai-2.5-27B-GGUF:Q2_0 \
  -ngl 99 -fa on -c 32768 \
  --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0 \
  -p "Explain quantum computing in simple terms." -n 16384
```

`--min-p 0` で既定値 `0.05` を上書きする点と、`-n 16384` を確保する点は外せない。既定推論強度は `xhigh` であり `low` は無効化されている。`-n 256` のような小さい上限だと、`<think>` の途中で切れて回答が出ない。

---

## 6 GB の重みが 10 GB GPU で溢れる理由

ファイルが `5.99 GB` なのに `10 GB` GPU で溢れることがある。

`discussions/1` の「KV Cache Tip」にて、`kotyKD` が RTX 3080 10 GB で VRAM 溢れを報告している。手元に 3080 はなく 4090 では再現しないため、ここは公式確認済みの既知事象として転記する。`llama-server` の自動モードは共有 KV Cache 上に 4 スロットを同時確保する。デスクトップ描画分も重なり、合計使用量が約 `9.5 GB` まで跳ね上がったという。

単一ユーザーで使うなら `-np 1` でスロットを 1 本に絞る。

```bash
./build/bin/llama-server \
  -m Ternary-Bonsai-2.5-27B-PTQ1_0.gguf \
  -ngl 99 -fa on -c 32768 -np 1 --min-p 0 --port 8080
```

同スレッドの続報では、`-np 1` 指定後に RTX 3080 10 GB の総使用量が約 `7.8 GB` まで下がったとある。`8 GB` GPU で 32K コンテキストを張るなら、コンテキスト長自体も削る必要がある。

---

## 1.76 bpw と従来 2-bit GGUF のベンチマーク差

下表の数値はすべて Prism ML モデルカードの白皮書表からの転記であり、私自身の環境で 7 構成を再実行したものではない。`GSQ-RCO` や `Unsloth UD-IQ2_XS` も同一の `xhigh` 思考評価表を出典としているため、公式条件の参考値として読んでほしい。

| 評価項目 | Qwen3.8 FP16 | GSQ-RCO IQ3_XXS | GSQ-RCO IQ2_XS | Unsloth UD-IQ2_XS | Bonsai 2 27B | Bonsai 2.5 27B |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| 容量 GB | 53.8 | 10.1 | 8.4 | 7.6 | 5.93 | 5.93 |
| 量子化 bpw | 16.0 | 3.00 | 2.50 | 2.27 | 1.76 | 1.76 |
| ツール 5 種平均 | 77.7 | 75.3 | 65.6 | 75.3 | 67.0 | 77.2 |
| AppWorld | 93.2 | 86.1 | 46.5 | 89.6 | 51.2 | 90.5 |
| SWE-bench Verified | 80.6 | 73.2 | 74.4 | 71.8 | 60.8 | 75.6 |
| Terminal-Bench 2.1 | 70.8 | 66.3 | 53.4 | 53.9 | 52.8 | 60.1 |
| DeepSWE | 30.1 | 27.0 | 17.7 | 17.7 | 0.0 | 27.0 |

目立つのは `GSQ-RCO IQ2_XS` だ。Bonsai 2.5 より 1.4 倍大きく `τ²-Bench` で `79.5` を取りながら、`AppWorld` では `46.5` へ落ちている。約 5 分の 1 のタスクで出力を見ないまま架空 API スクリプトを書き切り完了扱いにしてしまうためだという。

Bonsai 2.5 は `AppWorld` を `51.2` から `90.5`、`DeepSWE` を `0` から `27.0` へ戻した。弱点もはっきりしており、`BFCL v4` は `67.2` で FP16 より `3.6` 点低く、`Terminal-Bench 2.1` も `60.1` と 1.7 倍重い `IQ3_XXS` の `66.3` には届かない。16 ベンチマークの汎用平均は `82.1` 対 FP16 `84.3` と記載されている。

---

## Mac と NVIDIA 環境での使い分け

- **NVIDIA GPU**：`Ternary-Bonsai-2.5-27B-PTQ1_0-mtp.gguf` と `PrismML-Eng/llama.cpp` を組み合わせる。MTP 有効時で `1.5 - 1.8x` 速くなり、H200/B200 で約 `300 tok/s`、RTX 5090 で `280 tok/s` 超と記録されている。
- **Apple Silicon Mac**：MLX 版 `Ternary-Bonsai-2.5-27B-mlx-2bit` より `PQ2_0` + `PrismML-Eng/llama.cpp` Metal が速い。M5 Pro 実測は MLX がプリフィル `348 tok/s`・デコード `21.7 tok/s`、`llama.cpp` Metal が `416 tok/s`・`30.2 tok/s`。M4 Pro では MTP 効果はほぼ出ていない。
- **フォーク不要にしたい場合**：`b11556` 以上の本家 `llama.cpp` で `Q2_0` を選ぶ。H200 では `150 tok/s` から `109 tok/s` へ落ちるが、ビルドの手間は省ける。

短文の応答速度を優先するなら推論強度を `xhigh` から `medium` へ落としたい。ちょっとした雑談で十数秒の `<think>` 待ちが入るのはさすがに厳しい。

本記事は HF ツリー、Prism ML 公式文書、`kotyKD` のスレッドを精査してまとめており、私自身は M5 Pro や RTX 5090 で `PQ2_0` を実走させていない。別環境で違う実測が出たら教えてほしい。

---

### 参考情報

1. HF モデルカード・ファイル一覧：`https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF`
2. 公式デモ・実行スクリプト：`https://github.com/PrismML-Eng/Bonsai-demo`

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/ternary-bonsai-2-5-27b-gguf-agent-local-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

