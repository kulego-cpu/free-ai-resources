---
title: "Antigravity新規約の3つのレッドライン：Magpie連携403凍結の検証と完全オフラインKeychain切替ツールAgySwitch実測"
description: "MagpieやOAuthプロキシ経由でHTTP 403停止を受けた原因をAntigravity最新利用規約から精査。許可されたACP・Headless運用と、完全ゼロ通信のSwift製Keychain切替ツールAgySwitch v0.2.6を検証。"
pubDate: 2026-12-01
author: "FreeAI Dog 編集部"
category: "実践応用"
tags: ["Antigravity", "Claude Code", "ACP", "Keychain", "AgySwitch", "凍結対策", "macOS", "ワークフロー"]
featured: true
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/antigravity-terms-acp-headless-agyswitch-keychain-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


# Antigravity新規約の3つのレッドライン：Magpie連携403凍結の検証と完全オフラインKeychain切替ツールAgySwitch実測

昨日の昼食後、作業に戻った瞬間だった。

ターミナルに赤いエラー行が走り、対話セッションが途中で強制終了した。

```text
unexpected status 403 Forbidden: Forbidden: Antigravity [local agy CLI]:
"type":"permission_error","message":"agy bridge: Google has disabled this account's access to Antigravity for violating the Terms of Service"
```

429 レート制限ではない。

即時の `403 permission_error` だ。Antigravity の利用権限そのものが停止された。

昨日の V2EX スレッド `#1260911` でも同様の報告が上がっていた。Magpie 経由で Claude Code から 1 つ質問を投げただけで、昼休み明けに同じ 403 通知が返ってきたという。

作業中断以上に開発者を震え上がらせたのは「Antigravity の停止と同時に、同一アカウントの Gmail や Google Drive まで一括BANされるのでは」という噂だった。

昨日の午後、私は危うく十数ヶ月分の重要メールを丸ごとローカルへ退避させるところだった。

そして本日の正午、Google は `antigravity.google/terms` の公式利用規約を更新した。明文で 3 つの禁止行為と 4 つの許可ルートが定義されたことで、なぜプロキシラッパーが即死し、標準クライアント運用が無傷なのかが一目で分かるようになった。

---

## 1. 改定規約の原文精査：3つの禁止線と4つの許可ルート

昼休みに公式規約ページを開き、改定箇所を一語ずつ確認した。明示的に Prohibited と定義された行為は 3 種類ある：

```text
Prohibited Actions [antigravity.google/terms]:
a. using credentials [such as OAuth tokens] outside the official Antigravity runtime
b. modifying or bypassing the runtime, or repurposing the harness as a raw model proxy
c. sharing, pooling, or reselling individual entitlements across multiple users
```

第 1 は、**OAuth 認証情報の外部抽出利用**。トークンを抜き出してサードパーティ製中継ツールへ流す行為は規約違反となる。

第 2 は、**ランタイム改変および生モデルプロキシ化**。公式ハーネスを分解し、外部エージェントループ用の汎用 `/v1/chat/completions` ゲートウェイとして転用する手法も明確に禁じられた。

第 3 は、**利用枠の共有プールおよび転売**。個人向け枠を複数人で共有・分配する行為は即時停止の対象となる。

では懸念されていた「Google 本体アカウントへの連鎖凍結」はどう記載されたか？罰則項目に明確な一文が置かれた：

```text
Violations may result in suspension of your Antigravity access with an appeal path for re-enablement.
This will have no impact on your broader Google account.
```

違反時は Antigravity 権限のみが停止され、異議申し立てルートが用意される。Gmail や Drive など本体の Google サービスには影響しないことが明言された。

続いてその直後に、正当な技術連携を認めるホワイトリストが続く：

```text
Permitted Usage [antigravity.google/terms]:
running the unmodified Antigravity harness through its supported interfaces --
wrapping with a third-party UI via ACP, calling as a tool or subagent, headless CLI, or official extensions.
```

許可された連携手法は 4 通りある。最も実用的のは未改変の `agy` を土台に ACP 経由でサードパーティ UI を被せる構成であり、T3 Code や paseo などのフロントエンド連携は正式に容認されている。別のオーケストレーターから公式サポート API 経由でサブエージェントとして呼び出す運用も問題ない。自宅の Mac mini へ SSH 接続して `agy` をヘッドレス CLI モードで走らせる用法も明示的に許可された。カスタムエージェント、MCP、Skills、Rules、Hooks といった公式拡張機構もすべて安全圏に含まれる。

なぜ Magpie のようなプロキシ橋渡しが 403 を踏み、純正 `agy acp` が問題ないのか？境界線は未改変の公式ランタイムを経由しているか否かにある。

---

## 2. OAuthプロキシなしで Pro アカウントを安全に切り替えるには

規約の境界線が引かれた一方で、現場の日常的な課題も浮き彫りになった。

集中的に開発を進めると、Google AI Pro 1 アカウントの 5 時間枠や週間上限はあっという間に枯渇する。かといって Ultra プランへのアップグレードは負担が重いため、セール時に 2〜3 個の Pro アカウントを用意して使い回す開発者は多い。

だが上限に達するたび `/logout` を叩いてブラウザ OAuth 認証をやり直すのは極めて煩雑だ。ローカル OAuth プロキシが禁止された今、安全な切替手段は残されているのか？

本日 V2EX `#1261215` のコメント欄で、macOS ネイティブのメニューバー常駐アプリ `AgySwitch` が注目を集めた。

興味深いのは、作者が数日前に残枠表示用の通信機能を丸ごと削除していた点だ。内部 API への問い合わせが規約抵触の恐れがあると知るや、ネット接続コードを全廃したという。現行 `v0.2.6` は約 2.5MB の純粋な Swift / SwiftUI 製アプリであり、外部ライブラリ依存ゼロ、ネットワーク通信ゼロを貫いている。

<img src="https://img.freeaidog.com/images/blog/agyswitch-menu-overview.webp" alt="AgySwitch macOSメニューバー切替と3クライアント再読込画面" />

OS のキーチェーンへアクセスするアプリを検証なしで導入するわけにはいかない。まずリポジトリを取得して 3 つの安全境界を確認した。

### 1. キーチェーン直書きスナップショットと平文非保存

macOS 版 `agy` はログインキーチェーン内の `gemini / antigravity` エントリに `go-keyring-base64:` プレフィックス付きで資格情報を保持する。

AgySwitch はトークンの平文をディスク上の JSON に書き出さない。各アカウントの暗号化スナップショットはログインキーチェーン専用の隔離領域へ保存される。ローカルの `registry.json` にはエイリアス名、表示用メールアドレス、クールダウン時刻のみを格納し、ディレクトリ権限 `0700`、ファイル権限 `0600`、排他ロック `flock` で保護している。

アカウント切替時の書き込みはコマンドライン引数ではなく `/usr/bin/security -i` の標準入力パイプ経由で渡されるため、`ps aux` 等のプロセス一覧から機密文字列が覗き見られるリスクを抑えている。

また切替直前には、裏で `agy` が自動更新していた可能性のある最新トークンを現行スナップショットへ書き戻す。この同期を省くと、数日後に元のアカウントへ戻した際リフレッシュトークンが失効している罠を踏む。

### 2. 旧プロセスの書き戻し競合と Electron 環境変数汚染

私自身も過去に手動でキーチェーンを書き換えて別アカウントへ切り替えたつもりが、30 分後には元のアカウントから枠が消費され続ける怪現象に遭遇したことがある。

原因はプロセス側のメモリキャッシュにあった。

`Antigravity.app` デスクトップ版、T3 Code 配下の `agy acp` バックエンド、ターミナル上の旧 `agy` プロセスは起動時にのみキーチェーンを読み込む。旧プロセスを終了させずに裏でキーチェーンだけ書き換えると、旧プロセス終了時の終了処理で古いトークンがキーチェーンへ上書き戻しされてしまう。

さらにターミナルの親プロセスから GUI アプリを再起動する際、汚染された Electron や Node 環境変数が引き継がれて起動クラッシュを起こす問題も起きやすい。

AgySwitch は切替連動リロードでこの点を丁寧に潰している。親プロセスから引き継いだ Electron / Node 環境変数を剥ぎ取ってから `Antigravity.app` を再起動し、T3 Code のウィンドウを閉じずに `agy acp` バックエンドのみホットリスタートする。旧 CLI プロセス整理後にはキーチェーンを 1 バイト単位で再読み取り検証し、旧プロセスによる書き戻し上書きを即時検知する。

### 3. ローカルログ監視に潜む「スレッド番号 429」誤爆問題

パネル下部の「上限到達時自動切替」は通信を行わず、`~/.gemini/antigravity-cli/log/` 配下の `cli-*.log` と `acp-server-*.log` を読み取り専用で監視する。

履歴を辿るとリアルな開発苦労話が見つかった。glog 形式のログではスレッド ID が偶然 `429` になるケースがあり、初期版は通常のログ行を HTTP 429 レート制限と誤認して意図しないアカウント切替を発生させていたという。現在はスレッド番号と設定項目を除外するフィルタ、30 秒デバウンス、および切替瞬間の旧ログ監視切り離しにより誤爆を防いでいる。

---

## 3. ソース監査から始める macOS 実戦導入

Apple Silicon 搭載 macOS 14.0 以上の環境なら、バイナリをそのまま開く前に手元でコード監査を通してからビルドするのが確実だ。

### ローカル監査とソースからのビルド

Xcode または Swift 5.9 以上のツールチェーンを用意して実行する：

```bash
git clone https://github.com/wanghao-SunSky/AgySwitch.git
cd AgySwitch

# ネットワーク通信コードや外部パッケージ混入の有無を検査
grep -rnE "URLSession|NWConnection|URLRequest|Socket" Sources/
cat Package.swift

# テスト通過を確認しローカルビルドしてインストール
swift test
./scripts/build_app.sh --install
open -a /Applications/AgySwitch.app
```

上記 `grep` を叩くと `Sources/` 配下は空出力となり、通信 API が一切使われていないことが確認できる。`Package.swift` も外部依存ゼロだ。自己ビルドすればブラウザ由来の隔離属性が付与されないため Gatekeeper 警告も出ない。

ビルド環境を用意せず SHA-256 検証付きスクリプトで素早く導入したい場合は公式ワンライナーも使える：

```bash
curl -fsSL https://raw.githubusercontent.com/wanghao-SunSky/AgySwitch/main/scripts/install.sh | bash
```

ブラウザ経由で DMG や ZIP を手動ダウンロードして「破損しているため開けません」と出た場合は隔離属性を解除する：

```bash
xattr -cr /Applications/AgySwitch.app
```

起動するとメニューバー右上に `⇄` アイコンが常駐する。右上の `+` から現アカウントを退避した上で公式 `agy` ブラウザ OAuth ログインを呼び出し、完了後に保存カプセルを押せば登録完了。あとは開発中に上限へ当たったら `⌘↩` を押すだけで次の待機アカウントへ切り替わる。

---

## 4. 見落としてはならない 4 つの現実的境界

規約と切替手順が整ったからといって、どんな使い方でも安全になるわけではない。実検証を通じて 4 つの境界線が明確になった。

第 1 に、Apple Silicon 以外の環境は対象外となる。macOS キーチェーン機構と SwiftUI に依存しているため動作条件は macOS 14.0 以上・`arm64` 専用であり、Intel Mac・Windows・Linux では一切動かない。Ubuntu 等では素直に単一アカウントでコンテキスト圧縮を徹底する方が現実的だ。

第 2 に、自動ログ監視は `agy` の出力仕様に左右される。将来のアップデートで `QUOTA_EXHAUSTED` の文言やログ出力先が変われば自動切替は止まるため、その場合は手動の `⌘↩` 運用へ切り戻す必要がある。

第 3 に、同一 IP からの複数アカウント切替に明確な安全ラインは存在しない。未改変 `agy` と ACP は許可されたが共有プールは禁止されており、その間の判定基準は Google 側の非公開ルールの中にある。V2EX `#1261201` では 2〜3 個の個人契約を通常ペースで回す程度なら実害は少ないとの声が多かった一方、同一 IP で正体不明の十数アカウントを並列酷使すれば「個人利用」ではなく「組織的運用」と見なされても不思議ではない。切替頻度は控えめに保つべきだ。

最後に最も重要な注意点として、プロキシ経由で一度 403 停止を受けたアカウントは必ず公式ルートで異議申し立てを行い、解除後は二度と非公式プロキシへ接続しないことだ。`#1260911` の体験談でも、復帰後に再発したケースはまず解除されないと報告されている。

ツールは日々の `/logout` 入力を減らすだけの道具に過ぎない。まだ OAuth 抽出型の外部ブリッジを使っているなら今日中に切り離し、規約が認める `agy acp` またはヘッドレス呼び出しへ戻した方が賢明だ。

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/antigravity-terms-acp-headless-agyswitch-keychain-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

