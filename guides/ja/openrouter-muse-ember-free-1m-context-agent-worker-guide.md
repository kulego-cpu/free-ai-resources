---
title: '無料の百万コンテキスト実行モデル：muse-ember-1.1:free を curl で確かめ、Cline と Cherry Studio に繋いだ'
description: 'OpenRouter が 12 月 8 日に meta/muse-ember-1.1:free を載せた。公開の models エンドポイントを curl し、この記録をそのまま抜き出した。pricing は 0、コンテキスト 1,048,576、入力は text image video audio file を食べ、tools と structured_outputs も付く。agent の繰り返しサブタスクを回す下働きとしての適合性、クライアント接続、そして私が実測していない箇所を分けて書く。'
pubDate: 2026-12-09
category: 'guide'
tags:
  - 'OpenRouter'
  - '無料API'
  - 'クライアント接続'
  - 'Agent'
  - 'マルチモーダル'
author: '小可'
---

> 📌 **元記事のご案内**: このガイドは [FreeAI Dog 公式プラットフォーム](https://freeaidog.com/ja/blog/openrouter-muse-ember-free-1m-context-agent-worker-guide/) の転載です。リアルタイムのモデル稼働状況やオンラインAPIテストツールは公式サイトでご利用いただけます：[https://freeaidog.com/ja/](https://freeaidog.com/ja/)。


これは半分しか動かせなかった、という意味はこれだ。OpenRouter の /api/v1/models は公開エンドポイントなので、curl して meta/muse-ember-1.1:free の記録をそのまま拾った。ただ実際の対話リクエストには key が要る。手持ちの key はこのモデルに当てていない。だから遅延、スループット、返答品質のような、走らせて出る数字は一つも測っていない。走らせないなら数字は書かない。

curl で取れたもの。id は meta/muse-ember-1.1:free。pricing の prompt と completion は 0。コンテキストは 1,048,576。created を北京時間に直すと 12 月 8 日 22:53。入力モダリティは text、image、video、file、audio。無料枠で画像も動画も音声も PDF も食う。supported_parameters に tools、tool_choice、structured_outputs、reasoning が並ぶ。これは私の curl が返したもの、書き写しじゃない。

---

## 一、 刻む役、鍋を振る役ではない

公式カードはそのまま書いている。lightweight execution model、Muse Ember の後継で、agent が一日に何度も繰り返す手順のために作った、と。

役割分担も表に出ている。設計は Muse Wonder か Spark に渡し、Ember は実行だけ担う。私がそれを下働きに見立てる。親方は誰か。あの二つだ。献立も味付けはそちらが決めて、Ember は鍋の前で刻んで盛りを繰り返す。急に献立を変えさせると、鍋を焦がす。手元では、ツール呼び出し、ルーティング、抽出、テストを回して返す、境界のはっきりした作業になる。

---

## 二、 繋ぎ方、エンドポイントは叩いた

OpenRouter は OpenAI 互換。Cline、Cherry Studio、Continue に入れるなら変えるのは三つほど。まず本当に在るか、無料か確かめる。

```bash
curl -s https://openrouter.ai/api/v1/models | jq '.data[] | select(.id=="meta/muse-ember-1.1:free") | .pricing'
```

これは自分で走らせた。prompt も completion も 0 で返った。クライアント設定は数行。

```json
{
  "base_url": "https://openrouter.ai/api/v1",
  "api_key": "あなたの OpenRouter key",
  "model": "meta/muse-ember-1.1:free",
  "max_tokens": 8192
}
```

model slug を換えるだけで、大抵の SDK は base_url だけ動かせばいい。ツールを叩かせたければ tools と tool_choice を足す。形を固定したければ response_format に JSON schema を入れる。これらの引数は curl したときモデル側に並んでいた。

---

## 三、 無料でも穴はある、二つ先に読む

一つはレート。:free 枠は OpenRouter 共通の制限に乗る。チャージを埋めていない口座は毎分のリクエスト数も一日の回数も細く絞られる。正確な閾値は今の公式方針に従う。私は何発まで通るか、いつ戻るかをスクリプトで圧していない。だから偽数を並べない。まとめて回すならゆっくり始めるべきだ。

二つ目はデータの扱い、そちらが重い。Meta の contributor 枠は、prompts と outputs が製品改善に使われる可能性を明文で書いている。無料の :free も最悪の想定で扱うべきだ。マスキングしていない鍵、顧客契約、私有ソースを放り込まないこと。プライバシーが要るなら課金枠かローカル重み。これは公式条項の受け売りで、脅しではない。

---

## 四、 私が測れなかったところ

自分の足らなさは書く。手元は curl だけで、completion を一本書も投げていない。だから初 token まで何秒、毎秒何語、コードのサブタスクの通過率、一つも出せない。出せばでっち上げになる。

じゃあ何を頼りにするか。OpenRouter ページに出る課金版 meta/muse-ember の公開指標だけだ。P50 で 2.64 秒前後、毎秒 120 tok ようやく、provider は Meta と Google Vertex の二つ。ただしそれは課金版で、free の実測にはならない。無料枠は待ちと減速が目立つ。そこは心構えが要る。

---

## 五、 じゃあ繋ぐ価値があるか

私の見立てでは、これはただの無料の下働き枠だ。token の請求はゼロ、画像も PDF も音声もそのまま放り込める、tools と structured_outputs も通る。12 月 8 日の新顔だから、まず Cline に掛けて、サブタスク、抽出、文書のまとめ食いをさせるのがいい。レートに弾かれたら、主力へ戻せば済む話、一銭も掛からない。

脳のリッチな仕事は預けるな、それは Spark と Wonder の領域だ。どれほど安定し、制限がどれだけきつく、返答が君の閾を越えるか、key が無い私は圧し試しできない。それは君が curl して載せて、二三日回して数を出すしかない。無料の百万コンテキスト下働き枠、本番に張るか、token を浮かす小使いに留めるか。

---

> 💡 **元記事と稼働監視**：
> - 元記事: [FreeAI Dog 公式ブログ](https://freeaidog.com/ja/blog/openrouter-muse-ember-free-1m-context-agent-worker-guide/)
> - 無料AIモデルのリアルタイム稼働状況と遅延データは [FreeAI Dog 可用性レーダー](https://freeaidog.com/ja/radar/) をご覧ください。

