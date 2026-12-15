---
title: "llm.asm: 별 8422개짜리 맨메탈 어셈블리 AI OS, 코드는 진짜, 그런데 저 Verified 는 저자 혼자 재본 것"
description: "누군가 순수 x86-64 어셈블리에 아페어 SASS 를 손으로 짜서, 제로 리눅스·제로 CUDA 의 Ring-0 시스템을 만들고, 3090 한 장에서 Qwen4-35B-A3B 가 145 에서 150 tok/s 돈다고 Claims 한다. 저장소를 캤다—파일, 기여자, 오늘의 commit, 그리고 그 HN 스레드까지. 눈으로 대조할 단단한 것과 저자만 믿게 되는 자가 보고를, 이 글에선 두 더미로 나눠 놓는다."
author: "FreeAI Hub 운영팀"
category: "架构剖析"
pubDate: 2026-12-15
tags:
  - "bare-metal"
  - "x86-64 assembly"
  - "NVIDIA SASS"
  - "llama.cpp"
  - "MoE"
  - "UEFI"
featured: true
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/llm-asm-bare-metal-nasm-sass-ring0-35b-moe-verified-claims-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


<img src="https://img.freeaidog.com/images/blog/llm-asm-architecture.webp" alt="llm.asm 맨메탈 구조와 검증 경계" />

먼저 직관에 반하는 사실 하나. 이 프로젝트의 HN 스레드는 3 점, 댓글 0 개다. 그 item 을 curl 해서 확인했다. 같은 시각 GitHub 를 당기면 별 8422, 포크 1258, 파일 1054, MIT. 순수 어셈블리에 맨메탈로 35B MoE 를 돌린다는데, 지켜보는 사람이 거의 없다. 이 틈이 그 안의 그 어떤 성능 숫자보다 먼저 할 얘기를 준다.

llm.asm 이 하려는 건, 요즘 AI 스택이 끌어다 쓰는 몇 G 의 리눅스·파이썬·PyTorch·CUDA 런타임·커널 드라이버를 몽통 잘라내는 것. 그걸 순수 x86-64 NASM 으로 짠 UEFI Ring-0 실행 파일 하나로 바꾼다. 차갑게 식은 실리콘에서 GPU 를 깨워 큰 모델을 돌리고, 그 모델이 돌아가는 OS 를 고쳐쓰고 그 자리에서 네이티브 앱까지 Build 하게 한다. 표어는 Beyond Linux, Beyond CUDA, Beyond the Operating System.

내 태도는 딱 부러진다. 「처음부터 전부 손으로」 류는, 일단 무릎 꿇지 말고, 일단 깎아내리지도 말고, 저장소나 한번 까봐. 까보면 선이 두 갈래다. 하나는 내 눈으로 대조된다—파일, 기여자, 오늘 커밋. 다른 하나는 저자만 돌려봤다. 이 둘을 한 더미에 뒤섞어 놓으면, 코를 잡혀 끌려가는 게 아니겠나.

## 내가 대조한 단단한 것

눈으로 확인되는 데서 시작한다. 돌리지 않아도 맞볼 수 있다.

파일 규모는 진짜다. git tree 를 당겼다—1054 개 blob. 그중 .asm 167, .inc 166, .py 272, .c 26. 제일 큰 단일 파일 `kernels_sm120_decode.asm` 하나가 350 KB. 이건 README 에 화면 몇 장 얹은 빈 껍질이 아니다. 만 줄 넘는 어셈블리를 쌓아올린 것.

게다가 한 사람의 코미디도 아니다. contributors 여덟을 넘게 늘어선다. 주저자 alesha-pro 151 커밋. 그 뒤 JayYun98 53, Afloat16 31, StephenGenusa 27, KevinGriffin-new 25, bschrib 25, 거기에 jpr5, qsb300. 손짜기 SASS 프로젝트가 계속 이름 남긴 기여자를 열댓 명 거느린 건 드물다.

내 시각을 뒤집은 제일 큰 건 커밋 내용이었다. 오늘 12-15 를 봤더니 열댓 개 연속 이 결이다—

```text
fix(math): reconstruct exp_f64 across the finite range
fix(sampling): recover stable softmax at tiny temperatures
fix(export): quantize subnormal FP32 Q8 scales without overflow
fix(verify): honor FP32 Qwen3.5 block scales
fix(verify): reject failed Qwen3.5 emulator runs
```

별 사치기한 현장이 이런 걸 쓰나. 못 쓴다. 뭐를 깎고 있나? subnormal 부동소수, 유한 범위, 저온 softmax 안정성. 남이 손 대기 귀찮은 모서리다. 이 하나만으로도 난 아래층이 실제로 돌고 실제로 계산하는 쪽으로 믿는다.

저장소는 일곱 모듈로도 뻗는다. 각각 정확한 바이트를 새겼다. 01 은 33,248 B 의 Qwen3 CPU 엔진. 02 는 부팅되는 CPU 맨메탈 OS 50,668 B. 04 는 AMD SVM Type-1 하이퍼바이저 75,424 B. 06 은 119,256 B, 19,363 줄 NASM 의 앱 미리없음 시스템. `make verify-static` 을 실어 동적 라이브러리 0·libc 0·스택 실행불가를 검사하고, 각 모듈에 scripts 랑 tests 의 differential parity, ISA 체크를 달았다. 이 자체 검증 뼈대는 누가 돌려보라 벌려놓은 거다.

## 하지만 저 숫자는 전부 제가 재본 Verified

다음은 저자만 믿는 층이다. 하나씩 표시한다.

README 에 절 제목이 딱 Verified Bare-Metal Performance 다. 아래 표 하나. RTX 3090 한 장, VRAM 22,398 대비 24,576 MiB 에 Qwen4-35B-A3B 싣고, 64K 컨텍스트. 짧은 컨텍스트 디코드 145 에서 150 tok/s, 첨두 153.5. prefill 3,093 tok/s. 그리고 SASS Audit 줄—26,641 슬롯, 0 violations, 자체 sass-toolchain 이 셌다. 그 아래 Linux 정적 ELF 대 llama.cpp CUDA 는 디코드 +46.3% · prefill +9.8% 로 적혔다. CPU 표도 llama.cpp 보다 18% 에서 36% 빠르다고 쓴다.

함정은 어딘가? 이 Verified 는 자기 verifier 가 준 Verified 지, 제삼자가 재확인한 Verified 아니다. 저 0 violations 는 자기 도구가 셨고, 저 +46% 는 자기 기계로 돌렸다. 그리고 저장소는 HN 3 점에 논의가 없다. 두 번째 기계, 두 번째 사람이 돌려 숫자를 대조한 자취가 거의 없다는 뜻이다. README 는 18 행에 안 채운 자리 표석 주석까지 남긴다—「맨메탈 live coding 이랑 hot-reload 시연 영상/GIF 를 여기에」라는 뜻—지금도 비어 있다.

더 뿌리 깊은 의심 하나, 독자 대신 물어둔다. 한 저장소가 일곱 개의 손 많이 가는 저층 일을 동시에 한다. 맨메탈 GPU 추론. Type-1 가상화 안에서 리눅스 커널 예외를 live-patch. eBPF 에 INT8 순환망 넣고 안전 가드. MiniGPT 를 처음부터 훈련. 게다가 self-evolving. 이 야심이 상식 밖으로 크다. 하나만 뽑아도 팀이 반 년 물어야 할 수준이다. 파일이 진짜고 커밋이 진짜라도, 「각 모듈이 README 그 완성도까지 reached 했나」의 외부 증거는 없다. 그 물음표는 남긴다.

## 손댈 가치가 있나

어느 층을 확인할지 먼저 가른다.

가장 싼 길은 01. 3090 없이 CPU 로 돈다. 가중치를 `.asmbin` 으로 export 하고 `./build/asm-llm -m ... --chat -t 16`. README 는 EPYC 에서 Qwen3-0.6B 가 126 tok/s 라 한다. 문턱 제일 낮고, llama.cpp 대비 저 +18% 를 믿나 안 믿나, 부딪혀보면 감 온다.

반대로 제일 번지르는 그 문장—3090 맨메탈 35B MoE—네 손에 24 GB 카드 있나? 없으면 거기까지다. 있으면 그 UEFI ISO 를 build 하고, q35 에 OVMF, VFIO 로 GPU 를 가상머신에 직통, RAM 을 모델 용량의 1.5 배 이상 얹어라. 이 조립 가볍지 않다. 올라오기 전까지 145 tok/s 는 표 속 한 줄 글자에 불과하다.

성급히 「별 사칭」 모자 씌우지 마라. 1054 파일, 열댓 명 기명 기여자, 오늘도 subnormal 넘침 고친다—이건 사람이 쌓은 것이지 산 별이 아니다.

하지만 저 Verified 줄을 기정사실로도 취급 마라. 성능, SASS 무위반, self-evolving, 일곱 모듈 다 맞음, 전부 저자 자가 증명. HN 그 3 점이, 아무도 재현 못 한 증거다.

마지막으로 밝힌다. 난 3090 없다. 그 ISO 도 build 안 했다. bench 도 하나 안 돌렸다. 위 성능 수 전부 얻어들은 거다.

내 판단은 여기 떨어진다. 틀림없이 사람이 진심으로 힘을 poured, 무시무시한 저층 라이브러리를 쌓았고, 코드와 커밋 이력은 버틴다. 다만 지금은, 제삼자가 검증 안 한 성능과 야심을 팔 문구로 외친다. 별 8422, HN 쪽은 아무도 안 온 듯 싸늘하다. 이 틈 자체, 한 마디 더 물을 가치 없나? 혁명인진 상관 없다. 딱 현실적인 한마디—이 기계에서 오늘 내가 스스로 돌려볼 수 있는 부분이 어딘가? 01 그 CPU 길부터 부딪혀라. 돌아가면 돌아와 149 를 얘기하고, 못 돌리면 그 숫자는 그냥 숫자로 남는다. 그렇다는 거다.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/llm-asm-bare-metal-nasm-sass-ring0-35b-moe-verified-claims-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

