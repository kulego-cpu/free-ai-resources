---
title: "Windows で Rust を書くのに PowerShell に苦労しつつ、Gemini 契約は既にある？ gemini-wsl-mcp が手元の WSL2 を遠隔の手に変える"
description: "gemini-wsl-mcp は Gemini のウェブ・スマホ公式の +Custom コネクタを使い、手元の WSL2 や Linux を遠隔 MCP サーバーに変える。それで Gemini がその機械で read、write、git、cargo、bash を動かし、SSH でルーターや VPS も叩ける。今ある契約をそのまま使うので API 費用は増えない。MIT、17 コミット、OAuth 2.0 と PKCE で、クッキーの逆工程ではない。README を一行ずつ読み、コマンド、コネクタ設定、12 ツールの Safe と Unrestricted の対応表、セキュリティ設計を確認し、見落としがちな前提も拾った。"
author: "小可"
category: "实战进阶"
pubDate: 2026-12-24
lang: ja
featured: true
tags: ["gemini", "wsl2", "mcp", "local-dev", "tailscale", "agent", "free-api"]
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/gemini-wsl-mcp-gemini-subscription-local-linux-loop-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


# Windows で Rust を書くのに PowerShell に苦労しつつ、Gemini 契約は既にある？ gemini-wsl-mcp が手元の WSL2 を遠隔の手に変える

Windows で Rust を書く。いちばん厄介なのはどれだろう。

コンパイルではない。PowerShell の引用符、CRLF、パスだ。Makefile ひとつで揉める。

手元に Gemini のウェブかスマホの契約、たとえば Google AI Pro や Ultra が既にあるなら、gemini-wsl-mcp は見る価値がある。これは Gemini の公式 +Custom コネクタを、自分の WSL2 か Linux に差し込む。すると Gemini がその機械で edit、build、test、autofix を回す。SSH でルーターや VPS も片手で見られる。

追加の API 費用はゼロ。悪くないだろう。

線引きは先に言う。私は自分のアカウントで OAuth の全手順を回してはいない。コマンドと設定は README の写しだ。推測した箇所は条件を書く。

<img src="https://img.freeaidog.com/images/blog/gemini-wsl-mcp-gemini-subscription-local-linux-loop-guide.webp" alt="Gemini コネクタを自分の Linux に繋ぐ道筋" />

## 何をどう繋ぐのか

作者 cqkking が組む連鎖はこう流れる。

```text
Gemini ウェブ / スマホ + 公式 Custom コネクタ
    -- HTTPS Streamable HTTP + OAuth 2.0 Bearer -->
HTTPS ingress は Tailscale Funnel か Cloudflare Tunnel か Caddy / Nginx
    -- 127.0.0.1:8765 -->
WSL2 / Linux VPS / ARM 基盤上の遠隔 MCP サーバー、systemd + 60 秒 watchdog
    --> 手元の開発環境 read / write / git / cargo / bash
    --> Tailscale SSH か標準 SSH、SCP でルーターと VPS へ
```

Tailscale が第一選択だ。これがあれば公開 IP 不要、HTTPS 自動、ポート転送も要らない。

Tailscale が嫌なら、それでもいい。Cloudflare Tunnel、Caddy、Nginx、作者はそれぞれ雛形を置いている。

好きな点がひとつ。stateless HTTP に、ディスクへ残す OAuth トークンを組み合わせている。だから Windows を再起動してもサービスが落ちても痛くない。systemd が起き上げれば、Gemini の次のツール呼び出しはそのまま続く。再認証はいらない。この自己回復、欲しくないだろうか。

## 三手順、そのまま写せる

作者は install.sh の一発をくれる。

```bash
git clone https://github.com/cqkking/gemini-wsl-mcp.git ~/gemini-wsl-mcp
cd ~/gemini-wsl-mcp
bash install.sh --workspace /home/$USER/projects
```

既定は Safe Mode、Tailscale を自動検出して Funnel を開く。仕込みは Python の venv を作り、強いランダム認証情報を生成し、systemd とあの 60 秒 watchdog を登録し、接続情報を出してくれる。

それから `gemini.google.com/customize/connectors` を開く。+Custom を押す。MCP Server URL に自分の公開ドメイン + /mcp を入れる。詳細設定を広げ、OAUTH_CLIENT_ID と OAUTH_CLIENT_SECRET を貼る。承認画面で渡された ADMIN_PIN を打つ。Approve して Connect。

あとは Gemini の対話で `@あなたの接続名` を付ければ、WSL2 の作業場と遠隔機械を駆動できる。

遠隔機器を管理するには hosts.json を直す。

```json
{
  "router": "root@my-router.tail12345.ts.net",
  "vps-prod": "ubuntu@vps.example.com",
  "vps-custom-port": { "target": "root@203.0.113.10", "port": 2222 }
}
```

## 十二のツール、対応表こそが要点

README は 12 個の MCP ツールを、Safe と Unrestricted の二段に並べる。

閲覧と編集の一式、list_dir、read_file、search_text、write_file、replace_in_file。Safe は WORKSPACE_ROOT の中だけ。Unrestricted で任意のパスが開く。

git_cmd と run_dev_cmd は cargo、pytest、npm、make、go を扱う。Safe はサブコマンドの許可リストで通す。

いちばん尖るのが wsl_shell。任意の `bash -lc` を叩く。Safe では既定で閉。

ssh_exec、scp_upload、scp_download は跨機。Safe は登録済みの host しか触れない。

この表はリスクの目盛りをはっきり示す。既定の Safe は「ファイルは作業場の中、コマンドは許可リスト、任意 shell は閉、SSH は登録先のみ」を溶接して閉じる。クリックを惜しむために、その層を剥がすか。それは別の話だ。

## セキュリティは丁寧、だが本当のリスクは縁にある

既定で四層を積む。

```text
OAuth 2.0 + PKCE S256 に ADMIN_PIN、未認証は弾く
Safe の WORKSPACE_ROOT 収束、subprocess は shell=False で許可リスト
.env とディスク上のトークンは chmod 600、gitignore 済み
TransportSecuritySettings の Host 固定で DNS リバインディングを遮る
```

これは転送と認証の層の功课としては確かで、多くの self-host 道具より細かい。

だが本物のリスクは転送にない。ツールの縁にある。

live な bash と大量の SSH 先を、クラウドのモデルにツールとして渡すことになる。Safe でも、リポジトリのファイルやウェブページに仕込まれた悪意の指示が、hosts.json の一台へ ssh_exec を走らせうる。Unrestricted にすれば全開だ。

私の見立て、README ではなく常識から。hosts.json に秘密を入れない。クラウド鍵や SSH 秘密鍵のある機械をそこに入れない。Unrestricted は使い捨て機でしか開かない。これは shell と SSH を持つ代理を公の出力にさらす固有の代償で、いくら接続が綺麗でも消せない。このリスク台帳、受け入れるか。

## 日常の足場に据える前に、前提を読め

とても新しい。17 コミット、作者一人。ネットを探しても、これを滑らせて書き残した二人目が見つからなかった。試す分によろしい、チームの基盤にするのは早い、それでいいだろう。

人が最初につまずくのは何か。

+Custom コネクタそのだ。これはアカウントと地域で順次開放される。Gemini の設定に +Custom が無いアカウントは少なくない。その人にとって全体が空論になる。スクリプトを触る前に、自分のアカウントに入口があるか確かめるほうが、先だ。

公開 HTTPS ingress も要る。Tailscale のアカウントで Funnel か、自分のドメインに Caddy / Nginx / Cloudflare Tunnel を被せるか。家庭帯域が CGNAT の内側なら Tailscale が最も楽。

もうひとつ、Safe は wsl_shell を閉じる。任意 bash を期待する人は初手で止まる。.env で UNRESTRICTED_MODE を戻して再起動して初めてあの自由が出る。そしてその切替こそ、上のリスク計算の閊えなのだ。

純 Linux デスクトップは旨味が薄い。元々 shell がある。主に救うのは二群、Windows の連中と、スマホやウェブから遠隔機械を動かしたい連中だ。

## 結局だれが繋ぐべきか

境界付きの判断、説教はしない。

繋ぐべき人。Windows で Rust や Go を書き、PowerShell と WSL のパスに懲りている。すでに Gemini に払っている。スマホから一行投げて、ローカル Linux で build と test を走らせ、成果物を OpenWrt ルーターに置きたい。この像は、まさに gemini-wsl-mcp の的だ。

繋がない人。純 Linux デスクトップ。+Custom の無いアカウント。手元を公の HTTPS に晒したくない人。前二つは越えられぬ門。最後のは、自分で断って然るべき、そうだろう。

試すなら、こう動くのがよい。

まず Safe Mode、WORKSPACE_ROOT はどうでもいい小project一辺倒に囲う。OAuth の再ログインなし再開と watchdog が自分の機械で本当に効くか、edit、build、test の回環が閉じるかを確認する。

遠隔 host はまず一台の試験機。hosts.json に本番を書かない。連鎖が安定してから、専用機で Unrestricted を採るかを決める。

はっきり言えば、これは新発明ではない。元から公式にあるコネクタの、手元 Linux への欠けた経路を MCP で繋ぎ、最小権限と自己回復の地味な手間までやった代物だ。MIT、コマンドは公開、落とし穴も README に書いている。17 コミットの個人作で、この節度は貴重だ。手元がまさに Windows + Gemini なら、半日繋いで確かめる値打ちはあるまいか。私は Yes に傾く。

一次リポジトリ `github.com/cqkking/gemini-wsl-mcp`、V2EX 原帖 `v2ex.com/t/1267191`。

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/gemini-wsl-mcp-gemini-subscription-local-linux-loop-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

