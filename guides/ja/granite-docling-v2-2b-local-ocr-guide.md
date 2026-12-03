---
title: "2B パラメータ・5GB 重みで複雑レイアウト PDF をローカル解析：IBM Granite Docling V2 2B 実測と VRAM 計算"
description: "Hugging Face の一次モデルカードと重みファイルをもとに、IBM のオープンソース文書解析 VLM granite-docling-v2-2b を解説。8GB VRAM と Mac MLX における 5.01GB 重みの現実的ハードル、DocLang 構造化出力、20,502 ページベンチマークを確認する。"
pubDate: 2026-12-03
author: "Xiaoke · FreeAI Dog コア開発チーム"
category: "コンシューマーハードウェア"
tags: ["GraniteDocling", "ローカルOCR", "PDF解析", "DocLang", "MLX", "エッジAI"]
featured: true
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/granite-docling-v2-2b-local-ocr-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


# 2B パラメータ・5GB 重みで複雑レイアウト PDF をローカル解析：IBM Granite Docling V2 2B 実測と VRAM 計算

昨日 Hugging Face のトレンドで `ibm-granite/granite-docling-v2-2b` を見かけたとき、最初の反応は「また OCR のおもちゃか」だった。ただ、机の上にはちょうどスキャン版の目論見書が広げてある。2 段組、結合セル、行内 LaTeX 入り。以前の Tesseract と PaddleOCR を繋いだパイプラインは 3 ページ目の表で崩れた。よし、こいつをぶつけてみるか。

まずリポジトリのファイル一覧を引いた。Apache 2.0 ライセンスで、ベースは `granite-4.0-1b`。`model.safetensors` が `5118.5 MB`、リポジトリ全体で `5.01 GB` ある。

---

## 1. 5GB の重みを一般向けハードウェアでどう計算するか

「2B モデルなら 4GB VRAM で余裕」と書く記事は多いが、あれは当てずっぽうだ。

`granite-docling-v2-2b` の標準 `model.safetensors` は `5.01 GB` ある。これをそのまま 6GB VRAM のノート版 RTX 3060 に載せようとすれば、画像エンコーダと KV キャッシュが乗った時点で即 OOM になる。

8GB VRAM のデスクトップカードなら原版重みを安定して抱えられるが、並列バッチ処理の余裕は少ない。8GB メモリの MacBook Air で BF16 をそのまま回すとスワップに当たる。MLX 量子化版に切り替えるか、IBM が同時に出した `500M` 版の `granite-docling-v2-500m` に落とすのが現実的だ。

---

## 2. Markdown ではなく DocLang XML を吐く

出力形式は少し直感に反する。Markdown ではなく、座標付きの XML の塊——モデルカードで `DocLang` と呼ばれる形式を吐く。

ページ上の全要素に座標が付き、図の中の小さな文字まで `512 x 512` グリッドの `x0 y0 x1 y1` で囲まれる。表は OTSL セルタグ、数式はそのまま LaTeX になる。

<img src="https://img.freeaidog.com/images/blog/granite-docling-v2-doclang.webp" alt="Granite Docling V2 DocLang の 2 段組文書と座標付き XML マークアップ比較図" />

なぜひと手間かけるのか。タグも座標もすべて 1 トークンで表現されるため、生の HTML を吐くよりトークン消費を大幅に抑えられる。形式が厳格なので機械的なバリデーションが効き、`docling-core` を通して Markdown、HTML、JSON へ無劣化で変換できる。

ただ一つ気になる点がある。1 ページに何百もの座標タグが並ぶ超密集の決算表スキャンだと、出力長が伸びてレイテンシが悪化しないだろうか。モデルカードには極端な密集表の遅延分布が載っていないため、ここは実際の決算 PDF を通して確かめるしかない。

---

## 3. 20,502 ページベンチマークの主要数値

モデルカードには 10 個のベンチマークを統合した計 `20,502` ページの成績が載っている。`granite-docling-v2-2b` のコンテンツ `1 - NED` は `95.8%`、編集距離は前世代 `granite-docling-258M` の `23.3%` から `4.2%` まで下がった。

言語面では中国語、日本語、韓国語、および日中英混在ページが強化されている。手書き帳票も読めるが、著者自身も印刷文字のほうが精度は明確に高いと認めている。

スループットは極端だ。H100 単機で vLLM と MTP 投機デコーディングを有効にして毎秒 10 ページ、無効で毎秒 7 ページ。コンシューマー GPU ではこの数字は忘れよう。ローカル知識ベースの PDF スライス処理なら、1 ページ 1〜2 秒の遅延で十分実用になる。

<img src="https://img.freeaidog.com/images/blog/granite-docling-v2-speed-bench.webp" alt="Granite Docling V2 2B と 500M の 20,502 ページ精度および H100 スループット比較" />

---

## 4. ローカルで最短確認する手順

モデルカードは `transformers`、`vllm`、`mlx` 対応を明記している。Linux や Windows の NVIDIA 環境でまず 1 ページ試すなら、依存関係を入れてプロセッサを引けばよい。

```bash
pip install -U transformers torch pillow docling-core
python3 -c "from transformers import AutoProcessor, AutoModelForVision2Seq; AutoProcessor.from_pretrained('ibm-granite/granite-docling-v2-2b')"
```

ローカルに 5GB の空きを作らず出力だけ見たい場合は、Hugging Face 上の公式 `granite-docling-v2-playground` に複雑な表を数枚投げて試せる。

最初に境界線を引いておくと、これは純粋な文書解析専用モデルだ。写真の中の猫や犬について雑談する汎用 VQA として使ってはいけない。自分が何を解析したいのか先に決めるべきで、英語の通常レイアウト中心なら `2B` を無理に載せず `500M` 版で十分足りる。

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/granite-docling-v2-2b-local-ocr-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

