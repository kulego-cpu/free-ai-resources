---
title: "llmfit は「この機械でどのモデルが回るか」を一行にする：24702 件のモデルDBと、公開されている推定前提"
description: "ローカル選型でいちばん時間を食うのは、たいていダウンロードではなく、この機械が耐えるかどうかの判断だ。llmfit はメモリ帯域から換算し、21.6MB をビルド時に埋め込んだモデルDBと、数値ごとの前提まで一緒に差し出す。リポジトリを clone して core の分割、how-it-works、プラットフォーム対応表、CHANGELOG を読んだ。効率係数 0.55 が何を織り込んでいるか、帯域が引けない時にどのバックエンド定数へ落ちるか、Apple Silicon で --ram が VRAM まで書き換える罠まで、下に全部書いた。"
pubDate: 2027-01-02
category: "工程拆解"
tags: ["llmfit","Local-LLM","Hardware-Detection","Consumer-Hardware","Rust","GGUF"]
author: "運営チーム"
lang: ja
featured: false
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/llmfit-hardware-bandwidth-model-fit-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


<img src="https://img.freeaidog.com/images/blog/llmfit-hardware-simulation.webp" alt="llmfit のハードウェアシミュレーション画面。リポジトリ docs/tui.md 151 行目の元画像をローカルで再エンコードしたもの" />

ローカルでモデルを動かすとき、時間を食う工程はダウンロードではない。動く気がしないあの自己疑いだ。8GB で 14B に挑戦すれば、八回に八回やり直しになる。ウィンドウを延ばすと OOM。多くの人はフォーラムを漁り、「8G なら 7B」という一文を覚えてインストールし、その場で崩れる。

AlexsJones/llmfit は別の道を行く。推測しない。メモリ帯域から換算する。さらに珍しいのは、数値ごとの前提まで並べて差し出すこと。リポジトリを clone して一通り読んだ。この記事に書くのは、ファイルから拾えたものだけだ。

## リポジトリの中身

まず分割を見る。Rust workspace は五つのメンバ。core、tui、desktop、web、python。docs は横に並ぶ：how-it-works、cli、tui、benchmarking、cluster、providers、platform-support、json-output、custom-models。版数は version.txt にある。1.1.28。CHANGELOG に日付がある。2026-12-27。

一番場所を取るのはこのファイルだ。`llmfit-core/data/hf_models.json`。数えた。24,702 件のモデル記録、22,596,406 バイト。フィールドはこう並ぶ：

```text
architecture, context_length, format, head_dim, hidden_size,
num_hidden_layers, num_attention_heads, moe_intermediate_size,
shared_expert_intermediate_size, quantization, min_ram_gb,
min_vram_gb, license, hf_downloads, hf_likes, _discovered
```

出所は HuggingFace API。ビルド時にバイナリへ焼き込む。なぜオフラインでも判定できるのか？目録ごと実行ファイルに固定されているからだ。24,702 件の中に、いま狙っているモデルはあるか？無いなら docs/custom-models.md に追加経路が二つある。片方は再ビルド不要、もう片方は内蔵カタログへ。

## 計算の根拠

最初に一点を固める。トークン生成はメモリ帯域で決まる。トークンを一つ出すたびに、重みを一度最後まで読む。だから換算式はこうなる：

```text
(bandwidth_GB_s / model_size_GB) × efficiency_factor
```

効率係数の既定値は 0.55。ドキュメントによれば、この値に kernel のオーバーヘッド、KV cache の読み、メモリコントローラの影響がすでに織り込んである。変えたいなら TUI で A キー、Advanced Configuration を開く。変更は自由。ただし変えた責任は自分に載る。

帯域テーブルは約 80 枚をカバーする。NVIDIA のコンシューマ機とデータセンタ機、AMD の RDNA と CDNA、Apple Silicon が入る。解決順序は三段に固定：まず明示した `gpu_bandwidth_gbps_override`、次に GPU 型番テーブル、両方が空ならバックエンド別の定数へ落ちる。

| バックエンド | 速度定数 |
|---|---:|
| NPU Ascend | 390 |
| CUDA | 220 |
| ROCm | 180 |
| Metal | 160 |
| Vulkan | 150 |
| SYCL | 100 |
| CPU ARM | 90 |
| CPU x86 | 70 |

Ascend は何を根拠に CUDA へ乗っているのか？390 対 220。ドキュメントは理由を書かない。この行でかなり立ち止まった。コミュニティ実測から出た経験値と受け取るしかない。x86 CPU は 70。型番が引けないカードはこの定数に落ちる。出た数値は桁感として見れば足りる。

Asahi Linux のくだりは、誰かが実際に踏んだと分かる書き方だ。同じ Apple GPU でも Mesa の Vulkan 経由だと、大きいチップでは明確に遅い。だからそちらは Vulkan 定数、あるいはチップ帯域の推算値、低い方を使う。宣伝ページにはこういう文は出ない。

## 体積を単純換算しない

パラメータ数は VRAM に直結しない。Q8_0 から Q2_K まで順に下げ、メモリに載る最高品質档を選ぶ。フルウィンドウで一つも載らなければ、半ウィンドウに落して再試行する。

MoE は別建てだ。Mixtral 8x7B は総パラメータ 46.7B、トークンごとに実際に動くのは約 12.9B。VRAM 必要量は 23.9GB から約 6.6GB へ落ちる。前提は expert の重みを降ろせること。GLM-5.x のクラスタ計画は MLA 構造で KV サイズを数えるように変わった。1.1.28 の仕事で、issue #1470 が残っている。

採点は四次元、それぞれ 0 から 100：品質、速度、メモリ適合、ウィンドウ能力。適合の甘いゾーンは利用可能メモリの 50% から 80% に書かれている。重みは用途で揺れる。Chat は速度を 0.35 へ、Reasoning は品質を 0.55 へ上げる。動かない候補はリストの下に沈む。

## 前提を一緒に差し出す

<img src="https://img.freeaidog.com/images/blog/llmfit-live-benchmark.webp" alt="Benchmark this model 画面が llama.cpp を実際に走らせているところ。リポジトリ docs/benchmarking.md 59 行目の元画像をローカルで再エンコードしたもの" />

推薦リストは一瞥で終わった。この記事を書く気にさせたのは別の約束だ。推定すべてが自分の入力を連れてくる。README は直接的で、`llmfit info` がこの数値の前提と、自分の機械で確かめる方法を教えてくれる。帯域が override なのか型番テーブルなのかバックエンド定数なのかは、最後に `estimate_basis.gpu_bandwidth_gbps` へ読み出される。再確認用はこのフィールドを見る。誰でも照合できる。

最初は疑った。帯域からの換算は、楽観がすぎるのではないか。較正の出所まで読んで下がった。Apple Silicon は llama.cpp の公開議論 4167、NVIDIA T4 は 4225、加えてコミュニティ実測だ。

続けての一文が、ベンチを取ったことのない人にいちばん効く。ドキュメントに明記がある：override を設ける用途は、そのカードを持たない機械で他人の数字を再現すること。まさに我々の痛点を突く。誰かが tok/s を報告しても、同じカードは手元にない。これまで信じるか疑うかだけだった。同じ式へ相手の帯域と重み体積を代入して、数値の落ち方が見える。

## 目的機械のソロバンとして

CLI のオーバーライド欄には用途が並ぶ。`nvidia-smi` が壊れている。仮想マシン。GPU パススルー。検出が効かない場で使う。もう一つ、そもそも他人の機械を評価している場合だ。

```bash
# 目的機械で模擬
llmfit --memory=24G --ram=64G --cpu-cores=8 fit
llmfit --memory=24G --ram=64G system --json

# 容量を固定せず余裕だけ確保
llmfit --memory-percent 90 recommend

# 内蔵プロファイルで他人の機械を採点
llmfit hardware list
llmfit --profile nvidia-rtx-4090 fit

# 日常のいくつか
llmfit recommend --json
llmfit info <model>
llmfit storage
llmfit plan
llmfit doctor
```

罠は二つ、脚注に隠れている。Apple Silicon では `--ram` が VRAM も一緒に書き換える。統一メモリはもともと一つのプールだ。VRAM だけを動かしたいなら `--memory` しかない。もう一つはもっと厄介で、GPU が検出されないとき `--memory` が合成 GPU エントリを作る。純 CPU の機械が、GPU 推定のそれらしい結論を持ってしまう。この二つがドキュメントに無いと、魔術として扱われる。

サフィックスは G、GB、GiB、M、MB、MiB、T、TB、TiB、大文字小文字は問わない。内蔵プロファイルは `llmfit-core/data/hardware/` にある：apple-m3-max-128gb、nvidia-rtx-4090、ryzen-ai-max-plus-395。統一メモリの有無、帯域、FP16 演算能力は、それぞれの JSON に書かれている。

## 導入とサプライチェーン

```bash
# macOS と Linux、tap で事前ビルド版
brew install AlexsJones/llmfit/llmfit
# homebrew-core のフォーミュラは bottle が無い macOS ではソースからビルド
brew install llmfit
# Windows
winget install --exact --id AlexsJones.llmfit
scoop install llmfit
# MacPorts
port install llmfit
# スクリプト導入は /usr/local/bin、sudo が無ければ ~/.local/bin
curl -fsSL https://llmfit.axjns.dev/install.sh | sh
# Python 側
uv tool install -U llmfit
# コンテナで TUI
docker run -it --rm ghcr.io/alexsjones/llmfit --tui
```

install.sh には好ましい細部が二つある。最新版のタグを取りに GitHub の API ではなく releases/latest のリダイレクトを使い、コメントで明確に rate limit 回避と述べている。ダウンロード後はチェックサムを取って照合し、失敗したら「破損または改ざんの可能性」と言って終了する。ライセンスは MIT。crates.io にも出ている。

Windows のバイナリは SignPath の Authenticode を通る。パイプラインは sign-windows が三つ終えた後にだけ Windows アセットを付ける。署名済み。再パック。チェックサムの再計算。署名が飛ばされたか失敗したらどうなるか？zip も、そこから作る PyPI の Windows wheel も、まとめて保留で出ない。格好の悪い部分も自分で書いている。v1.1.19 より前のリリースは未署名の Windows 成果物が付いていた可能性がある。使う前に署名を見ろ、と。

## 実走の道も避けていない

TUI に Benchmark this model がある。llama.cpp を実際に一巡回す。コミュニティは `llmfit bench --share` で結果を返す。CHANGELOG にこの回線の管理コストが顔を出す。#1478 はコミュニティ提出ベンチのレビュー、#1492 はそのレビュー結論の訂正、両方とも 1.1.28 に入っている。

`llmfit doctor` の言い方も同じことを示す。レポート一式を issue へ貼れ、と。生の出力が検出の誤判定を回帰テストに変える。誤判定を資産として引き取る道具は、tok/s をいくら出すかより信頼に値する。

## 境界を明確に

これは推定器だ。ベンチは自分で回す。0.55 はあなたの機械でも成立するか？答えられるのは自分の実測だけで、だから係数を変更可能にし、責任を読者へ返している。帯域が引けなければ定数へ落ち、その桁感は動かない選択肢を落とす用途向き。ベンチの代わりに使うと、スループットの精度で転ぶ。必要なのは同僚と争える実測スループットだろう。これは屋根線以下の桁感と、再確認できる前提の一覧を渡すだけだ。長いコンテキストの KV ピークは別計算。当サイトは層数・ヘッド数・ウィンドウで分解する方針を変えない。

プラットフォーム側も線を引いてある。Android、Termux、PRoot では CPU とメモリは読めるが、GPU の自動検出は未対応。Adreno 系のモバイル GPU はなぜ見えないのか？依存しているのはデスクトップとサーバ向けの検出経路で、モバイル GPU はその中に無い。AMD の統合 GPU は Linux で GTT から容量を数える。#1472。RADV が名前を出せない時は二重計上しない。#1489。Panther Lake の Arc B390 と B370 は統合 GPU 扱い。#1460。Windows では同一型番の AMD と Intel を分けて数える。#1510。検出層は今も伸びている途中だ。その検出結果は読み取り値にすぎず、自分で核める必要がある。

同じ盤面で README は別の道を自分で示す。llm-checker は Node.js 製で、Ollama に繋いでモデルを実際に引き、実測スループットを出す。代償も書いてある：MoE 非対応、全記録を dense で換算するので、Mixtral と DeepSeek-V3 は高く出る。二つの道はどちらへ？機械が多く、他人の環境も組むなら llmfit。自分の一台が結局どれくらい速いかだけなら、実測へ。

## 入れるべきか

結局のところ入れるべきか？場面次第だ。機械が一台ではない、またはカードを頻繁に換える。他人のローカル環境を組んで、「動くか動かないか」を照合可能な帳簿にしたい。相手のカードは手元にないのに、報告された数字が妥当かを判断しなければならない。この三場面なら入れる価値がある。

精密なスループットが欲しい人は期待するな。長いコンテキストの VRAM ピークが欲しい人もだ。モバイル GPU の能力を判定したい人も同じだ。

この道具で最も中身があるのは、24,702 件の記録でも、帯域の式でもない。前提を広げている点だ。選型ツールの落とし穴はまさにここ：外れる、そしてどの値を使ったかを教えない。

## 参考

- リポジトリ https://github.com/AlexsJones/llmfit
- 式と係数 docs/how-it-works.md
- プラットフォーム対応 docs/platform-support.md
- ハードウェア上書き docs/cli.md
- モデルDB llmfit-core/data/hf_models.json
- プロファイル JSON llmfit-core/data/hardware/
- 署名とリリース README.md、CHANGELOG.md
- 比較路線 llm-checker

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/llmfit-hardware-bandwidth-model-fit-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

