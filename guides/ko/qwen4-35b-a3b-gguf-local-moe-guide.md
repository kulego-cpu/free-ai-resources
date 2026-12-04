---
title: "35B 모델인데 Q4가 32.77 GB나 되는 이유: unsloth/Qwen4-35B-A3B-GGUF의 20B Engram 구조와 18GB RAM 구동"
description: "unsloth/Qwen4-35B-A3B-GGUF 전체 샤드 용량을 확인해 보니 BF16 기준 105.06 GB에 달했다. 추가된 20B Engram 테이블을 SSD에 매핑해 두면 3-bit 양자화 버전을 18GB 메모리 환경에서도 돌릴 수 있다."
pubDate: 2026-12-04
author: "Xiaoke · FreeAI Dog 핵심 개발팀"
category: "일반 하드웨어"
tags: ["Qwen4", "GGUF", "MoE", "Engram", "Unsloth", "로컬LLM"]
featured: true
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/qwen4-35b-a3b-gguf-local-moe-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


# 35B 모델인데 Q4가 32.77 GB나 되는 이유: unsloth/Qwen4-35B-A3B-GGUF의 20B Engram 구조와 18GB RAM 구동

오늘 `unsloth/Qwen4-35B-A3B-GGUF` 파일 목록을 내려받다가 터미널을 보고 2초간 멈췄다.

명목상 `35B` 파라미터 모델이면 보통 Q4_K_M 양자화는 `20 GB` 초반대에 들어온다. 그런데 Unsloth의 `UD-Q4_K_M`은 `32.77 GB`, `Q8_0`은 `55.87 GB`, `BF16` 3개 샤드 합계는 무려 `105.06 GB`나 된다.

Unsloth가 샤드를 잘못 묶었나 싶어 모델 카드의 파라미터 명세표를 열어보고서야 이유를 알았다.

---

## 1. 35B는 백본일 뿐, 디스크에는 실제로 57B가 들어 있다

`Qwen4-35B-A3B`는 하나의 덩어리가 아니라 세 부분이 합쳐진 구조다:

- **MoE 추론 백본**: 전체 `35B` 파라미터, 256개 전문가 중 토큰당 라우팅 8개와 공유 1개만 켜져 실제 연산에 참여하는 활성 파라미터는 `3B`다;
- **Engram n-gram 임베딩 테이블**: 2번째 레이어에 들어가는 1,000만 개 bigram·trigram 조회 테이블로, 이 부분만 `20B` 규모다;
- **MTP 예측 헤드와 비전 인코더**: 추가로 `2B` 규모 MTP 헤드가 붙어 별도 파일 `mtp-Qwen4-35B-A3B-Q8_0.gguf`만 `1.87 GB`를 차지한다.

이렇게 계산이 맞아떨어진다. `35B` 백본에 `20B` Engram, `2B` MTP 헤드를 더하면 디스크상 덩치는 `57B`다. Q4가 `32.77 GB`까지 커진 것도 이상할 게 없다.

---

## 2. 28GB짜리 3-bit 파일을 어떻게 18GB RAM에 넣는가

28GB 파일을 18GB 메모리에 욱여넣는다는 말, 처음에는 나도 믿기 어려웠다.

Unsloth README 상단에는 3-bit 버전이 18GB에서 돌아간다고 적혀 있다. 어떻게 28GB를 18GB에 넣을까? 핵심은 그 `20B` Engram 파일에 있다. 행렬 곱셈 가중치가 아니라 정적인 n-gram 인덱스 테이블이기 때문에 `llama.cpp`의 `mmap`으로 SSD에 걸어두고 필요할 때만 읽어오면 VRAM을 거의 쓰지 않는다.

HN의 `mekpro` 역시 VRAM을 먹지 않고 지능만 챙길 수 있는 `20B` 임베딩 계층은 남는 장사라고 평가했다. Artificial Analysis v5.0.2 점수에서도 `Qwen4-35B-A3B`는 `3B` 활성 파라미터만으로 `25`점을 받아 `Mistral Large 4`의 `26`점을 바짝 쫓았다.

물론 대가는 있다. 긴 대화를 십여 분 이상 연속으로 돌리면 Engram이 SSD에서 계속 랜덤 읽기를 일으킨다. 방열판 없는 노트북 NVMe가 발열로 속도 저하를 겪지 않을지 장담하기 어렵다. README에 온도 언급은 없으니 장시간 돌릴 때는 `iostat`으로 디스크 온도를 살펴보는 편이 안전하다.

---

## 3. 양자화 등급별 샤드 용량과 메모리 기준

Hugging Face API에서 전체 51개 GGUF 샤드를 받아 폴더별로 합산한 실제 용량은 다음과 같다:

- `UD-IQ1_S`, `19.81 GB`. 16GB 메모리 맛보기용으로는 돌릴 수 있지만, 로딩이 끝나면 긴 대화를 이어갈 여유가 거의 남지 않는다.
- `UD-IQ2_XXS`와 `UD-IQ2_S`, `21.79 GB`와 `23.79 GB`. 24GB Apple Silicon 맥북에 들어가기는 하지만 긴 컨텍스트 여유분은 빠듯하다.
- `UD-IQ3_S`와 `UD-Q3_K_XL`, `27.76 GB`와 `28.76 GB`. 앞에서 말한 18GB 오프로드 구성이 주로 이 구간에서 버텨준다.
- `UD-Q4_K_M`, `32.77 GB`. `32GB` 이상 메모리가 있다면 고민할 필요 없이 이 등급이 코드 작성에 가장 무난하다.

---

## 4. 터미널에서 내려받고 실행하는 방법

Unsloth Desktop 대신 `llama.cpp`를 직접 쓴다면, `Qwen4`는 `40`레이어 하이브리드 구조에 네이티브 `1,048,576` 컨텍스트를 지원하며 Sparse Attention의 KV 헤드가 `2`개뿐이라 KV 캐시 증가폭도 완만하다.

`UD-IQ3_S` 기준으로 파일을 받아 16K 컨텍스트 테스트를 돌리는 명령은 다음과 같다:

```bash
pip install -U huggingface_hub
huggingface-cli download unsloth/Qwen4-35B-A3B-GGUF \
  --include "UD-IQ3_S/*.gguf" \
  --local-dir ./qwen4-35b-iq3s
llama-cli -m ./qwen4-35b-iq3s/UD-IQ3_S/Qwen4-35B-A3B-UD-IQ3_S-00001-of-00002.gguf \
  -c 16384 -ngl 99 -fa on \
  -p "디렉터리 내 모든 JSON 파일의 키 개수를 세는 Python 스크립트를 작성해 줘"
```

실행 전 두 가지는 짚고 넘어가자. 첫째, 로컬 `llama.cpp`에 최신 `qwen4_moe` 아키텍처 지원이 병합되어 있어야 한다. 구버전 바이너리는 알 수 없는 아키텍처 오류를 뱉고 바로 종료된다. 둘째, 8GB나 12GB 메모리 구형 노트북에서는 `UD-IQ3_S`를 무리하게 올리지 말자. Engram을 SSD로 빼도 나머지 MoE 활성 레이어만으로 스왑 지옥에 빠진다. 8GB 기기에서 `35B`가 버겁다면 얌전히 `8B` 이하 밀집 모델로 내려오는 편이 낫지 않을까?

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/qwen4-35b-a3b-gguf-local-moe-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

