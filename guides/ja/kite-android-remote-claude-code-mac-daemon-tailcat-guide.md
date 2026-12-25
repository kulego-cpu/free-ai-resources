---
title: "Claude Code をデスクの Mac に貼りついたまま看守している？ Kite はその会話と承認を Android のスマホに繋ぐ"
description: "Kite は Android アプリと、Mac 上で動く小さな daemon の合わせ技だ。daemon は自分のログイン・プラグイン・設定のまま Claude Code を動かし、スマホは流れ出る会話を見て、ツールの承認に答える。スマホは Claude にログインせず、Tailscale の Tailcat 経由で Mac に戻るから、モバイル回線でもポートを一つも開けない。MIT、49 コミット、作者も明示しているとおり Anthropic ではなく独立のプロジェクト。本稿は、どう繋がるのか、三行の立ち上げ、auto モードが鋭く切れる所、そして作者自身がまだ無いと書いた項目を解きほぐす。"
author: "小可"
category: "实战进阶"
pubDate: 2026-12-25
lang: ja
featured: true
tags: ["claude-code", "android", "tailscale", "remote-dev", "agent", "local-tooling"]
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/kite-android-remote-claude-code-mac-daemon-tailcat-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


# Claude Code をデスクの Mac に貼りついたまま看守している？ Kite はその会話と承認を Android のスマホに繋ぐ

Claude Code は良い。ただ硬い弱点が一つある。

動かしている機械に自分を繋ぎ止めることだ。長いタスクを始めれば、端末に座るか、後で戻って見るか、その二択になる。

Kite はまさにそこを解く。Mac に小さな daemon を走らせ、自分のログインとプラグインと設定のまま Claude Code を駆動する。スマホ側は流れる会話を見て、ツールの承認に答える。スマホは Claude のログインに一切触れない。Tailscale の Tailcat を経て Mac に戻るから、モバイル回線でもポートを一つも開けない。

作者 zhan9san はハッキリ書いている。独立したプロジェクト、MIT、Anthropic の作ではない、と。今ある Claude Code の契約に相乗りし、あの利用範囲の中で動く。抜け穴は突かない。クッキーをリバースする野良手法より、ずっと清潔ではないか。

## どうやって自分の Mac を背面にするのか

両端あるだけだ。

Mac 側は daemon が常駐し、自分の設定とプラグインとログイン態で Claude Code を回す。スマホ側は Android アプリで、daemon の出力を会話として流す。Claude がツールを呼ぶか何か訊くと、スマホに承認カードが一枚出る。

繋がりは Tailcat。Tailscale 一族の本業で、公の IP 不要、ポート転送不要、自動暗号化。作者の「Claude Code は Mac で飛び、スマホが糸を握る」という言い当ては、まさに適ている。

## Mac 側は三行、そのまま写せる

前提は、Mac に Claude Code が入ってログイン済み、Homebrew もあること。スマホは Android 8.0 以降。

Mac 側はこれだけ。

```sh
brew install zhan9san/tap/kite
brew services start kite
kite pair
```

`kite pair` は QR とリンクを出す。スマホで releases から `kite.apk` を取り、開いてそのコードを読み込む。Google Play 服務が無ければ、`kite pair` が印字するリンクを貼る。それから New chat、フォルダを選んで、Claude に働かせ、承認はスマホでタップする。

日々の命令も揃っている。

```sh
kite status      # daemon が今何をしているか
kite logs        # 追従ログ
brew upgrade kite && kite restart   # 更新
```

Mac を何台も持つなら、各台で `kite pair` を走らせ、スマホ上部の機械名をタップして切り替える。

一つの目録に閉じたいか。この設定ファイルで root を決めればよい。

```sh
# ~/Library/Application Support/Kite/config.json
{ "root": "~/code" }
# 設定後
kite restart
```

root を置かねば、スマホは home 下のあらゆる目録で会話を始められる。その輪を絞るか否かは、その機械に何を載せているかで決まる、そうだろう。

## 一番見るべき所：auto モードと遠隔アクセス

README のあの WARNING は一字ずつ読む価値がある。作者はぼかさなかった。

Kite は早期のベータで、実態は Mac への遠隔アクセスを差し出すことだ。ペアリングしたスマホを握る者は、あなたとしてその機械でコマンドを実行できる。質の悪い事に、会話の既定は Claude Code の auto モードで、多くのツール呼び出しは先に訊かずに走る。スマホを失くせば、救済は Mac 側にある。`kite devices` を打ち、その id を `kite devices revoke` で剥がす。

これを束ねて読めば、帳簿は出る。

スマホは承認の入口に過ぎない。だが auto モードゆえ、実際に走る大半は、あなたの手を一度も通らない。スマホから手を離せば、ペア済みの会話は Mac で動き続ける。

だから私の物言いはずばりと行く。Kite を本番鍵やクラウド認証や SSH 秘密鍵を持つ機械に載せるな。root は一つの小目録に釘付けろ。画面ロックを掛けろ、Kite は自前アプリロックを持たず、それ頼みだからだ。これは Kite の欠点ではない。shell を叩けるエージェントに遠隔の通路を一本足す、その固有の代償だ。ポケットのスマホに、この信を置く価値はあるか。

## 作者自身、まだ無い物を並べている

README に Not there yet の節が丸ごとある。

プッシュ通知は無い。Claude が終わったか、あなたを待っているか、押してくれない。アプリを開いて見るしかない。通知を待つ、という筋は今は通らない。スマホからモデルもモードも切れない。アプリ内ロックも無い。もう一つ、席に戻って `claude --resume` を打つと、スマホで始めた会話が現れない事がある。作者は issue 21 に載せている。

この用途で刺るのは、通知の無さだ。リモコンは作った、なのにリモコンが鳴らない。

## では誰が入れるべきか

入れる人。すでに Claude Code に払い、Mac で長いタスクを回し、席を離れつつ次の承認くらいは見ておきたい、という人。スマホをリモコン、Mac を本体、その分業を Kite はくれる。立て方は軽く、三行で済む。

まだ待つ人。Windows か Linux だけの人は無理、今のところ Mac 専用だ。Claude Code の契約が無い人は対象外、無料枠はくれず、あるログインを運ぶだけだ。本番機を晒す人、上の auto の帳を先に引いてからにしろ。

本当に試すなら、この順で動け。

機微な認証を載せぬ Mac を一台先に選ぶ。brew で入れ、`kite pair` を予備機に当て、root を捨て置きの目録に絞り、承認の流れと `kite status`、`kite logs` が通るを確かめてから日常に話す。スマホにはロックを掛け、`kite devices revoke` を憶えて、失くした日にスパッと断てるようにしておけ。

結論めいた事を並べぬまま言えば、Kite は難しい骨には挑んでいない。小さな穴を埋めているだけだ。すでにログイン済みの Claude Code に、スマホまでの一本、ポートも内網も触らない道が無かっただけ。daemon と Tailcat がその道を敷く。命令は公開、及ばぬ所も README に書いた。49 コミットの個人作が、そこまで素直に底を見せる例は少ない。席に縛られ続けてどれだけ経つ、brew 一行、試さずにおれるか。

リポジトリ `github.com/zhan9san/kite`、Tailcat `github.com/tailscale/tailcat`、V2EX 原帖 `v2ex.com/t/1267634`、全て元で確かめられる。

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/kite-android-remote-claude-code-mac-daemon-tailcat-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

