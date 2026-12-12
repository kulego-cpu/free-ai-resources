---
title: "Nanbeige4.3-3B を分解する：3B のループ変圧器が、なぜ重みを 2.60 GiB に詰めて 512K を名乗れるのか"
description: "公式 GGUF は Q4_K_M を 2.60 GiB、コンテキスト 512K と掲げる。config を引き、KV cache の帳簿を自分の手で検算した——「8GB で動く」の本当の代償は、重みではなく KV の行にある。"
author: "FreeAI Hub 運営チーム"
category: "架构剖析"
pubDate: 2026-12-12
tags:
  - "Nanbeige"
  - "GGUF"
  - "QAT"
  - "KV cache"
  - "llama.cpp"
  - "looped transformer"
featured: true
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/nanbeige43-3b-qat-gguf-looped-transformer-8gb-kv-reality-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


<img src="https://img.freeaidog.com/images/blog/nanbeige43-3b-architecture.webp" alt="Nanbeige4.3-3B の設計とVRAMの帳簿" />

同じ HF カードに二つの数字が並んでいる。`Q4_K_M` の重み 2.60 GiB、コンテキスト最大 512K。一目で怪しいと思った。3B のこの体格で 512K を名乗り、8GB のカードに収まる気か。この二つを並べると、中身が本当か、あるいは帳簿を計算しないすきに文案が賭けているか、どちらかだ。

三份の README と `config.json` を全部引き込んだ。あの 2.6G の重みを落としてサーバーは立てていない。確かめたのは速さではない。掲げた数字が筋を通しているかだ。結論を先に置く。通している。ただし「8GB で動く」の水増しは、重みの行ではなく KV cache の行に潜んでいる。

## 3B をどう膨らませるか

まず設計。これが越級の根だ。`config.json` の `num_hidden_layers` は 22、その隣に `num_loops` が 2 とある。これは Looped Transformer で、同じ 22 層を推論時に二周させる。積層の深さをループで買い替える形だ。見かけ上 44 層、重みは一份だけ。埋め込みを除いて 3B が、なぜ 9B や 15B の一桁に渡り合えると言い張れるのか。パラメータ量ではない。この loop だ。

注意力の欄も、節約の筋と噛み合う。query ヘッド 48、`num_key_value_heads` は 8 のみ、標準の GQA で KV を六分の一に削る。`rope_theta` は 1.2e8 まで振ってある。これは超長コンテキスト向けの回転周波数で、4K の小モデルが使う値ではない。

学習側が掲げるのは OPD、On-Policy Distillation。自社のもっと大きい 33B から蒸留し、SFT と RL の間に挟んだ。スコアは全て公式の自己申告・thinking モード、41 のベンチをカバーする。私は長い手順の項を特に見た。Terminal-Bench 2.1 は 68.57。SWE-bench Pro は 67.85。DeepSWE は 21.24。同じ行の ≤4B 基準を見る。DeepSWE は大半が 0 から 0.88 の間を這っている。この差は……確かに刺さる。

一つ言い添えておく。相手の欄は公式カードでマスクされた仮名になっている。どれが市販のどの機種かまでは、私は断定しない。カードが示した相対位置だけを引く。数字は走らせた本物だと信じる。ただ、どう枠をとり、どの列を空けたかは、ベンダーの手捌きだ。

## 私が検算した KV の帳簿が要点

重みのサイズは表の帳簿だ。実際に VRAM を喰うのは、コンテキスト側の KV だ。config の実値で手で検算した。22 層、KV ヘッド 8、`head_dim` 128、FP16 で 1 値 2 バイト。結果はこう。65K コンテキストなら KV cache は約 5.50 GiB。512K まで振ると約 44.0 GiB。

わかるか。Q4_K_M の重みは 2.60 GiB しかない。だが 65K を実際に開き、KV を既定の FP16 のままにすると、cache だけで 5.5G、重みを足して 8.1G に走る。あなたの 8GB カードは、モデルを積んで OS の余裕を引いたあと、KV が膨らんだ瞬間に突き破られる。これは「2.6G の小モデル」が見せる錯覚から、けた一つ分ずれている。

だから公式の量子化 KV cache は飾りではない。README の表は Q4_K_M の学習目標を `K: q5_1, V: q5_1` と載せている。私の式で畳み込めば、65K の KV は 5.5G から約 1.9G に落ち、重み 2.6G と合わせて 4.5G 前後。8GB カードがこれで初めて数万 token の長会話に届く。「8GB で動く」は、KV も一緒に量子化されて初めて本当になる。あの `-ctk q5_1 -ctv q5_1` を付けず、既定の FP16 で長コンテキストに突っ込めば、弾けるのは自分だ。

512K はどうか。FP16 なら cache だけで 44G、Q8 でも 22G。これはノートPCの仕事ではなく、データセンターの VRAM の仕事だ。512K を掲げるのは誇張ではない。ただそれは別の枠のハードで、「2.60G の重み、8GB で動く」とは場がまるで違う。自前のゲーミングノートで 512K を丸呑みする絵は描くな。

## ローカルで起こす、そして食べられない加速

道は広い。Ollama に四段階が揃う。いちばん楽な一本：

```bash
ollama run nanbeige/Nanbeige4.3-3B:q4_k_m
```

llama.cpp はこの形。`llama.cpp >= v0.4.0` で、nanbeige のアーキテクチャ対応をコンパイル済みである必要がある：

```bash
llama-cli -hf Nanbeige/Nanbeige4.3-3B-GGUF:Q4_K_M \
  --jinja -ngl 99 -fa on -c 32768 \
  -ctk q5_1 -ctv q5_1 \
  --temp 0.6 --top-p 0.95 --top-k 20 \
  --chat-template-kwargs '{"enable_thinking": true, "preserve_thinking": true}'
```

`-fa on` に `-ctk`/`-ctv` を添えて、初めて量子化 KV が効く。上の帳簿が、なぜ要なのかを示している。ツール呼び出しは公式が `tool_call_format="xml"` を勧める。agentic 用途の温度は 1.0、単問答で 0.6 に落とす。

もう一つ、DFlash2 は別枠で語る価値がある。普通の自己回帰ドラフトではなく、block-diffusion のドラフトだ。公式では一周に錨 1 と候補 7、GSM8K の受理長 6.15、MBPP 6.12、総合 4.49、無損失・出力分布は元モデルに揃うと報じる。美味しそうに聞こえる、だろう？

落とし穴は接続にある。DFlash2 が用意するのは二路だけ。SGLang と vLLM。vLLM 側は `vllm serve` に `--speculative-config`、さらに `--gpu-memory-utilization 0.8`。つまり llama.cpp や Ollama、個人機で一番楽な道では、この拡散ドラフトの復号加速は食べられない。その速さが欲しいなら vLLM か SGLang に載せ直す、それは普通まともな GPU を意味する。新しい設計で私が何度も突き当たる癖と同じだ。論文の加速数字と、本当に使う経路が、先にこちらを選別してくる。

## 誰に向くか

8GB のカードが一枚、コードを書き道具を使い、しかも数万 token の長会話を保つローカル agent が欲しい。この Q4_K_M に量子化 KV、これは本物の足場であって、お絵かきの餅ではない。4.5G 前後の占有で、余裕も残る。

512K に心を揺さぶられ、ノートPCでコードベースを丸ごと飲み込むつもりなら、目を覚ませ。あれは 22G から 44G の KV の世界だ。DFlash2 の数倍の復号提速を奪いたいなら、まず vLLM か SGLang を立てろ。llama.cpp の道には、まだ席がない。

この記事では、重みを落としてサービスを起こしていないし、実測の tok/s も取っていない。だから吞吐は報告しない。私がやったのは別の一件だ。`config.json` の実値を KV の式に一度通し、この主張が帳簿として合うか検算した——2.60G の重み、8GB で動く、さらに量子化 KV。合う。長い手順のスコアはベンダー自己申告として引き、再現はしていない。

自分で見極めるなら、三点を順に核えばいい。Q4_K_M は本当に 2.60 GiB か。その上に Q6_K 3.47、Q8_0 4.13、BF16 7.77 が並び、全て載っている。`num_loops` は本当に 2 か。`-ctk q5_1 -ctv q5_1` を開いた後、あなたの 8GB カードが、欲しいコンテキスト長に耐えるか。最初の二つは HF のファイル一覧と config に並んでいる。三つ目は、あなたのカードしか答えられない。

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/nanbeige43-3b-qat-gguf-looped-transformer-8gb-kv-reality-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

