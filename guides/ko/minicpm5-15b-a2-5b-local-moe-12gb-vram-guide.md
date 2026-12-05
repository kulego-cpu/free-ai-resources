---
title: "총 15B 중 활성 2.5B: MiniCPM5-15B-A2.5B의 8.49GB 양자화 용량과 12GB VRAM 실전 세팅"
description: "Hugging Face 모델 카드, config.json, GGUF 실제 바이트 용량을 바탕으로 openbmb/MiniCPM5-15B-A2.5B의 160개 전문가 MoE 구조, 524K KV 캐시 계산, 36개 벤치마크의 장문 약점과 llama.cpp b12847 투기적 디코딩 주의점을 정리한다."
pubDate: 2026-12-05
author: "샤오커 · FreeAI Dog 핵심 개발팀"
category: "가성비 하드웨어"
tags: ["MiniCPM5", "MoE", "GGUF", "llama.cpp", "DSpark", "온디바이스AI"]
featured: true
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/minicpm5-15b-a2-5b-local-moe-12gb-vram-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


# 총 15B 중 활성 2.5B: MiniCPM5-15B-A2.5B의 8.49GB 양자화 용량과 12GB VRAM 실전 세팅

온디바이스 모델이 15B급까지 올라오면 일반 PC에서 발목을 잡는 건 대개 VRAM 용량과 장문 맥락 붕괴다.

오늘 Hugging Face에서 `openbmb/MiniCPM5-15B-A2.5B`의 파일 목록, `config.json`, GGUF 저장소를 훑고 `r/LocalLLaMA` 반응도 같이 찾아봤다. 공식 홍보 문구는 화려하다. 총 `15B`, 토큰당 `2.5B` 활성, CMO 2026 공식 금메달 `123/126`, IMO 2026 자체 평가 `32`점, 거기에 Claude Code와 Codex 호환까지 내세운다.

파일 크기와 설정값, 36개 벤치마크 표를 펼쳐 보면 정말 그 정도로 일방적일까. 꼭 그렇지는 않다. 수학 증명과 일부 에이전트 지표에서는 분명 앞서지만, 장문 맥락과 지시 이행 약점 역시 자기 비교표에 그대로 찍혀 있다. `8.49 GB`짜리 `Q4_K_M` 가중치를 8GB 그래픽카드에 억지로 넣으면 똑같이 VRAM이 터진다.

---

## 1. `config.json`에서 확인되는 실제 구조

Hugging Face API의 safetensors 집계 기준 총 파라미터는 `15,002,556,640`개다. `BF16`이 `15,002,552,320`개, `F32`가 `4,320`개이며 Apache-2.0 라이선스를 따른다.

`config.json` 구조는 명료하다:

- 총 `28`개 레이어, `hidden_size` `2,048`, 어휘 수 `130,560`.
- `0`번 레이어는 Dense MLP로 중간 차원 `8,192`, `1`~`27`번 27개 레이어는 전부 MoE다.
- MoE 레이어마다 라우팅 전문가 `160`개를 두고 토큰당 라우팅 `16`개 + 공유 `1`개를 활성화하며, 전문가 중간 차원은 `512`, `routed_scaling_factor`는 `3.66`이다.
- 어텐션은 Gated GQA로 Q 헤드 `32`개, KV 헤드 `2`개, `head_dim` `128`, `max_position_embeddings` `524,288`, `rope_theta` `5,000,000`이다.

15B 모델이 어떻게 `524K` 컨텍스트를 내걸 수 있는지 KV Cache 계산부터 해보자.

FP16 기준 숫자 하나당 `2`바이트다. 토큰 하나가 28개 레이어를 통과할 때 필요한 KV 공간은:

$$2 \times 28\text{층} \times 2\text{헤드} \times 128\text{차원} \times 2\text{바이트} = 28,672\text{바이트}$$

토큰당 약 `28 KB`다. `8,192` 길이면 FP16 캐시가 `224 MiB`, `32,768` 길이면 약 `896 MiB`, `131,072` 길이도 `3.5 GiB` 안팎이다. `Q8_0` 캐시를 걸면 `32K` 창이 400MB대로 줄어든다.

토큰당 28KB는 분명 작다. 하지만 줄어든 건 캐시이지 가중치가 아니다. KV 헤드를 2개로 줄여서 524K를 적을 수 있었던 것이지, `8.49 GB`짜리 가중치는 1바이트도 줄지 않았다.

---

## 2. GGUF는 실제로 VRAM을 얼마나 차지하나

“모바일 3GB 메모리로 `30 tokens/s`”라는 문구만 보면 데스크톱 8GB GPU에서도 풀속도로 돌 것 같다. 두 환경은 포맷 자체가 다르다.

Hugging Face `blobs` API에서 직접 뽑은 공식 저장소별 실제 용량이다:

| 저장소 및 양자화 파일 | 실제 용량 | 대상 런타임 | 소비자 하드웨어 기준 |
| :--- | :--- | :--- | :--- |
| `MiniCPM5-15B-A2.5B-BF16.gguf` | `27.97 GB` | `llama.cpp` | 32GB+ VRAM 또는 64GB 통합 메모리 |
| `MiniCPM5-15B-A2.5B-Q8_0.gguf` | `14.87 GB` | `llama.cpp` | 24GB VRAM 카드 또는 24GB Mac |
| `MiniCPM5-15B-A2.5B-Q4_K_M.gguf` | `8.49 GB` | `llama.cpp` | 12GB VRAM부터 가능, 8GB 풀오프로드는 OOM |
| `MiniCPM5-15B-A2_5B-Q4_K_M-LCO.gguf` | `8.56 GB` | `llama.cpp-omni` | 모바일·저메모리 온디맨드 로딩 |
| `MiniCPM5-15B-A2_5B-Q3_gud-LCO.gguf` | `6.35 GB` | `llama.cpp-omni` | 8GB RAM 기기 최소 테스트용 |
| `MiniCPM5-15B-A2.5B-DSpark.gguf` | `822.5 MB` | `llama.cpp` | 투기적 디코딩 드래프트 헤드, 약 0.8GB 추가 |

8GB 그래픽카드는 여기서 막힌다. RTX 3060 8GB나 RTX 4060 8GB의 물리 VRAM은 `8,192 MiB`뿐이다. `Q4_K_M` 단일 파일만 이미 `8.49 GB`이고 CUDA 기본 점유, `822.5 MB` DSpark 드래프트, 추론 버퍼가 따로 붙는다. `-ngl 99`를 밀어 넣으면 즉시 OOM이 나거나 일부 전문가가 시스템 RAM으로 밀려나 PCIe 대역폭 병목으로 속도가 꺾인다.

모바일은 방식이 다르다. iPhone 18 Pro Max가 약 `3 GB`에서 `30 tokens/s`를 내는 건 `LES 1.0`, 네이티브 프리페치 라우팅 학습, `llama.cpp-omni`의 LCO 온디맨드 페이징으로 비활성 전문가를 플래시에 두고 예측 정확도를 약 `11%` 끌어올렸기 때문이다. 일반 PC의 표준 `llama.cpp`는 이 플래시 페이징을 쓰지 않는다.

결국 쾌적하게 쓰려면 최소 `12GB` VRAM 카드나 `16GB` 통합 메모리 호스트가 필요하다. RTX 3060 12GB나 RTX 4070이면 `8.49 GB` 본체, `822.5 MB` 드래프트, `32K` `Q8_0` 캐시를 합쳐 `10 GB` 초반대에 들어가 VRAM 여유가 남는다.

---

## 3. 점수가 잘 나온 영역과 표에 숨은 약점

`README-cn.md` SVG 차트에는 36개 벤치마크가 들어 있다. 외부 공유 글은 대개 앞쪽 수학·에이전트 1위만 잘라 올리지만 같은 표에 약점도 그대로 적혀 있다:

| 평가 벤치마크 | MiniCPM5-15B-A2.5B | Qwen3.6-35B-A3B | Qwen3.5-35B-A3B | Gemma-4-26B-A4B-it |
| :--- | :--- | :--- | :--- | :--- |
| 36개 평균 | `64.4` | `59.9` | `58.7` | `55.1` |
| `AIME 2025` / `2026` | `97.3` / `95.8` | `92.3` / `89.2` | `91.9` / `91.7` | `88.3` / `87.5` |
| `IMO-ProofBench` | `64.1` | `28.0` | `30.7` | `19.5` |
| `LiveCodeBench v6` | `82.1` | `73.0` | `74.5` | `76.0` |
| `SWE-Bench Verified` | `68.4` | `67.8` | `66.4` | `58.4` |
| `SWE-Bench Pro Verified` | `52.2` | `47.3` | `41.7` | `20.9` |
| `τ³-Bench Telecom` | `96.9` | `97.4` | `84.0` | `39.5` |
| `LongBench v2 128K` | `51.1` | `59.4` | `60.6` | `58.5` |
| `MultiChallenge` | `53.5` | `56.1` | `59.4` | `58.8` |
| `IFBench` | `64.3` | `66.7` | `73.0` | `83.7` |
| `NL2Repo` | `27.3` | `29.2` | `25.9` | `22.2` |

경시 수학 증명과 코드 패치는 확실히 강하다. `IMO-ProofBench` `64.1`점은 `Qwen3.6-35B-A3B`의 `28.0`, `Qwen3.5-35B-A3B`의 `30.7`을 두 배 넘게 앞선다. `SWE-Bench Pro Verified`도 `52.2`점이다. JustRL-II 장거리 강화학습과 22개 전문가 교사 MOPD 증류로 SFT 기준선 대비 평균 `7.85`점을 끌어올렸다고 한다.

반면 장문과 엄격한 지시 이행은 분명 뒤처진다. `524K`를 지원하면서도 `LongBench v2 128K`는 `51.1`점에 그쳐 두 `Qwen` 모델보다 9점 가까이 낮다. 왜 이렇게 차이가 날까. `IFBench` 역시 `64.3`점으로 `Gemma-4-26B-A4B-it`의 `83.7`점에 20점 가까이 밀리고 `MultiChallenge`도 35B MoE 두 종을 넘지 못했다.

2.5B 활성으로 연산량은 확실히 아낀다. 대가도 분명하다. `LongBench 128K`가 `51.1`점이라는 뜻은 수십만 자 재무제표 분석이나 깐깐한 중첩 JSON 추출을 맡기면 큰 모델보다 쉽게 무너진다는 얘기다.

`r/LocalLLaMA` 게시글을 보면 실사용 마찰도 적지 않다. 체스 추론에서 사고 블록이 끝없이 맴돌았다는 사례도 있고, JSON 도구 호출 스키마가 조금만 복잡해져도 헛소리를 뱉는다는 반응이 있다. 일부 벤치마크 과적합을 의심하는 댓글도 있지만 내가 검증할 수 있는 부분은 아니다. 업무 파이프라인에 붙이기 전에 본인 프롬프트로 10바퀴는 돌려보고 결정하는 편이 낫다.

---

## 4. `b12847` 배포 시 실전 주의점

우선 `llama.cpp`는 `b12847` 이상 버전이 필수다. 구버전 바이너리는 `minicpm5_moe` 아키텍처를 못 읽어 바로 종료된다.

12GB VRAM 기준 `Q4_K_M` + DSpark 실행 명령은 아래와 같다. 비인증 포트가 내부망에 열리지 않도록 `127.0.0.1`에 묶어 둔다:

```bash
# Q4_K_M 본체와 DSpark 드래프트 다운로드
hf download openbmb/MiniCPM5-15B-A2.5B-GGUF MiniCPM5-15B-A2.5B-Q4_K_M.gguf --local-dir ./minicpm5
hf download openbmb/MiniCPM5-15B-A2.5B-DSpark-GGUF MiniCPM5-15B-A2.5B-DSpark.gguf --local-dir ./minicpm5

# llama.cpp b12847+ 에서 DSpark 포함 실행
./build/bin/llama-server \
  -m ./minicpm5/MiniCPM5-15B-A2.5B-Q4_K_M.gguf \
  -md ./minicpm5/MiniCPM5-15B-A2.5B-DSpark.gguf \
  -a MiniCPM5-15B-A2.5B \
  --spec-type draft-dspark \
  --spec-draft-n-max 2 \
  --spec-draft-p-min 0 \
  --n-gpu-layers-draft 99 \
  -ngl 99 -fa on -ctk q8_0 -ctv q8_0 \
  --min-p 0 -c 16384 --jinja \
  --host 127.0.0.1 --port 8080
```

공식 README 기준으로 실전에서 걸리기 쉬운 지점이 세 가지다.

먼저 `--min-p 0`은 빼먹지 말아야 한다. `llama.cpp` 기본값 `min_p=0.05`를 그대로 두면 `MiniCPM5`의 사고 체인과 도구 호출이 반복 루프에 빠지기 쉽다. 공식 문서도 끄라고 명시해 뒀다.

DSpark의 `--spec-draft-n-max`는 최댓값 `7`을 그대로 쓰지 않는 편이 낫다. 문서에서도 `7`을 상한으로 적고 바로 아래에 `Q4_K_M` 같은 양자화에서는 드래프트 수락률이 떨어지므로 `2`로 낮춰야 더 빠르다고 덧붙였다.

마지막으로 사고 모드와 비사고 모드의 샘플링 값을 섞지 말아야 한다. 사고 모드는 `1.0 / 0.95 / 0.0`에 반복 시 `repetition_penalty 1.05`를 쓰고, 비사고 모드는 `0.7 / 0.80 / 20`에 `presence_penalty 1.5`를 쓴다. 설정을 잘못 넣어 긴 추론을 돌리면 출력이 금세 앙상해진다.

---

## 5. 맞는 하드웨어와 피해야 할 작업

12GB~16GB VRAM 데스크톱 GPU나 16GB~24GB 통합 메모리 Mac에서 단일 파일 리팩터링, 셸 명령 생성용 가벼운 코드 보조를 돌린다면 써볼 만하다. `2.5B` 활성에 DSpark까지 붙으면 30B급 MoE보다 체감 반응이 한결 가볍다.

반대로 8GB VRAM 구형 카드에서 하이브리드 오프로드 속도 저하를 버틸 이유는 없다. 수십만 자 감사 문서나 엄격한 중첩 JSON 추출이 주 업무라면 `LongBench v2 128K` `51.1`점이라는 한계를 보고 `Qwen3.5-35B-A3B`나 클라우드 API로 넘어가는 편이 낫다.

---

로컬 코드 어시스턴트를 돌릴 때 가장 자주 걸리는 벽은 VRAM 용량 부족인가, 아니면 1만 토큰을 넘길 때부터 시작되는 지시 누락인가?

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/minicpm5-15b-a2-5b-local-moe-12gb-vram-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

