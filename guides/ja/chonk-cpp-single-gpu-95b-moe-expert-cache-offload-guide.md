---
title: "chonk.cpp は 24GB の 3090 で 95B が動くと主張する、しかしその 49.7 GiB は VRAM に一バイトも入らない"
description: "ある人が chonk.cpp を出した。見出しは派手で、24GB の RTX 3090 一枚で 49.7 GiB・95B の MoE を 108 tok/s、llama.cpp の drop-in upgrade と謳う。私は README、ベンチ表、貼られている SHA-256 の receipt、パッチ一式を読み、モデルの重み容量も Hugging Face で確かめた。結論——49.7 GiB は 24GB の VRAM に入らない。動いているのは hot-expert キャッシュと host RAM offload のおかげで、しかも見出しの高速化の大部分は、上流の llama.cpp がもう取り込んだ機能に帰属する。著者自身の表でも、その既搭載版に対し残りは 5.2% しかない。"
author: "運営チーム"
pubDate: 2026-12-19
category: 架构剖析
tags: ["chonk-cpp", "llama-cpp", "moe", "offload", "rtx-3090"]
lang: ja
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/chonk-cpp-single-gpu-95b-moe-expert-cache-offload-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


## まず合わない算数を並べる

12 月 18 日、ある人が chonk.cpp を公開した。MIT。見出しの数字が派手だ。24GB の RTX 3090 一枚で、NemoChonk-Nano-95B-A7B——95B、重み 49.7 GiB の MoE を、diverse 4K 散文で 108.2 tok/s。位置づけは llama.cpp の drop-in upgrade。

この数はまだ飲まない。49.7 GiB は 24GB の二倍強。モデルは半分すらその VRAM に入らない。だから「24GB で 95B」が本当なら、額面ではない。

仕掛けはどこにある？

README の What Fits My GPU 表の中だ。一格ずつ読んだ。12GB の 3060 から 48GB の A6000 まで、mode 欄は同じ一文——GPU hot cache plus Host RAM offload。host メモリは？ 64GB 以上。要するに、VRAM に置くのはこの一手で点いた一部の専門家だけで、残り重みはメモリに寝かせ、PCIe で一往復ずつ運び込む。あの 96GB の PRO 6000 だけが、初めて 100% VRAM-resident に切り替わり、ピーク 55.4 GiB。本当に乗るからだ。

つまり 108.2 に要るのは二つ揃うこと——3090 と、64GB を刺した機械。表には書いてある。見出しにはない。ここは指摘してよい。稀疏 MoE をこう回すならメモリ往復は確かに前提で、そこは責めない。責めるのは、見出しがそれに触れず、24GB 一枚で足りると誤解させるところだ。

<img src="https://img.freeaidog.com/images/blog/chonk-cpp-single-gpu-95b-moe-expert-cache-offload-guide.webp" alt="熱い専門家は VRAM、残りは PCIe 越しに host RAM" />

## 動くのは一手で七つしか起動しないから

次の数が本題だ。95B 総計、起動は 7B だけ。

NemoChonk は Mixture-of-Experts。トークンが来ると、ルータが全専門家のうち一部だけを点し、残りはその手に関与しない。chonk がやるのは、点いた専門家を極力 VRAM に残し、点かないのをメモリに置く。そこに mtp の下書きモデルを添え MTP-2 の投機をする。一度に数トークン当ててから検証する。README はこれを動的専門家キャッシュ、重複 PCIe プリフェッチ、選択的 prefill ストリームと呼ぶ。この種のモデルで回るのも、一手の運搬と計算が起動率で抑えられるからだ。

稠密モデルは？ 著者自身が書いている。稠密は毎トークン全重みを起動するから、専門家キャッシュは一層も飛ばせない。素の llama.cpp の道に戻る。chonk が offload で動かせるのは稀疏 MoE だけだ。

その 49.7 はどう作った？ Hugging Face で NemoChonk のプレビュー倉の容量を確かめた。safetensors 四片、BF16 合計で約 63.3 GB。README の 49.7 GiB は Q8 の本体に MXFP4 の混合量化をかけた形態。二つの帳は合う。まず量化で 63 から 49.7 に落とし、次に offload でその 49.7 を VRAM とメモリに二層へ広げる。量化は運ぶ量を削り、offload は VRAM に載る量を削る。どちらも物理は破らない。

## 一番面白いのは、著者が自分に不利な基線も貼ったこと

速いだけでは意味がない。素のものと比べる必要がある。Controlled Same-Host の節があり、同一機・同一重み・三走の中央値。NemoChonk を 3090 で、素の llama.cpp の decode は 37.2、chonk v1.1 は 91.3、2.45 倍。prefill は 764 から 1532。

この数は綺麗だ。だが直後に、著者は自分不利な基線を足している。上流の llama.cpp は `--moe-cache-fit` をすでに本線へ入れていた。そこでその特性を有効にした素をまた基線に回すと、chonk の warm decode は +5.2% だけ。しかも 6/6 の逐トークン一致は保つ。

あの 4.39 倍は？ 新特性を入れていない古い素と比べた値だ。上流の成果をもう取り込んだ現行版に対しては、伸びは一桁台へ落ちる。自分に不利な版を README まで載せる著者は、この種の倉で私はあまり見ない。

もう一つ目を留めた点。README 末尾に External references を別枠で置き、別の prompt・別の機械で他人が出した独立数も貼り、「これは統制した直接比較ではない、自分の数と並べるな」と明記している。Sniper の節も細かい。ngram-mod は 157.8 tok/s まで出るが、出力の 52 番目トークンで本線から分岐する。著者の扱い——治るまでは bit-exact の宣言から外す、と。

私は 5.2% の当否を検証できない。回せないからだ。ただ各数は docs/receipts の SHA-256 付き receipt にくっ付いていて、私は 3090 のそれと打った patch を開き、どちらも読めた。検証可能性の作りは、「何倍速い」だけを並べる倉より堅い。

## 入れる前に、三つの現実の関門

入れ方は一行だ。curl で install.sh に流すか、Windows なら PowerShell。事前ビルドは CUDA 12.8 と Vulkan を載せ、fail-closed の SHA256SUMS と段階ロールバック付き。起動後 chonk_launch.py が VRAM 階層、メモリ余裕、CPU 数、GGUF 形式を自動で見、置き方を決める。

だが本当に動くか。関門は後にある。

まずメモリ。64GB 以上。これが無いと 12GB 級では実測 18.3 tok/s で、使えたものじゃない。

次は版。中身は要するに patch の重ねだ。三つの patch を順に当てる。ある llama.cpp の commit に固定し、著者の鍵は 80ca635e。上流へ戻す PR 群も付く。本線が動けば、打ち直し。単体バイナリを入れるのとは訳が違う。

最後は重み。NemoChonk は Mistral 側が 12 月 16 日に挙げたプレビュー倉で、license は other。寛容な Apache や MIT ではない。商用前に LICENSE を自分で読む。ここは著者が代行できない。

倉は 137 星、12 月 18 日作成、open issue は片手で足り、中身は主に構築スクリプトで、疑義ではない。まだ新しく、コミュニティはあの数字をまだ本格的に問い詰めていない。

私は 3090 を持たず、あの 49.7 GiB も下していない。上の数はすべて読み出したもので、私が再現したものは一つもない。稀疏 MoE を単一カードへ移すか否かは、まず手持ちの機械にメモリが足りるか数えてから、導入の話だ。

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/chonk-cpp-single-gpu-95b-moe-expert-cache-offload-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

