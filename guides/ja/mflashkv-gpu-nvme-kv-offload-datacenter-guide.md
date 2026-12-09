---
title: 'MFlashKV を昇騰で入れたら3つのパスで詰まった：コミュニティが Issue で一番欲しがっているのは RDMA なしの版'
description: 'MiniMax が MFlashKV をオープンソース化し、アクセラレータの kernel が NVMe ブロックを直接読み書きして KV cache と疎な注意を SSD に offload する。Ascend の手順で入れたが最初のビルドで3つのパスに詰まり、Issue #4 には自分以外にも同じ質問がいた。README、DESIGN、いくつかの Issue を読んで、誰向けの層なのか、コミュニティが何を求めるのか、ローカルで大きなモデルが動くのかの現実的な答えを書く。'
pubDate: 2026-12-09
category: 'guide'
tags:
  - '推論アーキテクチャ'
  - 'KVキャッシュ'
  - 'NVMe'
  - 'RDMA'
  - '昇騰'
author: '小可'
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/mflashkv-gpu-nvme-kv-offload-datacenter-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


M4 の発表直後、V2EX にこんな投稿があった。MiniMax は MSA2 をベースに MFlashKV を作り、SSD に KV を載せて HBM を大きく減らすらしい。これをローカル推論に移して、もっと大きいモデルを動かせるのか。僕は一行をしばらく眺めた。README を読み、Issue をいくつかめくると、答えは見出しより厄介だ。

最初にぶつかった壁。Ascend の手順で 950DT に入れようとして、最初のビルドで止まった。README は3つの変数を export せよと言う。SHMEM_SRC、SHMEM_PREFIX、HCCP_INCLUDE。ところが何を指すのか、一行も書いていない。詰まって Issue を見ると、#4 に同じ3つのパスを尋ねる人がいた。僕だけじゃない。誰のせいだ。ドキュメントが薄いのか、最初に触る人が多いのか。メンテナの Xseventh が答えを補った。SHMEM_SRC は ACLSHMEM のソースルートで、libshmem.so をビルドした revision と揃える必要がある。SHMEM_PREFIX は libshmem.so を置いた install ディレクトリ。HCCP_INCLUDE は hicann/hcomm をタグ v9.2.2 で clone し、いくつかのヘッダだけ取る。三つを正して初めて make -j ascend が意味を持つ。

---

## 一、 これはどの層の話か

GPU や NPU の kernel が SSD の 4 KiB ブロックを直接読み書きする。ファイルシステムと page cache を経由しない。OS を避けるのは何のため？アクセラレータが storage を起こす往復コストを極限まで削るためだ。

DESIGN.md のモデルは整いすぎている。IoLink ごとに NVMe の I/O queue pair を1組。バッチは二拍で動く。`submit_batches` が各 link の device 側カウントを読み、第一波を出す。SSD が働く間、アクセラレータは別のことをできる。`finish_batches` が第一波を終わらせ、残りを出して回収する。スケジューリングは加速側に乗る。device メモリの要求とカウントを書き換えれば、同じ CUDA Graph で別負荷を再生でき、作り直しはいらない。カウントが 0 の link は空転する。出てくるのは原語だ。動く推理サービスまでは、調度、メモリ回収、エラー処理、全部自分で載せる一整層がまだ横たわっている。

---

## 二、 多くの人は H100 を持たず、NIC も無いカードしかない

コミュニティが本当に気にするのは僕のような環境だ。H100 も RDMA カードも無く、単一のノードにある普通の消費者 GPU だけ。

これはそのまま Issue になった。#3 は RDMA NIC を要さない DRAM-only バックエンドを求めている。理由は素直だ。単ユーザー推論で VRAM が限られ、KV cache はホストのメモリに収まる、なのに専用ネットカードを刺す筋は違う。何人かが🎉を押した。その下に、Ampere のノート PC の 4GB カードを最初の対象にできるかと聞く人もいる。今日この版は？普通の消費者機械は大体入れない。

ただメンテナは受けた。Xseventh が #3 で答えた。CUDA GPU 用の host DRAM バックエンドを追加する予定で、今の IoBatch interface となるべく互換を保つ、と。コミュニティはこれを消費者側へ引きずり下ろしている。FreeAI Dog が見ているのは、まさにそこだ。

---

## 三、 入れる前に、ディスク一つを潰しかねないコマンドを知っておけ

README が太字で警告するのはこれだ。`write` の例はファイルシステムを飛ばし、namespace 1 の先頭から 4 KiB ブロックを裸で書く。あるブロックがパーティションテーブルやファイルシステムのメタデータの上に座っていれば、そこに当てた瞬間、ディスクはマウントできなくなる。公式の言い方は硬い。rebind でも write は戻せない。だから中身を捨ててよい専用のオフライン ディスクで write 用例を走れ、と言う。

read はマシだ。制御器を握ってもディスク上のデータは残り、モジュールの起動停止は制御器とメモリ上の queue を再初期化するだけで、フォーマットも消去もしない。read-only を終え target を止め、モジュールを外し rebind すれば、Linux は元のパーティションを再び見つけて無事なファイルを mount し直せる。

権限も広い。`target_ctl` を回すには `CAP_SYS_RAWIO` が要り、`/dev/mflashkv_target` に触れる。endpoint ファイルには access key が入っていて、README は新しい専用ディレクトリに入れろと言う。裸の device と kernel に直通する口だ。触る前に、この重さを見ておけ。

---

## 四、 本命の問いへ：ローカルでもっと大きいモデルは動くのか

一つの数に絞られる。公開でよく見る 70B 級 GQA 構成で粗く算えた。だいたい 80 層、KV ヘッド 8、head_dim 128、fp16。1 token の KV は 2 掛ける 80 掛ける 8 掛ける 128 掛ける 2 で、約 0.32 MB。単一の 128k 文脈の KV cache は 0.32 掛ける 131072 で、およそ 40 GB。

その 40 GB を NVMe に offload して、さらにリアルタイムで decode するなら、ディスク次第だ。queue を埋めきった時、小さなランダムリードを安定してどれだけ吐けるか。消費者ディスクの 4 KiB ランダムリードはその量級でかなり苦しく、遅延も震える。だからこれは大クラスタで HBM を浮かせる道に見えて、ノート PC への裏口ではない。MFlashKV の README にはスループットの数が無い。僕にできるのは推定だけ。ノートユーザーに番は来るのか？あの DRAM バックエンドが先に実装されてから、だ。

---

## 五、 熱量はどちらにあるか

HN では 36 ポイント、コメントゼロ、議論は起きていない。熱は主に V2EX と中国語圏にある。本物の手応えは移植だ。公開から一週間も経たず、PR はもう Moore Threads の MUSA、AMD HIP、AWS EFA に backend を敷き、Issue では ublk のブロックドライバを問う。この原語の居場所を、皆そろえて認めている。

だから V2EX の問いへの正直な答えはこう。今の段階で 16GB のノート PC を救おうとするな、その機械は手が届かない。#3 の RDMA なし DRAM バックエンドが main に入るその日が、普通ユーザーがもう一度見るべき時だ。それまで Hopper も RoCEv2 も無い箱で無理に入れると、ビルドの道に一回ぶつかって得るものは何だろう。GPU が直接 SSD の queue を開く仕組みを読んだ、それだけだ。この一回は無駄じゃなかった。

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/mflashkv-gpu-nvme-kv-offload-datacenter-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

