---
title: '무료 백만 컨텍스트 실행 모델: muse-ember-1.1:free 를 curl 로 확인하고 Cline, Cherry Studio 에 붙였다'
description: 'OpenRouter 가 12월 8 일에 meta/muse-ember-1.1:free 를 올렸다. 공개 models 엔드포인트를 curl 해서 이 기록을 그대로 뽑았다. pricing 은 0, 컨텍스트 1,048,576, 입력은 text image video audio file 을 받고, tools 와 structured_outputs 도 딸려 온다. 에이전트의 반복 서브태스크를 도는 심부름꾼으로 어디에 맞는지, 클라이언트 연결법, 그리고 내가 실측 못 한 부분을 나눠 쓴다.'
pubDate: 2026-12-09
category: 'guide'
tags:
  - 'OpenRouter'
  - '무료API'
  - '클라이언트연결'
  - 'Agent'
  - '멀티모달'
author: '小可'
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/openrouter-muse-ember-free-1m-context-agent-worker-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


이건 반만 돌렸다, 그게 무슨 뜻인가 하면. OpenRouter 의 /api/v1/models 는 공개 엔드포인트라 curl 해서 meta/muse-ember-1.1:free 기록을 그대로 건졌다. 근데 실제 대화 요청엔 key 가 필요하고, 내 key 는 이 모델에 안 얹었다. 그래서 지연, 처리량, 응답 품질처럼 돌려야 나오는 숫자는 하나도 못 잤다. 못 돌리면 숫자 안 쓴다.

curl 로 뽑은 것. id 는 meta/muse-ember-1.1:free. pricing 의 prompt 와 completion 이 둘 다 0. 컨텍스트 1,048,576. created 를 베이징시로 바꾸면 12월 8일 22:53. 입력 모달리티에 text, image, video, file, audio. 무료 판인데 그림, 영상, 소리, PDF 를 다 삼킨다. supported_parameters 에 tools, tool_choice, structured_outputs, reasoning 이 다 걸려 있다.이건 내 curl 로 받아온 거, 옮겨 쓴 거 아니다.

---

## 1. 채소 썰 담당, 팬 흔드는 담당 아니다

공식 카드에 그대로 적혀 있다. lightweight execution model, Muse Ember 의 후속, 에이전트가 하루에 몇 번씩 반복하는 단계용으로 만들었다고.

역할 표도 눈에 보인다. 설계는 Muse Wonder 나 Spark 에게 넘기고, Ember 는 실행만 한다. 내가 이걸 선반 앞에 선 보조 요리사로 쓴다. 주인공은 누구냐. 저 둘이다. 메뉴랑 간은 저 둘이 정하고, Ember 는 불 앞에서 계속 썰고 담는다. 갑자기 메뉴 바꾸라 하면 팬을 태운다. 네 쪽에선, 도구 호출, 라우팅, 추출, 테스트 돌리고 회신 같은 경계 분명한 일이다.

---

## 2. 붙이는 법, 엔드포인트는 쳤다

OpenRouter 는 OpenAI 호환이다. Cline, Cherry Studio, Continue 에 물리려면 세 개쯤 바꾼다. 먼저 정말 있는지, 진짜 무료인지 확인.

```bash
curl -s https://openrouter.ai/api/v1/models | jq '.data[] | select(.id=="meta/muse-ember-1.1:free") | .pricing'
```

이건 내가 직접 돌렸다. prompt 도 completion 도 0 으로 돌아왔다. 클라이언트 설정은 몇 줄.

```json
{
  "base_url": "https://openrouter.ai/api/v1",
  "api_key": "네 OpenRouter key",
  "model": "meta/muse-ember-1.1:free",
  "max_tokens": 8192
}
```

model slug 만 바꾸면 끝, 대부분 SDK 는 base_url 만 움직인다. 도구를 쓰게 하려면 tools 와 tool_choice 를 넣는다. 형태를 묶으려면 response_format 에 JSON schema 를 심는다. 이 인자들은 curl 했을 때 모델 쪽에 다 적혀 있었다.

---

## 3. 무료라도 함정은 있다, 두 개 먼저

하나는 제한. :free 풀은 OpenRouter 공용 제한을 탄다. 충전 안 채운 계정은 분당 요청이랑 하루 횟수가 꽉 조인다. 정확한 문턱은 지금 공식 정책에 따른다. 내가 스크립트로 몇 개까지되는지, 언제 도돌이표인지를 안 눌러봤다. 그래서 가짜 숫자 안 댄다. 몰아서 돌리려면 느긋하게 시작해라.

둘은 데이터 처리, 이게 더 날카롭다. Meta 의 contributor 등급은 prompts 와 outputs 가 제품 개선에 쓰일 수 있다고 명문으로 적었다. 무료 :free 도 최악 가정으로 다뤄야 한다. 가리지 않은 키, 고객 계약, 사적 소스 넣지 마라. 프라이버시가 필요하면 유료 등급이나 로컬 가중치. 이건 공식 조항 옮겨 말한 거, 협박 아니다.

---

## 4. 내가 못 쟀던 부분

모자란 건 밝힌다. 난 curl 만 있고, completion 을 한 줄도 안 쐈다. 그래서 첫 토큰까지 몇 초, 초당 몇 단어, 코드 서브태스크 실제 통과율, 하나도 못 준다. 주면 날조다.

그럼 뭘 믿나. OpenRouter 페이지에 뜬 유료판 meta/muse-ember 공개 지표뿐이다. P50 이 2.64초 안팎, 초당 120 토큰 정도, provider 는 Meta 와 Google Vertex 둘. 다만 그건 유료판이라 free 실측은 못 된다. 무료 판은 대기랑 감속이 더 도드라진다. 그건 마음의 준비가 필요하다.

---

## 5. 그래서 붙일 만한가

내 판단엔 그냥 공짜 심부름꾼 등급이다. 토큰 청구 0, 그림이랑 PDF, 소리 그냥 집어넣으면 되고, tools 랑 structured_outputs 도 먹는다. 12월 8일 신상이니까, 먼저 Cline 에 걸어서 서브태스크, 추출, 문서 몰아 씹게 해봐라. 제한에 걸렸나? 주력으로 바꾸면 그뿐, 한 푼도 안 든다.

머리 쓰는 중책은 맡기지 마라, 그건 Spark 와 Wonder 몫이다. 얼마나 안정적이고 제한이 얼마나 쎈지, 응답이 네 기준을 넘을지, key 없어서 내가 대신 눌러볼 수 없다. 그건 네가 curl 로 걸고 이틀 돌려서 숫자 내야 한다. 무료 백만 컨텍스트 심부름꾼 판, 본일에 세울래, 토큰 아끼는 잡일꾼으로 둘래?

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/openrouter-muse-ember-free-1m-context-agent-worker-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

