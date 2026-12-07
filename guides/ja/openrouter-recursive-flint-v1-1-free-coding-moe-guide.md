---
title: 'OpenRouter 無料コーディング MoE 実査：recursive/flint-v1.1:free の仕様とクライアント接続'
description: '2026-12-03 に OpenRouter へ登場した recursive/flint-v1.1:free は、総パラメータ 39.8B・活性約 2.5B の Apache 2.0 モデルを 262,144 コンテキストかつ BF16 原精度で提供します。endpoints API の生 JSON からツール呼び出し対応、暗黙キャッシュ無効の代償、Cherry Studio と Cline の設定を整理します。'
pubDate: 2026-12-07
category: 'guide'
tags:
  - 'OpenRouter'
  - '無料API'
  - 'MoE'
  - 'Cline'
  - 'CherryStudio'
author: '小可'
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/openrouter-recursive-flint-v1-1-free-coding-moe-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


2026-12-03 午前、OpenRouter に無料コーディング枠が 2 つ追加されました。`recursive/flint-v1.1:free` とリダイレクト用エイリアス `~recursive/flint-latest:free` です。

本日 `/api/v1/models` と `endpoints` API を取得して確認しました。個人キーで負荷テストは回していません。API 側の `latency_last_30m` と `throughput_last_30m` も現時点では `null` です。以下の仕様数値はすべてリアルタイム JSON に基づいています。

無料プールで `bf16` 原精度が提供されるのは珍しい部類です。多くの無料エンドポイントは 4-bit へ落とされています。その代わり `supports_implicit_caching` は `false` です。Cline で何十ターンも長い対話を回すと、後半で詰まりやすくなります。

---

## 1. まず endpoints JSON の 4 項目を見る

`Flint 1.1` は Recursive による Apache 2.0 ライセンスのオープンウェイト MoE で、総パラメータ 39.8B、推論時の活性パラメータは約 2.5B です。1 ステップあたり 2.5B しか動かさないため推論コスト自体が低く、無料枠で `bf16` を出せる計算もそこにあると考えられます。

`openrouter.ai/api/v1/models/recursive/flint-v1.1:free/endpoints` のレスポンスで押さえるべき項目は 4 つです：

- コンテキストと出力上限：`context_length` は 262,144、`max_completion_tokens` は 235,929 です。中規模リポジトリのツリーとスタックトレースを丸ごと入れられます。
- ツール呼び出し：`supports_tool_choice` 配下の `none`、`auto`、`required`、`function` がすべて `true` です。`supported_parameters` も `tools`、`response_format`、`reasoning` を網羅しています。
- 精度とモデレーション：提供元は `Recursive`、タグは `recursive/bf16`、`is_moderated` は `false`、直近 1 日の稼働率 `uptime_last_1d` は 100 です。
- 暗黙キャッシュ：`supports_implicit_caching` が `false` です。プレフィックス KV Cache の自動再利用は効きません。これで長期戦に耐えられるかと言えば、コンテキストが膨らむほどコストが効いてきます。

ネット上で見かける `SWE-bench` や `Terminal-Bench` の高スコアについてはローカルで再検証していません。ここでは API フィールドのみを事実として扱い、第三者ベンチマークの裏付けはしません。

---

## 2. レート制限とキャッシュ無効が重なるコスト

クライアントに繋ぐ前にレート制限を確認しておきます。OpenRouter の `:free` モデルには固定制限があり、毎分 20 リクエスト、残高 10 ドル未満のアカウントは 1 日 50 リクエストまで、10 ドル以上チャージ済みで 1 日 1,000 リクエストに緩和されます。

厄介なのはこの制限とキャッシュ無効が重なる点です。

Cline や OpenCode で数行修正するだけでも、ファイル読み込み・テスト実行・ログ確認で 1 タスク 7〜8 往復はすぐ消費します。未課金アカウントでは小規模タスクを 6〜7 件回しただけで 1 日 50 回の枠が尽きます。さらに暗黙キャッシュが無効なため、毎ターン 2,000 トークンのログを追加するたびに先頭 10 万トークンの prefill が毎回やり直しになります。料金はゼロでも、混雑時間帯のキュー待ちは避けられません。この待ち時間を許容できるかどうかが分かれ目です。

単発スクリプト生成やエラーログ解析、あるいは有料メイン回線が 429 で落ちたときの予備回線としては扱いやすい枠です。1 日中 IDE の主力として使うには日次 50 回では足りません。

---

## 3. Cherry Studio と Cline への設定例

OpenAI 互換プロトコルそのままなので、ローカルにプロキシを立てる必要はありません。`base_url` とモデル ID を入力するだけで接続できます。

Cherry Studio や Cline のカスタム OpenAI 互換設定例は次の通りです：

```json
{
  "provider": "openai-compatible",
  "base_url": "https://openrouter.ai/api/v1",
  "api_key": "sk-or-v1-あなたのOpenRouterキー",
  "model": "recursive/flint-v1.1:free",
  "fallback_model": "~recursive/flint-latest:free",
  "max_tokens": 8192
}
```

フォールバックも入れておきました。クライアントが代替モデル指定に対応しているなら、`~recursive/flint-latest:free` をフォールバック側に置くと便利です。`recursive/flint-v1.1:free` は 2026-12-02 版を固定するため挙動が安定し、`~recursive/flint-latest:free` は新版公開時に自動で切り替わります。

エディタへ設定する前に `curl` で疎通だけ確かめるなら 1 コマンドで済みます：

```bash
curl -sS https://openrouter.ai/api/v1/chat/completions \
  -H "Authorization: Bearer $OPENROUTER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "recursive/flint-v1.1:free",
    "messages": [{"role": "user", "content": "Output only HTTP 200 OK."}],
    "max_tokens": 32
  }'
```

なお `max_tokens` は空欄にしない方が安全です。最大 23.6 万トークンまで出力できる仕様のため、プロンプト次第で長い推論ループに入ると 1 リクエストでタイムアウト枠を使い切ります。クライアント側で 8192〜16384 に固定しておくと事故を防げます。

---

## 4. このエンドポイントは予備回線向き

OpenRouter 無料枠の他の 1M コンテキスト非公開ルートと比べると、Apache 2.0 の公開ウェイト、4-bit 劣化なしの `bf16`、4 状態すべて揃った `tool_choice` が強みです。

欠点も明確です。未チャージ 50 RPD では連続エージェント実行に足りず、暗黙キャッシュ無効で長文入力時の初回トークンが遅くなりやすく、`input_modalities` は `text` のみなのでエラー画面のスクリーンショットは渡せません。高並列に耐えられるかについては、公式の `latency_last_30m` が `null` のままなのでデータ不足として判断を保留します。

`recursive/flint-v1.1:free` は予備ルーティング表に入れておき、メイン回線が 429 を返したときに単一ファイル実装やログ確認へ切り替える運用が最も現実的です。終日のマルチファイル改修に使うなら、まず手元で初回トークン遅延を測ってからにしてください。

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/openrouter-recursive-flint-v1-1-free-coding-moe-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

