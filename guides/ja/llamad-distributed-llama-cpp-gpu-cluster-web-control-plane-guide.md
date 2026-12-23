---
title: "llama.cpp のマルチカードクラスタ、その都度 ssh で長いフラグを打つのに飽きたなら、Llamad はウェブ制御面をくれる"
description: "量子化 70B を llama.cpp の rpc-server で数台の NVIDIA マシンに分割して載せる作業は、公式マルチ GPU ドキュメントどおり、長いフラグ列を手で打ち、しかも各カードの残り VRAM が見えないままだった。Llamad はこれを三リポジトリと React のウェブ制御面に組み替える。私は README と OpenAPI 契約、Coordinator のみ と agent 付きの対照表を一行ずつ追い、llama.cpp 公式のマルチ GPU ドキュメントで突き合わせた。何を解くのか、そのまま写せるコマンド、成熟品と見るなという理由を、この一篇に落とす。"
author: "小可"
category: "平民硬件"
pubDate: 2026-12-23
lang: ja
featured: true
tags: ["llama.cpp", "rpc-server", "gpu-cluster", "distributed-inference", "fastapi", "react", "local-llm"]
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/llamad-distributed-llama-cpp-gpu-cluster-web-control-plane-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


# llama.cpp のマルチカードクラスタ、その都度 ssh で長いフラグを打つのに飽きたなら、Llamad はウェブ制御面をくれる

量子化した 70B を llama.cpp で数枚のカードに広げる。公式のマルチ GPU ドキュメントが示す作業は素っ気ない。下のフラグを手で打ち、各機械の VRAM を自分で睨め、というだけだ。

```text
-m  --rpc  -ngl  -sm  -ts  -c  -fa  -ctk  -ctv  --host  --port
```

作者 masalinas はこの手間が嫌になり、分散 rpc-server にウェブ制御面を付けた。名を Llamad という。

私は彼の README と OpenAPI 契約を一行ずつ追った。Coordinator のみ と agent 付き の対照表も、一マスずつ見た。仕上げに llama.cpp 公式のマルチ GPU ドキュメントで突き合わせた。

ここのポートもコマンドも、全部作者のリポジトリに戻って照らせる。判断は私のもの、条件は書く。

少し意地の悪い、だが本当の観察を一つ。この道具は新しすぎる。Show HN は 1 ポイント・0 返信、ネットを漁ってもこれを動かした二人目が見つからない。だから私は誰かの踏んだ穴を伝えているのではない。作者が自分で書いた物を分解している。検証した人が少ないほど、こちらが固くならねばならまい？

<img src="https://img.freeaidog.com/images/blog/llamad-distributed-llama-cpp-gpu-cluster-web-control-plane-guide.webp" alt="Llamad のクラスタ位相と注意点" />

## 事を三つに割る

README は明確だ。三リポジトリである。

一つ目 `llamad-store`。権威を置く。OpenAPI 3.1 の契約、四つの OpenSpec 能力、profile 付き Compose、そして生成した技術 PDF。

二つ目 `llamad-server`。Python と FastAPI。一パッケージ二入口、coordinator と agent。shell なしで子プロセスを起し、llama-server の health を張り、Ollama の manifest と blob、それに `.gguf` を解決する。状態は SQLite に落ち、NVIDIA 遥測は pynvml、取れなければ nvidia-smi へ落ちる。

三つ目 `llamad-portal`。React、TypeScript、Vite。Nginx の後ろで、緩衝なしの SSE プロキシをする。

ビューは四つ。GPU Nodes、Deployments、Models、Presets。tensorSplit のスライダー、実行中のコマンドプレビュー、SSE ログの引き出しが付く。

防火墙とリプロキシに使うポートも控えておく必要がある。

```text
portal 5173   coordinator 8080   llama-server 8081
rpc-server 50052   agent 9090
```

## 起し方は二通り、そのまま写せる

公式の推しは Docker Compose。各 GPU ノードに Docker、Compose v2、NVIDIA Container Toolkit が要る。

```text
cd llamad-store/deploy
cp .env.example .env
# DOCKERHUB_NAMESPACE、AGENT_TOKEN、LLAMAD_SERVER_TAG を設定、tag は cuda12.8 か cuda12.4

# 調和ノードで coordinator と portal を上げる
docker compose --profile coordinator pull
docker compose --profile coordinator up -d

# 各遠隔 GPU worker で agent と rpc-server を上げる
docker compose --profile agent pull
docker compose --profile agent up -d
```

裸機でもよい。Python 3.11 に uv、Node 20 に npm を入れる。

ただ硬い前提がある。二つの llama.cpp バイナリ、llama-server と rpc-server は、自分でビルド済みでなければならない。llama.cpp は入れてくれない。

各 worker で agent を起つ。

```text
cd llamad-server && uv sync
AGENT_TOKEN="クラスタ秘密" RPC_SERVER_BIN="/path/bin/rpc-server" \
RPC_SERVER_HOST="0.0.0.0" RPC_SERVER_PORT=50052 \
uv run llamad-agent --host 0.0.0.0 --port 9090
```

ハブ機で coordinator を起つ。モデル dir は手元の Ollama か GGUF を指す。

```text
AGENT_TOKEN="同じ秘密" LLAMA_SERVER_BIN="/path/bin/llama-server" \
RPC_SERVER_BIN="/path/bin/rpc-server" \
OLLAMA_MODELS_DIR="/usr/share/ollama/.ollama/models" \
GGUF_MODELS_DIRS="/path/to/gguf" DB_PATH="./data/llamad.db" \
uv run llamad-coordinator --host 0.0.0.0 --port 8080
```

portal は `npm install` して `npm run dev`、5173 を開く。coordinator が別機なら `VITE_API_BASE_URL` を置く。テストも揃う、バックエンドは pytest、フロントは npm test と build、契約は openspec validate。

## あの表こそ全体の取扱説明書だ

README に一枚の表がある。どの構成図より読む価値がある。coordinator のみ と agent を足す を較べている。

coordinator のみだと、llama-server を起しログは読める。だが `:50052` を見るのは素っ気ない TCP 確認だけ。遠隔の VRAM、温度、使用率、見えない。ある一台の rpc-server を起すには、ssh して手でやる。shell にはリスクが付く。

agent を足すと、そのマスが一変する。rpc-server のプロセス状態、PID、SSE ログが揃う。pynvml が VRAM・温度・使用率をリアルに積む。rpc-server は画面から認証付きで起停できる。実行も shell のままじゃない。

設計の狙いが読めるだろう。agent は飾りじゃない。一まとまりの機械を束ねる要だ。なければ薄い看板、あれば制御面。作者はこの表を並べて、選択の帳簿をこちらに替えて算えてくれたようなものだ、誠実ではなかろうか。

## セキュリティ、作者は明快、私は線を足す

README ははっきり書いている。

```text
agent は HTTP で実行パスや shell を一切受けない
RPC_SERVER_BIN はローカルの env で固定
各 /agent/v1 は Bearer token 必須
coordinator は shell なしの create_subprocess_exec に modelPath 許可リスト
ポート衝突は 409 PORT_IN_USE を返す
```

これは実トラフィックで圧し確認できないので、条件付きの判断として読んでくれ。

理屈は筋が通る。「どのバイナリを走らせるか」の権限をローカル env に閉じる。API は固定した物しか起せない。いちばん典型的な RCE の面は、確かに塞がっている。

ただ README が広げない点が一つ、言っておく。あの AGENT_TOKEN は一台一クラスタで共有秘密だ。coordinator も全 agent も同じ鍵。つまりクラスタ内は横向きに相互信頼。鍵が漏れれば、どのノードの rpc 起停も露呈する。

ノード単位の最小権限の形は見えない。信用ならぬ網を跨ぐなら、最低でも 9090 を TLS と IP 許可リストの後ろに置け。この判断は私が負う。

## 成熟品と見なさぬ理由

弱点は一つずつ並べる、隠さない。

HN 1 分・0 返信、裏付けはほぼゼロ。君が踏む穴は、誰も踏んでいないだろう。

リポジトリに LICENSE が無い。README、直下、それから LICENSE や COPYING の定石名を漁った、全部 404。読める、clone できる、自分で走らせられる。だが厳密には既定で全権留保。個人の実験、私有クラスタなら構わぬ。しかし商用や再配布を望むなら、LICENSE も無いまま裸で走る気か。まず作者に許可を求めよ。

NVIDIA Linux 縛り。pynvml と nvidia-smi が鎮座している。AMD カードならこの遥測は消える。

それも llama.cpp は入れない。二つのバイナリは自分でビルドする。箱を開ければ動く、ではない。

例の遠隔ノードは学術のホスト名だ。作者は自分の研究室クラスタのスケジューラを自作した風だ。こういう物は、大模型を複数機に広げるのに効く。ただ 24G を一枚しか持たぬなら、RPC の層割り当て自体が不要。無理に載せれば雑音が増えるだけだ。

三リポジトリに OpenSpec、契約まで、作りは重い。重さは長所であり、取っかかりの壁でもある。この心的負荷、君は耐えられるか。

## 結局だれが手にすべきか

境界付きの判断を出す。

使うべき人。手元に NVIDIA を載せた機械が二、三台。量子化 70B を広げたい。その度 ssh でフラグ列を打つのに嫌気が差している。VRAM をブラウザで睨みたい。この姿、Llamad の設計相手そのものではないか。

使うべきでない人。一枚しか無い。llama.cpp まで入れてくれると思っている。オープンライセンスを気にする。最初なら plain llama.cpp の公式 RPC ドキュメントを自力で触るほうが堅い。最後のは、LICENSE が無い現況で、配布物に放り込むな。

本当に試すなら、こう動け。

まず coordinator を一台。ローカルに llama-server を吊る。openspec validate と pytest を走らせ、契約と理屈が通るかを確かめる。

それから二台目の agent を付け、遥測と rpc 起停が portal で本当に動くか見る。いきなり三台並べるな、穏やかではなかろうか。

締め。これは成熟品を再包装した代物ではない。長い ssh フラグと「遠隔 VRAM が見えぬ」に嫌気が差した者が、制御面を丁寧に作り、しかも「どの部分が agent 頼みか」という表まで正直に書いた、といった趣だ。デモ動画だらけの時代に、己の弱点と依存を並べて出す道具、休ませて一台で半日試す値打ちはあるまいか。私は肯定に傾く。君はどうか。

リポジトリと一次文書は `github.com/masalinas/llamad`、製品表口は `liquidcomputing.io/products/llamad`、淋しい原帖は `news.ycombinator.com/item?id=51012273`。

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/llamad-distributed-llama-cpp-gpu-cluster-web-control-plane-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

