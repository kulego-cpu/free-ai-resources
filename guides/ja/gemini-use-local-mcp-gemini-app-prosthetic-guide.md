---
title: 'gemini-use：額度ただ乗りの外挂かと思った、ソースを読んで誤判と分かった、App に一手足を付ける代物'
description: '今日 11:13 V2EX 投稿、1 star、MIT、main。大厂の額度を逆プロキシで他所へ流す類に見えた。違う。額度は App の外へ一歩も出ない。App にローカルの MCP ランタイムを付けて、働く手足を生やす方だ。自分は README を読み、path-guard.ts の行番号を確認し、curl で star とライセンスを確かめた。以下の --bridge 接続は README のまま写す。ただし稼働サブスクには繋いでいない、build も daemon も走らせていない、Tailscale も触っていない。保証できる事とできない事を一行ずつ線を引いた。'
pubDate: 2026-12-10
category: 'guide'
tags:
  - 'MCP'
  - 'Gemini'
  - 'クライアント接続'
  - 'ソース分解'
  - 'ローカルツール'
author: '小可'
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/gemini-use-local-mcp-gemini-app-prosthetic-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


Gemini のサブスクは暫く続けている。だがコードの作業は全部 Antigravity にやってもらい、App の額度は干したままだ。今日 V2EX の 11:13、投稿が一本あった。作者は realwxg。第一声が刺さった。額度はある、でも使えない、と。Gemini App 内蔵のローカル能力は薄すぎる。ディレクトリを変えると再認証、開発サーバーは支えきれない、git は夢のまた夢。彼の作ったのは gemini-use、App にローカルの MCP ランタイムをぶら下げる代物だ。

最初は誤読した。大厂の額度を逆プロキシで汲み出して他所のクライアントに食わせる、これは腐るほど見た。軽くてアカウント停止、重くて闇ルート。二行読む前にレッテルを貼った。コメント欄で cnnblike という人が、skill にして antigravity に直接つなげられないかと聞く。作者 realwxg 自身が否定した。逆プロキシは無理、agy に App 内の額度を消費させられない、gemini 側に mcp を外へつけるだけ、いつか公式がサブスク共有を開くまでは。ちょっと待て、これは自分の思い込みと別ものだ。額度は盗まれない、App の手に残る。gemini-use は額度を握った側に働かせるだけ。先入観は自分の方だった。

悪いが最初に線を引く。この稿は半分しかやっていない。README を読み、path-guard.ts の行番号を見た、curl で star とライセンスを確認した。自分のサブスクには繋いでいない、npm install も build も test も走らせていない、daemon も上げていない、Tailscale も触っていない。接いで滑らかかを、実測なしに何を語れよう。編みはしない。

## 1. 見方を変えた 2 つの細部

README には 25 個のツール。一覧は読まない、何度も噛んだ二つを摘む。

一つは git_checkpoint。AI が触る前にスナップショットを撮る、ただし stash は通さない。一時的な GIT_INDEX_FILE を作り追跡・未追跡をまとめて入れる。戻しはもっと慎ましい、git clean -fd だけ、わざとあの -x を足さない。この -x はなぜ効くのか。一行の .env を失うのは改動一回よりコード書きには痛い。火傷した者だけがこの線引きを置ける。

もう一つはソースを見せた。今日出て 1 star の道具が口を開けると自分のマシンで shell_exec を走らせファイルを書くと言う。README が立派でも丸呑みはできん。だから src/security/path-guard.ts を開いた。148 行。55 行で fs.realpathSync が実パスを解き、103 行で外へ向くシンボリックリンクに SYMLINK_ESCAPE を投げ、47 行に allowAllPaths の迂回スイッチ。意味は明瞭、手で開かない限り読み書きは毎回 realpath でホワイトリストに溶接される、リンクは飛び出せない。なぜ既成のファイルシステム MCP を使い回さず PathGuard を書くのか。ホワイトリストとロールバックを自分の手に握らせ、汎用実装を信用していないのだろう、これは推測。もう一箇所は深い。リポジトリ側の `.gemini-use.yaml` は defaultProvider のような無害キーだけ認め、allowedRoots、security、providers はすべて無視。見知らぬ repo を clone しても同梱の設定で自己昇格できない。既定で断る方針はコンストラクタに焼き付き、allowAllPaths の初期値は false。他を十分読まないので稀とは言わん、だがこの一行は画面で自分の目を見た。

## 2. 接ぎ方、設定は README のまま

前提は先に、飛ばせばコケる。Node は 22.13.0 以上、内蔵の node:sqlite を使い C++ ビルドを避けたい為だ。git と rg も PATH に要る。ビルド三歩、README のまま：

```bash
npm install && npm run build && npm test
mkdir -p ~/.config/gemini-use
cp config.example.yaml ~/.config/gemini-use/config.yaml
```

macOS と Linux は --bridge を使い、App に /health を探らせて常駐 daemon を再利用させる。README の設定はこれ：

```json
{
  "mcpServers": {
    "gemini-use": {
      "command": "/usr/local/bin/node",
      "args": ["/path/to/gemini-use/dist/index.js", "--bridge"],
      "env": { "GEMINI_USE_DAEMON_URL": "http://localhost:3847/mcp" }
    }
  }
}
```

daemon は既定で 3847。bridge はまず /health を ping し、自分で起こすか既成に相乗りするか決める。コマンドもポートも項目も README の白黒。このまま写せば一発で通る？README は何も約束しない。自分は起していない、ただパスとモード名はソースの GEMINI_USE_DAEMON_URL と噛み合う。

## 3. 弱点と関門、見るか動すか

開封してすぐ走るのはじゃない。関所を囲う。

macOS が関所一。App に起こされた daemon は Seatbelt サンドボックスを継承し、キーチェーンとシステムの TLS 検証がまとめて塞がる。gh や SSH は x509: OSStatus -26276 を吐くか、素直に HTTP 401。回避は自分のターミナルで先に npm run daemon を起こし、--bridge を乗せる事。最初の接続、どこで死ぬと思うか。自分はここだと思う。

Windows は硬い。Desktop 1.24.1 はローカル stdio を通さず、Remote HTTPS と OAuth だけ。Tailscale Funnel で常駐 HTTPS ドメインを取り、admin で MagicDNS と HTTPS を開き、ACL の nodeAttrs に funnel を入れる；ペアリングは既定で閉じ、五分の窓を開け八桁の合鍵を打つ。エディタに一口啜らせるだけの為にトンネル一式を先に建てる、これは得か。作者がこの列を並べるのは苦労好きではなく、Desktop がこの門一つしか無いからだ。

star も確かめたくて api.github.com を curl した。返ってきたのは 403、未認証では枠をくれない。この機械に gh も無い。回り道、リポジトリページの HTML を curl し内蔵 json から掘った、1 star、MIT、既定 main。 もう二つは誰も庇わない。今日出て 1 star、ほぼ誰も走らせていない。コメントは cnnblike の一問と作者の一答だけ。1 star だから誰も検証していないのか。少なくとも今は見つからん。これ以上掘れない、この冷たさを認める。あとは allowAllPaths の非常口。shell_exec の常に許可と一緒に開けば、マシン全体のディレクトリとコマンドをモデルに預ける事になる。自分は開かん。

## 4. 繋ぐか、自分の線

判断。gemini-use は余った Gemini サブスクを、自機でコードを書ける作業場に変える代物だ。額度の中継所ではない。額度が本当に余っていて、MCP とサンドボックスに半日潰せるなら、上の設定を写して繋ぐ価値はある。これを Cursor や Cline に回したい人は、作者自身がその道を塞いだ、諦めろ。Windows はあの Tailscale 列を先に量り、立てられんなら無理にやるな。

繋ぐならホワイトリストは編集するディレクトリだけ、allowAllPaths は触るな、大改の前に git_checkpoint で退路を残せ。あの 25 個が本当に滑らかに走るか、自分にはカードもサブスクもない、保証できん。この一行がこの稿で一番覚えて欲しい境界だ。その余ったサブスク、1 star の為に半日遣うか、潔く主力を Antigravity に置くか。

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/gemini-use-local-mcp-gemini-app-prosthetic-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

