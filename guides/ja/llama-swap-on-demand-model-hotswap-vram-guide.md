---
title: "llama-swap：1枚のカードに載せたいモデルが同時に入らぬとき、リクエストでバックエンドを起こし、アイドルなら自動で下ろして VRAM を空ける"
description: "mostlygeek の llama-swap は Go 製のゲートウェイ。一つの実行ファイルと一つの config で、llama.cpp・vllm・ComfyUI・whisper を単一の OpenAI 兼 Anthropic エンドポイントにまとめ、リクエストでバックエンドを起動し、ttl を過ぎアイドルなら自動で下ろす。README、issues、v284 のリリースノートを読み、公開の重みサイズで VRAM の帳も算えた。VRAM をどう空けるか、コールドスタートと長いリクエストのタイムアウトの落とし穴、v284 以前に API key を誰へ渡していたかを解く。自分は走らせておらず、性能はドキュメント基準。"
author: "運営チーム"
category: "平民硬件"
pubDate: 2026-12-17
tags:
  - "llama-swap"
  - "llama.cpp"
  - "local models"
  - "VRAM"
  - "OpenAI compatible"
  - "model routing"
featured: true
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/llama-swap-on-demand-model-hotswap-vram-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


<img src="https://img.freeaidog.com/images/blog/llama-swap-on-demand-model-hotswap-vram-guide.webp" alt="llama-swap がリクエストでバックエンドを起こし ttl で自動下ろす VRAM の入れ替え" />

まず帳を置く。手元は 24G のカード。三つの用を回したい——コードに Qwen3-30B-A3B、画像に Flux、文字起こしに whisper。各社公開ページの重みの桁で粗算する。Qwen3-30B-A3B の Q4_K_M は 18G を少し超える。Flux.1-dev の fp8 は約 12G。whisper-large-v3 は約 3G。足すと 33G 近い。カードは 24G。この 9G はどこから出る？出ない。これはパラメータ調整の話ではなく、物理的に入らない。

一つずつ起こして `Ctrl-C` で落とし次を起動する往復をするか、それか任せる物を持つ。mostlygeek の llama-swap はそれだ。前に OpenAI と Anthropic 双方に互換の統一入口を構え、奥でリクエストが名指したモデルのバックエンドをその場で起こす。アイドルがしばらく過ぎれば自動で下ろし、VRAM を次に渡す。

この稿の出処を先に言う。README を読み、issues と v284 のリリースノートをめくり、MIT・六千余りの星まで確かめた。だが自分の機械で実際に一式組んで走らせてはいない。だから切替に何秒かかるか、下ろして何 G 空くかは実測として出せぬ。下の遅延はすべて定性的で、帳は公開サイズから私が算えた物だ。

## 一つの実行ファイル、一つの設定

Go 製、外部依存ゼロ。README の文言は one binary and one configuration file。最小構成は四行：

```yaml
models:
  model1:
    cmd: llama-server --port ${PORT} --model /path/to/model.gguf
```

`models` が全モデル項目。`model1` は API 呼びで書く ID。`cmd` はバックエンドを起すコマンド。`${PORT}` は自動で埋まる。これだけ、動く。入れ方は三つ。macOS と Linux は `brew install llama-swap`。既製バイナリは release ページに Linux・Mac・Windows・FreeBSD。一式入りは unified コンテナ——llama-server、ik-llama-server、whisper.cpp、stable-diffusion.cpp を llama-swap と一緒にソースから編み込み、CUDA 12・CUDA 13・Vulkan のマルチアーキタグ付き。

```bash
docker pull ghcr.io/mostlygeek/llama-swap:unified-cuda13
```

起すと `/ui/` のウェブ画面が付く。Playground でモデルを試せ、リクエスト指標も見られる。素の CLI でも難しくないが、この画面があれば今どのモデルが生きているか yaml とらにらめっこでにらまなくて済む。

## VRAM はどう空くか

一生は「リクエストでその場に起こし、アイドルで自動下ろし」。リクエストがモデルを名指す。バックエンドが無ければプロセスをその場で起こす——ここが VRAM 喰いの主体。起こしたら本物のバックエンドへ転送し、返す。`ttl` だけ触られぬ時間が過ぎればプロセスを下ろし、VRAM が即あく。五つ並べても、同じ瞬間に載っているのは使っている一つだけ。五つをカードに詰め込むのではなく、五人を列で順番に載せる——省くのは総量でなく同時常駐だ。

細く絞る層もある。`ttl` はアイドルから下ろすまでの時間。`hooks` は常用モデルを起動時にプリロードし最初の冷起動を避ける。`matrix` はカスタム DSL でいくつかを同時常駐。`profiles`・`selectors`・`peers` はルーティングと instance 間の振り分け。手で VRAM を空ける手もある：

```bash
curl -X POST localhost:8080/api/models/unload   # 起動中を全部下ろす
curl -X POST localhost:8080/api/models/pause    # 下ろして resume まで推論を拒む
```

## 二つの穴、ドキュメントと issue に露骨

一つはコールドスタート。未ロードのモデルへ切ると、プロセスをその場で起こし重みをディスクから VRAM へ読み込む間、詰まる。長さは重みの大きさとディスク速度次第。実測できぬので秒数は出さぬ。だが切るたびこの待ちを踏む——耐えられるか。repo でもこのタイミングを揉んでいる。#97 はリクエスト間に delay を挟めるか、#611 はアンロード遅延とモデル優先度の可変設定。最近の issue でもまだ動いてる。じゃあ ttl をどう置くのが妥当？要は切る頻度次第——短くすれば戻すたび再ロード、長くすれば VRAM が空いたまま占有される。

二つは長いリクエストがプロキシタイムアウトに当た事。llama-swap はクライアントとバックエンドの間にプロキシとして立つ。長いリクエストや最初のトークンが遅い物だと、タイムアウトに当たりやすい。この系の issue は多い。#735 は遅い上流に per-model の ackTimeout keep-alive、#519・#619 は可変の HTTP タイムアウトを追う。#1466 は「モデル超時の実際の既定値を config 例に書け」という open 項すらある。既定値が今も文書に載っていない証だ。時間のかかる推論を回すなら、箱を開けて切れぬと思うな。

もう一つ、v284 で直まった事。リリースノートにこうある——v284 以前、リクエストヘッダの `Authorization` や `x-api-key` がそのまま外へ転送されていた。どこへ？peers と第三者 API。v284 で既定で剥がし、透過させるには peer 側で明示 `enablePassthroughAuth` が要る。ローカル実行なら漏れぬ？真逆だ。旧版は自分の key を外へ差し出していた格好で、特に複数の instance を繋いだり外部 API を後ろに控えた時は裸で立てるな。v284 以降へ上げ、アクセス口を締めてからにしろ。

```bash
# 常用の大モデルは hooks でプリロードし冷起動を避ける
# 外部 API や複数 instance：v284 以降か確かめ、key を透過させるな
```

## これが救えぬ場合

言い切る。直すのは「複数同時に入らぬ」で、「単体でそもそも VRAM 超え」は直さぬ。この辺は硬い。走らせたいモデルが、重み plus KV cache で既に 24G を超えるなら、ttl の下ろすも無意味——重みはそこ、コンテキストが VRAM を喰うまま。24G に 32B の Q4_K_M を載せれば、重みだけで十数 G。コンテキストを 32k まで引くだけで cache が数 G 上乗せ。この編成は先に Q3 へ落とすか階層 offload をする他なく、載せ替えゲートウェイでは救えぬ。

## 誰が載せるか、どこから

合う者は一つ。一枚のカードに載せたいモデルが山で、替えるたび手で起こし直すのが馬鹿らしい者。Qwen を一つ常駐でコードだけ、なら入れると要るでも無い層を一枚足すだけ。VRAM が足り常用の二つ三つが同時に乗るなら——手動で数秒、無理に集う事もない。

載せるなら、最初から十個並べるな。常用一つ、時々一つを選んで `cmd` と `${PORT}` を通し、切替が起こる処まで確認。それから `ttl` に手を出す——数十秒を適当に置くのではなく、広めに見て数日どの位切るか観察し、詰めろ。で、結局何 G 空くか——`nvidia-smi` の切替前後二つの VRAM 数をそれぞれ写せば、それで分からぬか？私の転記より一万倍マシだ。

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/llama-swap-on-demand-model-hotswap-vram-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

