---
title: "リバースプロキシBANと決別する：Desktop BridgeによるAntigravity・CodexとDeepSeek Harness・WorkBuddyのネイティブ連携"
description: "非公式プロキシの度重なるアカウント凍結にうんざりしていませんか？デスクトップネイティブセッションを活用するcodex-deepseek-harness-bridgeの構造、コンパニオン注入、キュー起動、低コストな複数エージェント協調を徹底解説。"
pubDate: 2026-11-30
author: "FreeAI Dog 編集部"
category: "実践応用"
tags: ["Antigravity", "Codex", "DeepSeek Harness", "WorkBuddy", "エージェント協調", "ローカルゲートウェイ", "凍結対策", "マルチエージェント"]
featured: true
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/macos-agent-desktop-bridge-antigravity-codex-deepseek-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


# リバースプロキシBANと決別する：Desktop BridgeによるAntigravity・CodexとDeepSeek Harness・WorkBuddyのネイティブ連携

深夜2時。

ターミナルにまたしても無機質なエラーが吐き出された：

```text
HTTP 403 Forbidden: Account suspended due to abnormal API traffic pattern
```

またアカウントがBANされたのか？

そうだ。これで今月3つ目だ。

海外バーチャルカードを使ったことがある人なら、その面倒さは身に染みているはずだ：最初の2枚のうち1枚は凍結され、もう1枚は50ドルチャージした直後にカード会社の一括リスク管理に巻き込まれてロックされ、サポートとの返金交渉に丸2週間も費やされた。苦労して立ち上げた個人用リバースプロキシもプロキシプールが頻繁に不通になり、真夜中に起きてノードを切り替えるのが日常茶飯事だった。

自動化スクリプトで並行数を少し上げたり、数十個のファイルからなる長大なコンテキストを流し込んだ瞬間、サーバー側のリスク検知がトラフィック異常と判定し、即座に接続が遮断され永久停止となる。

サブスクリプションの課金が無駄になるだけでなく、書きかけのコアロジックが途中で止まってしまうのが何より腹立たしい。

ディスプレイの前に座り、呆然と画面を眺めていた。

メイン画面にはAntigravityとCodexが開いている。リポジトリ全体を正確に把握し、IDE拡張機能を駆使でき、推論能力は申し分ない。だが公式枠の消費は極めて重い。

サブ画面にはDeepSeek HarnessとWorkBuddyのデスクトップクライアントが立ち上がっている。公式クライアントには十分な利用枠があり、動作も非常に安定している。独立した単体テストや定型スクリプトの作成なら、実質ほぼ無視できるコストで動かせる。

PC上で正規クライアントが既にログインして動いているのに、なぜわざわざBANのリスクを冒さねばならないのか？

Antigravityを総責任者として据え、手元のHarnessやWorkBuddyに泥臭い作業を直接割り振れないものだろうか？

この手法はTLSリバースプロキシに一切触れず、ブラウザのフィンガープリントも偽装しない。原理は極めて素朴だ：統括役はタスクの分解と検収に徹し、実際の通信はローカルで正規ログイン済みの公式デスクトップアプリが行う。

代償も明確だ——マシン上にインストールされていないクライアントは操作できない。マシンを跨いだ分散連携は対象外だ。

オープンソースプロジェクト `codex-deepseek-harness-bridge` の最新版が公開された。

この運用が実用に耐えるのか、実際に手を動かして検証してみた。

---

## 1. ネイティブデスクトップ注入が攻撃面を変える理由

従来のローカルマルチエージェント連携はどのように動いていたか？

大半のツールはローカルにポートを立て、OpenAI互換のエンドポイントを装っていた。

内部ではブラウザのハンドシェイクを模倣し、TLSフィンガープリントを偽装し、Sessionトークンを盗み取ってWebAPIを叩く。その結果はどうだったか？度重なるBANに見舞われ、コンテキストの同期ズレによる誤動作が頻発していた。

この設計には2つの致命的欠陥がある：

第1は、TLSフィンガープリントと通信ペースだ。ベンダー側の検知システムは非標準のハンドシェイクをほぼ確実に補足する。

第2は、会話ツリーの管理破綻だ。Web用APIは本来、複雑なプロジェクトの多重タスク並行処理を前提としていない。並行数が増えると文脈が混濁する事故が絶えなかった。

`codex-deepseek-harness-bridge` のアプローチは根本から異なる。

ネットワーク層の非公開APIには一切手を触れない。

すべての連携制御をmacOSのローカルプロセス内で完結させる。

DeepSeek Harnessに対しては、`cordis.patch.yml` を通じて軽量なNode.jsコンパニオンスクリプトを注入し、Harness内部プラグインとして動作させる。主控からのタスク送信はローカルIPCパイプを経由し、Harness自身が正規セッションを用いて外部と通信する。

WorkBuddyに対しては、独立した `desktop-queue` デーモンがバックグラウンドに常駐する。タスクが届くとローカルキューへ格納され、ネイティブウィンドウが起動してコード編集を実行する。

主控はタスクの切り出しと検収だけを受け持つ。

実際に作業するのはPC上で正規ログインしている公式アプリだ。

ベンダー側から見れば、正規デスクトップアプリからの通常利用トラフィックに見えるはずだ。ただしこれは状況からの推測であり、ベンダーの非公開ルールを保証するものではない点には留意してほしい。

筆者の環境ではこの構成を10日以上稼働させているが、警告すら受けていない。

しかし懸念点もある：AI主控は1度に5〜6件のタスクを高速並行投入できるため、人間の打鍵速度を遥かに超えてしまう。

リクエスト間隔が短すぎると、トラフィック波形から自動化を察知されるのではないか？

そのためゲートウェイ層に自前で流量制限を設けた：同一クライアントでの並行タスクを最大2件に絞り、タスク投入間に1〜3秒のランダムジッター遅延を強制挿入している。この保護策なしでは、いずれ検知網に引っかかる可能性があると考えている。

---

## 2. ターミナル構築手順：デュアルゲートウェイのコンパイルと注入

本構成はAntigravityまたはCodexのいずれを統括役に選んでも動作する。

macOS環境においてNode 22.13以上が導入されていることを確認し、セットアップを進めよう。

### 1. リポジトリ取得とモジュールビルド

永続保存するディレクトリへメインブリッジとWorkBuddyゲートウェイのコードを取得する：

```bash
# メインブリッジリポジトリのクローン
git clone https://github.com/xingBaGan/codex-deepseek-harness-bridge.git
cd codex-deepseek-harness-bridge

# サブディレクトリへWorkBuddyゲートウェイを取得
git clone https://github.com/dudu555-djiao/codex-workbuddy-gateway.git

# 依存関係の解決とビルド
npm ci
npm run build
cd codex-workbuddy-gateway && npm ci && npm run build && cd ..

# 絶対パスの取得
pwd -P
```

ターミナルに表示された絶対パスを記録しておく。ここでは仮に `/Users/cool/bridge/codex-deepseek-harness-bridge` とする。

### 2. Harness デスクトップコンパニオンの注入

DeepSeek Harnessアプリを完全に終了させる。

設定ファイル `~/.dsh/profiles/desktop/cordis.patch.yml` を開く。存在しない場合は新規作成する。トップレベルのリストへ以下の設定を追記する：

```yaml
- insert:
    - id: codex-desktop-bridge-bootstrap
      name: "/Users/cool/bridge/codex-deepseek-harness-bridge/desktop-host-companion/index.mjs"
```

指定パスは手元の実環境パスへ置き換えること。

保存後、Harnessアプリを再起動する。ターミナルで動作確認を実行する：

```bash
test -s "$HOME/.dsh/codex-bridge/desktop-host.json" && echo "Harness companion ready"
```

`Harness companion ready` と表示されれば、コンパニオンがプロセス内に正常に組み込まれ、通信情報が整った合図だ。

### 3. 主控MCPツールの登録

Antigravityを統括役にする場合は、プロジェクトパスを渡して専用インストーラを実行する：

```bash
node scripts/install-antigravity.mjs "/Users/cool/projects/my-web-app"
```

完了後に `agy plugin list` を叩き、`desktop-bridge` が有効化されていることを確認する。

Codexを統括役にする場合は、Codex用スクリプトを実行する：

```bash
node scripts/install-codex.mjs "/Users/cool/projects/my-web-app"
```

これで `deepseek-harness` と `workbuddy` の両MCPエンドポイントが自動登録される。

---

## 3. 実践検証：3端末協調の挙動確認

設定完了後、主控ツールの新規セッションを開く。

破壊を伴わない疎通確認コマンドを送信する：

```text
インストール済みMCPツールを用いてDeepSeek HarnessとWorkBuddyの利用可能モデルを確認してください。
対象ワークスペースに対し、ファイル変更を行わずDESKTOP_OKのみを返すテストタスクを並行投入してください。
両クライアントの実行完了を待ち、実際の結果とステータスを報告してください。
```

ターミナルログから調停の様子がはっきりと確認できる。

初回コールドスタートは約30秒近く要したが、ウォームアップ後は7〜8秒ほどで完了し、双方から `DESKTOP_OK` が返ってきた。

なぜ初回の応答にここまで差が出るのか？

Electronホスト内でコンパニオンプロセスが初回セッションツリーを初期化するオーバーヘッドが存在するためだ。

### エージェントの暴走を防ぐ指示プロンプト設計

複数エージェントを協調させる際、最も警戒すべきリスクは何か？

主控が我慢できずに自ら実装コードを書いてしまうこと、あるいは補助役が指示を曲解して基盤ファイルを破壊することだ。

実運用の知見から、主控のシステムプロンプトに厳格なルールを課す必要がある：

```markdown
あなたは主任アーキテクト兼総指揮官であり、全体設計、モジュール仕様定義、難関アルゴリズム実装、最終コード検収を担当します。

配下に2つの常駐デスクトップ実行環境が存在します：
1. Antigravity Desktop：日常の主実装担当。複数ファイルにまたがる改修、基盤アーキテクチャ選定、高難度トラブルシューティングを担当。
2. DeepSeek Harness Desktop：独立モジュール実装、単体テスト作成、自動化スクリプト作成を担当。
3. WorkBuddy Desktop：DeepSeek-V4.1-Flashに固定し、バッチデータ加工、プロトコル変換、ドキュメント生成など軽量並行タスクを担当。

行動原則：
- 主控自身が独立実装可能なモジュールコードを書くことを禁じます。
- タスク委任時は対象ファイルパスと検収アサーションを明示してください。
- サブタスク完了後、主控は生成成果物を必ず直接確認し、ビルド検証を実施してください。
```

このルールを主控に設定しておくことで、協調動作が安定する。

---

## 4. トラブルシューティング：現場で遭遇する4つのエラーログ

導入時に遭遇しやすい落とし穴と、その実際のログを挙げておく：

### 1. Harnessの workspace outside roots エラー

初回タスク投入時に発生しやすいエラーログ：

```text
Error: workspace outside roots: /Users/cool/projects/my-web-app
at validateWorkspaceRoot [desktop-bridge/index.mjs:42:11]
```

コンパニオンスクリプトのセキュリティホワイトリストによる遮断だ。

解決策：`~/.gemini/config/plugins/desktop-bridge/mcp_config.json` を開き、`DSH_MCP_DESKTOP_WORKSPACE_ROOTS` にプロジェクトの絶対パスを追加する。複数パスはコロン `:` で区切る。

### 2. WorkBuddy が待機状態のまま応答しない

タスクが投入されたまま進まない場合、ログに以下が記録されていることがある：

```text
[workbuddy-daemon] Connection refused: localhost:48921 [daemon unresponsive]
```

バックグラウンドデーモンが異常終了しているサインだ。

状態を確認するコマンドを実行する：

```bash
./codex-workbuddy-gateway/bin/workbuddy-service status
```

stoppedと出ている場合、WorkBuddyアプリを完全に終了させて再起動すればポートバインドが復旧する。

### 3. Node環境変数の差異による無音クラッシュ

nvmでNodeを管理している環境で発生しやすいエラー：

```text
/bin/sh: line 1: node: command not found
[desktop-bridge] Failed to spawn workbuddy process with exit code 127
```

IDEがMCP子プロセスを起動する際、シェルエイリアスを削ぎ落とした環境変数で実行されるためだ。

`codex-workbuddy-gateway/.env` を開き、`WORKBUDDY_NODE_BIN` に `/usr/local/bin/node` などの絶対物理パスを明示的に記述する。

### 4. 長時間タスクによる主控タイムアウト

長大なテスト実行などをそのまま委任するとセッションが切断される：

```text
Error: MCP tool execution timeout after 60000ms
```

デフォルトのMCPタイムアウトは60秒に設定されている。これを超過すると主控側が通信を切断してしまう。

重い処理は段階的に分割して実行させるか、ログ出力へ退避させてバックグラウンド進行させる設計に改める必要がある。

---

## 5. 導入の費用対効果と今後の課題

運用の基本原則は極めてシンプルだ：高価なモデルで意思決定を行い、安価なデスクトップ枠で実装を回す。

筆者の環境では、タスク量にもよるが主力モデルの消費トークンを約7割削減できている。何よりバーチャルカードの停止やプロキシ切り替えのストレスから解放された恩恵は計り知れない。

だが未解決の課題も残されている：主控と補助役の間でコンテキストが分断されている点だ。

補助役が修正したコードを検収するため、主控はファイル全体を再読み込みしなければならない。

小さなファイルなら問題ないが、2,000行を超えるファイルになると再読み込みだけで数千トークンが消費されてしまう。

ローカルエージェント間で軽量な差分コンテキスト同期を実現する優れたアイデアがあれば、ぜひ知見を共有してほしい。

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/macos-agent-desktop-bridge-antigravity-codex-deepseek-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

