---
title: "Linger-Skydive 는 로컬 4-bit 에서 Freefall 을 스무 배 따돌린다, 같은 틀을 클라우드로 바꾸면 격차는 일곱 포인트 — 진짜 봐야 할 건 클라우드 표"
description: "Linger 팀이 macOS 위 완전 로컬 GUI 에이전트 Linger-Skydive 를 MIT 로 공개했다. 보고·듣고·생각하고·움직이고·말하는 걸 전부 로컬 모델로 돌린다 — Qwen4 ASR 에 Qwen4-35B-A3B 4-bit 시각, Kokoro TTS, 클라우드 API 는 제로. 나는 실제로 돌려보지 않았다. 다만 README 와, 같은 모델로 Freefall 과 붙인 두 장의 표와 명령을 한 줄씩 뜯어읽었다. 로컬 구간에선 클릭도 못 하는 약한 4-bit 모델을 ScreenSpot-Pro 4K 48.9% 대 2.2%, OSWorld-G 전체 35.1% 대 9.2%까지 끌어올린다. 프론티어 클라우드로 바꾸면 같은 표에서 격차가 76.7 대 70.0 으로 줄어든다. 이건 기반을 고친 이야기지, 천장을 올린 이야기가 아니다."
author: "FreeAI Hub 站长"
pubDate: 2026-12-21
category: 架构剖析
tags: ["linger-skydive", "gui-agent", "qwen4", "local-llm", "macos"]
lang: ko
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/linger-skydive-local-gui-agent-4bit-qwen4-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


## 또 클라우드 얹은 놈이려니, 완전 로컬 그 줄에서 걸렸다

Linger 팀이 GUI 엔진을 MIT 로 오픈소스화했다, Linger-Skydive. 첫 반응은 무감각했다. 또 데스크톱 에이전트, 아마 화면을 클라우드에 올리고 큰 모델에 좌표 읽히는 그거. macOS 에 낚여 열었는데 두 번째 줄에 눌렸다.

읽으면 이렇다. 본다·듣는다·생각한다·움직인다·말한다 전부 로컬로 돌린다, 클라우드 API 는 제로. 음성 입력은 로컬 Qwen4 ASR. 시각 이해와 데스크톱 계획은 로컬 Qwen4-35B-A3B 의 4-bit 판. 음성 답장은 로컬 Kokoro TTS. Option+Space 로 부르는 캡슐이 네 화면을 보며 옆에서 앱을 굴린다.

로컬 4-bit 이 진짜 마우스를 맞출 수 있을까. 절반만 믿는다. 어려운 건 돌 수 있느냐가 아니다, 다른 데 있다 — 작고 거친 로컬 시각 모델이 4K 화면을 맞는 것. 저자도 글에서 실토한다. 시중 GUI 에이전트는 대부분 클라우드 대형 모델에만 맞춰, 로컬 4-bit 로 바꾸면 4K 화면에서 거의 못 찍는다. 그래서 이 소재가 실제로 씹는 건, 못 찍는 약한 모델을 고해상도 화면에서 일하는 조작수로 어떻게 기르느냐다.

## 뜯어보면 속도와 정확은 모델 바깥 그 층에서 온다

첫 덩어리는 4K 화면 함정이다. 화면 통째로 시각 모델에 밀어넣으면? 토큰이 그 자리에서 터진다. 그들은 그렇게 안 했다. ScreenCaptureKit 으로 예산대로 타일을 썬다. 순항은 프레임당 최대 768 타일, 자세히 볼 땐 2,048 로 올리고 목표 영역에 1:1 확대를 건다. 넓게 훑어 영역을 잡고, 확대해서 세부 집어내기. 아끼는 게 전부 컨텍스트다.

또 한 가드는 더 투박하다. 화면을 스크샷으로 안 읽는다. macOS 의 AXUIElement 를 타서 요소를 한 번에 구조화 스냅숏으로 뜯는다. 그림 보고 버튼 맞추는 왕복을 줄인다. 왜 그대로 화면을 안 보나. 4K 스크샷을 작은 모델에 물리면 비싸고 부정확하다. 접근성 트리를 읽는 게 싸고 안정적이다. 거기에 CGEventPostToPid 로 지정한 프로세스에 이벤트를 넣는다. Background 모드면 커서 안 움직이고도 조작할 수 있다.

음성은 24 kHz 수집, 말하는 도중에도 끼어들게 하고, 스피커 메아리는 알아서 문지방을 친다. 눈에 안 띈다. 상주해서 언제나 네 말끊기를 듣는 데스크톱 에이전트를 진짜 굴리려면, 이 줄은 못 피한다.

셋을 합쳐도 큰 모델로 갈아치는 건 하나 없다. 컨텍스트 쪼개고, 화면을 구조로 읽고, 음성을 깨끗이 한다. 활성이 겨우 3B 인 35B 를 4-bit 로 쓰려고 그 만큼의 비계를 쌓는다. 이 비계는 점수보다 읽을 값어치가 있다.

<img src="https://img.freeaidog.com/images/blog/linger-skydive-local-gui-agent-4bit-qwen4-guide.webp" alt="클라우드와 로컬 두 운명, 완전 로컬 장부" />

## 같은 모델 대조표, 항목마다 구경부터 따졌다

같은 축의 Freefall 과 정면으로 부딪친다. 같은 기계 — Apple M5 Pro, 64GB 메모리, macOS 26.6, Retina 1512×982 @2x. 같은 모델 엔드포인트, 같은 정규화 좌표, 공식 OSWorld-G·ScreenSpot-Pro·MacArena 평가기, 상대하는 Freefall 은 commit 38935eb 에 고정. 양쪽 다 같은 Qwen4-35B-A3B 4-bit. 구경을 여기까지 냈으니 조해서 따졌다.

로컬 구간은 네 판 다 이긴다. ScreenSpot-Pro 4K macOS 90 건. Skydive 48.9%, 44 대 90, 중위 1.84 초. Freefall 2.2%, 2 대 90, 중위 4.04 초. OSWorld-G 전체 564 건 1080p. Skydive 35.1%, 198 대 564, p50 310.5 밀리초. Freefall 9.2%, 52 대 564, 806.2 밀리초. MacArena Stage A1 은 열 개뿐. Skydive 50.0%, Freefall 30.0%.

제목 그 말 "정확도 3.8 배" 는 OSWorld-G 칸에서 나왔다. 그런데 ScreenSpot-Pro 는 48.9 대 2.2, 스무 배 넘는다. 같은 README 에 격차 다른 두 배율이 있는데 제목엔 3.8 을 골랐다. 남은 스무 배는 어디로 갔나. 여럿 접은 평균일 수도, 한 항목이 너무 화려해 못 믿을까 두려웠을 수도. 한마디 더, 90 과 10 이라는 분모는 얇다. 2 대 90, 5 대 10 에서 표본 흔들림이 얼마나 작다고 할 수 있나. 단단한 건 564 건의 OSWorld-G 다.

## 48.9 에 잠시 속았다, 두 번째 표에서 정신 차렸다

로컬에서 스무 배 이긴다, 그것만이면 평범한 점수 글이다. 진짜로 받아들이게 만든 건, 저자가 제목 안 쓴 두 번째 표다.

같은 틀을 프론티어 클라우드에 붙여 다시 쟌다. ScreenSpot-Pro 4K, Skydive 76.7%, 69 대 90. Freefall 70.0%, 63 대 90. 로컬 4-bit 땐 스무 배 벌렸다가 gpt-6.2-sol 같은 클라우드 대형 모델로 바꾸면 남는 이득이 몇 개인가. 일곱 포인트로 주저앉아 거의 들러붙는다. MacArena 도 같아, 클라우드에선 80% 대 70%, 로컬의그 압살이 없다.

여기가 급소다. 클라우드 대형 모델과 누가 센지 겨루는 얘기가 아니다, Skydive 는 못 이긴다, 76.7 도 별개로 튀지 않는다. 그가 하는 건 다른 구간 — 못 찍던 약한 로컬 모델을 겨우 쓸 만한 대역으로 끌어올리고, 덤으로 데이터를 네 기계에 가둔다. 천장은 여전히 클라우드 몫이다. 공은 전부 기반 그 구간에 있다.

이치로, 클라우드 표까지 붙이는 프로젝트가 드물다. 대부분 제일 폭발하는 칸만 내놓는다. 이거 하나는 인정한다.

## 마우스를 대신 움직이는 물건, 안전 면을 먼저 생각했다

네 모드가 분명하다. Drive 는 커서와 키보드 함께 쓴다. Guide 는 안내선만 그리고 손을 안 댄다. Background 는 뒤에서 이벤트를 넣고 포인터를 안 건드린다. Dry-run 은 시스템 입력 없이 순연습만 한다.

물리적 장악은 세 경로 — 포인터, 클릭, 키보드, 사람이 닿는 즉시 양보. Esc 두 번이면 AI 가 누른 키를 다 놓고, 170 밀리초 안에 중단이라 보고한다. 암호칸 AXSecureTextField 는 자동 제거한다. 자기 창은 스크샷에서 빼내 스스로를 안 보게 한다. 위험 동작엔 확인 문.

이건 같은 축 기본값보다 한 발 앞서 있다. 칭찬 안 한다. 다만 못 피하는 민감 면 하나. 화면 전체를 읽는다. 로컬로 돌면 밖으로 안 나간다. 그런데 클라우드 엔드포인트를 붙이는 순간, 화면 내용은 다시 외부 망으로 나간다. 화면을 지켜보는 걸 상주시켜 뭘 얻겠다는 건지, Drive 를 켜기 전에 이걸 먼저_self_에게 답해라.

## 오늘 도는 건 소스, 원클릭판은 아직 coming soon

컴파일 제로인 Linger 데스크톱 통합, Option 1 은 README 에서 아직 coming soon. 그래서 오늘 돌 수 있는 건 결국 소스 한 길뿐이지 않은가. macOS 14 이상, Node 22 이상, pnpm, Swift, 먼저 xcode-select 로 도구사슬을 넣는다.

```bash
git clone https://github.com/simplexai-labs/linger-skydive.git
cd linger-skydive
pnpm install --frozen-lockfile && pnpm check
swift build -c release --package-path native/macos
bash scripts/e2e-macos-smoke.sh
```

띄우면 곁의 PolyStrata 같은 로컬 시각 엔드포인트에 붙인다.

```bash
pnpm open-skydive serve \
  --provider openai-compatible \
  --base-url http://127.0.0.1:18100/v1 \
  --model qwen4-35b-a3b \
  --mode drive --print-token
```

라이선스는 두 권으로 읽어라. Skydive 엔진 층은 순수 MIT. 숙주 Linger 데스크톱은 Apache-2.0 에 호스팅과 브랜드 부속조건을 다는 식이다.

최근세대 Apple Silicon, 64GB, 오프라인에서 로컬 모델로 화면을 찍게 하고 싶은 사람은 손에 값한다. 메모리가 16GB 급밖에 없다면? 4-bit 35B 도 안 얹히니, 못 돌린다고 저자 탓 말아라.

나는 직접 얹지 않았다. 구조 표본으로 읽었고, 48.9 를 내 결론에 옮겨담지 않는다. clone 전에 셋부터 정하라 — 이 Mac 메모리가 충분한지, 화면이 4K 인지, 화면을 계속 보는 걸 상주시켜도 되는지. 시원찮게 답하면 원클릭판을 기다려라.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/linger-skydive-local-gui-agent-4bit-qwen4-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

