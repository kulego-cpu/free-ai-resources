---
title: "Nanbeige4.3-3B를 뜯어본다: 3B 순환 변압기가 가중치를 2.60 GiB로 쥐어짜고 왜 512K를 내세우나"
description: "공식 GGUF는 Q4_K_M을 2.60 GiB, 컨텍스트 512K로 적었다. config를 내려받아 KV cache 장부를 내 손으로 계산해봤다—8GB에 돈다는 말의 진짜 대가는 가중치가 아니라 KV 칸에 숨어 있다."
author: "FreeAI Hub 운영팀"
category: "架构剖析"
pubDate: 2026-12-12
tags:
  - "Nanbeige"
  - "GGUF"
  - "QAT"
  - "KV cache"
  - "llama.cpp"
  - "looped transformer"
featured: true
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/nanbeige43-3b-qat-gguf-looped-transformer-8gb-kv-reality-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


<img src="https://img.freeaidog.com/images/blog/nanbeige43-3b-architecture.webp" alt="Nanbeige4.3-3B 구조와 VRAM 장부" />

같은 HF 카드에 두 숫자가 나란히 적혀 있다. `Q4_K_M` 가중치 2.60 GiB, 컨텍스트 최대 512K. 첫눈에 걸렸다. 3B 몸집으로 512K를 감히 내세우고, 8GB 카드에 들어가겠다는 건가. 이 둘을 나란히 놓으면, 실체가 진짜이거나, 아니면 계산 안 해볼 상대를 노리고 문구를 걸었거나, 둘 중 하나다.

세 개의 README와 `config.json`을 전부 내려받았다. 그 2.6G 가중치를 받아서 서버를 띄우진 않았다. 확인한 건 얼마나 빠른지가 아니다. 내건 숫자가 앞뒤가 맞는지다. 결론부터 놓는다. 맞는다. 다만 8GB에 돈다는 말의 물은 가중치 칸이 아니라 KV cache 칸에 숨어 있다.

## 3B를 어떻게 늘리나

먼저 구조, 이게 월급의 뿌리다. `config.json`의 `num_hidden_layers`는 22, 바로 옆에 `num_loops`가 2다. 이건 Looped Transformer로, 같은 22층을 추론 때 두 바퀴 돌린다. 쌓아올린 깊이를 순환으로 사서 쓰는 셈이다. 겉보기엔 44층, 가중치는 한 벌. 임베딩 빼고 3B가 어째서 9B, 15B 급과 겨룬다 하는 걸까. 매개변수량이 아니다. 이 loop다.

어텐션 칸도 같은 절약의 결에 맞는다. query 헤드 48, `num_key_value_heads`는 8뿐, 표준 GQA로 KV를 육분의 일로 깎는다. `rope_theta`는 1.2e8까지 끌어올렸다. 이건 초긴 컨텍스트용 회전 주파수, 4K 소형이 쓸 값이 아니다.

학습 쪽이 내건 건 OPD, On-Policy Distillation이다. 자사의 더 큰 33B에서 증류해, SFT와 RL 사이에 끼웠다. 점수는 전부 공식 자가 보고·thinking 모드, 41개 벤치를 아우른다. 나는 특히 긴 절차 항을 봤다. Terminal-Bench 2.1은 68.57. SWE-bench Pro는 67.85. DeepSWE는 21.24. 같은 행의 ≤4B 기준선을 보면, DeepSWE은 대부분 0에서 0.88 사이를 기어간다. 이 격차는……눈에 확 들어온다.

한 가지는 짚고 간다. 상대 열은 공식 카드에서 마스된 가명이다. 어느 시판 모델인지는 내가 단정하지 않는다. 카드가 준 상대 위치만따라 적는다. 숫자는 돌린 진짜라고 믿는다. 다만 어떻게 틀을 짜고 어느 칸을 비웠는지는, 업체의 손놀림이다.

## 내가 계산한 KV 장부가 요점

가중치 크기는 겉의 장부다. 실제로 VRAM을 잡아먹는 건 컨텍스트 쪽 KV다. config 실값으로 손으로 계산했다. 22층, KV 헤드 8, `head_dim` 128, FP16 한 값에 2바이트. 결과는 이렇다. 65K 컨텍스트면 KV cache 약 5.50 GiB, 512K까지 흔들면 약 44.0 GiB.

알리겠다. Q4_K_M 가중치는 2.60 GiB뿐이다. 그런데 65K를 실제로 열고 KV를 기본 FP16으로 두면, cache만 5.5G, 가중치까지 더해 8.1G로 달린다. 당신의 8GB 카드는 모델을 올리고 OS 여분을 깎으면, KV가 부풀는 순간 뚫린다. 이건 2.6G 소형 모델이 주는 착각에서 자리 하나만큼 비껴 있다.

그래서 공식의 양자화 KV cache는 장식이 아니다. README 표는 Q4_K_M의 학습 목표를 `K: q5_1, V: q5_1`으로 싣는다. 내 식으로 접어 넣으면, 65K의 KV는 5.5G에서 약 1.9G로 떨어지고 가중치 2.6G와 합쳐 4.5G 안팎. 8GB 카드가 이제야 겨우 수만 token 긴 대화에 닿는다. 8GB에 돈다는 말은, KV까지 함께 양자화된 뒤에야 참이 된다. 저 `-ctk q5_1 -ctv q5_1`을 붙이지 않고 기본 FP16으로 긴 컨텍스트에 밀어넣으면, 터지는 건 자기자신이다.

512K는 어떤가. FP16이면 cache만 44G, Q8으로도 22G. 이건 노트북 할 일이 아니라 데이터센터 VRAM 할 일이다. 512K를 내세운 건 부풀리기가 아니다. 다만 그건 다른 급의 하드웨어, 2.60G 가중치·8GB에 돈다는 것과 판이하다. 자기 게임을 노트북에서 512K로 통째로 삼키는 그림은 그리지 마라.

## 로컬로 띄우기, 그리고 먹지 못하는 가속

길은 넓다. Ollama에 네 등급이 다 있다. 제일 쉬운 하나:

```bash
ollama run nanbeige/Nanbeige4.3-3B:q4_k_m
```

llama.cpp는 이 꼴. `llama.cpp >= v0.4.0`에 nanbeige 구조 지원이 컴파일돼 있어야 한다:

```bash
llama-cli -hf Nanbeige/Nanbeige4.3-3B-GGUF:Q4_K_M \
  --jinja -ngl 99 -fa on -c 32768 \
  -ctk q5_1 -ctv q5_1 \
  --temp 0.6 --top-p 0.95 --top-k 20 \
  --chat-template-kwargs '{"enable_thinking": true, "preserve_thinking": true}'
```

`-fa on`에 `-ctk`/`-ctv`를 얹어야 비로소 양자화 KV가 돈다. 위의 장부가 왜 핵심인지 이미 짚었다. 도구 호출은 공식이 `tool_call_format="xml"`을 권한다. agentic 용도의 온도는 1.0, 단순 문답은 0.6으로 내린다.

또 하나, DFlash2는 따로 짚을 값어치가 있다. 평범한 자기회귀 초안이 아니라, block-diffusion 초안이다. 공식은 한 바퀴에 닻 1·후보 7, GSM8K 수용 길이 6.15, MBPP 6.12, 종합 4.49, 무손실·출력 분포는 원모델에 맞춘다고 전한다. 맛있어 들리겠지?

함정은 접속에 있다. DFlash2가 열어둔 건 두 길뿐. SGLang와 vLLM. vLLM 쪽은 `vllm serve`에 `--speculative-config`, 더해서 `--gpu-memory-utilization 0.8`. 즉 llama.cpp나 Ollama, 개인 기계에서 제일 편한 길에서는, 이 확산 초안의 디코딩 가속을 먹지 못한다. 그 속도가 탐나면 vLLM이나 SGLang에 올려야 하고, 그건 대개 변변한 GPU를 뜻한다. 새 설계마다 내가 몇 번씩 마주치는 버릇과 똑같다. 논문 속 가속 수치와, 실제로 쓰는 경로가 먼저 나를 골라낸다.

## 누구에게 맞나

8GB 카드 한 장, 코드를 쓰고 도구를 쓰면서도 수만 token 긴 대화를 버티는 로컬 agent가 필요해. 이 Q4_K_M에 양자화 KV, 이건 진짜 발판이지 그림의 떡이 아니다. 4.5G 안팎 점유로 여분도 남는다.

512K에 마음이 흔들려 노트북으로 코드베이스를 통째로 넘기려 한다면, 깨어나라. 그건 22G에서 44G KV의 세계다. DFlash2의 몇 배 디코딩 가속을 빼먹으려면 먼저 vLLM이나 SGLang을 세워라. llama.cpp 길엔 아직 자리가 없다.

이 글에서는 가중치를 내려 서비스로 띄우지 않았고, 실측 tok/s도 안 잡았다. 그래서 처리량은 보고하지 않는다. 내가 한 건 딴 일이다. `config.json` 실값을 KV 식에 한 번 통하고, 이 주장이 장부로 맞는지 계산해봤다—2.60G 가중치, 8GB에 돈다, 거기에 양자화 KV. 맞는다. 긴 절차 점수는 업체 자가 보고로 인용했고, 재현은 안 했다.

스스로 가려려면 세 가지를 순서대로 확인하면 된다. Q4_K_M은 정말 2.60 GiB인가. 위에 Q6_K 3.47, Q8_0 4.13, BF16 7.77이 나란히 다 실려 있다. `num_loops`는 정말 2인가. `-ctk q5_1 -ctv q5_1`을 연 뒤, 당신의 8GB 카드가 원하는 컨텍스트 길이를 버티는가. 앞 둘은 HF 파일 목록과 config에 놓여 있다. 셋째는, 당신의 카드만 답할 수 있다.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/nanbeige43-3b-qat-gguf-looped-transformer-8gb-kv-reality-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

