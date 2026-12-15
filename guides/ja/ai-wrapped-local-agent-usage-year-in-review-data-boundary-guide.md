---
title: "ai-wrapped：一年分のAI利用履歴をローカルエージェントでカード化 —— 「ローカル読み取り専用」は本物、ただし出力のひと手間でデータは外へ出る"
description: "Z40 の 2026 年振り返りは、手元のマシンに残った Claude Code・Cursor・Codex・Gemini CLI のログを走査し、ローカルエージェントに集計させてカード群を生成する。125 行の skill.md を読み、14,229 行の平文 run.js を取得し、作者自身の境界宣言も当たった。どこまで本当に秘匿されているのか、どの一手間でクラウドに触れるのか、分解して書く。"
author: "運営チーム"
category: "架构剖析"
pubDate: 2026-12-15
tags:
  - "AI usage stats"
  - "MCP"
  - "local-first"
  - "coding agent"
  - "data boundary"
  - "Z40"
featured: true
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/ai-wrapped-local-agent-usage-year-in-review-data-boundary-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


<img src="https://img.freeaidog.com/images/blog/ai-wrapped-architecture.webp" alt="ai-wrapped のデータフローとローカル読み取り専用の境界" />

年末らしい道具で、ai-wrapped というのがある。マシン上のありとあらゆる AI ツールが残したローカルログをかき集める。Claude Code、Cursor、Codex、Antigravity、Gemini CLI、Ollama、LM Studio、すべて対象だ。それを「この一年、AI とどう付き合ったか」のカード群に仕立てる。ログイン不要、ブラウザで描画。

正体はなにか。率直に言えば、GitHub から clone できるオープンソースではない。リポジトリ検索をかけたが、z40 ai-wrapped でも z40 wrapped でも該当なし。形はこうだ —— hosted のページ `ai-wrapped.z40.io` が一つ、それに curl で直接落として走らせられる CLI スクリプト `cli/run.js` が一枚。

走らせ方は二通り。片方は MCP server として積んでエージェントに任せる。

```bash
claude mcp add z40-ai-wrapped -- sh -c 'f=$(mktemp) && curl -fsSL https://ai-wrapped.z40.io/cli/run.js -o "$f" && exec node "$f" --mcp'
```

グローバル設定を触りたくなければ CLI 経路。

```bash
curl -fsSL https://ai-wrapped.z40.io/cli/run.js | node - --open
```

その run.js を curl した。566 KB、14,229 行。冒頭は `'use strict'`、続いて Self-contained, unobfuscated, zero-install runner の一文。圧縮も難読化もされていない。ここは評価していい。blind に node へ pipe させるのではなく、落として監査し、問題ないと確かめてから走らせる余地を渡している。skill.md にも audit-first、MCP 導入は厳密に任意、`claude mcp remove` でいつでも外せると明記。こっそり通信する玩具より誠実だ。

## カード出力のひと手間でデータは外へ

分解すべきは、その local-first・read-only・ローカル読み取り専用が、どこまで実現されているのかという点だ。

まず守れている部分。skill.md 冒頭の鉄則は具体的だ。`.env`、`auth.json`、`oauth_creds.json`、およびあらゆる credential・secret ファイルを読むことを決してしない。生のチャット prompt を収集・保存・アップロードすることもしない。この点は信じられる。

読み取り側が出るのは集計値のみ。トークン量、タイムスタンプ、モデルファミリー、それに `package.json` と `pyproject.toml` の依存名。ページ側も、コピーとトレンド基準のために匿名集計指標だけを提出すると書いている。請求 csv はブラウザ内でのみ解析。V2EX の作者自身の投稿も同じ境界を繰り返す。ゆえに「鍵を盗まず、会話原文を動かさない」という結論は立つ。

ただしマシン上の読み取り専用は、何も外へ出ない、を意味しない。あのカードを見る最後の一歩で、描画が匿名集計 payload を hosted ページへ渡す。作者は率直だ —— web でカードを生成するときだけ、個人情報を含まない匿名集計を、コピーとトレンド基準のために送ると。注目すべきは「トレンド基準」の四字。全站の利用量と並べて順位を出す以上、あなたの匿名統計はサーバー側に入り、他人分と合流する。これをデータが外へ出たと呼ばないわけにはいくまい。

もう一つ、よく見るべき設計がある。skill.md は Anti-Cloning を一本立てている。エージェントにカードを描かせず、HTML/SVG も生成させず、必ず公式ページへ handoff して描画させる。表向きは偽造防止、各家のエージェントが粗い絵を描くことの防止だ。だが同時に一つのことも溶接して封じている —— この年振り返りを純ローカルでは作れない、あの四枚の絵を出したければ z40 のドメインに戻るしかない。偽造防止は本物、描画とトラフィックを自社ページに縛るのも本物。後者までは俺も洗ってやらない。

## エンジニアリングは本気で、面白い再帰もある

境界は措いて、走査は本当に幅広い。skill.md と突き合わせると、触れるログ源は Claude Code、Codex、OpenCode、Antigravity、Cursor Local、Gemini CLI、AI Studio、Pi。加えて Hermes の state.db、OpenClaw の sessions jsonl、GitHub Copilot CLI の session-store.db。

ログだけではない。ローカルの `.git` の commit author と trailer を読み、Devin、Codex Cloud、Jules、Cursor Background のようなクラウド系エージェントの痕跡を識別し、git のブランチ接頭辞も走査する。手が届く範囲を広げたいなら `gh search prs` も使える —— ただしこれは匿名のカウントのみ保存で、repo 名・PR タイトル・diff は一切残さないと強調している。この秘匿のさじ加減は、「ローカル統計」を名乗る大半より上等だ。

走査後、既定で `~/z40-ai-wrapped/` に四つのファイルを落とす。完全に開き直せるリンク。匿名 JSON。Obsidian に放り込める Markdown 年報。そして 0600 権限の private recovery ファイル、reportId と同期コードを持つ。マルチデバイス・跨年の累積はこれら頼み。

いちばん面白いのは作者の自白だ。11 月末以来このツール自体を Gemini で書き続けて大量のトークンを焼き、自分の年報を走らせたとき、Gemini が 42%、Antigravity が 39% で首位に躍り出たという。年間の利用量を測るために、うっかり再帰的な自画自賛をやってのけた格好だ。さらに年 137 回の深夜、最遅 04:59、41 日 `/clear` しなかったウィンドウも掘り当てた。この自爆は公式セールスポイントよりずっと信用できるし、走査が実利用の奥まで届いている証でもある。

## 走らせるか否か —— 正直な帳簿

まず位置を見極める。これは z40 の hosted 製品で、fork して自前運用できるオープンソースではない。使うというは「ローカル読み取り・匿名集計のみアップロード」の便利と引き換えに、そのドメインで描画することだ。会員制度も持つ。skill.md はエージェントに free・Pro・Max・従量 API を推定させる。つまり年振り返りはユーザーの道具であると同時に、z40 の製品ラインへの導線でもある。この二つを前に、これを中立統計と呼べるだろうか。

帳簿を並べる。チャット原文を含まない匿名の利用数値をクラウドの描画サービスに渡せるなら、秘匿は同業より細かく、スクリプトは落として監査でき、年末の棚卸し一回は元が取れる。データを一ミリも外へ出したくないなら？ カード出力時のアップロードだけで致命的 —— 純ローカル描画を探すべきで、ただしあのカードとトレンド基準は諦めることになる。

もう一つ、俺からのはらいらかしがある。skill.md、サイト、run.js を curl し、14,229 行の平文・GitHub にリポジトリなし・作者の境界宣言までは確かめた。だがあの run.js を実際に走らせてはいない。自分の年報も作っていない。一万四千行を行単位で読み終えてもいない。秘匿ロジックは鉄則からの転記で、コードを検証して出した結論ではない。ここは切り分けてほしい。

走らせるなら順序が大事。blind に pipe せず、まずスクリプトを落とし、どのパスを読みどこへ送るかを一瞥、監査してから走らせる。

```bash
curl -fsSL https://ai-wrapped.z40.io/cli/run.js -o /tmp/z40.js
node /tmp/z40.js --open
```

突き詰めれば、これは散らばった複数ツールの AI の足跡 —— 普段誰も振り返らない —— を、共有できるカード一枚にまとめる道具だ。その便利を、匿名統計のクラウド送りへ値するかは、あなたが量るしかない。スクリプトを開いて audit してから走らせる余地を渡すのは、黙って接続する玩具よりマシだ。だが評価はその一点まで、滅多に持ち上げるな。あの一万四千行が結局きれいかどうかは、落として一瞥し、作者の read-only を鵜呑みにするな。監査して、それでもあの四枚が欲しければ、データを外へ一往復させる。気が進まなければ使わない。走らせるか、外へ一往復させるか —— それはあなたの判断で、俺は代わりに決めない。

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/ai-wrapped-local-agent-usage-year-in-review-data-boundary-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

