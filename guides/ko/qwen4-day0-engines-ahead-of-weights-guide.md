---
title: 'Qwen4 가중치는 12월 7일, llama.cpp 와 Transformers 는 12월 3일에 아키텍처를 본류에 넣었다'
description: 'Alibaba 가 Qwen4-35B-A3B 가중치를 푼 건 12월 7일이다. 그런데 llama.cpp 와 Transformers 는 12월 3일에 아키텍처를 main 에 합쳤고, Ollama 는 생각 단계까지 미리 맞춰뒀다. llama.cpp PR 에 누군가 anything but the model 이라고 쏘아붙였다. 모델 카드가 나온 뒤에야 kernel 안의 GDN, QSA, HyperConnection 이 공식 정식명과 맞물렸다. 이 35B 는 못 돌려보니, PR 과 모델 카드와 댓글 창만 읽고 쓴 기록이다.'
pubDate: 2026-12-09
category: 'guide'
tags:
  - '추론아키텍처'
  - 'Qwen4'
  - '오픈소스엔진'
  - 'MoE'
  - 'Day0'
author: '小可'
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/qwen4-day0-engines-ahead-of-weights-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


먼저 어긋난 사실 하나. 12월 3일에 llama.cpp, Transformers, Ollama 가 거의 나란히 Qwen4 지원을 합쳤다. Alibaba 가 가중치를 공개한 건 12월 7, 8일. 엔진이 모델보다거의 일주일 빨랐다.

llama.cpp 의 PR #33626 에 encryptedoreo 라는 사람이 한마디 남겼다. anything but the model. 모델 자체만 빼고 다 있다는 뜻. 이 댓글에 웃음 마크가 서른 개 넘게 달렸다. 모델 카드가 나온 뒤에야 알았다. 그 한마디가 오픈소스판에서 가장 미묘한 순간을 찍어둔 거였다.

---

## 1. 그 한 주에 각 엔진이 뭘 합쳤나

llama.cpp #33626 은 ngxson 이 12-03 에 합쳤고 제목이 그대로 model: qwen4 다. Transformers #51678 은 같은 날 vasqu 가 합쳤고 이름이 솔직하다, Add Qwen4 dense and MoE model support. Ollama #20178 은 좀 다르다. 모델을 올리는 일과는 무관하고, 건드린 건 렌더러의 생각 단계다. off, low, high, xhigh 만 남기고 medium 과 max 를 뺐다. 이걸 지원이라 할 수 있나.

SGLang AMD 갈래는 더 흥미롭다. Day0-1 부터 Day0-4 까지 네 개가 연달아 붙었다. 이름에 yichiche, HaiShaw, thomawan 이 걸려 있다. 범용 지원조차 아니다. MI355X, gfx950 같은 카드를 겨냥한 kernel 손질이다. 하나는 QSA 의 Split-K 희소 디코딩. 하나는 HyperConnection 의 combine 을 뒤의 norm 과 융합. 하나는 융합 M-RoPE. 하나는 GDN 의 BF16 입력 사영을 쌌다.

모델은아직 나오는데, 아키텍처는 이미 구현되고 튜닝까지 끝났다. 이게 무엇을 뜻할까. 이 설계들이 공개 전에 어떻게든 핵심 기여자 손에 닿았다는 뜻이다. 어떻게, 얼마나 먼저 받았는지는 공개 기록으론 못 밝힌다.

---

## 2. kernel 의코드명는 한 주 뒤에 공식 정식명과 맞물렸다

카드가 나오자 PR 의 약어를 공식 용어와 하나씩 대조해봤다. 얼마나 딱 맞았을까.

GDN 은 Gated DeltaNet, 선형 어텐션이다. 공식은 V 헤드 32, QK 헤드 16, head_dim 128 을 준다. QSA 는 Qwen Sparse Attention. MQA indexer 를 달고, query 헤드 4 에 공유 key 헤드 1, 예산은 block 512 개. SGLang Day0-1 이 그 희소 디코딩을 파던 이유가 있다.

HyperConnection 은 카드에서 Gated Residual. 가지 4 개, 저랭크 병목 rank 256. SGLang 의 combine 과 가지별 norm 을 융합한 그 커밋에 그대로 대응한다. mrope 는 세 칸 M-RoPE, 텍스트에선 같은 값 세 줄로축소. MTP 는 단일 층 다단계 토큰 예측 헤드. Transformers #51805 는 이게 PLE 를 잘못 끼는 문제를 고쳤다.

본체 규격은 카드가 훨씬 낫다. 총 35B, 활성 3B, hidden 2048, 40 층, 전문가 256 개인 MoE 가 매번 라우트 8 에 공유 1 을 타고, 2 층에 n-gram 1000 만 개짜리 PLE 를 심고, 원본 컨텍스트 1,048,576. 이걸 PR 주석에 되짚으면 방향이 다 맞는다. 이렇게 딱 맞는 건 공개 전에 어떤 소통이 있었기 때문일 터. 다만 난 증거가 없다. 타임라인으로 추정만 해둔다.

---

## 3. 선점 뒤에는 절반은 절차 절반은 어지러움

이 한 주 차이가 우연은 아니다. 그렇다고 내부 얘기처럼 포장하기도 싫다. 확인할 수 있는 건 이거뿐이다. 가중치 나오기 전에 llama.cpp, Transformers, SGLang 커밋에 이미 Qwen4 의 부품이 있었고, llama.cpp PR 에는 HF 직원 이름도 서명에 올라 있다. 이게 Qwen 의 상습적인 Day0 방식인지, 지난번엔 며칠 먼저였는지, 난 과거 PR 을 끌어 타임라인을 짚어보지 않았으니 단정 못 한다.

선점은 하류 어지러움도 불렀다. 가중치 공개 며칠 만에 Unsloth, OpenVino, 각종 커뮤니티 GGUF 양자화가 우르르 나왔다, 터무니없이 빠르게. 뒷받침은 못 따라갔다. 누가 docker 에서 선발행 Qwen4 GGUF 를 돌리다 unknown pre-tokenizer type qwen4 를 맞았다. 그 런타임이 새 토크나이저를 아직 몰라서다. 아키텍처 지원은 누구보다 빨리 달리고, 도구 체인은 나중에 흙을 뒤집어쓴다. 이 장면 익숙하지 않나.

---

## 4. 내 한계도 분명히 해둔다

각 엔진의 PR, SGLang 주석, 공식 카드를 한 편씩 읽었다. 인용한 건 다 열어서 대조할 수 있다. 다만 Qwen4-35B-A3B 본체는 못 돌린다. 35B 가중치만으로도 내 M1 Air 는 안 들어가고, MI355X 마이크로초를 확인할VRAM도 없다. 타일 모양까지 구체적인 GEMM 값은 엔진 주석대로 옮긴 것, 검증은 못 했다.

또 하나 온도차. 이런 선점을 HN 관련 글은 2 점에 댓글 0 개로 거의 무시했다. 요란함은 전부 GitHub PR 댓글 창에 있었다. 낮은 층 도구의 열기가 집계 사이트에까지 오려면 언제일까. 당분간은 무리겠다.

---

## 5. 그래서 이 선점을 볼 가치가 있나

새 아키텍처가 어떻게 굴러가는지 쫓는 사람이라면, 이 한 주 차이가 모델보다 볼 만하다. 첨단 설계가 내부 확정에서 kernel 이 돌기까지 며칠밖에 안 걸렸다. 그러니 다음에 새 모델이 터지면, 발표 보도자료를 먼저 보지 마라. PR 타임라인을 먼저 끄고, kernel 주석을 뒤지고, 마지막에 GGUF 와 토크나이저가 갖춰지길 기다려라. 이 순서의 앞뒤가, 어느 엔진이 진짜 준비됐는지를 보도자료보다 잘 말한다.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/qwen4-day0-engines-ahead-of-weights-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

