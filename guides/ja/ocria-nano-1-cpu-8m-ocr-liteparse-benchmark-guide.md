---
title: "8.1Mパラメータ・CPU単コア426ms/頁：OCRia-nano-1のローカル文書解析実力と商用ライセンスの罠"
description: "GPUなしでスキャンPDFや複雑な表を高精度解析できるLlamaIndexの8.1M軽量CPUパイプラインOCRia-nano-1を分解。ParseBench-2の6次元スコア、3製品が3.1点で並んだグラフ項目の理由、LICENSE末尾Attachment Aの商用制限まで解説。"
pubDate: 2026-12-01
author: "FreeAI Dog 編集部"
category: "実践応用"
tags: ["OCRia-nano-1", "LiteParse", "CPU推論", "OCR", "文書解析", "ONNX", "WASM", "低予算ハードウェア"]
featured: true
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/ocria-nano-1-cpu-8m-ocr-liteparse-benchmark-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


# 8.1Mパラメータ・CPU単コア426ms/頁：OCRia-nano-1のローカル文書解析実力と商用ライセンスの罠

GPUを搭載していない古いマシンでスキャンPDFを捌くのは骨が折れる。

標準のTesseractは1ページ平均751msかかり、結合セルを含む表ではP90遅延が2420msまで膨らんでMarkdownの罫線も崩れがちだ。かといって4Bクラスの文書特化VLMを載せるにはメモリが足りず、CPUだけで画像推論を回すのも現実的ではない。

LlamaIndexがHugging Faceへ公開した `OCRia-nano-1` は、同社の4B教師モデル `OCRia-1` から500分の1の **8.1Mパラメータ** へ蒸留したCPU向け軽量モデル群だ。ONNX Runtime一式を含めてもダウンロード容量は60〜75MBに収まる。

リポジトリの構成、`ParseBench-2` の評価基準、そして `LICENSE` の添付条項まで突き合わせて実力と境界線を確認した。

---

## 1. 単体スクリプトは存在せず、LiteParse経由でのみ動作

Hugging Faceのリポジトリをクローンしても `modeling_*.py` や単体Python推論スクリプトは入っていない。モデルカードにも明記されている通り、これはオープンソース文書パーサ `LiteParse` 専用のOCR・レイアウトバックエンドだ。

LiteParseはPDFiumを用いたテキスト層解析を1ページ2〜5msで処理し、スキャン画像ページのみをレンダリングしてOCRへ回す。CLI導入後にモデルを取得すると各ファイルのsha256が検証され、以降は自動的にデフォルトエンジンとして組み込まれる：

```bash
pip install liteparse
lit models pull ocria-nano
lit parse scan.pdf --format markdown
```

従来エンジンと精度比較したい場合は `--ocr-backend tesseract` を指定し、座標情報付きJSONブロックを取りたい場合は `--extract-blocks` を付与する。

---

## 2. 8.1Mパラメータの内訳：文字認識3.9M＋表構造LayoutNet 4.27M

モデル一覧を分解すると、1つの巨大VLMではなく役割特化型7モジュールのパイプラインになっている：

```text
det.onnx         -> テキスト行検出・Depthwise分離畳み込み、0.08M
router.onnx      -> 言語スクリプトおよび上下反転判定ルータ、0.04M
rec_latin.onnx   -> ラテン文字 int8 CTC 認識器・791文字対応、0.80M
rec_world.onnx   -> 約17言語対応の多言語 CTC 認識器、0.98M
rec_rtl.onnx     -> アラビア語・ヘブライ語などの右横書き認識、0.71M
rec_cjk.onnx     -> 日本語・中国語・韓国語専用 CTC 認識、1.27M
tablenet.bin     -> LayoutNet・テキスト単位6層Transformer＋CNN分岐、4.27M
```

文字認識の6モデル合計はわずか3.9M。表の行列結合や段組み見出しなど13種類のレイアウト分類を担うのは後半4.27Mの `LayoutNet` だ。画像特徴と座標を6層Transformerへ通すことで、HTML形式の `colspan` や `rowspan` を含む複雑表も再構成できる。

<img src="https://img.freeaidog.com/images/blog/ocria-nano-routing.webp" alt="OCRia-nano-1のテキスト行検出と多言語ルータによる振り分け例" />

サーバーやPCではネイティブONNX Runtime上で動き、ブラウザやエッジ環境では `@llamaindex/liteparse-wasm` がRust製 `tract` エンジン経由で実行する。英語のみを対象にレイアウト解析を外す設定 `{ scripts: ["latin"], layout: false }` を渡せば、WASM版モデル配信サイズは1.5MBまで削減可能だ：

```typescript
import init, { LiteParse, OcriaNano } from "@llamaindex/liteparse-wasm";

await init();
const ocria = await OcriaNano.fromUrl();
const parser = LiteParse.withOcriaNano({ ocrEnabled: true, outputFormat: "markdown" }, ocria);
const result = await parser.parse(pdfBytes);
```

---

## 3. ParseBench-2検証：表認識の躍進と「グラフ3.1点」のカラクリ

技術レポート `ocria-nano-1-report.pdf` が示す16 vCPU統一環境・300ページ抽出テストの結果は以下の通りとなる：

| CPU構成 | ParseBench-2総合 | 表 | レイアウト | グラフ | 16コア頁/秒 | 単コア平均/P90 ms |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| LiteParse＋Tesseract | 48.7 | 36.2 | 49.4 | 1.2 | 14.2 | 751 / 2420 |
| Marker 2.2.0 fast | 52.5 | 43.6 | 61.0 | 3.1 | 24.7 | 578 / 1111 |
| Indra 1.1.2 | 55.1 | 47.6 | 65.2 | 3.1 | 29.6 | 440 / 871 |
| LiteParse＋OCRia-nano-1 | 59.2 | 59.5 | 72.4 | 3.1 | 27.8 | 426 / 862 |
| OCRia-1 4B GPU教師版 | 87.0 | 89.9 | 89.2 | 77.4 | 未計測 | 未計測 |

<img src="https://img.freeaidog.com/images/blog/ocria-nano-accuracy-cost.webp" alt="ParseBench-2におけるOCRia-nano-1と他CPUパーサの精度・スループット比較" />

この表で真っ先に目を引く異常値がある。Marker 2.2.0 fast、Indra 1.1.2、OCRia-nano-1という別個のシステムが、**グラフ項目でまったく同じ `3.1` 点に並んでいる**点だ。

評価リポジトリ `run-llama/ParseBench` の仕様を辿ると理由が分かる。`ParseBench-2` は2,645文書・計4,317ページのテストケースを6次元等重みで集計し、数値誤読や見出し欠損に厳しい上限ペナルティを課す設計になっている。その中の `charts` サブセット568ページは、グラフ画像背後にある**完全な数値データ表**を正解データとしている。

視覚デコーダを持たない純CPU OCRパイプラインは、棒グラフの高さや折れ線からデータ数値を逆算できない。軸ラベルや凡例文字列を断片的に拾うことしかできないため、どの方式を使っても正解テーブルとの一致率が底辺の3.1点付近へ貼り付く仕組みだ。ローカルで再検証したい場合は以下の公式コマンドから全次元を実行できる：

```bash
uv run parse-bench run liteparse_ocria_nano --dataset parsebench-2
```

本領が発揮されるのは表とレイアウト領域だ。Tesseract併用時に36.2点だった表スコアは59.5点へ跳ね上がり、単コア平均426ms・P90は862msへと倍速化している。LayoutNetを切れば毎秒37.2ページまで伸びるが総合スコアは51.2へ下がる。

実運用では2つの測定前提に注意が必要だ。1つは426msがサーバー版ONNX Runtimeの数値であり、ブラウザWASMシングルスレッドではノートPC上で1ページ1000〜4000msかかること。もう1つは手書きメモや極端に不鮮明なスキャンに対して公式ドキュメント自体が限界を認めている点だ。

---

## 4. Apache-2.0の外枠とLICENSE末尾の商用制限

LiteParseの青い `Apache 2.0` バッジだけを見て商用製品へ無条件で組み込むのは危険だ。重み側の `LICENSE` を最後まで読むと、外枠とモデルで別体系のライセンスが敷かれている。

**Attachment B** に記載された実行基盤は完全に自由度が高い。LiteParse本体はApache-2.0、ONNX RuntimeはMIT、ブラウザ向け `tract` はApache-2.0またはMITとなっている。

対照的に `OCRia-nano-1` の重みファイルは独自の修正版 **Open RAIL-M** ライセンスを採用しており、真の商用制限は **Attachment A Section 2** に明記されている。前年度総売上200万ドル超、累計エクイティ・デット調達額200万ドル超の組織は研究用途を除き無償商用利用できない。さらに企業規模に関わらず、LlamaParseと競合する文書解析サービスでの利用も明示的に禁じられている。

個人の知識ベース構築や小規模スタートアップの社内RAG用途なら通常は免除枠に入るが、社内大量バッチ処理が競合サービス条項へ触れるかといった境界解釈は文書上やや曖昧であり、本格導入時は公式窓口か法務へ事前確認するのが安全だ。

---

## 5. GPU節約のための段階的ルーティング設計

統計グラフ、難解な数式、乱雑な手書き伝票まで8.1Mモデル単独で処理しようとしても限界がある。CPUノード側で `LiteParse` と `ocria-nano` を一次フィルタに据え、大多数を占める印刷テキストと標準的な表だけを高効率でMarkdown化した上で、グラフ比率の高いページだけ4B以上のVLMやクラウドAPIへ振り分ける二段構成が現実的だ。

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/ocria-nano-1-cpu-8m-ocr-liteparse-benchmark-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

