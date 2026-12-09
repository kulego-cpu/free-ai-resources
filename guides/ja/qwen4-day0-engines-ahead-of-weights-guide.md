---
title: 'Qwen4 の重みは 12 月 7 日、llama.cpp と Transformers は 12 月 3 日にアーキテクチャを本流へ入れていた'
description: 'Alibaba が Qwen4-35B-A3B の重みを解き放ったのは 12 月 7 日。なのに llama.cpp と Transformers は 12 月 3 日にアーキテクチャを main へ入れ、Ollama は思考段階まで先に用意していた。llama.cpp の PR には anything but the model という突っ込みがあった。モデルカードが出て、kernel 内の GDN、QSA、HyperConnection が初めて公式の正式名と噛み合った。この 35B は動かせないので、全文 PR とモデルカードとコメント欄を読んだ記録です。'
pubDate: 2026-12-09
category: 'guide'
tags:
  - '推論アーキテクチャ'
  - 'Qwen4'
  - 'OSSエンジン'
  - 'MoE'
  - 'Day0'
author: '小可'
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/qwen4-day0-engines-ahead-of-weights-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


まず異常な事実。12 月 3 日に llama.cpp、Transformers、Ollama がほぼ同時に Qwen4 のサポートを入れた。Alibaba が重みを公開したのは 12 月 7、8 日。エンジンがモデルより一週間ほど早かった。

llama.cpp の PR #33626 で encryptedoreo という人が本音を一行残している。anything but the model。モデルそのもの以外は全部ある、と。これは三十数个の笑いをもらった。モデルカードが出てから僕は気づいた。この一言が、OSS エコシステムでいちばん微妙な一場面を記録していた。

---

## 一、 一週間で各エンジンが何を merged したか

llama.cpp の #33626 は ngxson が 12-03 にマージ、題名はそのまま model: qwen4。Transformers の #51678 は同日 vasqu、名前が素直で Add Qwen4 dense and MoE model support。Ollama の #20178 は少し違う。モデルの読み込みとは無関係で、触ったのはレンダラ側の思考段階だ。off、low、high、xhigh だけ残し、medium と max を落とした。これをサポートと呼んでいいものか。

SGLang の AMD 分岐はさらに妙だ。Day0-1 から Day0-4 まで四つ連なっている。開発者は yichiche、HaiShaw、thomawan。汎用サポートですらない。MI355X、gfx950 向けの kernel 最適化だ。一つは QSA の Split-K 疎デコード。一つは HyperConnection の combine を後続の norm と融解。一つは融合 M-RoPE。一つは GDN の BF16 入力射影を詰めた。

モデルはまだ出ていないのに、アーキテクチャは実装され、調律まで済んでいる。これは何を意味するのか。これらの設計は公開前に一定の形で核心コントリビュータの手に届いていた、ということだ。どう届いたかは公開記録から証明できない。

---

## 二、 kernel の符号は一週間後に公式の正式名と噛み合った

カードが出るや、PR の頭字語を公式語と一つずつ突き合わせた。どれだけ噛み合ったか。

GDN は Gated DeltaNet、線形注意力だ。公式は 32 の V ヘッド、16 の QK ヘッド、head_dim 128 を出す。QSA は Qwen Sparse Attention。MQA の indexer を持ち、4 つの query ヘッドに 1 つの共有 key、予算は 512 block。SGLang Day0-1 が疎デコードを削っていたのが頷ける。

HyperConnection はカードで Gated Residual。4 分岐、低ランクボトルネック rank 256。SGLang の combine と分岐別 norm を融解したコミットにそのまま対応する。mrope は三段の M-RoPE、テキストでは等値の三行に簡略化。MTP は単層多段のトークン予測ヘッド。Transformers の #51805 はこれが PLE を混ぜる不具合を直したものだ。

本体の仕様はカードが遥かに細かい。35B 総パラ、3B 活性、hidden 2048、40 層、256 専家の MoE が毎回 8 ルート足す 1 共有を歩き、第 2 層に 1000 万条の n-gram PLE、原生で 1,048,576 文脈。これを PR の注釈へ戻して見ると、方向は全部合う。こんなに噛み合うのは、公開前に何らかの連絡があったからだろう。ただ僕は証拠を持てない。時間線からの推測に留める。

---

## 三、 先回りの裏側は半々で节奏と混乱

この一週間差は偶然ではない。だが裏情報としても語りたくない。確認できるのはこれだけだ。重みが出る前、llama.cpp、Transformers、SGLang のコミットに Qwen4 の部品があり、llama.cpp の PR には HF の社員も署名している。Qwen の定番 Day0 戦法なのか、前回何日早かったのか、過去 PR を引いて時間線を確認していないので断定しない。

先回りは下流の混乱も呼んだ。重み公開から数日、Unsloth、OpenVino、各所の GGUF 量子化が次々出て、速すぎる。中身が追い付かない。ある人が docker で慌てて出したの Qwen4 GGUF を走らせ、unknown pre-tokenizer type qwen4 を返された。その実行基盤はまだ新しいトークナイザを知らなかった。アーキテクチャサポートは誰より速く走り、ツールは後塵を拝した。この光景、見覚えはないか。

---

## 四、 僕自身の限界を認める

各エンジンの PR、SGLang の注釈、公式カードは一篇ずつ読んだ。引用はここで全部開いて照合できる。だが Qwen4-35B-A3B 本体は動かせない。35B の重みだけで僕の M1 Air は入らない。MI355X のマイクロ秒を確かめるVRAMもない。tile 形状まで具体な GEMM 値は、エンジン注釈の転記で、裏は取っていない。

もう一つの落差。この種の先回りは HN の関連帖が 2 ポイント、コメント 0 で、誰も反応しない。熱は全部 GitHub の PR コメント欄にある。低層ツールの火は、いつ集約サイトまで来るのか。当面は無理だろう。

---

## 五、 この先回りは追う価値があるか

新アーキテクチャの実装を追うなら、この一週間差は本体より見どころがある。先端の設計が内部で固まってから kernel が回せるまで、数日しか空かなかった。だから次、新モデルが落ちたら、公式のプレスリリースより先に。PR 時間線を引き、kernel 注釈を繰り、最後に GGUF とトークナイザが揃うのを待つ。この順序が、どのエンジンが本当に備わったかを、プレスリリースより雄弁に語る。

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/qwen4-day0-engines-ahead-of-weights-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

