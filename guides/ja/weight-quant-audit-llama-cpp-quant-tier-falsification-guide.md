---
title: 'weight-quant-audit を M1 Air で検証した、llama.cpp の量子化ランク選びの定番手をほぼ反証した'
description: '12 月 7 日作成、8 日 push、0 star、watcher 1、issue 0、commit 1。名前はツールを謳うが中身は Python 12,268 行と 15MB の committed JSON。GPU の計測値は再現できない、評価は llama.cpp の server-cuda イメージに乗り、Track 1 の 35B は 2×24GB を要求する。だが倉庫の検証に GPUは要らない。M1 Air でソースを clone し、part_a の CUDA アサートを読み、pyproject が torch を cu128 に張り付いているのに当たり、gh が無く curl に切り替え、committed JSON を python で割って再計算した。SVD の 0.015%、最終層の 153% から 216% は自分が弾いた数字だ。作業過程、自分の反証、Mac で今も使える二つのレシピを書く。'
pubDate: 2026-12-10
category: 'guide'
tags:
  - 'llama-cpp'
  - 'GGUF'
  - '量子化ランク'
  - '実作業検証'
  - '負の結果'
author: '小可'
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/weight-quant-audit-llama-cpp-quant-tier-falsification-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


12 月 7 日作成、8 日 push。0 star、watcher 1、issue 0、commit 1。リポジトリは weight-quant-audit。0 star、なぜわざわざ開くのか。この先を見てほしい。

名前はツールを謳う。開くと Python 12,268 行、15MB の JSON をそのまま repo に commit、テストは 4 ファイルだけ。焦って star は押すな。

GPU の計測値は再現できない。評価一式は llama.cpp の server-cuda-v1.1.1 イメージの上で動く。Track 1 の Qwen4-35B-A3B は VRAM を 2×24GB 喰う。手元は M1 Air 一台だけ。

だがこの repo の検証に GPU が要るか？要らない。clone、ソース読み、JSON 分解、再計算。全部 Air でやった。まず作業を並べる。

---

## 一、 ノートでやったこと

`git clone --depth 1` で落とす。`wc -l *.py` は 12,268 行を数える。`ls results/` には committed の json、csv、png が並び、RESULTS.md が三本。これだけで、ちゃんと実験を回した人間だと分かる。被せ物ではない。

`part_a_audit.py` を読む。15 行目で `CUDA_VISIBLE_DEVICES` を空にしている。152 行目では CUDA が無いことを assert までしている。Part A はわざと CPU 専用にしてあり、この節はあの Air で本当に回る。

注目度を知りたくて、癖で `gh api` を叩いた。`zsh: command not found: gh`、この機械に GitHub CLI が無い。回り道。`curl` で `api.github.com` を叩き、star 0、fork 0、watcher 1、open_issues 0、作成 12-07、push 12-08 を取り出した。一日ちょっとの個人 repo、まだコミュニティは見ていない。

一番削れる落とし穴は `pyproject.toml` にある。torch の源を download.pytorch.org の cu128 index に貼り付けている。README の通り `uv sync` すると、Mac は CUDA の wheel を取りに行って落ちる。Part A を動かすには、先に torch を CPU か MPS のビルドへ張り替えないといけない。README はこれに触れたか？無い。依存を読んで初めて当たった。

最後にモデルには触っていない。だが `results/` の生 JSON を python で開いて、何個かの要の数を自分で弾いた。この先は README の転記でなく、データから掘った値だ。

---

## 二、 自分で再計算した反証

作者は Hessian 重み付き SVD-LoRA を推していた。`part_c_part3_pareto.json` を開き、Llama IQ3_S の pareto_table を見る。土台は 3.6823 GB、wiki の Mean KLD 0.09733。

top6 r=16 の SVD-LoRA は 3.376 MiB 足す。弾くと Mean KLD は 0.097345、差は **+0.015%**。動いていないの同じ。全層 r=16 はもっと酷い。良くて横並びだと思っていた。18 MiB 足して Mean KLD は逆に **3.1%** 上がる。18 MiB が無駄、純マイナスだ。README は "flat/worse" と曖昧に濁すだけ、この数は自分が表から引いた。

次は `part_c_g3_layer_ablation.json` で深さの集中を確認する。作者は最終層 blk.31 の ffn_down だけ q6_K に上げ、弾くと down_l2_eq の低減幅の **153.2% と 215.8%** を再現する。対照に第一層 blk.0 を同じバイトでやると、down_l2_eq 比 **+12.33%**、むしろ悪い。誤差は深い層に詰まる。これは生 JSON から独力で再現した。

attention の gauge rebalancing はどうか。作者は各層 QK と VO の Frobenius 差を厳密な GQA で均す。FP32 KL は 8.85e-12 に落ち、Top-1 100%。無損の並べ替えに見える。ところが Q4_K_M と Q2_K の Mean KLD 差は -1.05% から +0.54%。全部標準誤差の一倍以内。なぜ空振りするか。k-quant は 32 要素ごとに独立した scale を持つので、スカラーの再配置は sub-block の scale に丸ごと飲まれる。もう一つ弾くと、q/k/v/o は Qwen2.5-7B の 10.79%、SwiGLU MLP が 87.40%。この程度の揺すりでは波が立たない。

Hadamard の残差流回転はもっと酷い。作者のデータで 48/48 が全て悪化した。Llama は 11.5% から 199.1% 上がり、Qwen は 13.8% から 115.0%。彼はこれをガウスのノイズフロアの罠と呼ぶ。回転は imatrix の対角異方性を潰し、Qwen の ffn_gate/up の max/median が 42,994 から 8.4 に落ちる。無損の FP32 RMSNorm を量子化重みに畳み込み、ノイズエネルギーが 1.31 から 1.91 倍になる。Hadamard は定番の効き手ではなかったのか。作者が一度回して自ら叩き落とした。

---

## 三、 Mac でまだ効く二つ

一つは、診断駆動のネイティブ `--tensor-type`。一言でいうと、IQ3_S の最後の数層 ffn_down を q4_K へ手動で上げ、丸ごと一段は上げない。作者は Llama を top6、31、30、29、28、27、26 と並べ、この 6 層が層全体の誤差和の 73.15% を占める。Qwen では L27/26=q4_K を選び、22.3 MiB だけで wiki KLD が 4.83%、Code が 10.95% 下がる。対照に IQ3_M へ一段上げると 71 から 98 MiB かけて、返りは -1.80% から +3.19%。

同じバイト予算で、一、二層の手動が一段の総上げに勝つ。これは M1 に落とせる。`llama-quantize` は Metal でそのまま走り、3090 は要らず、IQ3_S に最後の二層 q4_K を自分で再現できる。

二つは、ランク選びを PPL でなく KLD で見る事。作者は Qwen4-35B を BF16 から UD-Q2_K_XL まで刻んだ。BF16 の wiki PPL は 7.4062、UD-Q2_K_XL は逆に低く 6.9497。

PPL が下がった、喜ぶべきか。違う。同じ段で Top-1 agreement は 100% から 86.04% に落ち、Mean KLD は 0 から 0.1223 nats に上がる。理屈は簡単、量子化は logits の分布を平らにならして、低確率の token を持ち上げる。log-likelihood はよく見えるが、top-1 はとっくに外れている。PPL だけ見て段を選ぶと、ほぼ一度は騙される。なのにコミュニティの多くの段位表は PPL で並んでいる……

---

## 四、 その上流のバグ、自分は半分しか信じない

作者の報告では、`--tensor-type` で ffn_down を一層だけ上書きすると、llama-quantize 内部の 3 で割った余りのカウンタがずれ、本来 Q6_K の下流の層が黙って降格する。避け方は一層だけ pin せず、ffn_down を全部まとめて pin する事。

llama.cpp の master から `tools/quantize/quantize.cpp` を引き、980 行。`--tensor-type` が張量名の下文字列で一致するのは確認した。だがあの 3 余りのカウンタは今の master では直接見つけられず、彼が固定した v1.1.1 向けの話だろう。だからこれは作者の報告として載せ、自分の保証にはしない。Air で ffn_down を触るなら、安全には全部 pin がいい。

---

## 五、 自分の線引きと結論

範囲を引く。ソースは clone した、part_a の assert は読んだ、cu128 の落とし穴には当たった、API は curl で叩いた、results の JSON も割って再計算した。SVD の 0.015%、深さの 153% から 216% は、この Air で弾いた値で、君も手順を辿れば再現できる。

Part A を実走したか？torch の源を張り替えていない、走らせていない。Part B と C？素通し。llama.cpp？コンパイルしていない。だから attention と Hadamard の幾つか、PPL の一組は、作者が commit した結果で、自分の再現ではない。JSON から割れる物は全部弾き直し、GPU 上の幾つはカードが無いので作者の数に従う。線はここだ。

彼は段選びの仕事をやったが、入れられる CLI にはしていない。負の結果集にコードの附属を付けた物に近い。作者は README で、肯定的な発見、反証した仮説、負の結果を等量で報じると明言している。この検証は、JSON を一時間齧る値打ちがあるか？

Hadamard と SVD-LoRA を一つずつ潰して、なお "R1 fails 48/48" と書く repo は多くない。0 star のまま置いてある、要る分だけ持って行け。手に M1 があれば、IQ3_S に q4_K の配方をまず自分で一発試すか、面倒で unsloth の既製の UD 段に逃げるか。

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/weight-quant-audit-llama-cpp-quant-tier-falsification-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

