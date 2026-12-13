---
title: "context-mode：token 節約を再現可能な工学にした、99.4% が hook で、隠さなかった 77.2% が証"
description: "context-mode はローカルなプラグインで、コーディングエージェントのツール出力をコンテキスト窓の外へ押しやり、SQLite FTS5 へ入れて必要な分だけ戻す。700 行の README と bench 定義・セキュリティ章を読み、リポジトリと npm を curl した。節約は本物だが、license は ELv2 の source-available で OSI のオープンソースではなく、Gateway は別の有料サービス。まずこの二線を整理したい。"
author: "FreeAI Hub 運営チーム"
category: "架构剖析"
pubDate: 2026-12-13
tags:
  - "context-mode"
  - "MCP"
  - "SQLite FTS5"
  - "coding agent"
  - "context window"
  - "ELv2"
featured: true
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/context-mode-agent-context-savings-sandbox-sqlite-license-gateway-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


<img src="https://img.freeaidog.com/images/blog/context-mode-architecture.webp" alt="context-mode の機構と境界" />

コーディングエージェントが大きなファイルを読む、コマンドを一本走らせる、だけで、数百 KB の出力がそのままコンテキスト窓に流れ込む。これは token で金を払う代価だ。この手の詰まらない動きを、context-mode は途中で刈り取る。ツールは走るが、全出力は自分のマシン上の SQLite インデックスへ入り、エージェントは頼んだ一部分だけを受け取る。

星 38078。npm 112 万ダウンロード。作成は 2026-02-23。いずれも README 自身の申告値。リポジトリページと npm registry を curl した。最新 2.2.17、最終 publish は昨日。水増しの星ではない、実人が毎日使っている。とはいえ毎日使われている＝そのまま目を閉じて導入していいのか。

先に二線を引く。この稿を「ただ取り教程」に読みたくないからだ。一つ、license は ELv2。README 自身が source-available と名乗る。ソースは GitHub に開いているが、OSI いう標準のオープンソースではない。二つ、プラグインが無料でローカルなのは一つの事実、その隣に Context Mode Gateway が別にある。アカウントも購読も独立した、hosted サービスだ。この二つは混ぜるな、下で分けて話す。

## どう出力を刈り取るか

プロンプトに一文「大きなファイルは読むな」と囁いていると思うか？柔すぎる。やることは硬い。PreToolUse hook が、ツールが本当に走る前に呼び出しを止める。README の how it works が連鎖を細かく書いてある。

導入時、各エージェント自身のインストールコマンドが MCP server と hook、いくつかの skill をその設定フォルダへ入れる。Claude Code は二行：

```sh
claude plugin marketplace add mksglu/context-mode
claude plugin install context-mode@context-mode
```

ツールの呼び出しごとに、PreToolUse hook が決まった順序で一通り見る。ユーザー自身の deny list。WebFetch、curl、wget。インラインの HTTP、build コマンド。OUTPUT_CAP、あの 16384 バイトを超える全ファイルの Read。それと cat、tail のように単一ファイルを丸ごと吐く shell。当たれば hook は呼び出しを止め、代わりに使うべき ctx 始まりの呼び出しを名指しで返す。たとえば ctx_execute。

止められた仕事は MCP server がローカルな sandbox で走らせる。全出力は SQLite の FTS5 インデックスへ入る。エージェントは後で ctx_search を使い必要な分を拾う。ただ出力がコンテキストへ入らなかったなら、エージェントはどうやって自分が何を落としたと分かるのか。圧縮の後、返るのは巨大な transcript ではなく、最大 2048 バイトの状態ブロックだ。一式で九つのツール。実際に働くのは ctx_execute、ctx_batch、ctx_index、ctx_search、ctx_resume、この五つは毎日触る。残り四つは運用寄り——ctx_stats、ctx_doctor、ctx_upgrade、ctx_purge、うち ctx_doctor は入れたら一度回すだけでいい。

動かし方はこう。普段どおりエージェントに大きなファイルを読ませる。途中で hook に押し戻され、ctx_execute に切り替える。コードは sandbox で走りきり、印字された分だけがコンテキストへ入る。入れ終えると `context-mode doctor` が項目ごとに PASS か修正コマンドを出す。入れ終えれば本当にネットへ触れないのか。この物言いには割引が必要で、次の節で述べる。前提は Node 24.15.0 以上。Windows では Git for Windows も要る——shell ツールは Git Bash を通り、doctor がそれを確認する。

## 数字は自己申告、そして見苦しいのを隠さなかった

このプロジェクトを本当に立たせているのは、あらゆる看板の数字へ測定口径を定めた点だ。「99% 浮いた」を投げて済ませない。

規則は書いてある。raw 出力が 10KB 以上の行だけを数える。各行 5 回の中央値。ctx_bytes を raw_bytes に対して測る。1KB は 1024 バイト。36 の該当行を六分類し、中央値で出力バイトの 99.4% をコンテキスト外へ置いた。bench は 2.0.0-next.23、macOS arm64、2026-11-01 で走らせ、自分で再計算できる結果ファイルのリンクも付けている。

六類で Sandbox 99.5%。Hook redirect 99.8%。Session total 98.8%。だが一類が目につく——Retrieval、つまり ctx_search の取り戻し、わずか 77.2%。なぜこの弱点をあえて並べるのか。理由は本人が出す。検索の返信は当たり原文を携えるので、99% までは省けない。

この 77.2% こそ、五つの 98 点台より信用させる。回した人間は知っている。「全指標 99%」を語り始めた途端、だいたい水が混じる。ある一類の短所をそのまま表に載せるのは、工学の誠実さの形だ。

本物の端末写真もある。ctx_stats は 82.5% kept out を出す。これは全期間と本セッションの口径で、「≥10KB 行の中央値」の 99.4% とは別物だ。前者は小さい出力も全部入れる。こういう口径差を、自分の評定へそのまま写せるか。

## セキュリティ章がいちばん効く、だが Gateway は別の話

プラグインは zero telemetry、入れたらオフラインで動く、と言う。自分は信じる。なぜなら「何回ネットへ出すか」を表にし、一本ずつソースファイルを貼っている。四類ある。agent に ctx_index で URL を取らせる時の取得一回。doctor を走らせる時に npm の dist-tags を一度読み、git ls-remote を落し穴に使う。upgrade 時の npm i -g、あるいは不具合報告時の gh issue create。残り一類はあなた自身のインストールコマンド。

さらに効くのが D-PRIVACY-NET-1 の守りテスト。ソース内の HTTP client、socket、DNS 照会、git の通信、gh と npm の spawn を舐める。誰か通信点を一つ足せば、テストがそれを吊るす。あの表を真のまま保つためだ。たかがそれだけ。だがどれだけの道具がここまで細かにやるか。

あの URL 取得は SSRF 防止もしている。README は private と link-local を弾き、ホスト名が解いた各住所を先に確かめ、確かめた住所へ繋ぎ、redirect のたびに再検査する、と書く。ctx_purge は session、source、project 単位でインデックスデータを消せる。ローカルと hosted、この線は引き分けられるか。引き分けられればそれでいい。

だが Gateway は完全に別の筋で、上に混ぜるな。独立した hosted サービスで、アカウントと購読が別にある。プラグインは tool output だけ、自分のマシンだけ、それで完結する。Gateway は対話全体、全リクエスト、session も agent も跨いで扱い、機能は 11。決め手の一文が docs にある——Gateway を点けると、自分のリクエストはそのサーバーを通る、と。プラグイン分のデータはローカルに残るが、流量の道は変わる。あの「いくら浮いた」画面の数字は作者自身のアカウント 30 日のもので、一人のusageとして読め。

## 入れるべきか、態度を置く

まず自分がどの筋にいるか分ける。一つ目のプロジェクト、一台のマシン、コマンドごとに文脈を張り詰めるのが嫌だ——それなら plugin。ローカル、無料、zero telemetry、入れ終えればオフライン。`context-mode doctor` が自ら点検し、ctx_stats が本当にどれだけ押しやったか出す。ここは虚空が見つからない。

跨ぎセッション、複数マシン、チームの請求を狙うなら、それは Gateway。購読で、リクエストはそちらのサーバーへ通る。絶対な秘密が要るなら点けるな、点けるなら先にこの境界を呑んでからにしろ。

license もある。ELv2 は source-available。README は個人も企業も無料だとも言う。だがそれは MIT の勝手に改て勝手に商用、とは別物だ。本当に fork し、二開し、自社製品へ組み込むつもりなら、まずあの license を読む。「オープンソース」の四字で思い込むな。

自分で握る線が一本ある。それは節約したのをコンテキストのバイトと token の金で、エージェントを賢くはしていない。節約は本物。代価は？ツール出力は外へ押やられ、モデルは自分で ctx_search した一部分だけ見え、残りは見えぬ。圧縮したものは、再次 ctx_search しない限り覚えていない。「十個のファイルを読み、コマンドを走らせ、結果が窓へ積もってモデルを溺らす」——この手の仕事では頼りになる。モデルに全量を見せた上で判断させる仕事では、取り戻しで足りるか、自分で考えろ。

本当に動かすなら、これを順に確認する。まずローカル plugin だけ入れ、実際の仕事を少し回し、ctx_stats の kept-out がいくらか、見るべき分が戻り損ねていないかを見る。Gateway の購読を急ぐな。長く頼るつもりなら、README が貼った bench ファイルへ行き、その口径で 77.2% の一類を自分で数え直す。ELv2 の商用条項は、LICENSE を一読してからコードに触るか決める。これら四つ、README が二つ答え、残りはあなたの仕事とマシン次第だ。あなたのあのエージェントのコンテキストは、本当にこの出力で張り詰めたことがあるか。

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/context-mode-agent-context-savings-sandbox-sqlite-license-gateway-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

