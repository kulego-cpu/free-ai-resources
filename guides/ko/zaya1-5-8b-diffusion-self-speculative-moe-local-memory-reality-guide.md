---
title: "ZAYA1.5-8B-Diffusion 분해: 활성 1.3B 라고 적혀 있지만, 상주 9.5B 를 요구한다"
description: "Zyphra 공식 블로그, HF model card, llama.cpp PR, HN 토론을 전부 읽고 대조했다. 8.8B / 활성 1.3B 의 자기추정 확산 MoE, SWE-bench Verified 61.1% 보고. 데이터센터에서는 맛좋지만, 로컬 장부는 다른 이야기를 한다."
pubDate: 2026-12-11
author: FreeAI Hub 운영팀
category: 架构剖析
tags:
  - 확산 언어 모델
  - ZAYA1.5
  - MoE
  - 추측 디코딩
  - VRAM
  - 아키텍처
featured: false
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/zaya1-5-8b-diffusion-self-speculative-moe-local-memory-reality-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


Zyphra 가 12 월 10 일 ZAYA1.5-8B-Diffusion 을 공개했다. HN 에서 145 점까지 올라갔다.

제목은 상당히 요란하다. SWE-bench Verified 61.1%, 같은 급보다 2.1 배 빠르다.

공식 블로그를 한 절씩 읽고, HF 의 model card, prithivMLmods 의 GGUF 저장소, 그리고 llama.cpp 의 해당 PR 을 서로 대조해 봤다. 결론부터 놓겠다. 나는 이 글에서 벤치를 치할 생각이 없다. 분해하고 싶은 건 같은 카드 줄에 나란히 놓인 두 숫자다. 활성 1.3B, 체크포인트 9.5B. 로컬에서 돌리는 쪽에서는 이 둘이 정반대를 가리킨다.

<img src="https://img.freeaidog.com/images/blog/zaya1-5-8b-diffusion-architecture.webp" alt="ZAYA1.5-8B-Diffusion 단일 순행 자기추정과 활성 대비 상주 메모리 비교도" />

## 왜 이걸 확산 언어 모델이라 부를 수 있나

먼저 메커니즘부터 분명히 하자. 흔한 추측 디코딩하고는 다른 물건이다.

평범한 추측 디코딩, 블로그가 지목하는 DFlash 같은 경우 별도 초안 모델을 훈련한다. 큰 모델이 토큰 하나씩 검증하고. 모델 둘, 순행 두 번, 가중치 두 벌 몫의 VRAM 을 먹는다. ZAYA1.5 는 그 모양새를 거부한다. 한 벌이 초안을 쓰고, 같은 벌이 검증한다, 그것도 한 번의 순행 안에서.

그 한 번의 순행이 두 가지 일을 끌어안는다. 지금 초안을 자기회귀로 검증한다. 동시에 다음 라운드용 공유 mask canvas 를 계산해 놓는다.

그 16 개의 mask 자리는 뭐 하는 자리인가? 다음 초안의 판이다. 이번 라운드에 채택된 수만큼, canvas 위의 대응 자리는 이미 확정 텍스트와 짝이 맞는다. 그 앞은 건너뛰고, 그 뒤에서 다음 7 개를 집어온다. 한 판이 모든 채택 길이를 감당한다, 라고. 블로그는 여기가 초기 단일 순행 설계와의 차이라고 주장한다. 그쪽은 채택 길이마다 초안을 따로 준비했다.

숫자는 card 에서 그대로 옮긴다. 라운드당 인과 검증 좌표 8 개, mask 좌표 16 개, 초안 7 토큰.Their prompt packet 실측에서 라운드당 평균 2.2 개 채택, 그래서 한 라운드에 실제로 확정되는 건 3.2 토큰.

Markov head 도 걸려 있다. 한 스텝 확산은 각 좌표를 독립적으로 샘플링한다. canvas 는 어떤 토큰이 확정될지 알기 전에 이미 계산돼 있다. 뒤쪽 초안 자리는 상한다. 그 logits 를, 방금 확정된 토큰을 단서로 rank-256 Markov head 가 샘플링 시점에 고쳐준다. 블로그는 temperature 1 에서도 채택률이 안 무너진다고 분명히 적어 놨다. 탐욕만 잘 되면 의미가 없다는 얘기다.

내가 진짜 손을 멈춘 건 이 문장이다. 자기추정은 자기회귀 경로가 검증한 토큰만 확정시킨다. 그래서 출력 분포는 순수 자기회귀와 일치한다, 어떤 temperature 에서도.

품질을 깎아 속도를 사는 내기가 아니다. 무손실로 빠르게 하는 내기다. 이 설계 태도에는 감탄한다.

## 벤치는 벤더 실측이고, 조건도 카드에 적혀 있다

아래 수치는 전부 Zyphra 가 B200 에서 직접 잰 것이다. 내 환경 재현이 아니다. 조건도 함께 놓는다, 읽는 법에 그게 필요하니까.

16 개 평가, coding, agentic, reasoning 섞어서 평균 49.5%. SWE-bench Verified 61.1%. 블로그가 대응을 붙였다. Laguna XS 2.1 이 60.2%, 저쪽은 3 배에서 4 배 규모다. 급을 넘은 것처럼 보인다.

그런데 SWE-bench Pro v2 는 ZAYA 58.3, Laguna 77.4. 여기서는 진다. Terminal-Bench 2.1 은 27.7, Ling-3.0-Tiny 와 동률. 카드에 동률 항목도 써 놨다, 숨기진 않았다.

처리량 조건도 카드에 실려 있다. 478 개 프롬프트, 최대 32k, B200, FP8, 출력 4096 상한, prefix cache off, temperature 1. 단일 요청 약 1215 토큰/초, 1 에서 64 동시까지 같은 가중치를 자기회귀로 돌린 것 대비 1.7 에서 2.1 배, 128 동시에서는 25000 토큰/초를 넘긴다.

세 배치 실연. 100 개 시뮬레이션 과제에서 ZAYA 는 87 을 푼다, Qwen3.5-4B 에 DFlash 를 붙이면 38, Ling 은 22. 실제 Python 버그 171 개 재현에서 ZAYA 는 132, 18 분에 171 건을 모두 마친다. 두 베이스라인은 91 과 89. HMRC 와 아일랜드 정부 지불 실데이터로 만든 20 번의 월말 마감, ZAYA 는 17 건을 닫았고 나머지 둘은 9 와 3.

여기서 나는 좀 걸렸다. 상대를 누구로 잡았나? Qwen3.5-4B, Ling-3.0-Tiny, 다 sub-agent 방면의 동기들이다. Laguna 와 Nemotron 은 ZAYA 가 안 진 칸에만 등장한다. 수치가 실제 실행에서 나왔다는 건 믿는다. 숫자를 어떤 액자에 담아 식탁에 올리고 어느 칸을 비워 둘지는, 다른 문제다.

## 장부가 갈라지는 건 로컬 쪽이다

카드 첫 줄에 8.8B total, 1.3B active 라고 있다. 후반부만 보고 읽기를 끝내는 사람이 얼마나 될까.

두 숫자는 VRAM 에서 정반대 의미를 낸다. 1.3B 활성은 토큰당 계산이 가벼워 빠르다는 얘기다. 그런데 MoE 는 전체 가중치가 상주해야 한다. 전문가 파라미터를 디스크에 누워 있게 하고 필요할 때 주워 쓸 방법은 없다. 카드는 정직하게 갈라 적었다. 코어 8.8B, draft heads 별도 0.67B, 합쳐서 9.5B. BF16 은 41 개 분할 샤드.

prithivMLmods 가 양자화 라인업을 갖췄다.

```text
Zyphra-ZAYA1.5-8B-Diffusion.Q3_K_S.gguf   4.17 GB
Zyphra-ZAYA1.5-8B-Diffusion.Q4_K_M.gguf   5.61 GB   card 标 recommended
Zyphra-ZAYA1.5-8B-Diffusion.Q5_K_M.gguf   6.48 GB
Zyphra-ZAYA1.5-8B-Diffusion.Q8_0.gguf     9.53 GB
Zyphra-ZAYA1.5-8B-Diffusion.BF16.gguf    17.8 GB
```

8GB 카드면 Q4_K_M 의 5.61GB 를 넣고 여유가 조금 남는다. 그런데 컨텍스트 창이 131,072 다. 실제로 긴 세션을 돌리면 KV cache 가 그 여유를 통째로 먹어 치운다. KV 는 활성 1.3B 로 늘어나는 게 아니라, attention 전 층에서 는다.

HN 에서 solarkraft 가 정확하게 찔렀다. 이 급에서 MoE 는 아깝다, 로컬 운용에서 가장 아픈 건 항상 가중치를 통째로 RAM 에 얹어 두는 지점이라고. bee_rider 는 더 파고든다. 한 자리 수 VRAM 에서 실제로 도나? 텍스트 확산 모델은 양자화에 어떤 반응을 보이나?

이 두 질문에 벤더를 대신해 답할 수 없다. 카드에 소비자 카드 기준의 KV 실측 곡선이 없다. 8GB 에서 긴 컨텍스트를 걸었을 때 OOM 경계도 안 적혀 있다. 노트북 GPU 에서 편안하게 앉을 수 있는지는, 실제로 누군가 재는 걸 기다려야 한다.

더 중요한 얘기가 있다. 그 카드로 실제로 돌리는 물건은, 아마도 그들이 홍보하는 그 확산 경로가 아니다. 안 믿기나? 먼저 증거를 놓겠다.

llama.cpp 의 ZAYA 추가 PR #32071 을 열어 봤다. 11 월 18 일에 master 로 병합됨. 제목은 model: add Zaya1 8B. 본문은 base 가 돌아가는 데까지다. SSM_CONV 가 CUDA 에서 abort 되는 문제 수정도 같이 떨어졌다. 그리고 본문에 명시한다. base 먼저, GPU 와 speculator 는 이후로 넘긴다, 라고.

즉 llama.cpp 경로, 지금은 ZAYA1 을 자기회귀로만 돌리고 있다.

그 2.1 배는 도대체 어디에 살아 있나? 공식 하차 경로는 vLLM 커스텀 이미지다.

```bash
docker run ... vllm/vllm-openai:zaya Zyphra/ZAYA1.5-8B-Diffusion \
  --speculative-config '{"method": "single_forward"}'
# AMD 版 vllm/vllm-openai-rocm:zaya
# DGX Spark 要限流，并发压到 32 以内
```

목표 하드웨어를 소리 내어 읽어 봐라. Blackwell, H200, DGX Spark, MI355X. 네 본체에 꽂혀 있는 게 몇 장이나? 한 장도 없다.

## 이 글이 정말로 전하려는 것

데이터센터 급을 쥐고 있거나, 배치로 sub-agent 를 돌리려는 사람에게는, 이 모델은 볼 가치가 있다. Apache 2.0. 공식은 훈련 전 기간 오픈소스와 자체 합성 데이터만 썼고, 데이터 벤더의 태스크는 사지 않았다고 한다. 가중치도 prompt packet 도 HF 에 있다. vLLM 은 day-0 지원이다. 무손실 자기추정이라는 골격은 설계가 아름답다. 반복 텍스트 위에 채택률을 세운 안목도 옳다. 에이전트 세션에서는 토큰의 17% 에서 65% 가 이미 나온 8 토큰 이상의 중복 구간에 들어 있다. 바로 이 모델이 건 지반이다.

8GB 카드나 16GB Mac 에서 작고 빠른 코딩 모델을 건지려는 사람에게는, 이 글을 검수증으로 쓰지 마라. 오늘 설치 가능한 건 양자화 base 를 llama.cpp 에서 자기회귀로 도는 경로다. 그 2.1 배는 vLLM 쪽에 놔둔 그대로, 소비자 카드까지는 오지 않았다. 그래도 값이 0 이냐? 그건 아니다. 5.61GB 의 Apache 2.0 가중치를 열어 두고, 동률 벤치까지 정직하게 적어 놓은 모델은, 내려받아 만져 볼 값어치가 있다. 다만 그 2.1 배를 노리고 다가가지는 마라.

llama.cpp 가 speculator 를 떨구거나, 누군가 8GB 에서 긴 컨텍스트를 실제로 재서 터지는지 확인하면, 나는 이 글을 다시 끌어내 고칠 것이다.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/zaya1-5-8b-diffusion-self-speculative-moe-local-memory-reality-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

