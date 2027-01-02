---
title: "llmfit 은 「이 기기에서 어떤 모델이 도는가」를 한 줄로 만든다: 24702 건 모델 라이브러리와 공개되는 추정 전제"
description: "지역 모델 선택에서 시간을 가장 많이 먹는 지점은 내려받기가 아니라, 이 기기가 버티는지 판단하는 일이다. llmfit 은 메모리 대역폭으로 환산하고, 빌드 시 포함시킨 21.6MB 모델 라이브러리와 수치별 전제를 함께 내민다. 저장소를 clone 해서 core 분리 구조, how-it-works, 플랫폼 지원 표, CHANGELOG 을 읽었다. 효율 계수 0.55 가 무엇을 접었는지, 대역폭을 찾지 못하면 어느 백엔드 상수로 떨어지는지, Apple Silicon 에서 --ram 이 VRAM 까지 함께 바꾸는 함정까지 아래에 전부 적었다."
pubDate: 2027-01-02
category: "工程拆解"
tags: ["llmfit","Local-LLM","Hardware-Detection","Consumer-Hardware","Rust","GGUF"]
author: "운영팀"
lang: ko
featured: false
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/llmfit-hardware-bandwidth-model-fit-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


<img src="https://img.freeaidog.com/images/blog/llmfit-hardware-simulation.webp" alt="llmfit 의 하드웨어 시뮬레이션 화면. 저장소 docs/tui.md 151 행 원본을 로컬에서 재인코딩한 것" />

지역 모델 실행에서 시간을 잡아먹는 단계는 내려받기가 거의 아니다. 진짜 소모는 시작 전의 자기 의심이다. 8GB 로 14B 에 붙으면 여덟 번 중 여덟 번 다시 한다. 컨텍스트를 늘리는 순간 OOM. 많은 사람은 글을 뒤져 「8G 면 7B」라는 한 문장을 외우고, 설치하고, 그 자리에서 무너진다.

AlexsJones/llmfit 은 다른 길을 간다. 추측하지 않는다. 메모리 대역폭에서 환산한다. 더 드문 부분은 수치별 전제까지 함께 내놓는다는 점이다. 저장소를 clone 해서 한 바퀴 읽었다. 이 글에는 파일에서 건진 것만 적는다.

## 저장소에 들어 있는 것

먼저 분리 구조를 본다. Rust workspace 는 다섯 구성원. core, tui, desktop, web, python. docs 는 옆에 줄을 선다: how-it-works, cli, tui, benchmarking, cluster, providers, platform-support, json-output, custom-models. 버전은 version.txt 에 있다. 1.1.28. CHANGELOG 에 날짜가 있다. 2026-12-27.

자리를 가장 많이 먹는 자산은 이 파일이다. `llmfit-core/data/hf_models.json`. 세어봤다. 24,702 건 모델 기록, 22,596,406 바이트. 필드는 이렇게 늘어서 있다:

```text
architecture, context_length, format, head_dim, hidden_size,
num_hidden_layers, num_attention_heads, moe_intermediate_size,
shared_expert_intermediate_size, quantization, min_ram_gb,
min_vram_gb, license, hf_downloads, hf_likes, _discovered
```

출처는 HuggingFace API. 빌드 시 바이너리에 박아 넣는다. 왜 인터넷이 끊겨도 판단이 되는가? 목록 자체가 실행 파일에 고정되기 때문이다. 24,702 건 안에 지금 노리는 모델이 있을까? 없다면 docs/custom-models.md 에 추가 경로가 두 개 있다. 하나는 재빌드 없이, 하나는 내장 목록에 넣는 길이다.

## 계산의 근거

먼저 한 가정을 못 박는다. 토큰 생성은 메모리 대역폭에 묶여 있다. 토큰 하나를 낼 때마다 가중치를 처음부터 끝까지 읽는다. 그래서 환산식은 이렇다:

```text
(bandwidth_GB_s / model_size_GB) × efficiency_factor
```

효율 계수 기본값은 0.55. 문서에는 이 값에 kernel 오버헤드, KV cache 읽기, 메모리 컨트롤러 효과가 이미 접혀 있다고 적혀 있다. 바꾸려면 TUI 에서 A 키, Advanced Configuration 을 연다. 변경은 자유다. 다만 바꾼 책임은 자기 몫이다.

대역폭 표는 약 80 장을 다룬다. NVIDIA 소비자용과 데이터센터용, AMD 의 RDNA 와 CDNA, Apple Silicon 이 들어 있다. 값이 정해지는 순서는 세 단계로 고정: 먼저 명시한 `gpu_bandwidth_gbps_override`, 그다음 GPU 모델명 표, 둘 다 비면 백엔드별 상수로 떨어진다.

| 백엔드 | 속도 상수 |
|---|---:|
| NPU Ascend | 390 |
| CUDA | 220 |
| ROCm | 180 |
| Metal | 160 |
| Vulkan | 150 |
| SYCL | 100 |
| CPU ARM | 90 |
| CPU x86 | 70 |

Ascend 은 무슨 근거로 CUDA 위에 올라 있는가? 390 대 220, 문서는 이유를 적지 않는다. 이 줄에서 꽤 오래 멈췄다. 커뮤니티 실측에서 나온 경험치로 받아들이는 수밖에 없다. x86 CPU 는 70.모델명을 찾지 못한 카드는 이 상수로 떨어진다. 나온 수치는 자릿수 감각으로 보면 충분하다.

Asahi Linux 구간은 누가 실제로 밟은 글이다. 같은 Apple GPU 도 Mesa 의 Vulkan 을 타면 큰 칩에서 확실히 느리다. 그래서그쪽은 Vulkan 상수, 또는 칩 대역폭 추정값 중 낮은 쪽을 쓴다. 홍보 페이지에는 이런 문장이 안 나온다.

## 부피를 그대로 곱하지 않는다

파라미터 수는 VRAM 으로 직결되지 않는다. Q8_0 에서 Q2_K 까지 순서대로 내려가며, 메모리에 실리는 최고 품질 단을 고른다. 전체 컨텍스트에서 하나도 실리지 않으면 절반 컨텍스트로 내려 다시 시도한다.

MoE 는 따로 계산한다. Mixtral 8x7B 는 전체 파라미터 46.7B, 토큰마다 실제로 움직이는 건 약 12.9B. 그래서 VRAM 필요량이 23.9GB 에서 약 6.6GB 로 떨어진다. 전문가 가중치를 내릴 수 있다는 전제가 붙는다. GLM-5.x 클러스터 계획은 MLA 구조로 KV 크기를 세도록 바뀌었다. 1.1.28 의 작업이고, issue #1470 이 남아 있다.

점수는 네 축, 각각 0 에서 100: 품질, 속도, 메모리 적합, 컨텍스트 능력. 적합도의 달콤한 구역은 사용 가능 메모리의 50% 에서 80% 로 적혀 있다. 가중치는 용도에 따라 흔들린다. Chat 은 속도를 0.35 로, Reasoning 은 품질을 0.55 로 올린다. 못 돌리는 후보는 목록 맨 아래로 가라.

## 전제를 함께 내놓는다

<img src="https://img.freeaidog.com/images/blog/llmfit-live-benchmark.webp" alt="Benchmark this model 화면이 llama.cpp 를 실제로 돌리는 장면. 저장소 docs/benchmarking.md 59 행 원본을 로컬에서 재인코딩한 것" />

추천 목록은 한 번 보고 넘어갔다. 이 글을 쓰게 만든 건 다른 약속이다. 모든 추정이 자기 입력을 데리고 온다. README 는 직접적이다. `llmfit info` 가 이 수치의 전제와, 자기 기기에서 확인하는 방법을 알려준다는 문장이다. 대역폭이 override 인지 모델명 표인지 백엔드 상수인지는 마지막에 `estimate_basis.gpu_bandwidth_gbps` 에 다시 읽힌다. 재확인할 때 보는 필드가 이거다. 누구나 대조할 수 있다.

처음엔 의심했다. 대역폭 환산이 낙관으로 지나치지 않은가. 보정 출처까지 읽고 내려놨다. Apple Silicon 은 llama.cpp 공개 토론 4167, NVIDIA T4 는 4225, 거기에 커뮤니티 실측이 붙는다.

바로 다음 문장이 벤치를 안 돌려본 사람에게 가장 쓸모 있다. 문서에 또렷하다. override 를 거는 용도는, 그 카드를 들고 있지 않은 기기에서 남의 수치를 재현하는 것. 우리가 딱 아픈 지점이다. 누군가 tok/s 를 보고했지만 같은 카드는 손에 없다. 전엔 믿거나 의심하거나 둘 중 하나였다. 이제 상대의 대역폭과 가중치 부피를 같은 식에 넣으면 수치가 어떻게 떨어지는지 보인다.

## 목적 기기의 주판으로

CLI 의 덮어쓰기 영역에는 쓰임새가 늘어서 있다. `nvidia-smi` 가 망가졌다. 가상 머신. GPU 패스스루. 감지가 안 먹히는 상황에서 쓴다. 다른 하나는 애초에 남의 기기를 평가하는 경우다.

```bash
# 목적 기기로 모의
llmfit --memory=24G --ram=64G --cpu-cores=8 fit
llmfit --memory=24G --ram=64G system --json

# 용량을 박지 않고 여유만 확보
llmfit --memory-percent 90 recommend

# 내장 프로파일로 남의 기기 채점
llmfit hardware list
llmfit --profile nvidia-rtx-4090 fit

# 일상 몇 개
llmfit recommend --json
llmfit info <model>
llmfit storage
llmfit plan
llmfit doctor
```

함정은 두 개, 각주에 숨어 있다. Apple Silicon 에서는 `--ram` 이 VRAM 까지 함께 바꾼다. 통합 메모리는 애당초 하나의 연못이다. VRAM 만 건드리려면 `--memory` 를 써야 한다. 다른 하나는 더 신경질적이다. GPU 가 감지되지 않을 때 `--memory` 가 합성 GPU 항목을 만든다. 순수 CPU 기기가 GPU 추리인 듯한 결론을 손에 넣는다. 이 둘이 문서에 없으면 주술로 취급된다.

접미사는 G, GB, GiB, M, MB, MiB, T, TB, TiB, 대소문자를 가리지 않는다. 내장 프로파일은 `llmfit-core/data/hardware/` 에 있다: apple-m3-max-128gb, nvidia-rtx-4090, ryzen-ai-max-plus-395. 통합 메모리 여부, 대역폭, FP16 연산 성능은 각 JSON 에 적혀 있다.

## 설치와 공급망

```bash
# macOS 와 Linux, tap 으로 사전 빌드본
brew install AlexsJones/llmfit/llmfit
# homebrew-core 처방전은 bottle 이 없는 macOS 에서 소스에서 컴파일
brew install llmfit
# Windows
winget install --exact --id AlexsJones.llmfit
scoop install llmfit
# MacPorts
port install llmfit
# 스크립트 설치는 /usr/local/bin, sudo 가 없으면 ~/.local/bin
curl -fsSL https://llmfit.axjns.dev/install.sh | sh
# Python 쪽
uv tool install -U llmfit
# 컨테이너에서 TUI
docker run -it --rm ghcr.io/alexsjones/llmfit --tui
```

install.sh 에서 마음에 드는 디테일이 두 개 있다. 최신 태그를 GitHub API 가 아니라 releases/latest 리다이렉트로 꺼내고, 주석으로 rate limit 회피라고 못 박는다. 받아온 뒤 체크섬을 먼저 내려받아 대조하고, 실패하면 「손상 또는 변조 가능성」을 말하고 끝난다. 라이선스는 MIT. crates.io 에도 올라 있다.

Windows 바이너리는 SignPath 의 Authenticode 를 거친다. 파이프라인은 sign-windows 가 세 가지를 끝낸 뒤에 Windows 자산을 붙인다. 서명 완료. 재포장. 체크섬 재계산. 서명이 건너뛰어지거나 실패하면 어떻게 되는가? 압축 파일과 거기서 만드는 PyPI 의 Windows wheel 이 함께 보류되어 나오지 않는다. 낯뜨거운 부분도 스스로 적었다. v1.1.19 이전 릴리스는 서명되지 않은 Windows 산물이 붙었을 수 있다. 쓰기 전에 서명을 확인하라고.

## 실주행 길도 피하지 않는다

TUI 에 Benchmark this model 이 있다. llama.cpp 를 실제로 한 바퀴 돌린다. 커뮤니티는 `llmfit bench --share` 로 결과를 되돌려 준다. CHANGELOG 에 이 경로의 관리 비용이 드러난다. #1478 은 커뮤니티 제출 벤치의 심사, #1492 는 그 심사 결론의 정정, 둘 다 1.1.28 에 들어갔다.

`llmfit doctor` 의 표현도 같은 얘기를 한다. 보고서 전체를 issue 에 붙이라고 한다. 원시 출력이 감지 오판정을 회귀 테스트로 바꾼다. 오판정을 자산으로 거두는 도구는, tok/s 를 몇 개 내놓는가보다 신뢰할 만하다.

## 경계를 분명히

이건 추정기다. 벤치는 돌려야 한다. 0.55 가 자기 기기에서도 성립하는가? 답할 수 있는 건 자기 실측뿐이라, 계수를 변경 가능하게 만들고 책임을 독자에게 되돌렸다. 대역폭을 찾지 못하면 상수로 떨어지고, 그 자릿수는 확실히 못 도는 선택지를 잘라내는 용도다. 벤치를 대신하려 하면 처리량 정밀도에서 넘어진다. 동료가 논쟁용 실측 처리량을 원한다면 이건 못 준다. 지붕선 아래 자릿수 판단과, 재확인 가능한 전제 목록만 내민다. 긴 컨텍스트의 KV 피크는 따로 계산한다. 본 사이트는 층수·헤드 수·컨텍스트로 분해하는 방침을 바꾸지 않는다.

플랫폼 쪽도 선이 그어져 있다. Android, Termux, PRoot 는 CPU 와 메모리는 대개 읽히지만 GPU 자동 감지는 미지원이다. Adreno 계열 모바일 GPU 는 왜 안 보이는가? 의존하는 경로가 데스크톱과 서버용 감지 경로라, 모바일 GPU 는 그 안에 없다. AMD 내장 GPU 는 Linux 에서 GTT 로 용량을 센다. #1472. RADV 가 이름을 못 낼 때 이중 계상하지 않는다. #1489. Panther Lake 의 Arc B390, B370 은 내장 GPU 로 취급한다. #1460. Windows 에서는 같은 모델명의 AMD 와 Intel 을 나눠 센다. #1510. 감지 층은 아직 자라는 중이다. 그 감지 결과는 읽은 값일 뿐, 직접 확인이 필요하다.

같은 트랙에서 README 가 다른 길을 스스로 가리킨다. llm-checker 는 Node.js 로 만들어 Ollama 에 붙여 모델을 직접 내리고 돌리고, 실측 처리량을 낸다. 대가도 적혀 있다: MoE 미지원, 모든 항목을 dense 로 환산하니 Mixtral 과 DeepSeek-V3 가 높게 나온다. 두 길 중 어느 쪽으로? 기기가 많고 남의 환경까지 짜려면 llmfit. 자기 한 대가 결국 얼마나 빠른지만 확인하려면 실측으로.

## 넣을 것인가

결국 넣는가? 상황이다. 기기가 한 대가 아니거나, 카드를 자주 바꾼다. 남의 지역 환경을 짜면서 「도는가 못 도는가」를 대조 가능한 장부로 만들어야 한다. 상대의 카드는 손에 없는데 보고된 수치가 타당한지 판단해야 한다. 이 세 가지면 넣을 가치가 있다.

정밀한 처리량이 필요한 사람은 기대하지 말라. 긴 컨텍스트의 VRAM 피크를 원하는 사람도 마찬가지다. 모바일 GPU 의 능력을 판정하려는 사람도 같다.

이 도구의 진짜 알짜는 24,702 건 기록도, 대역폭 식도 아니다. 전제를 펼쳐 놓는 지점이다. 선택 도구의 함정은 바로 여기 있다: 틀리고, 어떤 값을 썼는지 말하지 않는다.

## 참고

- 저장소 https://github.com/AlexsJones/llmfit
- 식과 계수 docs/how-it-works.md
- 플랫폼 지원 docs/platform-support.md
- 하드웨어 덮어쓰기 docs/cli.md
- 모델 라이브러리 llmfit-core/data/hf_models.json
- 프로파일 JSON llmfit-core/data/hardware/
- 서명과 릴리스 README.md, CHANGELOG.md
- 비교 경로 llm-checker

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/llmfit-hardware-bandwidth-model-fit-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

