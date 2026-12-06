---
title: '5.93 GB로 27B 온디바이스 에이전트 돌리기: Ternary-Bonsai-2.5-27B-GGUF 포맷 선택, b11556 깨짐 함정, -np 1 VRAM 한계선'
description: 'Qwen3.8-27B를 1.76 bpw 삼진 양자화로 5.93 GB까지 줄이면서 AppWorld 90.5, SWE-bench Verified 75.6을 기록한 prism-ml/Ternary-Bonsai-2.5-27B-GGUF의 파일 크기, llama.cpp b11556 호환 조건, kotyKD의 RTX 3080 10GB 실측 피드백을 정리합니다.'
pubDate: 2026-12-06
category: 'guide'
tags:
  - 'Ternary-Bonsai'
  - '삼진양자화'
  - 'GGUF'
  - 'llama.cpp'
  - '온디바이스에이전트'
author: '小可'
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/ternary-bonsai-2-5-27b-gguf-agent-local-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


5.93 GB.

원본 FP16 가중치는 53.8 GB다. 약 9분의 1로 줄였는데도 Prism ML 모델 카드 기준 `SWE-bench Verified`가 `75.6`에 걸려 있다.

요즘 Hugging Face 트렌딩에 `prism-ml/Ternary-Bonsai-2.5-27B-GGUF`가 계속 올라와 있다. 다운로드 수는 중복 집계가 심해서 정확한 숫자는 따로 적지 않는다. `Qwen3.8-27B` 하이브리드 어텐션 기반에 `1.76 bpw`로 압축했고, 도구 호출 5종 벤치마크 평균은 `77.2` 대 FP16 `77.7`이다. 0.5점 차이다——시드 흔들림 범위를 생각하면 오차가 아니라고 장담하긴 어렵다.

내 컴퓨터에서 GGUF 8종을 다 받아 GPU별로 재실측한 것은 아니다. 아래 파일 용량과 포크 호환 기준, 점수는 전부 HF 트리 API, `README.md`, `PrismML-Eng/Bonsai-demo`, 그리고 `discussions/1`의 `kotyKD` 글을 대조해 정리했다. `8 GB`~`12 GB` 그래픽카드 사용자가 막히는 지점은 양자화 수식이 아니라 저장소에 올라온 3가지 비슷한 접미사 `PTQ1_0`, `PQ2_0`, `Q2_0`에 있다.

---

## 접미사 셋에 커널 둘——잘못 받으면 경고 없이 깨진 글자만 나온다

Hugging Face 파일 목록을 열면 27B 본체 6개와 비전 프로젝터 2개가 올라와 있다. 용량은 비슷해도 돌아가는 런타임 조건이 다르다.

| 접미사 | 실제 파일 크기 | 호환 런타임 | 핵심 전제 |
| :--- | :--- | :--- | :--- |
| `PTQ1_0` | 5.99 GB / 5.58 GiB | PrismML `llama.cpp` 포크 | CUDA 최속, 본가 PR `#29672`·`#29676` 심사 중 |
| `PQ2_0` | 7.25 GB / 6.76 GiB | PrismML `llama.cpp` 포크 | Apple Metal 벤치마크 주력, 본가 미지원 |
| `Q2_0` | 7.67 GB / 7.15 GiB | 업스트림 순정 `llama.cpp` | `b11556` 이상 필수 |
| `*-mtp.gguf` | 약 0.24 GB 추가 | 각 백엔드 + 드래프트 헤드 | 다중 토큰 예측 헤드 포함 |
| `mmproj-Q8_0` | 0.63 GB / 0.59 GiB | 멀티모달 비전용 | 텍스트 전용이면 불필요 |

가장 주의할 함정은 `Q2_0` 버전이다. 모델 카드 경고대로 순정 `llama.cpp`는 PR `#29600`으로 Fast Walsh-Hadamard 커널이 들어간 `b11556` 이상만 지원한다. 구버전으로 `Q2_0`를 열면 에러가 날까. 안 난다. 경고 한 줄 없이 열리고 알아볼 수 없는 쓰레기 토큰만 계속 뿜어낸다……겉으로는 정상 실행처럼 보인다.

내장 엔진을 쓰는 데스크톱 앱이라면 `llama-cli --version`부터 찍어 봐야 한다. NVIDIA 카드에서 제일 작은 `5.99 GB` `PTQ1_0`을 쓰려면 순정 `llama.cpp`는 타입 자체를 거부하므로 `PrismML-Eng/llama.cpp` 릴리스나 직접 빌드를 써야 한다.

```bash
llama-cli -hf prism-ml/Ternary-Bonsai-2.5-27B-GGUF:Q2_0 \
  -ngl 99 -fa on -c 32768 \
  --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0 \
  -p "Explain quantum computing in simple terms." -n 16384
```

`--min-p 0`은 기본값 `0.05`를 끄는 옵션이고 `-n 16384`는 사고 토큰 여유분이다. 기본 추론 강도가 `xhigh`이고 `low`는 막혀 있어 `-n 256`처럼 짧게 잡으면 답이 나오기 전에 잘린다.

---

## 6 GB 파일이 10 GB GPU에서 VRAM을 넘기는 이유

파일이 `5.99 GB`인데 `10 GB` GPU에서 넘칠 수 있을까.

HF 토론방 `discussions/1`의 "KV Cache Tip" 글에서 `kotyKD`가 RTX 3080 10 GB 메모리 초과를 공유했다. 내게 3080 실기가 없어 4090에서는 재현이 안 되므로 스레드에서 확인된 사례 전달로 적는다. `llama-server` 자동 모드는 공용 KV Cache 위에 요청 슬롯 4개를 한 번에 열어 둔다. 데스크톱 화면 출력 점유까지 겹치면서 총 VRAM 사용량이 약 `9.5 GB`까지 치솟았다고 한다.

혼자 로컬에서 띄울 때는 `-np 1`로 슬롯을 1개로 고정한다.

```bash
./build/bin/llama-server \
  -m Ternary-Bonsai-2.5-27B-PTQ1_0.gguf \
  -ngl 99 -fa on -c 32768 -np 1 --min-p 0 --port 8080
```

같은 스레드에서 `kotyKD`가 `-np 1`을 추가한 뒤에는 총 VRAM이 약 `7.8 GB`로 내려갔다. `8 GB` 카드에서 32K 컨텍스트를 꽉 채우려면 `-c` 수치도 같이 낮춰야 안전하다.

---

## 1.76 bpw와 기존 2-bit GGUF 비교표

아래 표 수치는 전부 Prism ML 모델 카드 백서 표를 옮긴 것이며 내 장비에서 7가지 구성을 다시 돌린 값이 아니다. `GSQ-RCO`와 `Unsloth UD-IQ2_XS`도 같은 `xhigh` 사고 모드 기준표에서 가져왔으므로 공식 조건 참고치로만 보자.

| 평가 항목 | Qwen3.8 FP16 | GSQ-RCO IQ3_XXS | GSQ-RCO IQ2_XS | Unsloth UD-IQ2_XS | Bonsai 2 27B | Bonsai 2.5 27B |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| 크기 GB | 53.8 | 10.1 | 8.4 | 7.6 | 5.93 | 5.93 |
| 가중치당 비트 | 16.0 | 3.00 | 2.50 | 2.27 | 1.76 | 1.76 |
| 도구 5종 평균 | 77.7 | 75.3 | 65.6 | 75.3 | 67.0 | 77.2 |
| AppWorld | 93.2 | 86.1 | 46.5 | 89.6 | 51.2 | 90.5 |
| SWE-bench Verified | 80.6 | 73.2 | 74.4 | 71.8 | 60.8 | 75.6 |
| Terminal-Bench 2.1 | 70.8 | 66.3 | 53.4 | 53.9 | 52.8 | 60.1 |
| DeepSWE | 30.1 | 27.0 | 17.7 | 17.7 | 0.0 | 27.0 |

눈에 띄는 쪽은 `GSQ-RCO IQ2_XS`다. Bonsai 2.5보다 1.4배 크고 `τ²-Bench`는 `79.5`를 받았는데 `AppWorld`에서 `46.5`로 무너졌다. 약 5분의 1 작업에서 응답도 보지 않고 API 호출 스크립트를 통째로 지어내 완료 처리해 버렸기 때문이라고 설명한다.

Bonsai 2.5는 `AppWorld`를 `51.2`에서 `90.5`로, `DeepSWE`를 `0`에서 `27.0`으로 복구했다. 약점도 분명하다. `BFCL v4`는 `67.2`로 FP16 대비 `3.6`점 빠졌고 `Terminal-Bench 2.1`도 `60.1`로 1.7배 큰 `IQ3_XXS`의 `66.3`에는 못 미친다. 16개 범용 벤치마크 평균은 `82.1` 대 FP16 `84.3`으로 적혀 있다.

---

## Mac과 NVIDIA 환경별 선택 기준

- **NVIDIA GPU**: `Ternary-Bonsai-2.5-27B-PTQ1_0-mtp.gguf`와 `PrismML-Eng/llama.cpp` 조합이 가장 빠르다. MTP 적용 시 `1.5 - 1.8x` 빨라져 H200/B200 약 `300 tok/s`, RTX 5090 `280 tok/s` 이상으로 기록됐다.
- **Apple Silicon Mac**: MLX 변환판 `Ternary-Bonsai-2.5-27B-mlx-2bit`보다 `PQ2_0` + `PrismML-Eng/llama.cpp` Metal 쪽이 낫다. M5 Pro 기준 MLX는 프리필 `348 tok/s`·디코드 `21.7 tok/s`, `llama.cpp` Metal은 `416 tok/s`·`30.2 tok/s`다. M4 Pro에서는 MTP 효과가 거의 없다.
- **포크 없이 쓸 경우**: `b11556` 이상 순정 `llama.cpp`에서 `Q2_0`을 쓴다. H200 기준 `150 tok/s`에서 `109 tok/s`로 내려가지만 별도 빌드 부담이 없다.

짧은 질답 응답 속도가 우선이면 추론 강도를 `xhigh`에서 `medium`으로 내리는 편이 좋다. 가벼운 대화 한 줄에 `<think>` 대기만 십몇 초 걸리면 답답할 수밖에 없다.

이 글은 HF 파일 트리, Prism ML 문서, `kotyKD` 스레드를 대조해 정리했고 내 손으로 M5 Pro나 RTX 5090에서 `PQ2_0`을 직접 돌리지는 못했다. 다른 환경에서 수치가 다르게 나오면 편하게 짚어 주기 바란다.

---

### 참고 링크

1. HF 모델 카드 및 파일 목록: `https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF`
2. 공식 데모 및 실행 스크립트: `https://github.com/PrismML-Eng/Bonsai-demo`

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/ternary-bonsai-2-5-27b-gguf-agent-local-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

