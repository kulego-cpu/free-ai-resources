---
title: "llama.cpp 멀티 카드 클러스터, 바꿀 때마다 ssh 로 긴 flag를 치는 게 지겹다면, Llamad 는 웹 제어면을 준다"
description: "양자화 70B 를 llama.cpp 의 rpc-server 로 여러 NVIDIA 기계에 켜켜이 얹는 일은, 공식 멀티 GPU 문서 그대로, 긴 flag를 손으로 두드리고 각 카드에 몇 GB나 남는지도 못 본다. Llamad 는 이것을 세 리포지토리와 React 웹 제어면으로 다시 짠다. 나는 README 와 OpenAPI 계약, Coordinator 만 과 agent 포함 대조표를 한 줄씩 훑고, llama.cpp 공식 멀티 GPU 문서로 교차 확인했다. 이 글은 그게 뭘 푸는지, 그대로 옮겨 칠 명령, 성숙한 도구로 보지 말 이유를 뜯는다."
author: "小可"
category: "平民硬件"
pubDate: 2026-12-23
lang: ko
featured: true
tags: ["llama.cpp", "rpc-server", "gpu-cluster", "distributed-inference", "fastapi", "react", "local-llm"]
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/llamad-distributed-llama-cpp-gpu-cluster-web-control-plane-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


# llama.cpp 멀티 카드 클러스터, 바꿀 때마다 ssh 로 긴 flag를 치는 게 지겹다면, Llamad 는 웹 제어면을 준다

양자화 70B 를 llama.cpp 로 몇 장의 카드에 나누어 얹기. 공식 멀티 GPU 문서가 주는 일은 짧다. 아래 flag를 손으로 치고, 각 기계의 VRAM은 네가 직접 봐라, 그뿐이다.

```text
-m --rpc -ngl -sm -ts -c -fa -ctk -ctv --host --port
```

저자 masalinas 는 이 고된 게 싫어서 분산 rpc-server 에 웹 제어면을 달았다. 이름은 Llamad.

나는 그의 README 와 OpenAPI 계약을 한 줄씩 훑었다. Coordinator 만 과 agent 추가의 대조표도 칸마다 봤다. 마무리로 llama.cpp 공식 멀티 GPU 문서와 교차 확인했다.

여기 포트랑 명령은 전부 저자 저장소로 돌아가 찾을 수 있다. 판단은 내 것이고, 조건은 적는다.

좀 까탈스럽지만 진짜인 관찰 하나. 이 도구가 너무 새것이다. Show HN 은 1 표·0 답글, 그물을 뒤져도 이것을 돌려본 두 번째 사람이 안 잡힌다. 그러니 나는 남이 밟은 구멍을 옮겨 적는 게 아니다. 저자가 직접 쓴 것을 해체하는 중이다. 검증한 사람이 적을수록 내가 더 단단해야 하지 않겠나.

<img src="https://img.freeaidog.com/images/blog/llamad-distributed-llama-cpp-gpu-cluster-web-control-plane-guide.webp" alt="Llamad 클러스터 위상과 주의점" />

## 일을 세 조각으로 나눈다

README 가 분명하다. 세 리포지토리다.

첫째 `llamad-store`. 권위를 둔다. OpenAPI 3.1 계약, 네 개의 OpenSpec 능력, profile 달린 Compose, 그리고생성된 기술 PDF.

둘째 `llamad-server`. Python 과 FastAPI. 한 패키지 두 진입점, coordinator 과 agent. shell 없이 자식을 띄우고, llama-server 의 health 를 돌고, Ollama 의 manifest 와 blob, 그리고 `.gguf` 를 푼다. 상태는 SQLite 에 쌓고, NVIDIA 원격자는 pynvml, 못 잡으면 nvidia-smi 로 떨어진다.

셋째 `llamad-portal`. React, TypeScript, Vite. Nginx 뒤에 서 버퍼링 없는 SSE 프록시를 한다.

화면은 넷. GPU Nodes, Deployments, Models, Presets. tensorSplit 슬라이더, 살아있는 명령 미리보기, SSE 로그 서랍이 붙는다.

방화벽과 리버스 프록시 하려면 포트도 적어둬야 한다.

```text
portal 5173 coordinator 8080 llama-server 8081
rpc-server 50052 agent 9090
```

## 띄우는 길 두 갈래, 그대로 옮겨 칠 수 있다

추천은 Docker Compose. 각 GPU 노드에 Docker, Compose v2, NVIDIA Container Toolkit 이 필요하다.

```text
cd llamad-store/deploy
cp .env.example .env
# DOCKERHUB_NAMESPACE, AGENT_TOKEN, LLAMAD_SERVER_TAG 를 채운다, tag 는 cuda12.8 또는 cuda12.4

# 조율 노드에서 coordinator 과 portal 을 올린다
docker compose --profile coordinator pull
docker compose --profile coordinator up -d

# 각 원격 GPU worker 에서 agent 와 rpc-server 를 올린다
docker compose --profile agent pull
docker compose --profile agent up -d
```

베어메탈도 된다. Python 3.11 에 uv, Node 20 에 npm 을 넣는다.

다만 단단한 전제가 있다. llama.cpp 의 두 바이너리, llama-server 와 rpc-server 는 네가 먼저 컴파일해 둬야 한다. llama.cpp 를 대신 설치해주진 않는다.

각 worker 에서 agent 를 켠다.

```text
cd llamad-server && uv sync
AGENT_TOKEN="클러스터 비밀" RPC_SERVER_BIN="/path/bin/rpc-server" \
RPC_SERVER_HOST="0.0.0.0" RPC_SERVER_PORT=50052 \
uv run llamad-agent --host 0.0.0.0 --port 9090
```

허브에서 coordinator 을 켠다. 모델 dir 은손에 둔의 Ollama 나 GGUF 를 가리킨다.

```text
AGENT_TOKEN="같은 비밀" LLAMA_SERVER_BIN="/path/bin/llama-server" \
RPC_SERVER_BIN="/path/bin/rpc-server" \
OLLAMA_MODELS_DIR="/usr/share/ollama/.ollama/models" \
GGUF_MODELS_DIRS="/path/to/gguf" DB_PATH="./data/llamad.db" \
uv run llamad-coordinator --host 0.0.0.0 --port 8080
```

portal 은 `npm install` 뒤 `npm run dev`, 5173 을 연다. coordinator 이 다른 기계면 `VITE_API_BASE_URL` 을 둔다. 테스트도 있다, 백엔드는 pytest, 프론트는 npm test 와 build, 계약은 openspec validate.

## 저 표가 통째로 설명서다

README 에 표 하나가 있다. 그 어떤 구조도보다 읽을 값어치가 크다. coordinator 만 과 agent 를 더한 것을 견준다.

coordinator 만이면, llama-server 를 띄우고 로그는 본다. 그런데 `:50052` 를 살피는 건 맨날 TCP 확인뿐. 원격의 VRAM, 온도, 사용률, 안 보인다. 어느 대의 rpc-server 를 띄우려면 ssh 로 손을 쓴다. shell 이면 위험이 따라온다.

agent 를 더하면 그 칸이 바뀐다. rpc-server 의 프로세스 상태, PID, SSE 로그가 모인다. pynvml 이 VRAM·온도·사용률을 리얼로 쌓는다. rpc-server 는 화면에서 인증된 호출로 기고 끈다. 실행도 shell 밖으로 나간다.

설계 노안이 읽히지 않나. agent 는 장식이 아니다. 한 무더기의 기계를 묶는 요체다. 없으면 얇은 대시보드, 있으면 제어면. 저자는 이 표를 벌여놔서, 선택의 장부를 대신 셈해준 셈이다, 이 정도면 후하지 않나?

## 보안, 저자는 또렷하고 나는 선을 하나 더 그린다

README 가 똑 부러지게 적는다.

```text
agent 는 HTTP 로 실행 경로도 shell 도 안 받는다
RPC_SERVER_BIN 은 로컬 env 에 못 박는다
매 /agent/v1 은 Bearer token 필수
coordinator 는 shell 없는 create_subprocess_exec 에 modelPath 허용 목록
포트 충돌은 409 PORT_IN_USE 를 돌려준다
```

이걸 실트래픽에서 눌러 확인할 수는 없으니, 조건 단 판단으로 읽어다오.

논리는 맞물린다. "어떤 바이너리를 돌리나"의 권한을 로컬 env 에 가둔다. API 는 박아둔 것만 띄운다. 가장 전형적인 RCE 면,틀림없이막혔다.

다만 README 가 안 넓힌 점이 하나, 짚겠다. 저 AGENT_TOKEN 은 클러스터 하나에 비밀 하나다. coordinator 도 모든 agent 도 같은 열쇠. 그러니 클러스터 안은가로로 서로 믿는다. 열쇠가 새면, 어느 노드의 rpc 기고 끄기든 다 드러난다.

노드 단위 최소 권한의 기척은 없다. 못 믿는 망을 건너지 않으면, 최소한 9090 은 TLS 와 IP 허용 목록 뒤에 둬라. 이 판단은 내가 진다.

## 성숙한 부품으로 보지 말 이유

약점은 하나씩 벌린다, 안 숨긴다.

HN 1 표·0 답글, 뒷받침은 거의 0. 네가 밟는 구멍은, 아마 아무도 안 밟았다.

저장소에 LICENSE 가 없다. README, 바로 아래, 그리고 LICENSE 나 COPYING 같은 정석 이름을 뒤졌지만, 전부 404. 읽을 수 있고, clone 도, 직접 돌림도 된다. 그러나 엄히는기본 모든 권리를 유보한다. 개인 실험, 사설 클러스터는 상관없다. 그런데 상용이나 재배포를 노린다면, LICENSE 도 없이 맨몸으로 달릴 건가. 먼저 저자에게 허락을 구해라.

NVIDIA Linux 에 묶였다. pynvml 과 nvidia-smi 가 버티고 있다. AMD 카드면 이 원격자는 그냥 사라진다.

게다가 llama.cpp 를 안 깔아준다. 두 바이너리는 네가 컴파일해야 한다. 상자 열면 돌아가는 거, 그 설계 아니다.

예의 원격 노드는 학술 호스트명이다. 저자는 자기 연구실 클러스터의 조정대를 손수 만든 분위기다. 이런 물건은 큰 모델을 여러 기로 넓히는 데 잘 맞는다. 다만 24G 한 장뿐이면, RPC 층 나누기 자체가 필요 없다. 억지로 얹으면 소음만 는다.

세 리포지토리에 OpenSpec, 계약까지, 만들기가 무겁다. 무거움은장점이자 넘기 힘든 문턱이다. 이 멘탈 부담, 네가 견디겠나.

## 결국 누가 손에 집을까

조건 단 판단을 낸다.

쓸 사람. 수중에 NVIDIA 를 실은 기계 두세 대. 양자화 70B 를 나누어 얹고 싶다. 바꿀 때마다 ssh 로 저 flag열을 치는 게 진절머리 난다. VRAM 을 브라우저로 보고 싶다. 이 모습, Llamad 가 겨냥한 상대 그 자체 아닌가.

안 쓸 사람. 한 장뿐인 쪽. llama.cpp 까지 넣어주길 바라는 쪽. 오픈 라이선스를 따지는 쪽. 첫 둘은 plain llama.cpp 공식 RPC 문서로 손으로 만지는 게 더 단단하다. 마지막은, LICENSE 가 없는 판에 배포물에 집어넣지 마라.

정 쓸 거면 이렇게 움직여라.

먼저 coordinator 한 대. 로컬에 llama-server 를 매단다. openspec validate 와 pytest 를 돌려 계약과 논리가 통하는지 확인한다.

그다음 두 번째 agent 를 달아, 원격자와 rpc 기고 끄기가 portal 에서 진짜 사는지 본다. 처음부터 세 대를 나란히 세우진 마라, 그게 덜 흔들리지 않나.

맺는다. 이건 성숙한 도구를 다시 포장한 게 아니다. 긴 ssh flag와 "원격 VRAM 이 안 보인다"에 질린 사람이, 제어면을 성실하게 만들었고, 게다가 "어느 부분이 agent 덕인가"라는 표까지 솔직히 쓴, 그런 성격에 가깝다. 데모 영상 투성이인 철에, 자기 약점과 의존을 벌려내는 도구, 놀리고 있는 한 대 반나절 붙여볼 값어치는 없겠나. 나는 그래 쪽이다. 너는 어떻고.

저장소와 1차 문서는 `github.com/masalinas/llamad`, 제품 현판은 `liquidcomputing.io/products/llamad`, 쓸쓸한 원글은 `news.ycombinator.com/item?id=51012273`.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/llamad-distributed-llama-cpp-gpu-cluster-web-control-plane-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

