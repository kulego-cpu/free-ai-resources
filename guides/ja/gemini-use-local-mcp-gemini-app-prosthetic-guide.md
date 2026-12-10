---
title: gemini-use アーキテクチャ探訪：三日で九版を叩き出し、Gemini App に地元の義肢を嵌めた 1 star ランタイム
description: gemini-use を README、DESIGN.md、九つの release、ソースツリーと突き合わせて分解した。額度には一切触れない。額度を持つ Gemini App に、跨プラットフォームの MCP ランタイムを装着する側だ。ツールは 15 から 25 へ育ち、v0.1.0 のレビューで自白した symlink 脱出とリポジトリ側の RCE をどう一本ずつ溶接して閉じたか、内蔵 OAuth の照会で issue 三番と五番が何を暴いたか、そしてこれは誰に向くのか。
pubDate: 2026-12-10
author: FreeAI Hub 運営チーム
category: 架构剖析
tags:
  - MCP
  - Gemini
  - Agent Architecture
  - OAuth
  - Source Teardown
  - Architecture Notes
featured: false
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/gemini-use-local-mcp-gemini-app-prosthetic-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


三日間、star が 1 つしかないリポジトリを追い続けた。gemini-use だ。

V2EX、今朝 11:13、作者 realwxg が投稿した。最初の一目で分かった気になった。また大厂の額度を逆プロキシで汲み出し、他所のクライアントに食わせる類だろう、と。これは腐るほど見た。軽くてアカウント停止、重くて闇ルート。

README、DESIGN.md、九つの release、ソースツリーを最後まで読んで、方向は逆だと分かった。

額度には触れない。package.json に作者自身が率直に書いてある。The local prosthetic body for Gemini App。App に地元の義肢を一本嵌める。額度は App の手の中に残ったままだ。gemini-use がするのは、その手に地元のファイルとターミナルと git をやっと握らせることだ。

<img src="https://img.freeaidog.com/images/blog/gemini-use-architecture.webp" alt="gemini-use ランタイムの三段分離トポロジと PathGuard 境界" />

## 一、語るべき主役はリリース速度だ

リポジトリ作成が 12-07、今日 12-10 でもう v0.7.3 に着いた。三日で九つの release、十五回の commit。

見栄えの README を掲げて三か月びくともしない掘り出し物の坑位、私は大量に見送ってきた。これは違う。

ツールの数がそのまま速度だ。v0.4.0 は 15 個。v0.6.0 で 21 個。v0.7.0 で一気に 25 個。各 release の changelog に、どのツールを足したか、どの穴を塞いだか、テストを何本積んだかが並びます。作者は自分の仕事で本当に使い、その勢いでオープンソースにした。

DESIGN.md が本気にした理由だ。作者自身の手で書かれた P0 から P2 の仕様書。その中で v0.1.0 のレビューが拾った七つの問題を、隠さず並べている。エンジン直張り、パスの symlink 脱出、上限なきメモリ連結、孤児プロセスツリーの残留、fs_edit 正規表現のドル記号破壊、git stash create が未追跡を見落とす件、それからリポジトリ側設定の RCE。

自分の初版の穴を一本ずつ設計文書に書き込む。その振る舞いだけで分解する値がある。

## 二、PathGuard：ホワイトリストは溶接、脱出口は一つだけ

src/security/path-guard.ts、148 行。

起動時にホワイトリストの全ルートへ fs.realpathSync を通して正規化する。既存ファイルは実パスを直接取り、新規は上へ遡って最も近い存在する親で検証する。symlink で外へ跳ねようとするか？103 行で SYMLINK_ESCAPE を投げる。

POSIX のルートスラッシュ、Windows のドライブ直下、APFS と NTFS の大文字小文字の非区別。一つ一つ特別扱いしてある。startsWith を貼り付けただけの柵ではない。

唯一の裏口が allowAllPaths。コンストラクタで最初から false、49 行に焼き付いている。手で開かない限り、読み書きは毎回ホワイトリストに溶接されたままだ。

リポジトリ側の RCE の塞ぎ方が見事だ。出所の怪しいリポジトリを開いても、同梱の .gemini-use.yaml が上書きできるのは三つの無害キーだけ。defaultProvider、defaultIsolation、maxOutputChars。

allowedRoots、allowAllPaths、security、providers、mcpServers、stateDir。権限を上げたりコマンドを滑り込ませたりしうる項目は、すべて無視して stderr に警告を一本書く。

なぜこれを一本で取って語ったか。悪意あるリポジトリが自分の設定で自分で昇格できない、という意味だからだ。命綱は常にあなたのグローバル設定の手にある。

## 三、Git の安全網：反直感の三つの細部

git_checkpoint は stash を通さない。

一時的な GIT_INDEX_FILE を作り、read-tree HEAD、add -A、write-tree、commit-tree を順に走らす。追跡済みも未追跡もまとめて、refs/gemini-use/checkpoints/ 下の一つの ref に撮る。最後まで自分の stash 自体には触れない。

git_rollback はもっと慎ましい。git clean -fd だけ、わざと -x を足さない。

この -x に語る価値がある。なぜか。一行の .env を失うのは、改動一回を失うよりコード書きには痛い。この足し算を外すのは、本気で火傷した者だけが握れる加減だ。

git_diff は引数注入を防ぐ。v0.7.1 で专ら直した。base ref がダッシュで始まれば INVALID_INPUT で弾く。同時に --no-ext-diff と --no-textconv を強制し、git_inspect と揃える。これは release の Security Fix に載った。

shell も同じ流儀だ。macOS と Linux は zsh、bash、sh を順に探し、EXIT trap で現在の階層を 0600 の一時ファイルへ書き、cwd を憶える。タイムアウト時はどうする？process.kill に負の pgid を打って、子プロセスごと一掃する。

Windows は pwsh か powershell を選ぶ。taskkill に /T /F を付けプロセスツリー丸ごと回収、さらに windowsHide で黒枠のちらつきを消す。孤児プロセスの穴はこうして埋めた。

上限なきメモリはログの緩衝に落ちる。RAM には頭 20% と尾 80% だけ残し、全イベント列は jsonl に落とす。再起動時にゾンビプロセスを突き合わせ、Unix 系は ps、Windows は tasklist。タスク状態は Node 内蔵の node:sqlite に載せるから、C++ のビルドはゼロ。代償に Node は 22.13.0 以上が要る。

## 四、内蔵 OAuth：コミュニティの issue のほうが README より雄弁だ

v0.7.0 は内蔵 OAuth 2.0 を一式積んだ。リモート HTTPS を Windows のデスクトップに繋ぐためだ。

README のまま規格名を唱えれば、おもちゃでないと分かる。RFC 9728 の oauth-protected-resource。RFC 8414 の authorization-server。/oauth/register は DCR。/oauth/authorize は PKCE S256 を強制、RFC 8707 の resource を添え、CSRF も乗る。token と revoke も揃う。

照会窓は既定で閉じる。繋ぐには端末で五分の暫定窓を手で開けるしかない。八桁の一回限り passcode を照合、Crockford Base32 符号。突っ込めば鍵をかけ、承認した瞬間に自動で閉じる。Token は oauth.db にハッシュだけ、平文は地に残さない。

本当に信服させたのは、コミュニティが挙げた三つの issue だ。

issue 三番、@huaiyanchen の報告。Windows デスクトップ 1.24.1 の OAuth 照会がどうやっても通らない。

作者の v0.7.2 の直し手が効いている。正確な三つのコールバック域を認めた。oauth-redirect、oauth-redirect-sandbox、oauth-redirect-test、すべて googleusercontent 下。だが非空の /r/ と /a/ の階層へ厳しく縛る。

汎域 *.googleusercontent.com はどうか。相変わらず拒む。userinfo や fragment を抱えた URL も拒む。ついでに一クライアントの redirect_uris 上限を 5 から 10 へ上げた。

私の見立て：作者は手抜きの汎域開けをしなかった。デスクトップを通すことと、コールバックに野道を開けないこと。その間で精密な境界を削り出した。

issue 五番はもっと細かい。OAuth のクライアントは confidential と public に分かれる。v0.7.3 は二者へまったく違う刷新方針を与えた。

client_secret を持つ機密クライアント、Gemini Desktop App を含め、refresh token は安定を保ち、刷新ごとに回さなくなった。なぜか。分散バックエンドが並列リトライしたとき、誤って reuse_detected を吐いて接続を叩き切るのが、まさにそれだ。

public の PKCE クライアントは逆に、厳格な単回使用の刷新を残す。再使用を掴んだ瞬間、トークン一族まるごと失効。加えて family_created_at の列で、刷新一族を九十日に硬く突っ張る。

public と confidential を分けて扱う。OAuth の教程を写すだけでは出てこない。二種のクライアントがそれぞれどこから漏れるか、彼が考え抜いた証拠だ。

## 五、本物の設定負荷：macOS は一行、Windows は一式

macOS が一番軽い。App は地元の MCP に原生で繋がり、--bridge が推奨。地元の /health を探り、無ければ常駐 daemon を起こし、複数セッションで使い回す。

```json
{
  "mcpServers": {
    "gemini-use": {
      "command": "/usr/local/bin/node",
      "args": ["/path/to/gemini-use/dist/index.js", "--bridge"],
      "env": {
        "GEMINI_USE_DAEMON_URL": "http://localhost:3847/mcp"
      }
    }
  }
}
```

ビルドは三歩、README のまま。

```bash
npm install
npm run build
npm test
```

避けられぬ段がある。daemon を App が直接起こすと、macOS の Seatbelt サンドボックスを継承する。ログインキーチェーンにもシステムの TLS 信頼ストアにも届かない。gh や SSH を走らせると x509: OSStatus -26276、あるいは素直な HTTP 401 が返る。

作者の回避策は、自分のターミナルで先に npm run daemon を起こし、--bridge をそこへ乗せること。初めての接続、自分はここで詰まると賭ける。

Windows が本丸だ。デスクトップ 1.24.1 はリモート HTTPS の MCP と OAuth しか受けず、地元の stdio の戸は開いていない。使うには Tailscale Funnel を引きずり出し、常駐の HTTPS 名を取らねばならぬ。

```text
node ./dist/index.js remote init
node ./dist/index.js oauth pair
node ./dist/index.js oauth status
node ./dist/index.js oauth revoke-all
```

remote init は一コマンドの裏で四つやる。tailscale funnel --bg 3847 を起こし固定名を得る。ハッシュのみの oauth.db を初期化し、icacls で NTFS の権限を締める。ログイン静かに自起動する GeminiUseDaemon の計画タスクを据える。443 が埋まれば 8443 へ退ける。

運用面は oauth と service の二組が揃う。revoke-all はオフラインでも全リモートを一度に弾ける。

これは得か。私は計算した。一個の余ったサブスクの為に、トンネル一式と OAuth と自起動を先に立てる。作者が Windows の並びをここまで長く書くのは、彼が構うのが好きだからじゃない。公式デスクトップがこの一戸しか残さなかったからだ。

## 六、誰に向くか、と必ず憶えるべき一コマンド

まず、この見立ての資料がどこまでか。対にしたのは作者の README、DESIGN.md、package.json、九つの release の changelog、それに issue 三番から五番の本文。

release notes は通しでテスト通過数と修復の項目だ。v0.7.1 はテストが 70 から 79 へ、と書く。v0.4.0 は 13 suite、32 用例。

スループットや遅延の圧測基準はどうか。一つも貼っていない。この部分、今は本当に数がない。この稿を受験票に使うな。

コミュニティもまだほぼ誰も繋いでいない。1 star、1 fork、issue 区は五番まで。一人で三日九版を叩き、熱度はまだ初日。

誰に向く。Gemini の額度が本当に余っていて、App を一言きく所から地元の作業台へ変えたい人。App に agy、Claude Code、Codex、Kimi、Aider、t3code を直接回させたい人。App に義肢を嵌める。これが本物の位置だ。

誰が諦めるべきか。額度を逆プロキシで外へ汲み出し Cursor や Cline に回そうとする人だ。作者自身がコメント欄でその道を塞いだ。額度は App から出ない。できるのは gemini へ MCP を外へ付けるだけ。

最後に一言きつく。これは API にただ乗りする便乗じゃない。額度は豊かでも手が無いクライアントの、地元の義肢だ。設計の密度は、本気のアーキテクチャ分解に値する。

ただ本気で公網へ繋ぐなら、着手前に一つ確かめろ。oauth revoke-all の場所を憶えているか。三日で育った OAuth の照会面は、既定で閉じる窓を置く度胸がある。なら一発で線を引き抜く戸も、必ず残しているはずだ。

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/gemini-use-local-mcp-gemini-app-prosthetic-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

