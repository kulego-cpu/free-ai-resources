---
title: "OpenRouter に無料匿名モデル stealth/tinsel-alpha がひっそり登場：1M コンテキストだが癖もいくつかある"
description: "OpenRouter のモデルメタデータを実測取得した。stealth/tinsel-alpha は確かに無料で 1,048,576 コンテキスト・5 モダリティ入力対応だが、reasoning が max 強制、tool_choice で関数名指定不可、暗黙キャッシュ非対応。Claude Code 連携前に仕様を押さえておく。"
pubDate: 2026-12-05
author: "小可 · FreeAI Dog コア開発チーム"
category: "無料枠活用"
tags: ["OpenRouter", "TinselAlpha", "Stealthモデル", "ClaudeCode", "無料API", "クライアント連携"]
featured: true
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/openrouter-stealth-tinsel-alpha-free-1m-coding-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


# OpenRouter に無料匿名モデル stealth/tinsel-alpha がひっそり登場：1M コンテキストだが癖もいくつかある

今日 OpenRouter のモデル一覧 API を叩いていたら、見慣れない無料匿名モデル `stealth/tinsel-alpha` が増えていた。表示名は `Tinsel Alpha` だ。

[OpenRouter モデルページ](https://openrouter.ai/stealth/tinsel-alpha)の説明は控えめで、高頻度のコーディングやツール呼び出し向けの小型モデル、局所的なコード修正や長文からの情報抽出に使うとされている。大きなワークフローでは主力モデルが計画を立て、細かい実作業をこれに振る想定だ。

目を引くのはやはり `0` 円かつ `1,048,576` コンテキストという点だろう。ただ `/api/v1/models/stealth/tinsel-alpha/endpoints` の JSON を丸ごと引いてみると、仕様表の段階で癖が 3 つ埋め込まれている。確認せずに Claude Code や自作エージェントへ繋ぐと途中でエラーが出やすい。

---

## 一、 endpoints メタデータに書かれている制約

OpenRouter 公開 API から取得したライブメタデータの要点は以下の通り：

| API フィールド | 実測値 | 実装上の意味 |
| :--- | :--- | :--- |
| `id` / `provider_name` | `stealth/tinsel-alpha` / `Stealth` | 匿名テスト経路、非オープンウェイト |
| `pricing` | `prompt: 0`, `completion: 0` | 入出力とも完全無料 |
| `context_length` | `1,048,576` | ネイティブ 1M コンテキスト |
| `max_completion_tokens` | `943,718` | 1 回の最大出力は約 900K |
| `architecture.modality` | `text+image+file+audio+video->text` | テキスト・画像・ファイル・音声・動画入力対応 |
| `reasoning.mandatory` | `true` | 思考モード強制、オフ不可 |
| `reasoning.supported_efforts` | `["max"]` | `max` 強度のみ対応 |
| `supports_tool_choice` | `none/auto/required: true`, `function: false` | 自動・必須は可、特定関数の名指し強制は不可 |
| `supports_implicit_caching` | `false` | 暗黙プレフィックスキャッシュ非対応 |
| `endpoints` | `/chat/completions`, `/completions`, `/messages`, `/responses` | OpenAI と Anthropic `/messages` 両対応 |

2026 年 12 月 5 日に `/api/v1/models/stealth/tinsel-alpha/endpoints` を取得した時点では、直近 24 時間稼働率 `100`、`status: 0` で稼働中だった。

1M ウィンドウは本題ではない。本当に引っかかるのは `reasoning.mandatory: true` で、しかも `max` しか選べない点だ。思考を切って高速補完だけに使えるかというと API レベルで無理。契約書から日付を 3 つ抜くだけでも毎回最大強度の推論チェーンを回してから本文を出し始める。

---

## 二、 クライアント連携でエラーが出る理由

仕様上 `tools` と `structured_outputs` に対応しているため標準的な関数呼び出しモデルに見える。だがローカルのオーケストレーターに繋ぐと 2 つの項目で躓きやすい。

まず `supports_tool_choice.function: false`。自作エージェントや古い LangChain ラッパーには `tool_choice: {"type": "function", "function": {"name": "read_file"}}` のように特定関数を名指しで強制する実装がある。しかし `stealth/tinsel-alpha` が受け付けるのは `none`、`auto`、`required` だけだ。関数名を指定するとサーバー側で弾かれる。

回避は単純で、クライアント側は `auto` か `required` に留め、「先にファイルを読んでから編集する」という手順はシステムプロンプト側に書く。

もう 1 つは `supports_implicit_caching: false` だ。`1,048,576` トークンが無料となるとリポジトリ丸ごと突っ込んで 10 ターン回したくなる。しかしプレフィックスキャッシュがないため毎ターン数十万トークンを再計算する。課金は 0 円でも初回トークン待ち時間がターンごとに膨らむ。高頻度編集では関連ファイルとエラーログだけ渡す方が現実的だ。

---

## 三、 ターミナル導通テストと Claude Code 接続

`/api/v1/messages` エンドポイントが開いているため、Cline や Roo Code などの OpenAI 互換プラグインだけでなく Anthropic 互換クライアントもそのまま繋がる。

まず `curl` で `/api/v1/chat/completions` を叩いて導通を確認する。キーは環境変数で渡し、設定ファイルに直書きしない：

```bash
export OPENROUTER_API_KEY="your_openrouter_key"

curl -sS https://openrouter.ai/api/v1/chat/completions \
  -H "Authorization: Bearer $OPENROUTER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "stealth/tinsel-alpha",
    "messages": [
      {"role": "user", "content": "同ディレクトリの config.json を読みキー数を出力する 3 行の Python を書いて"}
    ],
    "max_tokens": 1024,
    "temperature": 0.2
  }'
```

レスポンスの `reasoning` フィールドを見ておきたい。`mandatory: true` のため 3 行のスクリプトでも思考過程が返る。`reasoning` と `content` を分離しないクライアントだとチャット欄に思考文がそのまま流れ、コードブロック抽出が崩れることがある。

Claude Code の補助モデルとして繋ぐなら、Claude Code が末尾に `/v1/messages` を自動付与する仕様に合わせて `ANTHROPIC_BASE_URL` を `https://openrouter.ai/api` に向ける：

```bash
# 現在のターミナルセッションのみ有効
export ANTHROPIC_BASE_URL="https://openrouter.ai/api"
export ANTHROPIC_AUTH_TOKEN="$OPENROUTER_API_KEY"
export ANTHROPIC_API_KEY=""
export ANTHROPIC_MODEL="stealth/tinsel-alpha"

claude -p "package.json の scripts 欄を確認し、ファイルは変更せず整理案だけ出力して"
```

`ANTHROPIC_API_KEY` を空にして `ANTHROPIC_AUTH_TOKEN` に OpenRouter キーを入れるのは、手元に残っている公式 Anthropic キーを優先読込させないためだ。戻すときは新しいシェルを開くか 4 変数を `unset` する。

Cline や Roo Code などの GUI プラグインでは `OpenRouter` を選び、モデル ID に `stealth/tinsel-alpha` を手入力する。コンテキスト上限は最初から 1M にせず `65536` や `131072` で日常の単一ファイル編集から試す方が無難だ。

---

## 四、 マルチモーダル入力と作業分担の現実解

`modality` は `text+image+file+audio+video->text` となっており 5 入力モダリティがすべて開いている。フロントエンドのエラー画面スクショ、PDF 仕様書、画面録画などをそのまま渡してテキスト要約させられる。

とはいえモデル自身の位置づけは小型ワーカーだ。数十ファイルをゼロから設計させれば破綻しやすい。作業を分ける方が噛み合う：

- 推論の強い主力モデルに修正リストとインターフェース制約を作らせる。
- 300 行の既存ファイルを読んでルール通りに 20 行直し単体テストを回すような定型作業を `stealth/tinsel-alpha` に任せる。
- 長い PDF や音声会議ログは先にこれで構造化要点を抜いてから主力モデルへ渡す。

無料の 1M ウィンドウは拾い物だが、全体設計まで背負わせてはいけない。既存ファイル読込、小規模パッチ、テスト実行が本来の持ち場だ。

---

## 五、 匿名 Stealth 経路のコンプライアンス線引き

無料とはいえ匿名テスト枠には明確な条件が付く。

OpenRouter は [stealth/tinsel-alpha モデルページ](https://openrouter.ai/stealth/tinsel-alpha) と Stealth Model Terms において、自社はルーターに過ぎず、背後の匿名提供者が**フィードバック・評価目的で Prompt と Completion を保持する**と明記している。学習には使わないとされているものの、データは匿名事業者側に残る。テスト枠ゆえ SLA もなく突然の制限や終了もあり得る。

守るべき線引きは 3 つ：

- 会社の非公開ソース、本番 DB 接続入りの `.env`、未マスクの顧客ログは絶対に送らない。
- 個人情報を含む音声、動画、スキャン文書を 5 モダリティ入力へ流さない。
- 個人の OSS スクリプト、公開ドキュメント整理、エラー切り分け、またはマスク済みダミーデータでのツール呼び出し検証に限定する。

---

OpenRouter の無料匿名テストモデルを使うとき、マスク済みスクリプトの検証だけに絞っているだろうか、それとも普段のエディタプラグインへそのまま繋いで使っているだろうか？

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/openrouter-stealth-tinsel-alpha-free-1m-coding-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

