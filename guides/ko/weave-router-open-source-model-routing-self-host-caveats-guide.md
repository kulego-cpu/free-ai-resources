---
title: "Weave Router: 똑똑한 라우팅을 공짜로 빼먹기 전에, self-host가 기본으로 띄우는 그 stub을 봐라"
description: "6천 개 넘은 별을 단 요청 단위 모델 라우터, npx 한 줄로 Claude Code·Codex·Copilot에 물린다. README와 self-host 대목을 끝까지 읽었고, 216점 Show HN도 캤다. 공짜로 건지는 것과 못 건지는 것의 경계가 어디냐면."
author: "FreeAI Hub 운영팀"
category: "架构剖析"
pubDate: 2026-12-12
tags:
  - "model routing"
  - "Claude Code"
  - "Codex"
  - "Cursor"
  - "prompt cache"
  - "self-hosted"
featured: true
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/weave-router-open-source-model-routing-self-host-caveats-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


<img src="https://img.freeaidog.com/images/blog/weave-router-architecture.webp" alt="Weave Router 구조와 self-host 경계" />

먼저 공짜로 되는 것과 안 되는 것을 갈려 놓자.

Weave Router는 요청마다 모델을 골라주는 프록시다. Anthropic, OpenAI, Gemini API에 통하니 손에 쥔 코딩 도구에 그대로 물릴 수 있다. 저장소는 진짜로 뜨겁다. GitHub API를 curl 해봤다 — 별 6137, 포크 312, 아직 열린 issue 534개, 순수 Go, 마지막 push는 오늘이다. `npx @weave-os/router --claude` 한 줄이면 도구의 설정을 바꿔놓으러 간다.

저장소 설명엔 자기 구호를 걸어뒀다. 모든 prompt를 50ms에 알맞은 모델로 태우고, 엔드포인트만 바꿔 비용을 4할에서 7할 깎는다는 것. 이 말은 업체 자가 보고로 인용한다. 나는 docker로 띄워본 적 없고, 진짜 key로 처리량도 안 돌려봤다. 그 50ms, 그 4할 7할은 저쪽 홍보 문구 속 얘기다.

내가 궁금한 건 더 구체적인 대목이었다. 문서대로 직접 self-host 하면, 실제로 뭘 건지느냐. 여기서 '공짜'라는 두 글자가 통하느냐 무너지느냐 갈린다.

## self-host 대목, 세 번 읽었다

완전 self-host 길은 제대로 열려 있다. 말뿐이 아니다. Docker, Go 1.26, 네가 준비한 provider key 하나, 로컬 체크아웃. 넷을 갖추고 `make full-setup`, router가 `localhost:8080`에 뜨고 패널은 같은 포트의 `/ui`. provider key는 `.env.local`에 따로 남고, DB에 평문으로 안 들어간다. 이 길에서, 라우팅이라는 층의 소프트웨어는 Apache-2.0으로 무료다.

이게 '공짜'로 통하는 유일한 앞문장이다. 그런데 self-hosted HMM 대목에 닿아서 멈췄다.

모델 고름은 HMM 분류기에 맡긴다. 그런데 문서가 딱 잘라 쓴다. self-host하는 선택적 HMM은 알뜰판, 얼린 판이라고. 관리형에 있는 학습도, 온라인 학습도, registry도 안 들어 있다고.

다음 문장이 더 아프다. 로컬 compose를 띄우면, 기본으로 `smoke/hmmstub`이라는 스텁 분류기를 걸어둔다. 네 모든turn을 단 하나의 라우팅 그룹에 집어넣는다.

이 말을 곱씹어 봐라. self-host, 기본 상태, 손 하나 안 대면, 똑똑한 라우팅을 아예 안 한다. 전부 한 그룹에 몰린다. 그냥 투명하게 비켜가는 껍데기다. 진짜 라우팅이 필요하면 손으로 `make up-hmm`을 쳐서 진짜 sidecar로 갈아치워야 한다 — 그런데 문서가 그 명령에도 `local dev only`, 로컬 개발 전용이라는 딱지를 달았다.

공짜로 건지는 건 껍데기다. 도구에 걸리고 네 key로 도는, 오픈소스 투명 프록시 껍데기. 주력인 '매turn 알맞은 모델을 고른다'를 빼먹으려고 하면, self-host 기본은 격하된 상품을 내민다. 진짜 엔진은 얼린 낡은 판이고, 그것 돌리는 것조차 local-dev 딱지 아래에 있다.

꼬리 하나 더, 설계도 주석에 숨어 있다. HMM sidecar는 호환 임베딩 서비스를 요구하고, 기본 설정은 Google의 embedding API를 곧장 건드린다. 완전히 로컬이라 믿지 마라, 똑똑한 절반의 라우팅은 기본으로 바깥으로 보낸다.

## 이 계산이 진짜 터지는 데는 캐시다

216점 Show HN을 파러 갔다. 댓글에서 가장 단단한 반론의 줄기가 다 같은 한 점에 떨어졌다 — prompt cache다.

한 줄로 꿰뚫는 이가 있었다. 모델을 이리저리 바꾸면 캐시 적중률이 무너진다. 코딩 보조가 가장 축내는 게 캐시인데, 청구서로 환산하면 남느냐 손해냐. 또 다른 이는 캐시의 5분 TTL을 끌어들여, 한 대화에 섞는 모델이 많을수록 네가 삼킨 캐시 미스가 늘어난다고 했다. 긴 사슬의 agentic 코딩을 하는 이는 더 직격이었다. Claude Code 같은 건 prompt cache에 깊이 기대는 긴 세션인데, proxy 층에서 도중에 모델을 바꾸는 대가는 억눌리지 않는다. 또 다른 이는 다그쳤다. A/B는, benchmark는? 못 찾았다.

 이건 안티의 트집이 아니다. 라우팅은 모델을 자주 갈아치우고 싶어 하고, 캐시는 한 모델에 딱 달라붙고 싶어 한다. 두 목표는 타고로 부딪친다. 물리적 충돌이다.

올린 사람 adchurch는 스레드에서 얻어맞고 같은 답을 반복했다. 우리 cache-aware라는 것. 한 모델을 쓰기 시작하면 거기서 떠나는 문턱을 확 올린다. 캐시 미스의 대가를 아낀 돈이 넘어서야만 바꿀 값어치가 있다. 그가 준 전형 수치는, 주 agent 루프는 보통 1에서 3개 모델에 앉는다는 것.

난 그가 그 층을 만들었다고 믿는다. 하지만 동시에, 그건 홍보의 '매요청 태운다'에 구멍을 뚫는다 — 정말 캐시에 친절하려면 한 대화는 대개 한두 모델에 붙어, 네가 상상한 것처럼 매turn 날뛰지 않는다. '무조건 다 열어놓고 돌린다'는 그림과는 딴판이다. 그러면 이걸 아직도 똑똑한 라우팅이라 할 수 있을까?

## 실제로 누굴 돈 아끼게 하나

한 가선은 그어야 한다, 안 그러면 '공짜'가 오도가 된다.

이건 절약네 돈을 네 Claude나 Codex 구독을 슬쩍 넘는 걸로 벌지 않는다. 답은 곧았다. Claude/Codex 구독이 있으면 그 구독을 쓰고, 보조 단가를 라우팅 판단에 녹인다. 구독 없거나, 한도를 다 태운 때에만 API 과금으로 돌아간다. 구독 있는데 Claude를 골라야 하는 국면은? 그는 말한다. 이 층은 거의 투명하게 그대로 비켜가는 것. 평상시 claude 쓰듯 정상 과금된다.

그럼 절약은 어디서? 단순한 서브태스크, subagent에 던지는 일을, 비싼 모델로 통째로 갉는 대신 값싼 오픈소스 모델로 흘려보내는 데서 온다. 네 정액을 무제한 API로 변신시키진 않는다.

댓글엔 다그치는 이가 있었다. Claude Code를 거쳐 프로그램적으로 태우면 정지 안 당하나. 올린 사람은 구독의 정상 경로를 탄다고 강조했다. 다만 그 위험의 선이 어딘지, 스레드엔 권위 있는 결론이 없다. 나는 저 사람 대신 확인 못 한다.

저희 hosted판이야말로 돈 내고 마음 편한 길이다. weavemax 링크를 따라 날아가면 weaveos의 router/max 제품 페이지에 떨어지고, 200 정상, 매달 10달러·첫 달 무료라고 걸어뒀다. self-host가 아끼는 건 라우팅 소프트웨어라는 층의 돈. hosted가 파는 건 'HMM도 학습도 registry도 내가 돌보지 않는다'는 그 편의. 이 두 길을 문서는 안 숨긴다.

## 탈까

코딩 도구에 한 층을 얹고 싶다. 모델을 바꿀 수 있고, 내 key로 돌고, 요청을 제3자에게 넘기지 않는 것. self-host는 진짜 길이다. Apache-2.0, 네 개의 프로토콜 엔드포인트, `/v1/route`는 보내지 않고 판단만 엿볼 수도 있다. 뼈대는 깔끔하다.

다만 '똑똑한 라우팅 공짜 빼먹기'로 온 놈은 찬물 세 대접 먼저 뒤집어써라. self-host 기본의 똑똑한 부분은 꺼져 있다, stub이 모든 요청을 한 그룹에 처넣는다. 진짜 HMM을 열어도, 그건 얼린 낡은 판, 여전히 local-dev 딱지. 로컬이라면서, embedding은 기본으로 Google을 건드린다. 캐시 충돌은 물리적이라, cache-aware로 눌러막는다 — 눌러막는 대가값, 매turn 여러 모델 사이 날뛰기를 기대하지 말라는 것.

Cursor 유저에게 한 가지 더. Cursor는 제 서버 쪽에서 네 base URL을 부르니, `localhost`는 안 닿는다. hosted를 쓰거나, self-host를 공개망에서 닿는 주소로 만들어라. 게다가 Cursor의 BYOK는 유료 좌석이 필요한다. 이것, 밟아봤나?

끝까지 읽은 내 판단은 이렇다. 이건 설계에 정직하고 엔지니어링으로도 뜨거운 진짜 프로젝트이고, self-host의 오픈소스 껍데기는 실제로 건네진다. 하지만 'self-host' 네 글자를 '주력 똑똑한 라우팅을 공짜 빼먹기'와 등치시키는 건, 홍보의 읽기이지 문서의 읽기가 아니다. 문서 스스로 기본은 stub이라고 쓴다. 이 한 문장이, 저장소 설명의 그 4할 7할보다 훨씬 실재한다.

정말 손대려면 내 다음 수는 `--codex --local`로 로컬에 걸고, 구독 있는 key와 없는 key 하나씩, 긴 세션을 각자 돌리는 거다. 몇turn째에 모델을 바꾸는지, 바꾼 뒤 캐시가 얼마나 떨어지는지. 이건, 네 청구서만 답할 수 있다.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/weave-router-open-source-model-routing-self-host-caveats-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

