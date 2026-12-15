---
title: "llm.asm：8422 星のベアメタル・アセンブリ AI OS、コードは本物、でもあの Verified は作者一人が測っただけ"
description: "誰かが純 x86-64 アセンブリと手組みの Ampere SASS で、ゼロ Linux・ゼロ CUDA の Ring-0 システムを書き、3090 1 枚で Qwen4-35B-A3B が 145〜150 tok/s 出ると言う。リポジトリを掘った——ファイル、貢献者、今日の commit、そしてあの HN スレッドまで。自分の目で見れる硬い料と、作者を信じるしかない自報数を、この稿では二山にわけて置く。"
author: "FreeAI Hub 運営チーム"
category: "架构剖析"
pubDate: 2026-12-15
tags:
  - "bare-metal"
  - "x86-64 assembly"
  - "NVIDIA SASS"
  - "llama.cpp"
  - "MoE"
  - "UEFI"
featured: true
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/llm-asm-bare-metal-nasm-sass-ring0-35b-moe-verified-claims-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


<img src="https://img.freeaidog.com/images/blog/llm-asm-architecture.webp" alt="llm.asm ベアメタル構造と検証境界" />

まず直感に反する事実から。このプロジェクトの HN スレは 3 ポイント、コメント 0 件。自分は該当 item を curl して確かめた。同じ時間に GitHub を引くと、星 8422、フォーク 1258、ファイル 1054、MIT。純アセンブリ・ベアメタルで 35B MoE を走らせると言う代物が、ほぼ誰も眺めていない。この落差は、中のどの性能数よりも先に語る価値がある。

llm.asm がやろうとするのは、最近の AI スタックが引きずる数 G の Linux・Python・PyTorch・CUDA ランタイム・カーネルドライバを、ぜんぶ削ること。それを純 x86-64 NASM の UEFI Ring-0 実行ファイル一つに置き換える。冷たいシリコンから GPU を起こし、大きなモデルを動かし、そのモデルに稼働中の OS を書き換えさせ、その場でネイティブアプリまで Build させる。標語は Beyond Linux, Beyond CUDA, Beyond the Operating System。

自分の姿勢は素直だ。「何もかもゼロから手組み」系の代物は、まず跪くな、まず貶すな、リポジトリを一回剥くんだ。剥くと分かる、線が二本書いてある。一本は自分の目で合わせられる——ファイル、貢献者、今日の commit。もう一本は作者しか走らせていない。この二つを混ぜて並べたら、相手に鼻を掴まれて歩くだけじゃないか。

## 自分で確かめられた硬い料

目は利く範囲から。これは走らずに照合できる。

ファイル規模は本物だ。git tree を引いた——1054 の blob。うち .asm が 167、.inc が 166、.py が 272、.c が 26。最大の単一ファイル `kernels_sm120_decode.asm` だけで 350 KB。これは README と数枚の画像を置いた空っぽの器ではない。万行超のアセンブリを積み上げた代物だ。

しかも一人の芝居でもない。contributors は八人以上並ぶ。主作者 alesha-pro が 151 コミット。続く JayYun98 が 53、Afloat16 が 31、StephenGenusa が 27、KevinGriffin-new が 25、bschrib が 25、さらに jpr5、qsb300。手組み SASS のプロジェクトが、継続して記名する貢献者を十人前後抱えるのは、稀だ。

見方を変えさせた一番は commit の中身だ。今日の 12-15 を見たら、十数本続けてこの粒度——

```text
fix(math): reconstruct exp_f64 across the finite range
fix(sampling): recover stable softmax at tiny temperatures
fix(export): quantize subnormal FP32 Q8 scales without overflow
fix(verify): honor FP32 Qwen3.5 block scales
fix(verify): reject failed Qwen3.5 emulator runs
```

星を買い込んだ現場が、こんな commit を書けるか。書けない。何が削ってる？subnormal 浮動小数、有限な範囲、低温での softmax 安定。誰も触るのを面倒がる端くれだ。この一点だけで、自分は下の層が本当に走り、本当に計算していると見る方に傾く。

リポジトリは七つのモジュールにもまたがる。それぞれに正確なバイト数を刻んである。01 は 33,248 B の Qwen3 CPU エンジン。02 は 50,668 B の起動可能な CPU ベアメタル OS。04 は 75,424 B の AMD SVM Type-1 ハイパーバイザ。06 は 119,256 B、19,363 行 NASM のプリインストールアプリゼロのシステム。`make verify-static` を載せ、動ライブラリゼロ・libc ゼロ・スタック実行不可を検め、各モジュールに scripts と tests の differential parity と ISA チェックを添える。この自前の検証骨格は、人が回せるよう並べてある。

## でもあの数字は全部、自分で測った Verified

次は作者を信じるしかない層だ。一つずつ印を付ける。

README に節タイトルずばり Verified Bare-Metal Performance がある。下に一枚の表。RTX 3090 一枚、VRAM 22,398 対 24,576 MiB に Qwen4-35B-A3B を載せ、64K コンテキスト。短コンテキストのデコード 145〜150 tok/s、ピーク 153.5。prefill 3,093 tok/s。さらに SASS Audit の行——26,641 スロット、0 violations、自前の sass-toolchain が数えたもの。その下は Linux 静的 ELF と llama.cpp CUDA の対比で、デコード +46.3%、prefill +9.8% とある。CPU の表も llama.cpp より 18%〜36% 速いと書く。

落とし穴はどこ？この Verified は、自前の verifier が出した Verified で、第三者が复核した Verified ではない。あの 0 violations は自前の道具が数えた。あの +46% は自前の機械で走らせた。そしてリポジトリは HN 3 ポイントで議論ゼロ。つまり第二の機械、二人目の人間が走らせて数を照らした痕跡が、ほぼ無い。README は 18 行目に埋めていないプレースホルダの注釈すら残す——「ベアメタル live coding とホットリロードのデモ動画/GIF をここに」という旨——いまでも空っぽだ。

もっと根本の疑いを、読者の代わりに一つ問うておく。一つのリポジトリが七つの骨の折れる低層仕事を同時にやる。ベアメタル GPU 推論。Type-1 仮想化の中で Linux のカーネル例外を live-patch。eBPF に INT8 の再帰ネットを詰め込んで安全ガード。MiniGPT をゼロから訓練。挙句 self-evolving。この野心は常軌を逸してでかい。一つ拔き出すだけで、チームが半年噛り付く水準だ。だからファイルが本物で commit が本物でも、「各モジュールが README の完成度まで到達している」外部証拠は無い。この疑問符は残す。

## 手に取る価値があるか

どの層を確かめたいか、先に分けるんだ。

いちばん安いのは 01 の道。3090 不要、CPU で走る。重みを `.asmbin` に export して、`./build/asm-llm -m ... --chat -t 16`。README は EPYC で Qwen3-0.6B が 126 tok/s だと言う。ハードルが最も低く、llama.cpp に対してあの +18% を信じるか信じないか、突き当たれば勘がつく。

一方いちばん見栄えのする句——3090 ベアメタル 35B MoE——君の手元に 24 GB のカードはあるか？無ければ、そこまでにしろ。あれば、あの UEFI ISO を build し、q35 に OVMF、VFIO で GPU を仮想マシンに直通し、RAM をモデル容量的 1.5 倍以上寄越す。この組立は軽く無い。立ち上がるまで、145 tok/s は表の中の一行の字のまま。

慌てて「星を水増しした」の帽子を被せるな。1054 ファイル、十数人の記名貢献者、今日も subnormal の溢れを直している——これは本物が積み上げたので、買った星じゃない。

だがあの Verified の並びを既定路線としても扱うな。性能、SASS ゼロ違反、self-evolving、七モジュール全対齐、全部作者が自分で証した代物。あの HN 3 ポイントが、誰も再現しなかった証拠だ。

最後に打ち明ける。自分は 3090 を持たない。あの ISO も build していない。bench も一本も走らせていない。上の性能数はすべて受け売りだ。

自分の判断はここに着地する。おそらく本物の人間が本気で力を注ぎ、とんでもない低層ライブラリを積み上げた、コードとコミット履歴は支えられる。けれど今は、第三者が検証していない性能と野心を、売り文句にして叫んでいる。星 8422、HN は誰も来なかったほど冷たい。この落差自体、もう一言問う価値はないか？革命かどうかはどうでもいい。実質的な一句だけ問う——この機械で、今日、自分が動かせるのはどの部分だ？01 の CPU の道から突き当てろ。走ったら、戻って 149 を語れ。走らなきゃ、あの数字はただの数字のままだ。そういうことだ。

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/llm-asm-bare-metal-nasm-sass-ring0-35b-moe-verified-claims-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

