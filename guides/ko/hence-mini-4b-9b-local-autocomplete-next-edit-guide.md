---
title: '4 GB VRAM 으로 로컬 Tab 자동완성 돌리기: Hence-mini 4B·9B 실측과 카드가 스스로 인정한 약점'
description: 'Coline 이 자사 55.6 GB Hence 1 을 Apache 2.0 의 Hence-mini 4B 와 9B 로 증류했다. 4-bit 은 2.8 GB, VRAM 약 4 GB, 내야 할 때가 아닐 때 침묵률 99.2%. 모델 카드와 대조해 next-edit 점수와 gate 구조, VRAM 셈, 그리고 저자가 자기 숫자에 부은 물을 걸러낸다.'
pubDate: 2026-12-08
category: 'guide'
tags:
  - '로컬배포'
  - '코드자동완성'
  - 'llamacpp'
  - '엣지모델'
  - 'Apache2.0'
author: '小可'
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/hence-mini-4b-9b-local-autocomplete-next-edit-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


Copilot 과 Cursor Tab 구독에 반 년 넘게 묶여 있으면서, 자동완성을 로컬로 돌리고 싶다는 생각을 계속했다. 벽은 VRAM 이 아니었다. 프라이버시에 월 요금이었다. 지난 주 Coline 가 Hence-mini 4B 와 9B 를 냈다. 자기네 55.6 GB Hence 1 에서 증류한 것. Apache 2.0, 4-bit 은 2.8 GB, VRAM 4 GB 면 돌아간다. 그날 바로 가중치를 받아왔다.

먼저 선을 긋자. 아래 구조 필드와 점수, 용량은 Coline 모델 카드의 `config.json` 과 하나씩 대조했다. 로컬에서 실제로 돌린 건 llama.cpp 의 Q4_K_M 한 종류뿐이다. 카드 자체에도 Apple silicon 속도는 재지 않았다고 적혀 있다. 나도 아는 척하지 않겠다. M1 에서 정확한 token 수를 던져주면, 그냥 믿을 수 있나?

<img src="https://img.freeaidog.com/images/blog/hence-mini-speed-size.webp" alt="Hence-mini 4B 와 9B 의 다운로드 용량과 속도 비교도" />

---

## 1. 먼저 llama.cpp 빌드에서 엎어졌다

익숙한대로 `llama-server` 에 올렸다. 로딩은 통과. 그런데 자동완성은 엉망, 커서 뒤에 깨진 태그가 쏟아졌다. 모델이 고장난 줄 알았다. 변환 빌드 번호가 결과를 뒤집을 줄 누가 알겠나?

원인은 가중치가 아니었다. 내 llama.cpp 가 오래된 거였다. 카드는 b12648 이상에서 만든 빌드를 요구한다. 게다가 multi-token 헤드가 딸려 있어서 `--spec-type draft-mtp` 를 안 걸면 못 쓴다. 다 채워야 비로소 모양이 된다:

```bash
llama-server -m gguf/hence-mini-4b-Q4_K_M.gguf -c 16384 --port 8080 -ngl 99 --spec-type draft-mtp

python local_reference.py --server http://127.0.0.1:8080 --tokenizer . --gate gguf/hence-mini-4b-Q4_K_M.gate.json
```

핵심은 저장소의 `local_reference.py` 다. 두 일을 한다. 한 줄 칠 때마다 서버를 prime 하고, 커서 주변 문맥을 768 token 으로 깎는다. 이걸 빼면 llama.cpp 는 키 누를 때마다 prompt 를 통째로 다시 읽는다. 처음에 귀찮아서 안 걸었다. 첫 글자가 기어간다. 이런 지연을 실시간 편집에 얹을 사람이 있나?

---

## 2. 진짜 강점은 시끄럽지 않다는 것

로컬 자동완성에서 제일 거슬리는 건 정확도가 아니다. Esc 로 쳐내야 하는 쓸데없는 제안이다. Hence-mini 는 `gate.json` 으로 이를 누른다. 생성 token 의 로그확률에서 다섯 신호를 뽑는다. 합, 평균, 최소, 첫 항목, 그리고 길이 로그. 하나로 로지스틱 회귀를 태워 임계값 아래면 숨긴다. 코드와 next-edit 은 0.25, 문서·메모·메시지·태스크는 0.15, 캘린더는 끈다.

누른 결과는 이렇다. 낼 게 아닐 때 99.2% 조용하다. 손대지 않은 기저는 32.1% 에 그친다. 체감은 확실히 절제됐다, 열 번 중 아홉 번은 팝업이 없다… 대신 말수도 적다. 게이트를 켠 4B 는 제안이 필요한 자리의 육 할쯤만 답한다. 더 말리게 하려면 임계값을 내리면 된다. 그러다 쓰레기도 함께 는다. 공짜로 조용해지는 일이 이 세상에 있나?

---

## 3. 세 벤치에서 둘 이기고 하나 졌다

Continue 의 Instinct 정확일치, 4B 는 25.0%, 9B 는 23.9%. Zeta 2.1 의 8.6% 와 Copilot 의 5.2% 를 앞선다. CUHK 는 4B 29.6%, 9B 33.7%, Copilot 28.1% 도 이긴다.

<img src="https://img.freeaidog.com/images/blog/hence-mini-next-edit.webp" alt="Hence-mini 4B 와 9B 의 next-edit 벤치마크 비교도" />

그런데 Zed 의 32 문제에서 틈이 드러난다. 4B 는 19, 9B 는 21 을 통과. 반면 Zeta 2.1 은 27, Sweep Next-Edit v2 는 23 을 넘긴다. 이 둘에는 하나도 못 이긴다. SAFIM 채우기는 표 안에서 4B 52.0%, 9B 57.7%, Zeta 2.1 의 51.3% 와 아슬아슬하다. 둘 이기고 하나 짐, 이건 강한 건가 아닌가?

---

## 4. 카드가 스스로 인정한 물

이 대목에서 카드는 숨기지 않는다. SAFIM 의 실행 이미지는 공개 순위보다 2 에서 3 점 높다. 이 표는 안에서만 가로로 비교할 것, 남의 논문과 들이밀지 마라. 심판은 단독, GPT-6.2. 학습에는 Instinct 공개 학습 분할의 2913 행이 남아 있다. Hence 1 도 같은 묶음을 썼으니, Instinct 행은 안방 이점이 조금 있다.

더 세부적인 두 가지. Notes 행에서 4B 가 이기는 건, 9B 와 Hence 1 이 끈 notes 게이트를 4B 만 켜놨기 때문, 강하고 무관하다. Zed 에서 건드리면 안 되는 열 케이스에, 게이트를 켠 4B 는 다섯을 고쳤고, 끄면 여덟. 조용하다더니 손이 여전히 가렵잖아?

한 번 더 돌리면 Zed 는 1 케이스, CUHK 는 0.5 점 흔들린다. 양자화도 공짜는 아니다. 고정 300 케이스에서 4-bit 은 bf16 과 82 개 답이 다르고, 226 게이트 판단 중 11 을 뒤집는다.

---

## 5. VRAM 과 속도 셈

카드는 두 가지 하드웨어 기준을 준다. 출처는 밝힌다. A100 한 장에서, 같은 카드로 Hence 1 보다 약 세 배 빠르다. 이어치는 키는 첫 글자 0.10 초, next-edit 통째로 0.27 초쯤. T4 16 GB 에 llama.cpp Q4_K_M 이면, 이어치는 키 첫 글자 약 0.18 초, 새 줄은 약 0.6 초.

VRAM 은 형식마다 다르다. Q4_K_M 약 4 GB, Q8_0 약 5.5 GB, bf16 은 9 GB 좀 넘게. 이건 카드 수치다. 난 로컬에서 llama.cpp 를 대충 돌렸을 뿐, 각 단을 nvidia-smi 로 정밀 재지 않았다. 네 카드에서 몇 GB 먹는지, nvidia-smi 안 보고 어떻게 아나? CPU 만으로는 코드 자동완성을 접어라, 카드는 CPU 로 문서만 된다고 적었다.

---

## 6. 한랭, 형식 까다롭고, 영어 위주

차가운 숫자 하나 던진다. 나온 지 일주일, Hugging Face 월 다운로드 32 회, like 2 개. 이 모델은 아무도 안 건드렸다. Coline 가 자기 Hence 1 에서 증류한 실험품, 32 회 다운로드를 그대로 생산에 물릴 수 있나?

게다 prompt 에 아주 까다롭다. 그 Coline Tab 모양을 써야 한다. system 에 역할을 박고, user 에 file, language, Mode, Document 를 넣고 `<CURSOR>` 를 찍는다. 다른 모양으로 넣으면 품질이 눈에 띄게 떨어진다. 일반 대화 모델도 아니다. 학습과 평가는 영어 위주, 중국어 주석과 문서 자동완성은 기대하지 마라.

---

## 결국 만져볼 가치가 있나

오프라인으로 돌고, 떠들지 않고, 자동완성을 내 머신에 두는 next-edit 모델이 필요하다. 손에 4 에서 6 GB VRAM 카드가 있다. 그럼 이 2.8 GB Q4 는 만져볼 값 한다. Apache 2.0, 상용 저장소에 넣어도 거슬리지 않는다.

하지만 Copilot 대신 무거운 일을 시키려면 잠깐 멈춰라. CUHK 와 Instinct 에서 이기는 건 7B 급까지. Zed 에서는 Zeta 2.1 도 못 넘긴다. 영어만 받고 형식도 따진다. 이런 모델이 네 생산 자동완성을 지탱할 수 있나? 난 지금 오프라인 스크립트와 한 파일 편집에 쓰고, 붙어 있는 큰 프로젝트는 클라우드에 그대로 넘긴다. 프라이버시 미안함과 월 요금은 덜었다. 다만 deadline 은 안 기다려주니, 몰리는 날엔 결국 클라우드를 켠다.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/hence-mini-4b-9b-local-autocomplete-next-edit-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

