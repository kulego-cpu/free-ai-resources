---
title: 'Looped-Qwen4-35B-A3B 실측 검증: 22.8 MB 루프 어댑터와 단일 시드의 착시'
description: 'Hugging Face 첫 화면에는 LiveCodeBench v6 +18.33 pp가 걸려 있지만, 2026-12-06 추가된 다중 시드 감사에서는 v1.0과 기본 T=1의 차이가 0~2 pp에 그칩니다. sliderforthewin/Looped-Qwen4-35B-A3B 저장소와 Mac MLX·CPU·16 GB GPU 실측을 대조해 T=3의 속도 비용을 정리합니다.'
pubDate: 2026-12-07
category: 'guide'
tags:
  - 'Qwen4'
  - '루프추론'
  - 'MLX'
  - '소비자용GPU'
  - '로컬LLM'
author: '小可'
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/looped-qwen4-35b-a3b-v1-audit-consumer-hardware-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


`sliderforthewin/Looped-Qwen4-35B-A3B`를 열면 맨 위에 `LiveCodeBench v6` `+18.33 pp`, LoRA 가중치 0, 원본 가중치 무수정이라는 문구가 보입니다.

하지만 백 줄 넘게 내려가면 점수표 바로 위에 2026-12-06 자로 추가된 굵은 감사 공지가 있습니다. 이 부분을 놓치기 쉽습니다. 다중 시드와 전체 데이터셋 재검증 결과 `v1.0`과 기본 `T=1`의 실제 차이는 0에서 2 퍼센트포인트 수준이었습니다.

제 책상에는 80 GB H100이 없고 35B 전체 벤치마크를 로컬에서 다시 돌리지도 않았습니다. 아래 아키텍처 필드, 처리 속도, 감사 수치는 모두 해당 저장소 `README.md`, Hugging Face 스레드 `#2` `#6` `#7` `#8`, 그리고 `jasontitus/loopedqwen#7`을 대조해 옮긴 것입니다.

---

## 1. 22.8 MB 루프가 실제로 바꾼 것

`Qwen/Qwen4-35B-A3B`는 총 40개 레이어로 `3 Gated DeltaNet + 1 Qwen Sparse Attention` 혼합 매크로 블록 10개, 은닉 차원 2048, 4레인 HyperConnection 잔차 경로를 씁니다.

`Looped-Qwen4`는 앞 12개 레이어와 뒤 12개 레이어를 건드리지 않습니다. `L0..11`과 `L28..39`는 토큰당 한 번만 통과합니다. 추론 시 `T=2` 또는 `T=3`회 반복하는 것은 중간 16개 레이어 `L12..27`, 즉 매크로 블록 4개뿐입니다.

특이한 점은 레이어 내부 가중치를 거의 학습하지 않았다는 것입니다. `v1.0`은 Phase A Step 40에서 조기 종료한 `ckpt_best`를 쓰는데, `lora_frozen`이 `True`여서 Core와 Coda의 LoRA `B` 행렬이 전부 0입니다. `sushi/default_t3` 사이드카가 22.8 MB밖에 안 되는 이유도 4레인 `HCWorkspaceEntry`와 QSA 경계 `HCCrossPassMixers` 4개만 들어 있기 때문입니다.

여기서 의문이 생깁니다. `gs` 게이트 절대값 평균이 1.5%, 최대치도 3.55%에 불과한데 어떻게 코딩 점수가 18포인트나 뛰었을까요. 전체 데이터셋 감사 결과가 나오자 그 답이 바로 드러났습니다.

---

## 2. `+18.33 pp`가 `p = 1.000`으로 바뀐 경위

문제는 원래 점수표 자체에 있었습니다. 60문항, 단일 시드, 단 1회 실행이었습니다.

기본 `T=1`이 29/60, 루프 `T=3`이 40/60을 받았습니다. 그런데 같은 표에서 루프를 돌리지 않은 `d=1` 대조군조차 샘플링 변동만으로 24/60에서 29/60까지 5문항이나 움직였습니다. 이 5문항의 흔들림이 해당 표의 노이즈 바닥이며, 40 대 29 격차의 상당 부분이 노이즈 구간 안에 걸쳐 있습니다.

12월 초 커뮤니티 개발자들이 전체 문제셋으로 재검증하자 거품이 빠졌습니다:

- `@chenjiel`이 `#8`에서 `LiveCodeBench` 전체 454문항을 돌린 결과 `Looped T=3`은 71.67%, 기본 `T=1`은 70.87%로 `+0.80 pp` 차이에 그쳤습니다. 같은 작성자가 `AIME 2025`를 64회 샘플링해 1,920개 샘플로 검증했을 때도 93.23% 대 93.07%로 0.16포인트 차이였습니다.
- `@LiRunGuo`는 `jasontitus/loopedqwen#7`에서 1,066문항 쌍대 감사를 진행해 통계적 유의성 없음 `p = 1.000`을 확인했습니다.
- 원저자도 `REVIEW_2026-12-05.md`에서 5개 시드 220회 재감사를 돌렸고 62.73% 대 60.45%, `+2.27 pp`에 95% 신뢰구간 `[-3.18, +8.18]`이 나왔습니다. 구간이 0을 걸치면 유의하지 않다는 뜻입니다.

Step 40 조기 종료로 인해 `v1.0`은 아직 일관된 다중 패스 추론 이득을 학습하지 못했습니다. 저자 역시 일상 코딩과 대화에는 `v2` 학습이 끝날 때까지 기본 `T=1` 속도를 쓰라고 권장을 수정했습니다.

---

## 3. 일반 하드웨어에서 `T=3`을 켰을 때의 속도 비용

정확도가 거의 오르지 않았다면 `T=3`을 켰을 때 속도 손실은 얼마나 될까요. `README.md`와 커뮤니티 실측을 나란히 두면 분명합니다.

4-bit Mac MLX 빌드 `netprojects/Looped-Qwen4`에서는 `T=1`이 90 tok/s, `T=2`가 68 tok/s, `T=3`이 54 tok/s로 떨어집니다. 처리량이 40% 줄어듭니다. 이 감속을 감수할 수 있을지는 작업 성격에 달려 있습니다.

순수 CPU 환경은 더 벅찹니다. `llama-modchip v3.4.0`으로 `default_t3`를 32k 컨텍스트에서 돌리면 RAM 11.7 GiB를 점유하고 속도는 15.3 tok/s에 머뭅니다.

16 GB GPU와 통합 메모리 장비에서는 `@aiordanescu`가 `Talus`와 `Strata` 브랜치 실측을 공유했습니다:

- AMD Strix Halo 128 GB·`Talus` `UD-IQ4_XS`: 코드 생성이 97 tok/s에서 약 55 tok/s로, 산문은 73에서 43 tok/s로 하락.
- AMD RX 6900 XT 16 GB·`Strata` Balanced: 기본 44 / 54 tok/s가 `T=3`에서 34 / 30 tok/s로 감소.
- Windows RTX 5080 16 GB·CUDA 13.4: `cobra91` 측정 기준 Compact 팩 + MTP 드래프터에서 84~95 tok/s, MTP를 끄면 51 tok/s.
- 듀얼 RTX 3080: `@BernardCribbins`가 `#7`에서 `Strata` GGUF + MTP 수락률 83%로 `T=3` 기준 106 tok/s를 기록.

중간 16개 레이어를 세 번 통과하는 이상 KV와 잔차 연산이 늘어날 수밖에 없습니다. `v1.0`에서 시간을 40% 더 기다려도 손에 쥐는 것은 대부분 단일 샘플 노이즈입니다.

---

## 4. 그래도 직접 비교해 보고 싶다면

아직 일상 워크플로에 넣을 단계는 아니지만 Apple Silicon에서 `T=1`과 `T=3` 차이를 직접 확인해 보고 싶다면, 35B 전체를 다시 받지 않고 22.8 MB짜리 `sushi/default_t3` 폴더만 받으면 됩니다:

```bash
# 22.8 MB sushi T=3 사이드카 다운로드
hf download sliderforthewin/Looped-Qwen4-35B-A3B --include "sushi/default_t3/*" --local-dir ./qwen4-35b-loop

# 기존 Qwen4-35B-A3B Cooler 팩에 루프 깊이 3으로 연결
sushi serve --model <path-to-Qwen4-35B-A3B-STQ-or-BF16-pack> \
  --loop ./qwen4-35b-loop/sushi/default_t3 --loop-depth 3
```

단, `mlx/default_t3`를 쓰기 전에 `README.md`의 엔진 제약을 확인해야 합니다. `sushi` 커밋 `35dc854`는 `s_hat`만 비트 단위로 일치시키며, 저랭크 `gm`/`gamma` 항의 `delta_rms_match: true`는 아직 메인라인에 병합되지 않아 per-stream RMS 비율이 약 20배 차이 납니다. 그대로 쓸 수 있느냐면 아닙니다. 약 25줄짜리 패치 명세는 `docs/SUSHI_QWEN4_35B.md`에 있으므로 `qwen4_loop.zig`를 직접 빌드할 생각이 아니라면 구버전 `sushi`에 `mlx` 팩을 억지로 붙이지 않는 편이 낫습니다.

---

## 5. 결론: 당분간 `T=3`은 꺼 두자

`v1.0`은 18.33포인트 상승을 증명하지 못했습니다. 대신 다른 공학적 가능성은 확인했습니다.

22.8 MB 라우팅 패치만 옆에 붙이면 원본 가중치를 1바이트도 건드리지 않고 MLX, `llama.cpp`, `Strata`에서 모두 돌아갑니다. `vLLM` 쪽은 제가 Hopper 장비가 없어 테스트하지 못했으니 보장할 수 없습니다. MTP 추측 디코딩도 겹쳐 쓸 수 있으며 듀얼 3080에서는 수락률 83%가 나왔습니다.

결론은 간단합니다. `v2`가 나오기 전까지 `T=3`을 켜지 않는 것입니다.

평소에는 `T=1`로 돌리고 아낀 40%의 시간을 테스트 코드 돌리는 데 쓰는 편이 낫습니다. 루프가 정말 효과가 있는지는 전체 게이트 학습이 끝난 `v2`가 나온 뒤 454문항 쌍대 검증으로 확인해도 늦지 않습니다. 지금 `v1.0`에서는 세 바퀴를 돌려도 한 바퀴와 차이가 노이즈 안에 머물러 있습니다.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/looped-qwen4-35b-a3b-v1-audit-consumer-hardware-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

