---
title: weight-quant-audit アーキテクチャ探訪：0 star リポジトリの committed データで llama.cpp の定番量子化テクを一枚ずつ否定する
description: 12-07 作成、commit は一つ、0 star。名前は audit、中身は 11,868 行の Python に results ディレクトリごと放り込んだ代物。自分は clone して生 JSON を再計算した。定番の三手は自分のデータで潰れた。Mac で本当に動く二手は第三節に置いた。
pubDate: 2026-12-10
author: FreeAI Hub 運営チーム
category: 架构剖析
tags:
  - llama-cpp
  - GGUF
  - quant-tier
  - negative-result-audit
  - source-teardown
  - architecture-notes
featured: false
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/weight-quant-audit-llama-cpp-quant-tier-falsification-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


まず位置づけを。weight-quant-audit は導入できる CLI ではない。コード付きの負結果レポートだ。llama.cpp 界隈で一番回る量子化の選び方を一枚ずつ走らせ、負けた方も書いたし、勝った方も同じ README に並べた。

その姿勢だけで分解する値がある。だから自分は clone し、ソースを読み、pyproject にぶつかり、results の JSON を開いて再計算した。下の数字は全部リポジトリ内の値と対応する。

<img src="https://img.freeaidog.com/images/blog/weight-quant-audit-architecture.webp" alt="weight-quant-audit の出典・監査パイプライン・判定を三層で示した図" />

## 一、このリポジトリは何で、どう検証したか

作成 12-07、最後の push は 12-08。0 star、watcher 一人、issue ゼロ、commit 一つ。0 star なのに、なぜ開く価値があるのか。読んでくれ。数を取りに自分は普段 gh api を叩くが、この機械には GitHub CLI が無く、zsh が command not found を返す。回り道して curl で api.github.com を叩き、star 0、fork 0、created 12-07 を取った。

開いて規模を見る。名前は audit、実態はトップレベルの Python 16 ファイル、自分で数えて 11,868 行。加えて results ディレクトリごと json、csv、png、RESULTS.md 三本まで commit してある。モデルの重みは入れず、生の計測データだけを入れた。ここが肝で、N 卡を触らずに再検証できる。

最初に安心できたのは part_a_audit.py。三行目のコメントが Strictly CPU-only と縛る。十五行目で CUDA_VISIBLE_DEVICES を空にし、152 行目は `assert not torch.cuda.is_available` の硬性アサーション。この三重ねで Part A は CPU から逸れられない。意図的に CPU 専用で作ってある。

一番きつい落とし穴は pyproject.toml。20 から 24 行で torch の源を download.pytorch.org/whl/cu128 に釘付けだ。README のまま uv sync をかけると、Mac は CUDA のホイールを取りにいって壊れる。Part A を走らせるには先に torch を CPU か MPS のビルドへ差し替えないといけない。README はこれを書いていない。自分は依存を読んだときにぶつかった。

## 二、それ自身のデータで否定された定番三手

一手目、Hessian 重み付きの SVD-LoRA。作者はこれを推していた。誤差の大きいテンソルに低秩の当て布をして品質を買う筋書きだ。part_c_part3_pareto.json を開き、Llama IQ3_S の pareto_table を見る。土台 3.6823 GB、wiki Mean KLD 0.09733。top6 r=16 で 3.376 MiB 足し、再計算すると Mean KLD は 0.097345、動きは **0.015%**。要するに動いていない。全層 r=16 はさらに手厳しく、18 MiB 足して Mean KLD が逆に **3.1%** 上がる。バイトを食って品質は戻る。この当て布、何のためだったのか。README 自身は flat/worse と曖昧に書くだけ。この二つの百分率はこちらが表から掘り出した。

二手目、attention の gauge rebalancing。作者は各層の QK と VO の Frobenius 規範を精密な GQA で均す。qwen25_7b_rebalance_audit.json の equivalence 節で FP32 の mean_kl_nats は 8.85e-12。top1_agreement は 100%。完全に無損、棚ボタに見える。ところが k-quant を通すと正体が落ちる。Q4_K_M と Q2_K の Mean KLD 差は -1.05% から +0.54% だけ。すべて一倍の標準誤差に収まる。なぜ崩れるのか。k-quant は 32 要素ごとに独立した scale を持つから、こちらのスカラー再配置はサブブロックに一枚ずつ呑まれる。割合も数え直す。Qwen2.5-7B で q/k/v/o は 10.79% のパラメータ、SwiGLU MLP が 87.40%。一成に満たぬ所が無損でも、全体を動かせない。

三手目、QuaRot の Hadamard 残差回転。界隈の評判はほぼ無損、そのまま入れろ、だ。このリポジトリは weight-only の k-quants で走らせ、**48/48 すべて悪化**を出した。Llama は 11.5% から 199.1%、Qwen は 13.8% から 115.0%。機構まで掘っている。回転は imatrix の対角異方性を平坦化し、Qwen の ffn_gate/up max/median が 42,994 から 8.4 へ落ちる。これは全テンソルをガウスのノイズ床へ押し込むのと同じだ。無損の FP32 RMSNorm も量子化重みへ畳り込み、ノイズエネルギーが 1.31 から 1.91 倍になる。作者はこれを Gaussian Noise-Floor Trap と呼ぶ。無損と countless チュートリアルに書かれた看板手が、どうして weight-only で転けたのか。

## 三、ぐるっと回って Mac で本当に動くのは二手だけ

一手目、診断で導く native の `--tensor-type`、全体を一段上げないこと。作者は part_c_g3_layer_ablation.json で誤差が深層に集まる所を割り出した。最後の層 blk.31 の ffn_down だけを q6_K へ上げる。結果、層全体 down_l2_eq の降幅のうち 153.2% と 215.8% を、一層で再現してしまう。第一層 blk.0 を対照にすると？同じバイトで逆に 12.33% 悪い。では誤差はどこに載るか。深層だ。top6 層だけで層毎誤差総和の 73.15% を食べる。配方は一行。IQ3_S で誤差の大きい ffn_down を 1 から 3 個、q4_K へ手動で上げる。7.4 から 22.3 MiB だけ、GPU の追加コストはゼロ。それでも全体を IQ3_M に上げると 71 から 98 MiB を食う。同じ利得でバイトは 4 から 8 分の 1。Qwen の L27/26=q4_K は wiki KLD -4.83%、Code -10.95%。全体を上げた IQ3_M は -1.80% から +3.19% にすぎない。これは M1 で自分で検証できる。llama-quantize は Metal で走る、3090 がいらない。

二手目、選び目は PPL でなく KLD を見る。Track 1 は Qwen4-35B-A3B で丸ごとの量子化梯子を回した。BF16 の wiki PPL 7.4062、UD-Q2_K_XL は逆に低い、6.9497。PPL が下がった、嬉しいか。いや。同じ段で Top-1 agreement は 100% から 86.04% に落ちる。Mean KLD は 0 から 0.1223 nats へ増える。量子化は logits 分布を潰し、低確率の token を持ち上げる。log-likelihood はよく見えるのに top-1 はとっくに外れている。PPL だけで選べば、一回は騙される。界隈のランキングの多くが、まさに PPL で並べている。

## 四、上流のバグは作者の報告として引く

README は llama-quantize の内部バグを報告している。`--tensor-type` で ffn_down を一つだけ上書きすると、llama-quantize の `i_ffn_down % 3` カウンタがずれる。結果、本来 Q6_K の下流層が黙って Q4_K へ落ちる。回避は ffn_down を全部まとめて pin すること。

このバグは今も master にあるか。自分はできる限り確かめた。llama.cpp master の tools/quantize/quantize.cpp を取り、980 行。`--tensor-type` は名前の部分一致で決まるのを確認した。だがあの mod 3 のカウンタは、今の master では直接見つけられなかった。作者が釘を打つのは server-cuda-v1.1.1。このバグは概ねその版本の調度だけを突いている。だから作者の報告として引き、口径をはっきり書く。master では未確認、v1.1.1 で作者が再現。Air で ffn_down を触るなら、念のため全部 pin。コストはゼロだ。

## 五、口径、境界、そして自分の判断

まず測りの条件を並べる。ここがこのデータを使える理由だ。eval は全部、作者の Docker 内の llama.cpp を走る。イメージの tag は server-cuda-v1.1.1。これは llama.cpp の発布番号ではなく、イメージのラベルだ。だから公式の releases ページを探しても出てこない。コマンドは `llama-perplexity --chunks 64 -c 512 --kl-divergence` に固定。各コーパス 64 × 255 = 16,320 の採点 token。基準は精密な BF16 logits。コーパスは二路、WikiText-2 と一段の本番 Python コード。機械の側は RTX 3090 を一枚。README は正面の発見・否定された仮説・負結果を等量で載せると明記している。

ソースも、メタデータも、results の JSON も全部下ろして突き合わせた。第二、三節の百分率は、落としたテンソルから自分で再計算した数で、README を写したものではない。README の本文は flat/worse と曖昧。0.015% や +3.1% の反転幅まで出すには表を自分で掘る必要がある。clone して同じ手順を踏めば数は合う。Track 2b と Track 1 の GPU 走りは、committed の JSON を引いたもので、自分が 3090 で回し直したのではない。境界はここだ。

自分の判断。このリポジトリは選び抜く仕事を作り切った、なのに導入口の CLI にはまとめていない。定番手を一枚ずつ検分する報告書に近い。負結果を隠さない。48/48 全滅、そのまま書く。それだけで 0 star の位置より値打つ。JSON を一時間齧る価値はあるか。自分は齧り終え、落ちるものだけ選んで渡した。

自分が次に試すのは、IQ3_S の最後数層 ffn_down を q4_K へ上げること。バイトは 4 から 8 分の 1、KLD も下がる。これは 3090 不要、M1 で動く。Hadamard のワンクリック無損と、PPL 一本の順位付け、その二つの穴はこのリポジトリの実測データが代わりに踏んでくれた。選び目は今は KLD だけを信じる。PPL は買わない。

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/weight-quant-audit-llama-cpp-quant-tier-falsification-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

