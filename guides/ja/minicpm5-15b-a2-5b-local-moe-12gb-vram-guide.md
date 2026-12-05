---
title: "総パラメータ 15B で稼働は 2.5B：MiniCPM5-15B-A2.5B の 8.49GB 量子化容量と 12GB VRAM 運用実測"
description: "Hugging Face モデルカード、config.json、GGUF 実ファイル容量をもとに、openbmb/MiniCPM5-15B-A2.5B の 160 エキスパート MoE 構造、524K KV キャッシュ計算、36 項目ベンチマークの長文弱点、llama.cpp b12847 投機的デコードの罠を分解する。"
pubDate: 2026-12-05
author: "小可 · FreeAI Dog コア開発チーム"
category: "平民ハードウェア"
tags: ["MiniCPM5", "MoE", "GGUF", "llama.cpp", "DSpark", "エッジAI"]
featured: true
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/minicpm5-15b-a2-5b-local-moe-12gb-vram-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


# 総パラメータ 15B で稼働は 2.5B：MiniCPM5-15B-A2.5B の 8.49GB 量子化容量と 12GB VRAM 運用実測

エッジ向けモデルが 15B クラスまで来ると、民生 PC で詰まるのは主に VRAM 容量と長文処理の崩れだ。

今日 Hugging Face で `openbmb/MiniCPM5-15B-A2.5B` のファイル一覧、`config.json`、GGUF リポジトリを確認し、`r/LocalLLaMA` のスレッドも一通り読んだ。公式のアピールは強い——総パラメータ `15B`、1 トークンあたり `2.5B` 稼働、CMO 2026 公式金賞 `123/126`、IMO 2026 自己評価 `32` 点、さらに Claude Code や Codex にも対応するという。

ただ実際の容量、設定値、36 項目比較表を並べてみると、本当にそこまで一方的なのか。実はそうでもない。数学証明や一部のエージェント指標では確かに上位に出ている。一方で長文脈と指示追従の弱さも自分の比較表にそのまま書かれている。`8.49 GB` の `Q4_K_M` を 8GB GPU に無理やり押し込めば普通に VRAM 不足で落ちる。

---

## 一、 `config.json` から読み取れる構造

Hugging Face API の safetensors 集計では総パラメータ数 `15,002,556,640` で、`BF16` が `15,002,552,320`、`F32` が `4,320`、ライセンスは Apache-2.0 だ。

`config.json` の構成は以下の通り：

- 全 `28` 層、`hidden_size` は `2,048`、語彙数 `130,560`。
- 第 `0` 層が Dense MLP で中間次元 `8,192`、第 `1`〜`27` 層の 27 層が MoE。
- MoE 層は `160` 個のルーティングエキスパートを持ち、各トークンで `16` 個 + 共有 `1` 個が発火、エキスパート中間次元 `512`、`routed_scaling_factor` `3.66`。
- Attention は Gated GQA で Q ヘッド `32`、KV ヘッド `2`、`head_dim` `128`、`max_position_embeddings` `524,288`、`rope_theta` `5,000,000`。

なぜ 15B で `524K` コンテキストを謳えるのか。まず KV Cache の計算式を出す。

FP16 では 1 数値あたり `2` バイト。1 トークン・全 28 層の KV 容量は：

$$2 \times 28 \text{ 層} \times 2 \text{ ヘッド} \times 128 \text{ 次元} \times 2 \text{ バイト} = 28,672 \text{ バイト}$$

1 トークンあたり `28 KB` に収まる。`8,192` 長なら FP16 で `224 MiB`、`32,768` 長で約 `896 MiB`、`131,072` 長でも約 `3.5 GiB` だ。`Q8_0` キャッシュを有効にすれば `32K` でも 400MB 台まで落ちる。

1 トークン 28KB は確かに小さい。だが減っているのはキャッシュであって重みではない。KV ヘッドを 2 つに削ったから 524K を書けるのであって、`8.49 GB` の重み自体は 1 バイトも減っていない。

---

## 二、 GGUF は実際にどれだけ VRAM を食うか

「モバイル 3GB メモリで `30 tokens/s`」と聞くと、デスクトップの 8GB GPU でも全速で回りそうに思える。中身はまったく別物だ。

Hugging Face `blobs` API から取得した各リポジトリの実バイト数を並べる：

| リポジトリと量子化ファイル | 実容量 | 想定バックエンド | 民生ハードウェア目安 |
| :--- | :--- | :--- | :--- |
| `MiniCPM5-15B-A2.5B-BF16.gguf` | `27.97 GB` | `llama.cpp` | 32GB+ VRAM または 64GB 統合メモリ |
| `MiniCPM5-15B-A2.5B-Q8_0.gguf` | `14.87 GB` | `llama.cpp` | 24GB VRAM または 24GB Mac |
| `MiniCPM5-15B-A2.5B-Q4_K_M.gguf` | `8.49 GB` | `llama.cpp` | 12GB VRAM 必須、8GB 全層載せは OOM |
| `MiniCPM5-15B-A2_5B-Q4_K_M-LCO.gguf` | `8.56 GB` | `llama.cpp-omni` | スマホ・省メモリ向けオンデマンド読込 |
| `MiniCPM5-15B-A2_5B-Q3_gud-LCO.gguf` | `6.35 GB` | `llama.cpp-omni` | 8GB RAM 端末向けの最低ライン |
| `MiniCPM5-15B-A2.5B-DSpark.gguf` | `822.5 MB` | `llama.cpp` | 投機的デコード用ドラフト、約 0.8GB 追加 |

8GB GPU はここで詰まる。RTX 3060 8GB や RTX 4060 8GB の物理 VRAM は `8,192 MiB` しかない。`Q4_K_M` 単体で `8.49 GB` あり、CUDA コンテキスト、`822.5 MB` の DSpark、推論バッファがさらに乗る。`-ngl 99` を強行すれば即 OOM か、エキスパート層がシステム RAM に落ちて PCIe 帯域で急減速する。

スマホ側は仕組みが違う。iPhone 18 Pro Max が約 `3 GB` で `30 tokens/s` を出すのは、`LES 1.0`、ネイティブプリフェッチルーティング学習、`llama.cpp-omni` の LCO オンデマンド読込により、非活性エキスパートをフラッシュに残して予測精度を約 `11%` 高めているからだ。通常 PC 版の `llama.cpp` はこの機構を使わない。

快適に回すなら最低でも `12GB` VRAM か `16GB` 統合メモリが要る。RTX 3060 12GB や RTX 4070 なら、`8.49 GB` の本体、`822.5 MB` のドラフト、`32K` の `Q8_0` キャッシュを合計 `10 GB` 台に収められる。

---

## 三、 スコアが良い箇所と隠れた弱点

`README-cn.md` の SVG には 36 項目のベンチマークが並んでいる。SNS では数学とエージェントの 1 位だけ切り抜かれがちだが、同じ表に弱点も出ている：

| 評価指標 | MiniCPM5-15B-A2.5B | Qwen3.6-35B-A3B | Qwen3.5-35B-A3B | Gemma-4-26B-A4B-it |
| :--- | :--- | :--- | :--- | :--- |
| 36 項目平均 | `64.4` | `59.9` | `58.7` | `55.1` |
| `AIME 2025` / `2026` | `97.3` / `95.8` | `92.3` / `89.2` | `91.9` / `91.7` | `88.3` / `87.5` |
| `IMO-ProofBench` | `64.1` | `28.0` | `30.7` | `19.5` |
| `LiveCodeBench v6` | `82.1` | `73.0` | `74.5` | `76.0` |
| `SWE-Bench Verified` | `68.4` | `67.8` | `66.4` | `58.4` |
| `SWE-Bench Pro Verified` | `52.2` | `47.3` | `41.7` | `20.9` |
| `τ³-Bench Telecom` | `96.9` | `97.4` | `84.0` | `39.5` |
| `LongBench v2 128K` | `51.1` | `59.4` | `60.6` | `58.5` |
| `MultiChallenge` | `53.5` | `56.1` | `59.4` | `58.8` |
| `IFBench` | `64.3` | `66.7` | `73.0` | `83.7` |
| `NL2Repo` | `27.3` | `29.2` | `25.9` | `22.2` |

競技数学の証明とコード修正は確かに強い。`IMO-ProofBench` は `64.1` で `Qwen3.6-35B-A3B` の `28.0` や `Qwen3.5-35B-A3B` の `30.7` を倍以上離している。`SWE-Bench Pro Verified` も `52.2` だ。JustRL-II の長程強化学習と 22 教師モデルの MOPD 蒸留で、SFT ベースラインから平均 `7.85` 点伸びたという。

しかし長文脈と厳格な指示追従ははっきり落ちる。`524K` 対応を掲げつつ `LongBench v2 128K` は `51.1` で、2 つの `Qwen` に約 9 点差をつけられた。なぜここまで差がつくのか。`IFBench` も `64.3` で `Gemma-4-26B-A4B-it` の `83.7` に 20 点近く負けており、`MultiChallenge` でも 35B MoE 勢に届いていない。

2.5B 稼働で計算量は確実に軽い。だが代償も明確で、`LongBench 128K` が `51.1` ということは、十数万字の決算書読解や厳密なネスト JSON 抽出を投げると大型モデルより崩れやすい。

`r/LocalLLaMA` を読むと実運用の引っかかりも報告されている。チェス推論で思考ブロックが無限に回り続けた例や、JSON ツール呼び出しのスキーマが少し複雑になると崩れる報告が出ている。一部ベンチマークへの過学習を疑う声もあるが、そこは私には検証できない。実務ワークフローへ繋ぐ前に自分のプロンプトで 10 回試してから決めるべきだ。

---

## 四、 `b12847` 導入時の実地落とし穴

まず `llama.cpp` は `b12847` 以降が必須で、古いバイナリは `minicpm5_moe` を認識せず即終了する。

12GB VRAM 向けの `Q4_K_M` + DSpark 起動コマンドは以下の通り。未認証ポートの LAN 露出を防ぐため `127.0.0.1` に固定する：

```bash
# Q4_K_M 本体と DSpark ドラフトを取得
hf download openbmb/MiniCPM5-15B-A2.5B-GGUF MiniCPM5-15B-A2.5B-Q4_K_M.gguf --local-dir ./minicpm5
hf download openbmb/MiniCPM5-15B-A2.5B-DSpark-GGUF MiniCPM5-15B-A2.5B-DSpark.gguf --local-dir ./minicpm5

# llama.cpp b12847+ で DSpark 付き起動
./build/bin/llama-server \
  -m ./minicpm5/MiniCPM5-15B-A2.5B-Q4_K_M.gguf \
  -md ./minicpm5/MiniCPM5-15B-A2.5B-DSpark.gguf \
  -a MiniCPM5-15B-A2.5B \
  --spec-type draft-dspark \
  --spec-draft-n-max 2 \
  --spec-draft-p-min 0 \
  --n-gpu-layers-draft 99 \
  -ngl 99 -fa on -ctk q8_0 -ctv q8_0 \
  --min-p 0 -c 16384 --jinja \
  --host 127.0.0.1 --port 8080
```

公式 README ベースで引っかかりやすい箇所が 3 つある。

まず `--min-p 0` は外さないこと。`llama.cpp` 既定の `min_p=0.05` のままだと、思考連鎖やツール呼び出しが反復ループに入りやすい。公式ドキュメントでも明示的に無効化が指示されている。

次に DSpark の `--spec-draft-n-max` は最大値の `7` をそのまま写さない。ドキュメントでも `7` が上限と書かれた直後に、`Q4_K_M` などの量子化では受諾率が落ちるため `2` まで下げた方が速いと補足されている。

最後に思考モードと非思考モードのサンプリング設定を混ぜないこと。思考モードは `1.0 / 0.95 / 0.0` で反復時のみ `repetition_penalty 1.05`、非思考モードは `0.7 / 0.80 / 20` に `presence_penalty 1.5` を使う。設定を間違えて長い推論を回すと出力が一気に痩せる。

---

## 五、 買うべきマシン・避けるべき用途

12GB〜16GB VRAM のデスクトップ GPU や 16GB〜24GB 統合メモリの Mac で、単一ファイルのリファクタリングやシェル生成用の軽量コード補助を回すなら試す価値がある。`2.5B` 稼働 + DSpark は 30B 級 MoE より体感が軽い。

逆に 8GB VRAM の古い GPU でハイブリッドオフロードの減速に耐えるのは勧めない。また十数万字の監査文書や厳密なネスト JSON 抽出が中心なら、`LongBench v2 128K` の `51.1` という現実を見て `Qwen3.5-35B-A3B` やクラウド API へ逃げる方が早い。

---

手元でローカルのコード補助を回すとき、一番詰まりやすいのは VRAM 容量不足か、それとも 1 万トークンを超えたあたりからの指示抜けだろうか？

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/minicpm5-15b-a2-5b-local-moe-12gb-vram-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

