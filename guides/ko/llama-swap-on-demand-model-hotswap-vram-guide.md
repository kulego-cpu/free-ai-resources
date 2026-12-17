---
title: "llama-swap: 한 장의 카드에 돌리고 싶은 모델이 한꺼번에 안 들어갈 때 —— 요청으로 백엔드를 띄우고, 놀면 자동으로 내려 VRAM을 비운다"
description: "mostlygeek의 llama-swap은 Go로 쓴 게이트웨이. 바이너리 하나에 config 하나로 llama.cpp·vllm·ComfyUI·whisper를 하나의 OpenAI 겸 Anthropic 호환 엔드포인트로 묶고, 요청으로 백엔드를 즉석에서 띄우고 ttl 지나 논면 자동으로 내린다. README와 issues, v284 릴리스 노트를 읽고, 공개된 가중치 크기로 VRAM 장부까지 계산했다. VRAM을 어떻게 비우는지, 콜드스타트와 긴 요청 타임아웃의 함정, 그리고 v284 이전엔 네 API key를 누구에게 넘겼는지 뜯는다. 나는 실제로 돌려보지 않았고, 성능은 문서 기준이다."
author: "운영팀"
category: "平民硬件"
pubDate: 2026-12-17
tags:
  - "llama-swap"
  - "llama.cpp"
  - "local models"
  - "VRAM"
  - "OpenAI compatible"
  - "model routing"
featured: true
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/llama-swap-on-demand-model-hotswap-vram-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


<img src="https://img.freeaidog.com/images/blog/llama-swap-on-demand-model-hotswap-vram-guide.webp" alt="llama-swap이 요청으로 백엔드를 띄우고 ttl 뒤 자동 내려 VRAM을 돌리는 구조" />

먼저 장부부터. 손엔 24G짜리 카드 하나. 세 가지를 번갈아 돌리고 싶다——코딩엔 Qwen3-30B-A3B, 그림엔 Flux, 받아쓰기엔 whisper. 각 사 공개 페이지의 가중치 자릿수로 대략 계산한다. Qwen3-30B-A3B의 Q4_K_M은 18G를 조금 넘는다. Flux.1-dev fp8은 약 12G. whisper-large-v3은 약 3G. 더하면 33G에 가깝다. 카드는 24G. 이 9G는 어디서 나오나? 안 나온다. 이건 파라미터 놀음 얘기가 아니라, 물리적으로 안 들어간다.

하나씩 띄우고 쓸 때마다 `Ctrl-C`로 내리고 다음을 기동하는 왕복을 할까, 아니면 그걸 대신 관리할 걸 둘까. mostlygeek의 llama-swap이 바로 그거다. 앞에 OpenAI와 Anthropic 모두 호환되는 통일 출입구를 세우고, 뒤에서 요청이 지정한 모델의 백엔드를 즉석에서 띄운다. 논 시간이 한참 지나면 자동으로 내려 VRAM을 다음에 넘긴다.

이 글의 내력을 먼저 밝힌다. README를 읽고, issues와 v284 릴리스 노트를 뒤지고, MIT·별 육천여 개까지 확인했다. 다만 내 기계에 실제로 한 세팅을 짜서 돌려보진 않았다. 그래서 전환에 몇 초 걸리는지, 내리면 몇 G가 비는지는 실측으로 못 낸다. 아래 지연은 전부 정성적이고, 장부는 내가 공개 크기로 계산한 것이다.

## 바이너리 하나, 설정 하나

Go로 썼고, 외부 의존성이 없다. README가 딱 one binary and one configuration file라 한다. 최소 설정은 네 줄:

```yaml
models:
  model1:
    cmd: llama-server --port ${PORT} --model /path/to/model.gguf
```

`models`는 모든 모델 항목. `model1`은 API 호출에서 쓰는 ID. `cmd`는 백엔드를 띄우는 명령. `${PORT}`는 알아서 채운다. 이만큼, 돈다. 넣는 길은 셋. macOS와 Linux는 `brew install llama-swap`. 미리 만든 바이너리는 release 페이지에 Linux·Mac·Windows·FreeBSD. 전부 묶은 건 unified 컨테이너——llama-server, ik-llama-server, whisper.cpp, stable-diffusion.cpp를 llama-swap과 함께 소스에서 엮어 넣고, CUDA 12·CUDA 13·Vulkan 멀티아치 태그까지 낸다.

```bash
docker pull ghcr.io/mostlygeek/llama-swap:unified-cuda13
```

띄우면 `/ui/` 웹 화면이 딸려 온다. Playground에서 모델을 시험하고 요청 지표도 본다. 순수 커맨드라인도 어렵진 않지만, 이 화면이 있으면 지금 어느 모델이 살아있는지 yaml만 노려보지 않아도 된다.

## VRAM은 이렇게 빈다

평생은「요청으로 즉석 띄우고, 놀면 자동 내림」. 요청이 모델을 지정한다. 백엔드가 없으면 프로세스를 즉석에서 띄운다——여기가 VRAM 먹음의 본체. 띄우면 진짜 백엔드로 전달해 돌려준다. `ttl`만큼 손 안 타면 프로세스를 내리고 VRAM이 즉시 논다. 다섯을 올려놔도 같은 순간 올라있는 건 쓰는 하나뿐. 다섯을 카드에 쑤셔넣는 게 아니라, 다섯을 줄 세워 번갈아 태우는 것——아끼는 건 총량이 아니라 같은 순간의 상주다.

더 조이는 층도 있다. `ttl`은 논 뒤 내리기까지의 시간. `hooks`는 잘 쓰는 모델을 시작 때 미리 띄워 첫 콜드 로드를 피한다. `matrix`는 커스텀 DSL로 몇 개를 동시 상주. `profiles`·`selectors`·`peers`는 라우팅과 instance 사이 연결. 손으로 VRAM을 비우는 입도 있다:

```bash
curl -X POST localhost:8080/api/models/unload   # 도는 것 전부 내림
curl -X POST localhost:8080/api/models/pause    # 내리고 resume까지 추론 거부
```

## 두 함정, 문서와 issue에 뻔히

첫째는 콜드스타트. 아직 안 올려둔 모델로 전환하면, 프로세스를 즉석 띄우고 가중치를 디스크에서 VRAM으로 읽는 동안 막힌다. 길이는 가중치 크기와 디스크 속도에 달렸다. 실측 못 하니 초수는 안 낸다. 하지만 전환마다 이 대기를 밟는다——버틸 만 한가. repo에서도 이 타이밍을 두고 다툰다. #97은 요청 사이에 delay를 넣을 수 있는지, #611은 언로드 지연과 모델 우선순위 가변 설정. 최근 issue에서도 아직 움직인다. 그럼 ttl을 얼마로 두는 게적절? 결국 네가 얼마나 자주 전환하느냐다——짧게 두면 돌아올 때마다 다시 로드, 길게 두면 VRAM이 빈 채로 차지된다.

둘째는 긴 요청이 프록시 타임아웃에 걸리는 것. llama-swap은 클라이언트와 백엔드 사이에 프록시로 선다. 긴 요청이나 첫 토큰이 느린 건 타임아웃에 걸리기 쉽다. 이 계통 issue가 많다. #735은 느린 상류에 per-model의 ackTimeout keep-alive, #519·#619는 가변 HTTP 타임아웃을 쫓는다. #1466에는「모델 초과의 실제 기본값을 config 예시에 적어라」는 open 항목까지 있다. 기본값이 아직 문서에 안 올라온 증거다. 오래 끄는 추론을 돌린다면, 상자 열면 안 끊기길 바래선 안 된다.

한 가지 더, v284에서 막 고친 것. 릴리스 노트에 이렇다——v284 이전엔 요청 헤더의 `Authorization`이나 `x-api-key`가 그대로 밖으로 전달됐다. 어디로? peers와 제3자 API. v284에서 기본으로 떼어내고, 통과시키려면 peer 쪽에서 명시로 `enablePassthroughAuth`를 켜야 한다. 로컬 실행이면 새나 않는다? 정반대다. 옛 버전은 네 key를 밖으로 내밀고 있었고, 특히 여러 instance를 잇거나 외부 API를 뒤에 둘 맨몸으로 세우지 마라. v284 이후로 올리고, 접근구를 조인 뒤 얘길 꺼내라.

```bash
# 잘 쓰는 큰 모델은 hooks로 미리 띄워 콜드스타트를 피한다
# 외부 API나 여러 instance: v284 이후인지 확인하고, key를 통과시키지 마라
```

## 이게 못 구하는 경우

못 박자. 고치는 건「여럿이 동시에 안 들어감」이지,「하나 자체가 이미 VRAM 초과」는 못 고친다. 이 경계가 딱딱하다. 돌리려는 모델이 가중치 plus KV cache로 이미 24G를 넘는다면, ttl 내리든 마든 의미 없다——가중치는 그 자리고 컨텍스트가 VRAM을 더 먹는다. 24G에 32B Q4_K_M 태우면 가중치만 십수 G. 컨텍스트를 32k까지 늘리면 cache만 몇 G 얹힌다. 이런 구성은 먼저 Q3로 내리거나 계층 offload를 해야지, 태우기 갈아치우는 게이트웨이가 못 구한다.

## 누가 태우고, 어디서 시작하나

맞는 이는 하나. 한 카드에 쓰고 싶은 모델이 산더미인데, 바꿀 때마다 손으로 띄우고 내리는 게 말도 안 돼는 이. Qwen 하나 상주로 코딩만 한다면, 넣어서 안 있을 층 하나 더 얹을 뿐이다. VRAM 넉넉해 잘 쓰는 둘셋이 동시에 올라간다면——수동으로 몇 초, 굳이 끼어들 것도 없다.

올리려면, 처음부터 열 개를 늘어놓지 마라. 잘 쓰는 하나, 가끔 쓰는 하나 골라 `cmd`와 `${PORT}`를 통하고, 전환이 일어나는 데까지 확인한다. 그러곤 `ttl`에 손을 댄다——몇십 초를 대충 두지 말고, 넉넉히 두고 며칠 얼마나 자주 전환하는지 보고 다시 졸여라. 결국 몇 G 비는가——`nvidia-smi`의 전환 전후 두 VRAM 수를 각각 옮겨 적으면, 그것으로 안 드러나나? 내 전언보다 만 배 낫다.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/llama-swap-on-demand-model-hotswap-vram-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

