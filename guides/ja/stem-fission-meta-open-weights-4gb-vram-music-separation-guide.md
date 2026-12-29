---
title: "Stem Fission は分離器を自己教師なしの音楽基盤モデルに繋いだ——4GB の VRAM で端側に載る"
description: "Meta が公開した Stem Fission は、MUSDB18-HQ の四トラックで平均 cSDR 14.97 dB、四つとも過去の公開学術ベースラインも商用製品も上回ると主張する。README、HF のモデルカード、arXiv 抄録、ソースを突き合わせた結果、勘所は PupuM2D という自己教師なしの音楽基盤にあり、小さな 444M モデルは 4GB VRAM での端側分離を謳っていた。"
pubDate: 2026-12-29
author: "運営チーム"
category: "架构剖析"
lang: ja
tags: ["Stem-Fission", "Music-Source-Separation", "Meta", "Open-Weights", "Local-AI", "PupuM2D"]
featured: true
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/stem-fission-meta-open-weights-4gb-vram-music-separation-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


<img src="https://img.freeaidog.com/images/blog/stem-fission-self-supervised-architecture.webp" alt="Stem Fission のパイプライン、MUSDB18-HQ の cSDR 比較、3 段階のチェックポイント" />

Meta が今週 Stem Fission をオープンソースにした。読みようは「ローカルで歌を抜く」への宣戦布告だ。抄録は強い。MUSDB18-HQ の四トラックで平均 cSDR 14.97 dB、四つとも過去の公開された学術ベースラインも商用製品も上回る。耳のブラインド評価では、分離結果は本物の分離音とほぼ同格だという。大風呂敷だ。それでもコードも重みもエンコーダまで MIT。小さい方は 444M で、4GB の VRAM に載ると謳っている。この数字は論文、HF のカード、ソース、作者の HN 返信と突き合わせた。全部辿れる。

## 勘所は PupuM2D

いつもの音楽分離は、素直な教師ありだ。ミックスと、対応するクリーンな分離音を山ほど組にして学ぶ。詰まりは物理にある。分離音付きの高品質マルチは極端に少なく、ネット上にはミックスだけが無数に転がっている。その壁がずっと立っている。

Stem Fission は壁に突っ込まない。迂回する。まず自己教師なしの音楽基盤 PupuM2D を、分離音が一つもない大量の曲で事前学習する。その基盤が取り出す特徴に、分離器を condition させる。ややこしく聞こえるが一文だ。沢山の歌を聴いた、でも拆解き方は誰も教えたことがない表現が、拆解きは知っている、だが歌をあまり聴いていない分離ヘッドを導く。

消融もちゃんとやっている。基盤、エンコーダ規模、帯域数、時間文脈を、一変ずつ差し替えて測る。付録の表は伸びていて、私は半分で見飛ばした。だが向きは読める。最先端を名乗る根拠は、この「自己教師表現を教師ありタスクに流し込む」筋にある。モデルを大きくしたからではない。なぜ新状態と言えるのか。分離音付きデータは貴重で、無標識のミックスは誰でも拾える。拾えるほうに力を投じたからだ。

## cSDR の数字を一行ずつ当たった

抄録は MUSDB18-HQ の四トラック基準。伝言ゲームで水増しされると困るので、数値はそのまま写す：

```text
平均 cSDR：14.97 dB
ボーカル 15.30 ／ ドラム 16.84 ／ ベース 15.68 ／ その他 12.05
最も厳しい joint museval 条件でも 14.48 dB
作者いわく各トラックとも既存の公開ベースラインと商用を上回る
```

ベース 15.68 はボーカルより低く見える。これは出来が悪いのか。いや。`other` は MUSDB で元々いちばん難しく、12.05 しか出ていない。四トラックを横で較べても意味が薄い。見るべきは、同じ基準で他の連中が報告した値より何 dB 上かだ。筆頭は Reuben Dunn ら五人、論文名は `Source Separation Using Pre-learned Embeddings`。HF のカードで一行確認した。エンコーダの重みは PupuM2D 由来で、こちらも MIT で出る。

## 端側で、あの小カードは回るのか

ここが私が本当に気にしている所だ。HF のカードは三段階のを素直に並べている：

```text
v1-Large   1034M  容量 4.1GB  bf16 で VRAM 約 7GB   既定
v1-Small    444M  容量 1.8GB  bf16 で VRAM 約 4GB   Large の約 40 倍速
dereverb    909M  容量 3.6GB  入力は分離済みボーカル、残響を剥がす
```

使い方はコマンド一発。私は `uv` を使う。なければ README の `pip install git+` でもいい：

```bash
# Python 3.11 以上、README は GPU を強く推奨と明記
uv tool install --python 3.12 git+https://github.com/facebookresearch/stem-fission

stem-fission song.wav                              # 声/ドラム/ベース/その他に分離
stem-fission one.flac --stems vocals --quality medium
stem-fission song.wav --model v1-Small --device cuda --output-dir stems
```

ソースを当たると、入口は `stem_fission.cli:main`。`--stems`、`--quality`、`--model`、`--device`、`--output-dir` は全部噛み合う。`--device` があるから、既定は CUDA に置くが、他所へ向けられる。

一つ、名指ししておきたい穴がある。README は「WAV はそのままで、Flac や Mp3 だけ TorchCodec のシステムライブラリが要る」と書く。ところが `pyproject.toml` では `torchcodec>=1.0` が基礎依存にべた書きだ。WAV だけでも、インストール時にそれは回避できない。「そのまま動く」は現実に少し綺麗すぎている。README の外を読まないと、この綱引きは見えない。

VRAM の見方も雑にできない。あれは bf16 の標称値で、論文にはカード別の曲線がない。重み 1.8GB、推定 4GB。帳面なら余る。だがもっと小さいカードに詰めたり、CPU や MPS で走らせたりした場合、通るか、1 曲どれ位の時間がかかるか、作者は測っていない。そこは batch と精度を自分で振って詰めるしかない。私が代わりに表でっち上げるわけにはいかない。

## 何を分離しないのか、そして私がbookmarkする理由

声の四分類。それだけ。kick はドラムのトラックに入ったままで、バスドラもスネアもハイハットも分かない。これは作者が HN で自ら認めている。per-instrument 分離は来るのか、界隈が好む Roformer のように気軽にファインチューンできるのか、という質問に、返ってきたのは「細かい声部は次の版で検討」だ。扉は開けた、期限は出さない。もう一つ、リポジトリは動く参考実装であって、kernel を詰め上げた版ではないと、作者自身が書いている。つまり公称の速度は床値だ。後続の社区最適版と較べるとき、これを敷きに置いてほしい。

今すぐ載せる価値は？カード次第だ。6GB 以上を持っていて、カバーや素材用にローカルで歌を抜きたいなら、試す価値はある。ハードルは確実に下がった。要するに、今は捨て値の 4GB カードでも曲をきれいに分離できる。それだけの話で、悪くない。

まだどこまで下げられるか。一つ賭ける。三か月以内に誰かが v1-Small を 2GB 未満に量子化して出す。それも多分 Meta ではない——Roformer 界隈は公式より手が早い。半信半疑なら、少ししてからこの稿を掘り返してほしい。いま手元のカードはどれだ？言ってくれれば、この表で Small が足りるか一緒に算数する。

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/stem-fission-meta-open-weights-4gb-vram-music-separation-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

