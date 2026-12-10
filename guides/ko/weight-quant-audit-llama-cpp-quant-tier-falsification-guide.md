---
title: 'weight-quant-audit 을 M1 Air 에서 직접 감사했다、llama.cpp 양자화 단계 고르는 흔한 수들을 대부분 반증했다'
description: '12월 7 일 생성、8 일 push、0 star、watcher 1、issue 0、commit 1. 이름은 도구라 걸었지만 실체는 Python 12,268 줄에 15MB 커밋 JSON. GPU 계측값은 재현 못 한다. 평가는 llama.cpp 의 server-cuda 이미지에 얹혀 있고 Track 1 의 35B 는 2×24GB 를 요구한다. 다만 저장소 감사엔 Nvidia 카드가 필요 없다. M1 Air 에서 소스를 clone 하고、part_a 의 CUDA 어설션을 읽고、pyproject 가 torch 를 cu128 에 박아둔 걸 밟고、gh 가 없어 curl 로 갈아타고、committed JSON 을 python 으로 쪼개 다시 계산했다. SVD 의 0.015%、마지막 단계의 153%에서 216% 는 내가 직접 낸 수다.실습 과정、내가 뽑은 반증、그리고 Mac 에서 아직 쓸만한 두 가지 Recipes 를 적는다.'
pubDate: 2026-12-10
category: 'guide'
tags:
  - 'llama-cpp'
  - 'GGUF'
  - '양자화단계'
  - '실습감사'
  - '부정결과'
author: '小可'
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/weight-quant-audit-llama-cpp-quant-tier-falsification-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


12월 7 일 생성、8 일 push。0 star、watcher 1、issue 0、commit 1。저장소는 weight-quant-audit。0 star, 그런데 왜 굳이 열까. 아래를 봐라.

이름은 도구라 건다. 펼쳐보면 Python 12,268 줄, 15MB JSON 을 그냥 저장소에 커밋, 테스트는 4 개뿐. 별부터 누르지 마라.

GPU 계측값은 재현 못 한다. 평가 전체가 llama.cpp 의 server-cuda-v1.1.1 이미지 위에서 돈다. Track 1 의 Qwen4-35B-A3B 는 VRAM 을 2×24GB 먹는다. 내 손엔 M1 Air 한 대뿐이다.

그런데 이 저장소 감사에 GPU 가 필요하나? 아니다. clone、소스 읽기、JSON 분해、재계산. 전부 Air 에서 했다. 먼저 과정을 깔겠다.

---

## 1. 노트북에서 한 일

`git clone --depth 1` 로 받는다. `wc -l *.py` 는 12,268 줄을 센다. `ls results/` 에는 커밋된 json、csv、png 가 줄줄이、RESULTS.md 가 세 개. 이 한 걸음만으로 실험을 진지게 돌린 사람임을 알 수 있다. 껍데기가 아니다.

`part_a_audit.py` 를 읽는다. 15 행에서 `CUDA_VISIBLE_DEVICES` 를 비운다. 152 행에서는 CUDA 가 없음을 assert 까지 한다. Part A 는 일부러 CPU 전용으로 만든 거라、그 Air 에서 이 절은 실제로 돈다.

인기를 알고 싶어 버릇처럼 `gh api` 를 쳤다. `zsh: command not found: gh`, 이 기계엔 GitHub CLI 가 없다. 돌아가기. `curl` 로 `api.github.com` 을 때려 star 0、fork 0、watcher 1、open_issues 0、생성 12-07、push 12-08 을 받아왔다. 하루 남짓한 개인 저장소, 커뮤니티는 아직 못 봤다.

 제일 꺾이는 함정은 `pyproject.toml` 에 있다. torch 소스를 download.pytorch.org 의 cu128 인덱스에 못 박았다. README 대로 `uv sync` 하면 Mac 은 CUDA wheel 을 가지러 가서 터진다. Part A 를 돌리려면 먼저 torch 를 CPU 나 MPS 빌드로 바꿔야 한다. README 가 이걸 적었나? 없다. 의존성 읽다가 처음 밟았다.

마침내 모델엔 손대지 않았다. 다만 `results/` 의 날 JSON 을 python 으로 열고、핵심 숫자 몇 개를 다시 계산했다. 아래는 README 옮겨 적기가 아니라 데이터에서 파낸 값이다.

---

## 2. 내가 다시 계산한 반증

저자는 Hessian 가중 SVD-LoRA 를 밀었다. `part_c_part3_pareto.json` 을 열고 Llama IQ3_S 의 pareto_table 을 봤다. 밑바탕은 3.6823 GB、wiki Mean KLD 0.09733.

top6 r=16 SVD-LoRA 는 3.376 MiB 를 더한다. 계산하면 Mean KLD 가 0.097345、차이 **+0.015%**. 움직인 게 없다. 전층 r=16 은 더 심각하다. 기껏해야 동급이라 봤다. 18 MiB 를 더하는데 Mean KLD 가 오히려 **3.1%** 오른다. 18 MiB 헛더하기、순손실이다. README 는 "flat/worse" 로 얼버무리기만、이 수는 내가 표에서 뽑았다.

다음은 `part_c_g3_layer_ablation.json` 으로 깊이 집중을 확인한다. 저자는 마지막 층 blk.31 의 ffn_down 만 q6_K 로 올렸고、계산하면 down_l2_eq 감소폭의 **153.2% 와 215.8%** 를 재현한다. 대조로 첫 층 blk.0 을 같은 바이트로 하면、down_l2_eq 대비 **+12.33%**、오히려 나쁘다. 오차는 깊은 층에 몰린다. 이건 날 JSON 에서 홀로 재현했다.

attention 의 gauge rebalancing 은 뭔가. 저자는 층마다 QK 와 VO 의 Frobenius 차를 정확한 GQA 로 균등화한다. FP32 KL 은 8.85e-12 로 떨어지고、Top-1 100%. 완전 무손 재배치처럼 보인다. 그런데 Q4_K_M 과 Q2_K 의 Mean KLD 차가 -1.05% 에서 +0.54%. 전부 표준오차 한 배 안쪽. 왜 헛도는가. k-quant 는 32 요소마다 독립 scale 을 주니、스칼재 배치를 sub-block scale 이 통째로 삼킨다. 한 번 더 셈하면、q/k/v/o 는 Qwen2.5-7B 의 10.79%、SwiGLU MLP 가 87.40%. 이 정도 흔들론 물결이 안 인다.

Hadamard 잔차 회전은 더 처참하다. 저자 데이터로 48/48 전부 나빠졌다. Llama 는 11.5% 에서 199.1%、Qwen 은 13.8% 에서 115.0% 로 오른다. 그는 걸 가우시안 노이즈 바닥 함정이라 부른다. 회전이 imatrix 의 대각 이방성을 뭉개、Qwen 의 ffn_gate/up max/median 이 42,994 에서 8.4 로 떨어진다. 무손인 FP32 RMSNorm 을 양자화 가중치에 접어 넣어、노이즈 에너지가 1.31 에서 1.91 배 는다. Hadamard 는 늘 먹히는 간판 수가 아니었나. 저자가 한 번 돌려 직접 걷어찼다.

---

## 3. Mac 에서 아직 통하는 둘

첫째, 진단 유도 네이티브 `--tensor-type`. 한마디로、IQ3_S 의 마지막 몇 층 ffn_down 을 q4_K 로 손으로 올리고、전체를 한 단 올리는 건 하지 마라. 저자는 Llama 를 top6、31、30、29、28、27、26 으로 놓고、이 6 층이 층 전체 오차합의 73.15% 를 차지한다. Qwen 은 L27/26=q4_K 를 골라 22.3 MiB 만 더하고、wiki KLD 4.83%、Code 10.95% 를 깎는다. 대조로 IQ3_M 으로 한 단 올리는 건 71 에서 98 MiB 를 쓰고 -1.80% 에서 +3.19% 를 얻는다.

같은 바이트 예산에、한 두 층 손올리기가 통째 올리기를 이긴다. 이건 M1 에서 통한다. `llama-quantize` 는 Metal 에서 그대로 돌고、3090 없이도 IQ3_S 에 마지막 두 층 q4_K 를 스스로 재현할 수 있다.

둘째、단계 고기를 PPL 이 아니라 KLD 로 본다. 저자는 Qwen4-35B 를 BF16 에서 UD-Q2_K_XL 까지 새긴다. BF16 의 wiki PPL 은 7.4062、UD-Q2_K_XL 는 오히려 낮은 6.9497.

PPL 이 떨어졌다、기뻐해야 하나? 아니다. 같은 단에서 Top-1 agreement 는 100% 에서 86.04% 로、Mean KLD 는 0 에서 0.1223 nats 로 는다. 이유는 간단、양자화가 logits 분포를 납작하게 만들고 낮은 확률 token 을 끌어올린다. log-likelihood 는 좋아 보이지만 top-1 은 이미 샜다. PPL 만 보고 단을 고르면 거의 한 번은 속는다. 그런데 커뮤니티 순위판은 PPL 로 줄을 세운 게 많다……

---

## 4. 그 상류 버그、절반만 믿는다

저자는 보고한다. `--tensor-type` 으로 ffn_down 을 한 층만 덮으면、llama-quantize 내부의 3 나머지 카운터가 어긋나、본래 Q6_K 여야 할 하류 층이 몰락 강등된다고. 피하는 법은 한 층만 pin 하지 말고、ffn_down 을 전부한꺼번에 pin 하라는 것.

llama.cpp 의 master 에서 `tools/quantize/quantize.cpp` 를 당겼고、980 줄이다. `--tensor-type` 이 텐서 이름 부분문자열로 매칭되는 건 확인했다. 다만 그 3 나머지 카운터는 현행 master 에서 바로 못 찾았다、아마 그가 고정한 v1.1.1 을 겨눈 얘기일 거다. 그래서 이건 저자 보고로 싣고、내가 보증하진 않는다. Air 에서 ffn_down 을 건드리려면、안전하게 전부 pin 이 낫다.

---

## 5. 내 선과 결론

범위를 긋자. 소스는 clone 했고、part_a 의 assert 는 읽었고、cu128 함정은 밟았고、API 는 curl 로 때렸고、results 의 JSON 도 쪼개 다시 계산했다. SVD 의 0.015%、깊이 쪽 153% 에서 216% 는 이 Air 에서 낸 값이라、네가 순서를 밟으면 재현된다.

Part A 를 실제로 돌렸나? torch 소스를 안 바꿨고、안 돌렸다. Part B 와 C? 그냥 넘겼다. llama.cpp? 컴파일 안 했다. 그래서 attention 과 Hadamard 몇 조、PPL 한 조는 저자가 커밋한 결과지、내 재현이 아니다. JSON 에서 쪼갤 수 있는 건 전부 다시 계산했고、GPU 위 몇 조는 카드가 없어 저자 수를 따른다. 선은 여기다.

그는 단 고르기 일을 끝냈지만、설치 가능한 CLI 로는 안 냈다. 부결과 집합에 코드 부록을 붙은 것에 가깝다. 저자는 README 에서 긍정 발견、반증 가설、부정 결과를 동량으로 싣겠다고 명시했다. 이 감사、JSON 을 한 시간 씹을 값어치가 있나?

Hadamard 와 SVD-LoRA 를 하나씩 밟아 눕히고도 "R1 fails 48/48" 을 적어두는 저장소는 드물다. 0 star 로 걸려 있다、필요한 만큼 가져가라. 손에 M1 이 있으면、IQ3_S 에 q4_K 처방을 먼저 한번 직접 시도할까、귀찮아서 unsloth 의 다된 UD 단으로 도망칠까.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/weight-quant-audit-llama-cpp-quant-tier-falsification-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

