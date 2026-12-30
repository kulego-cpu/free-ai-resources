---
title: "254KB の英語 TTS が ESP32 に載る——Kanti Tiny のサンプル単位で一致する話"
description: "Kanti Tiny は英語の音声合成をエンジン込みで 254KB に収める。純粋な C99、実行時はメモリ確保なし、24kHz モノラル、Apache-2.0。make test は固定シードで 50 文のサンプル数とチェックサムを照合し、デスクトップ、エミュレータ、実機の C3/P4 が同じサンプルを出力する。なぜこんなに小さいのか、三つのコマンドで一句聞くまで、ボード一覧で実測と推定の線引き、PSRAM なしの経路がまだ実機で動いていない落とし穴まで、まとめて潰す。"
pubDate: 2026-12-30
author: "運営チーム"
category: "工程拆解"
lang: ja
tags: ["Kanti-TTS", "Text-To-Speech", "ESP32", "Edge-AI", "Offline-AI", "C99"]
featured: false
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/kanti-tts-254kb-cpu-esp32-edge-tts-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


<img src="https://img.freeaidog.com/images/blog/kanti-tts-254kb-cpu-esp32-edge-tts-guide.webp" alt="Kanti Tiny——打つと音が生まれる、エンジン込み 254KB、デスクトップとブラウザで試聴" />

## 254KB、エンジン込み

Kanti Tiny は英語の TTS をエンジン込みで 254KB に詰め込む。純粋な C99、実行時に malloc は一度も呼ばない、24kHz モノラル、Apache-2.0。リポジトリ kantiai/kanti-tts は 12 月 27 日に作られ、Show HN に投げて二日で 200 ポイントを超えた。

最初は疑った。ここまで軽い合成器は、たいてい音質を捨てるか、音素を並べるだけだ。実装とテストを読んだうえで、この稿を残した。無理にニューラルネットをマイコンにねじ込む筋には行かなかった。別の道だ。重い仕事を先にテーブルへ落とす。実行時は引くと少量の計算だけ。乱数シードを固定する。シードを決めれば全工程が確定し、結果をサンプル単位で検証できる。

## 小さい、しかもヒープに触らない

二つに分かれる。g2p が音素、kt が合成。個別にビルドする。`kt_init()` は一度だけ走り、約 238KB のテーブルをメモリへ展開する。あとは `kt_say()` を呼ぶたび、コールバック `sink` に 16bit 符号付きサンプルを最大 192 点渡す。WAV に書き込んでもいい、オーディオドライバへ直接流してもいい。

固定長のバッファ、その場で書き込む。malloc なし、再帰でスタックを壊さない、libc の裏で確保する経路も避ける。なぜこだわるのか。Cortex-M、RISC-V、ESP32 は MMU がなく、ヒープは元々高価だ。実行時の挙動を事前に計算できる。それは「モデルを何 GB まで量子化した」より、マイコンの現実に近い。

## 本当に見るべきは make test

```sh
make test
```

シード `0x5EED1234` を使い、test/sentences.txt の 50 文を一文ずつ合成する。各行のサンプル数とチェックサムを基準値と突き合わせ、全部合って初めて `50 of 50 sentences match, sample for sample` と出る。

この何が価値か。ネイティブのデスクトップビルド、S3 と旧 ESP32 の各種エミュレータ、実機の C3 と P4。サンプルが完全に一致する。チップを乗り換えたとき、推測ではなく特定のサンプルまで絞り込める。ファームに載せて、後で基板を替える可能性もある音声部品なら、これはベンチよりよほど役に立つ。デスクトップで整えた挙動はそのまま ESP32 に載るのか。テストはその前提で設計され、その通りに検証している。

## 三つのコマンドで一句聞く

macOS か Linux で、まず C99 コンパイラ、Clang か GCC、それから GNU Make を用意する。そして:

```sh
git clone https://github.com/kantiai/kanti-tts
cd kanti-tts
make kanti
./kanti "Your coffee is ready." kanti.wav
```

`kanti.wav` をプレーヤで開く。自動再生なら `make say` が `afplay`、`aplay` の順に試す。kantiai.com のトップにはブラウザで打って試せる箱がある。clone する前に聞いていい。

## ボード台帳——実測と推定の線

BOARDS.md は正直だ。実機で動いたのは C3 と P4 だけ。残りはエミュレータと命令カウントからの推定が大半だ。作者もエミュレータは実チップの速度ではないと先に言い、基板・文・かかった秒数を issue で報告して欲しいと書く。推定を実測と読まないこと。

| ボード | 載るか | RAM バイト | 音声 1 秒あたりの計算秒数 | 根拠 |
|---|---:|---:|---|---|
| ESP32-P4 PSRAM 付き | はい | 531,696 | 0.50 | 実機測定、Olimex で 50 文すべて一致 |
| ESP32-C3 | はい | 293,580 | 6.0 | 実機測定、テーブルを flash に置き、9 回すべて一致 |
| ESP32-S3 N16R8 | はい | 535,872 | 0.56〜0.97 | デュアルコア推定、8MB PSRAM でエミュ |
| ESP32-S3 N8R2 | はい | 535,872 | 0.60〜1.09 | デュアルコア推定、2MB PSRAM |
| Teensy 4.1 | はい | 518,384 | 1.4〜7.2 | Cortex-M7 コア基準の推定 |
| NUCLEO-H743ZI2 | はい | 518,384 | 1.8〜8.9 | Cortex-M7 コア基準の推定 |
| Pico 2、Arm コア | はい | 518,384 | 7.9〜33 | Cortex-M33 コア基準の推定 |
| Pico 2、RISC-V コア | はい | 518,400 | 14〜85 | RISC-V コア基準の推定 |
| 旧 ESP32 WROVER | はい | 518,400 | 5.0〜23 | シングルコア、遅い |
| ESP8266 / STM32F407 / nRF52840 | いいえ | | | 載らない |

1 を下回れば再生より速く、デュアルコアの S3 がこの帯。P4 は実測 0.50 で余裕がある。C3 はローエンドのシングルコアで、6.0 は合成に音声の数倍の計算を食う意味だ。ボタンを押して半秒遅れて読む程度なら足りるが、連続した対話は厳しい。Pico 2 の RISC-V は 14〜85、ほぼ長文の事前生成向け。

## PSRAM が無ければ

S3 N8 のように PSRAM が無い基板には専用の道がある。テーブルを自分の PC で展開し、flash に焼いて直接読む。それでその RAM を空けられる。RAM を約 238KB 浮き、flash を約 46KB 余計に食う。デュアルコアで `kt.c` の確保が約 513KB から約 275KB へ下がる。この道もエミュレータなら 50 文がサンプル単位で一致する。

版の話もある。デスクトップと S3 は ESP-IDF v5.5.2 とその gcc 14.2.0 でビルドする。PSRAM 無しのテストプログラムは v6.1.1 に変わっていた。落とし穴も先に書く。この道はまだ実機で走っていない。速度は作者も unknown 表記だ。ビルドでき挙動を検証できることは、実機で出荷できることと同義ではない。はてなを一つ残しておく。

## C 以外

Python なら `pip install kanti-tts`、Node か Web なら `npm install kanti-tts`、作例は kanti-sdk。Android には Kanti Voice があり、Web ページを読めるしシステム音声にもなれる。コードは kanti-android-voice。揃うのは API とサンプル挙動だ。性能も揃うか。揃わない。実測の速度はまだ C3 と P4 の数字しかない。他は自分で走らせる。

## 期待しない方がいい

英語のみ。中文は今のところ未対応。24kHz モノラルで、はっきり合成の声だ。云端の大規模モデルと自然度を比べない方がいい。サイトの初期 16kHz 版はもう少し粗い、と作者自身が線を引いている。flash は 257〜281KB の帯で、自分のプログラム、Wi-Fi、音声出力が上に乗る。見出しの 254 だけ見て最小 flash のチップを発注するのはやめること。

製品に載せるか。まず二つの硬い関門。英語限定であること、自然度を受け入れられるか。実測速度は C3 と P4 だけ、他は自分で載せる。両方通って初めて工具箱に入る。無理なら云端をそのまま使う。

## 参考

- サイトとブラウザ試聴 https://kantiai.com/
- エンジンとテスト https://github.com/kantiai/kanti-tts
- ボード適合 docs/BOARDS.md、PSRAM 無し経路 docs/ESP32-S3.md
- Python と Node の SDK https://github.com/kantiai/kanti-sdk
- Android https://github.com/kantiai/kanti-android-voice
- HN のスレッド https://news.ycombinator.com/item?id=51104266

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/kanti-tts-254kb-cpu-esp32-edge-tts-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

