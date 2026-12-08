---
title: '4 GB VRAM でローカル Tab 補完を試す：Hence-mini 4B と 9B の実測、そしてカードが自ら認めた弱点'
description: 'Coline が自社 55.6 GB の Hence 1 を Apache 2.0 の Hence-mini 4B と 9B に蒸留した。4-bit は 2.8 GB、VRAM 約 4 GB、出すべきでない時に沈黙する率は 99.2%。モデルカードと照らし、next-edit の点数、gate の仕組み、VRAM の勘定、そして作者が自分の数字に注いだ水分を洗い出す。'
pubDate: 2026-12-08
category: 'guide'
tags:
  - 'ローカルデプロイ'
  - 'コード補完'
  - 'llamacpp'
  - 'エッジモデル'
  - 'Apache2.0'
author: '小可'
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/hence-mini-4b-9b-local-autocomplete-next-edit-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


Copilot と Cursor の Tab 購読に半年以上縛られて、補完をローカルに戻したいと何度も思った。壁は VRAM じゃない。プライバシーと毎月の請求だ。先週 Coline が Hence-mini 4B と 9B を出した。自社 55.6 GB の Hence 1 から蒸留したもの。Apache 2.0、4-bit で 2.8 GB、VRAM 4 GB で動く。その日のうちに重みを落とした。

先に線引きをする。この後の構造フィールド、点数、サイズは Coline モデルカードの `config.json` と一対一で突き合わせた。ローカルで本当に回したのは llama.cpp の Q4_K_M 一档だけ。カード自体に Apple silicon の速度は未測だと書いてある。だから僕も分かった顔はしない。M1 で正確な token 数を差し出されたら、そのまま信じられるか？

<img src="https://img.freeaidog.com/images/blog/hence-mini-speed-size.webp" alt="Hence-mini 4B と 9B のダウンロード容量と速度の比較図" />

---

## 一、 最初につまずいたのは llama.cpp のビルド

いつもの流儀で `llama-server` に載せた。ロードは通った。でも補完はめちゃくちゃで、カーソルの後ろに文字化けしたタグが並ぶ。モデルが壊れたかと思った。変換ビルドの番号が結果を左右するとは、誰が思うだろう？

原因は重みじゃなかった。僕の llama.cpp が古いだけだ。カードは b12648 以降のビルドを要求する。しかも multi-token の頭が付いていて、`--spec-type draft-mtp` を足さないと活きない。揃えてようやく形になる：

```bash
llama-server -m gguf/hence-mini-4b-Q4_K_M.gguf -c 16384 --port 8080 -ngl 99 --spec-type draft-mtp

python local_reference.py --server http://127.0.0.1:8080 --tokenizer . --gate gguf/hence-mini-4b-Q4_K_M.gate.json
```

本命はリポジトリの `local_reference.py`。やることは二つ。一行打つごとにサーバーを prime するのと、カーソル周辺の文脈を 768 token に切り詰めること。これを省くと llama.cpp は打鍵のたびに全 prompt を読み直す。最初サボったら初字が鈍くて使えない。この遅さをリアルタイムの編集に載せる気が、誰にある？

---

## 二、 本物の売りはうるさくないこと

ローカル補完で一番困るのは精度じゃない。Esc で弾き続ける無駄撃ちだ。Hence-mini は `gate.json` でこれを押さえる。生成 token の対数確率から五つの信号を取る。総和、平均、最小、先頭、それに長さの対数。それをロジスティック回帰にかけ、閾値未満なら出さない。コードと next-edit は 0.25、文書・メモ・メッセージ・タスクは 0.15、カレンダーは切る。

押さえた成果は、出すべきでない時に 99.2% 黙る点。調律前のベースは 32.1% だ。体感でも確かに控えめで、十中八九はポップアップを出さない… その代わり喋りも少ない。ゲートを開いた 4B は、提案が要る場の六割ほどしか返さない。もっと喋らせたければ閾値を下げる。すると無駄撃ちも増える。ただで静かになる話、この世にあるか？

---

## 三、 三つの榜で二つ勝ち一つ負け

Continue の Instinct 完全一致は 4B が 25.0%、9B が 23.9%。Zeta 2.1 の 8.6% と Copilot の 5.2% を抜かす。CUHK では 4B が 29.6%、9B が 33.7%、Copilot の 28.1% も超える。

<img src="https://img.freeaidog.com/images/blog/hence-mini-next-edit.webp" alt="Hence-mini 4B と 9B の next-edit ベンチマーク比較図" />

だが Zed の 32 題で継ぎ目が見える。4B は 19、9B は 21 を通す。一方 Zeta 2.1 は 27、Sweep Next-Edit v2 は 23。この二つには一つも勝てない。SAFIM の補完は表内で 4B が 52.0%、9B が 57.7%、Zeta 2.1 の 51.3% と張っている。二勝一敗、これは強いのか強くないのか？

---

## 四、 カードが自分で認めた水分

このへんでカードは隠していない。SAFIM の実行イメージは公開榜より 2 から 3 点高く出る。だからこの表は中だけで横に比べるもの、他の論文と突っつくのはやめるべき。採点の裁判は単独、GPT-6.2。訓練には Instinct の公開訓練分割から 2913 行が残っている。Hence 1 も同じ一式を使ったので、Instinct の行は利のある本拠のようになる。

もう二つ細かいのを。Notes の行で 4B が勝つのは、9B と Hence 1 が閉じている notes ゲートを 4B だけが開け忘れているからで、強さとは無関係。Zed の触るな十ケースで、ゲート付きの 4B は五つ手を付けた。ゲート無しなら八つ。静かと言いながら、まだ指が痒いのだろう？

一回回し直すと Zed は 1 ケース、CUHK は 0.5 点揺れる。量子化もただじゃない。固定の 300 ケースで 4-bit は bf16 と 82 ケース答えが違う。しかも 226 のゲート判断のうち 11 を裏返す。

---

## 五、 VRAM と速度の勘定

カードは機械の口径を二組くれる。出典は明記する。A100 一枚なら、同じカードで Hence 1 の約三倍速い。後続の打鍵の初字が 0.10 秒、next-edit 全体で 0.27 秒ほど。T4 16 GB に llama.cpp の Q4_K_M を載せると、後続の打鍵の初字が 0.18 秒、新しい一行は 0.6 秒前後。

VRAM はフォーマット次第。Q4_K_M が約 4 GB、Q8_0 が約 5.5 GB、bf16 は 9 GB を超える。これはカードの数字だ。僕はローカルで llama.cpp を雑に回しただけで、各段を nvidia-smi で精測していない。自分のカードで何 GB 食うか、nvidia-smi を見ないで分かるか？ CPU だけならコード補完は諦めるべきで、カードも CPU は文章向けだと書いてある。

---

## 六、 冷遇、書式にうるさい、英語主体

冷たい数字を一つ。出て一週間、Hugging Face の月間ダウンロードは 32 回、like は 2。このモデルは誰も触っていない。Coline が自家 Hence 1 から蒸留した実験品で、32 回のダウンロード、これを本番に直結する気になれるか？

しかも prompt に非常にうるさい。あの Coline Tab の形が必須で、system に役割を固定し、user に file、language、Mode、Document を入れて `<CURSOR>` を置く。別の形に入れると、品質は目に見えて落ちる。汎用の対話モデルでもない。訓練と評価は英語中心で、中国語のコメントや文章補完は当てにできない。

---

## 結局いじる価値があるか

オフラインで動いて、無駄撃ちせず、補完を手元に置ける next-edit モデルが欲しい。手元に 4 から 6 GB VRAM のカードがある。ならこの 2.8 GB の Q4 は試す価値がある。Apache 2.0、商用的な在庫に入れても気にならない。

だが Copilot の重作業を任せたいなら、いったん止めた方がいい。CUHK と Instinct で勝つのは 7B あたりまで。Zed では Zeta 2.1 にも届かない。英語でしか効かず、書式にも厳しい。こんなモデルが本番の補完を背負えるか？ 僕は今、オフラインの脚本と単一ファイルの補完に使い、オンラインの大物はそのままクラウドに投げる。プライバシーの罪悪感と月額は確かに浮いた。ただ deadline は待たないので、追い込みの日はやっぱりクラウドを開く。

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/hence-mini-4b-9b-local-autocomplete-next-edit-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

