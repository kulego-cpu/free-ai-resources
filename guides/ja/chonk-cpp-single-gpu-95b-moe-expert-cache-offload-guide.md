---
title: "chonk.cpp は 24GB の 3090 で 95B が走ると言う、その帳簿を解体した——49.7 GiB は一バイトも VRAM に入っていない"
description: "12 月 18 日、誰かが chonk.cpp を出した。MIT。見出しは 24GB の RTX 3090 一枚で 49.7 GiB・95B の MoE を 108 tok/s、llama.cpp の drop-in upgrade と謳う。私は README、ベンチ表、掲げている SHA-256 の receipts、パッチ一式を全部ほぐし、NemoChonk の容量も自分の目で確かめた。帳は明瞭だ。49.7 GiB は物理的に 24GB の VRAM に入らない。動いているのは hot-expert キャッシュと host RAM の offload のおかげだ。そして看板の高速化の要は、上流 llama.cpp がもう取り込んだ部分に帰する。著者自身の受控対照表でも、その既搭載版に対しては 5.2% しか残っていない。"
author: "運営チーム"
pubDate: 2026-12-19
category: 架构剖析
tags: ["chonk-cpp", "llama-cpp", "moe", "offload", "rtx-3090"]
lang: ja
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/chonk-cpp-single-gpu-95b-moe-expert-cache-offload-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


## まず合わない帳から置く

12 月 18 日、誰かが chonk.cpp を出した。MIT。見出しが派手だ。24GB の RTX 3090 一枚で NemoChonk-Nano-95B-A7B を——95B、重み 49.7 GiB の MoE を、diverse 4K 散文 108.2 tok/s。位置づけは llama.cpp の drop-in upgrade。

この数は額面で飲まなかった。49.7 GiB は 24GB の二倍強。モデルは半分すらその VRAM に満たない。だから「24GB で 95B」が本当なら、文字通りではない。仕掛けはどこだ？

README の What Fits My GPU 表の中だ。一格ずつほぐした。12GB の 3060 から 48GB の A6000 まで、mode 欄は同じ一文——GPU hot cache plus Host RAM offload。host メモリは？ 64GB 以上。要は VRAM に載せるのはこの一手で点いた一部の専門家だけで、残り重みはメモリに寝かせ、PCIe で一往復ずつ運び込む。あの 96GB の PRO 6000 だけが 100% VRAM-resident に切り替わり、ピーク 55.4 GiB。本当に全体を載せられるのはそのカードだけだ。

だから 108.2 が立つには二つ揃う必要がある。3090 と、64GB を刺した機械。これは表に書いてある。見出しにはない。稀疏 MoE をこう回すならメモリ往復は確かに前提で、そこは責めない。責めるのは、見出しがその一言もなく、一行だけ読んだ人に 24GB 一枚で足りると思わせるところだ。誤導と言えるか？ 私はそう思う。

<img src="https://img.freeaidog.com/images/blog/chonk-cpp-single-gpu-95b-moe-expert-cache-offload-guide.webp" alt="熱い専門家は VRAM、残りは PCIe 越しに host RAM へ" />

## 一手で七つしか起動しないから動く

次の数が本題だ。95B 総計、起動は 7B だけ。

NemoChonk は Mixture-of-Experts。トークンが来ると、ルータは全専門家の一部だけを点して計算し、残りはその手に関わらない。ここが動く根だ。

chonk の仕事は、点いた専門家をできるだけ VRAM に残し、点かないのをメモリに置く。そこに mtp の下書きモデルを添えて MTP-2 投機をする。一度に数トークン当て、後で検証する。README はこれを動的専門家キャッシュ、重複 PCIe プリフェッチ、選択的 prefill ストリームと呼ぶ。一手の運搬と計算が起動率で抑えられるから、回る。

稠密モデルは？ 著者自身が README に書いた。稠密は毎トークン全重みを起動するから、専門家キャッシュは一層も飛ばせない。素の llama.cpp に戻る。chonk が offload で動かせるのは稀疏 MoE だけだ。

では 49.7 はどう作った？ Hugging Face へ行って NemoChonk のプレビュー倉を掘った。safetensors 四片、BF16 合計で約 63.3 GB。README の 49.7 GiB は Q8 の本体に MXFP4 混合量化をかけた形態だ。二つの帳は合う。まず量化で 63 を 49.7 に落とし、次に offload でそれを VRAM とメモリへ二層に広げる。量化は運ぶ量を削り、offload は VRAM に載る量を削る。どちらも物理は破らない。

## 一番面白いのは、著者が自分に不利な基線も貼ったこと

速いだけでは意味がない。素のものと比べる必要がある。README の Controlled Same-Host の節を掘り出した。同一機・同一重み・三走の中央値。NemoChonk を 3090 で、素の llama.cpp の decode は 37.2、chonk v1.1 は 91.3、2.45 倍。prefill は 764 から 1532。この数は綺麗だ。

だが直後に、著者は自分不利な基線を足している。なぜ自分の顔を叩くのか？ 上流の llama.cpp はすでに `--moe-cache-fit` を本線へ入れていたからだ。その特性を有効にした素をまた基線に回すと、chonk の warm decode は +5.2% だけ。それでも 6/6 の逐トークン一致は保つ。

あの 4.39 倍は？ 新特性を入れていない古い素と比べた値だ。上流の成果をもう取り込んだ現行版を基線にすれば、伸びは一桁台へ落ちる。自分に不利な版を README まで貼る著者は、この種の倉で私は見ない。

もう一つ目を留めた点。README 末尾に External references を別枠で置き、別の prompt・別の機械で他人が出した独立数も載せ、「これは統制した直接比較ではない、自分の数と並べるな」と明記している。Sniper の節も細かい。ngram-mod は 157.8 tok/s まで出るが、出力の 52 番目で本線から分岐する。どう扱ったか？ 治るまでこれは bit-exact の宣言から外す、と。

各数は docs/receipts の SHA-256 付き receipt にくっ付いている。私は 3090 のそれと打った patch を開いて確かめ、どちらも読めて、帳も合った。不利な基線と非比較の外部数を分けて置く、その姿勢だけで、この信頼性は「何倍速い」を並べるだけの倉を上回る。

## 入れる前に、三つの現実の関門

入れ方は一行だ。curl で install.sh に流すか、Windows なら PowerShell。事前ビルドは CUDA 12.8 と Vulkan を載せ、fail-closed の SHA256SUMS と段階ロールバック付き。起動後 chonk_launch.py が VRAM 階層、メモリ余裕、CPU 数、GGUF 形式を読んで、置き方を決める。

だが本当に動くか。関門は後にある。噛む順に並べる。

最難はメモリだ。64GB 以上。無いと、その表で 12GB の 3060 級は実測 18.3 tok/s、使えたものじゃない。これはどのパッチより固い。

次は版。中身は要するに patch の重ねで、単体バイナリではない。三つを順に当て、ある llama.cpp の commit に固定し、著者の鍵は 80ca635e。上流へ戻す PR 群も付く。本線が動けば打ち直し。単体を入れるのとは訳が違う。

最後は重み。NemoChonk は Mistral 側が 12 月 16 日に挙げたプレビュー倉で、license は other。寛容な Apache や MIT ではない。商用前に LICENSE を自分で読む。ここは誰も代行できない。

倉は 137 星、12 月 18 日作成、open issue は片手で足り、中身は主に構築スクリプトで疑義じゃない。まだ新しく、コミュニティはあの数字をまだ本格的に問い詰めていない。

だから位置づけを一文で置く。稀疏 MoE 専用の VRAM 調度パッチだ。一つの消費カードで大きな MoE を齧る、という吹きを、receipts で確かめられる仕事に変えた。ただしメモリが足り、パッチが版に縛られるのを厭わないなら。乗り換えるかは、まず手持ちの機械にメモリがどれだけ刺さっているか数えること。そこが第一の関門で、3090 そのものより効く。

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/chonk-cpp-single-gpu-95b-moe-expert-cache-offload-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

