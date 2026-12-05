---
title: "OpenRouter에 조용히 올라온 무료 익명 모델 stealth/tinsel-alpha: 1M 컨텍스트지만 함정이 몇 개 있다"
description: "OpenRouter의 라이브 모델 메타데이터를 직접 조회했다. stealth/tinsel-alpha는 무료에 1,048,576 컨텍스트와 5모달 입력을 지원하지만 reasoning이 max로 강제되고 tool_choice 함수명 지정과 암묵적 캐싱이 막혀 있다. Claude Code 연동 전에 이 옵션부터 확인하자."
pubDate: 2026-12-05
author: "샤오커 · FreeAI Dog 핵심 개발팀"
category: "무료 티어"
tags: ["OpenRouter", "TinselAlpha", "Stealth모델", "ClaudeCode", "무료API", "클라이언트연동"]
featured: true
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/openrouter-stealth-tinsel-alpha-free-1m-coding-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


# OpenRouter에 조용히 올라온 무료 익명 모델 stealth/tinsel-alpha: 1M 컨텍스트지만 함정이 몇 개 있다

오늘 OpenRouter 모델 목록 API를 훑다가 무료 익명 모델 하나가 새로 올라온 걸 봤다. `stealth/tinsel-alpha`, 표시 이름은 `Tinsel Alpha`다.

[OpenRouter 모델 페이지](https://openrouter.ai/stealth/tinsel-alpha) 설명은 담백하다. 고빈도 코딩과 도구 호출용 소형 모델로, 국소 코드 수정, 툴 콜, 긴 문서에서 핵심 필드를 뽑는 용도에 맞췄다. 큰 워크플로우에서는 주력 모델이 계획을 짜고 잔손이 가는 작업을 이 모델에 넘기는 그림이다.

눈길이 가는 건 역시 `0`원 가격과 `1,048,576` 컨텍스트다. 그런데 `/api/v1/models/stealth/tinsel-alpha/endpoints` 전체 JSON을 내려받아 보면 파라미터 표에 박힌 성질머리가 세 가지 보인다. 확인 없이 Claude Code나 자작 에이전트에 바로 물리면 중간에 에러를 뿜기 쉽다.

---

## 1. endpoints 메타데이터에 찍힌 실제 제약

OpenRouter 공개 API에서 조회한 실시간 메타데이터 핵심 값은 아래와 같다:

| API 필드 | 실시간 반환값 | 실무 의미 |
| :--- | :--- | :--- |
| `id` / `provider_name` | `stealth/tinsel-alpha` / `Stealth` | 익명 테스트 경로, 비공개 가중치 |
| `pricing` | `prompt: 0`, `completion: 0` | 입력·출력 모두 무료 |
| `context_length` | `1,048,576` | 네이티브 1M 컨텍스트 |
| `max_completion_tokens` | `943,718` | 단일 응답 최대 약 900K |
| `architecture.modality` | `text+image+file+audio+video->text` | 텍스트·이미지·파일·오디오·비디오 5모달 입력 |
| `reasoning.mandatory` | `true` | 사고 모드 강제, 끄기 불가 |
| `reasoning.supported_efforts` | `["max"]` | `max` 강도만 지원 |
| `supports_tool_choice` | `none/auto/required: true`, `function: false` | 자동·필수는 가능, 특정 함수명 지목 강제는 불가 |
| `supports_implicit_caching` | `false` | 암묵적 프리픽스 캐싱 미지원 |
| `endpoints` | `/chat/completions`, `/completions`, `/messages`, `/responses` | OpenAI·Anthropic `/messages` 동시 호환 |

2026년 12월 5일 `/api/v1/models/stealth/tinsel-alpha/endpoints` 조회 기준 최근 24시간 가동률 `100`, `status: 0`으로 정상 응답 중이다.

1M 창이 핵심이 아니다. 진짜 걸리는 건 `reasoning.mandatory: true`에 `max` 단일 옵션만 열린 점이다. 사고를 끄고 빠른 자동완성 보조로만 쓸 수 있을까. API 수준에서 막혀 있다. 계약서에서 날짜 세 개만 뽑아내도 매번 최대 강도 추론 체인을 다 돈 뒤에야 본문이 나온다.

---

## 2. 클라이언트에서 이유 없이 터지는 두 가지 지점

명세상 `tools`와 `structured_outputs`를 지원해 일반 함수 호출 모델처럼 보인다. 막상 로컬 오케스트레이터에 붙이면 두 필드에서 부딪힌다.

첫째는 `supports_tool_choice.function: false`다. 커스텀 에이전트나 구형 LangChain 래퍼 중에는 `tool_choice: {"type": "function", "function": {"name": "read_file"}}`처럼 특정 함수 이름을 박아 강제 호출하는 코드가 많다. `stealth/tinsel-alpha`는 `none`, `auto`, `required`만 받는다. 함수명을 지목해 보내면 서버가 그대로 거부한다.

우회법은 간단하다. 클라이언트에서는 `auto`나 `required`로 두고 “파일을 먼저 읽고 수정하라”는 순서는 시스템 프롬프트에 적으면 된다.

둘째는 `supports_implicit_caching: false`다. `1,048,576` 창이 공짜다 보니 저장소 전체를 컨텍스트에 밀어 넣고 열 바퀴씩 돌리고 싶어진다. 프리픽스 캐시가 없으면 매 턴 수십만 토큰을 처음부터 다시 계산한다. 요금은 0원이지만 턴이 쌓일수록 첫 토큰 대기 시간이 길어진다. 잦은 편집에는 `git` 전체 대신 관련 파일과 에러 로그만 잘라 넣는 편이 낫다.

---

## 3. 터미널 점검과 Claude Code 연동 설정

`/api/v1/messages` 엔드포인트가 열려 있어 Cline, Roo Code 같은 OpenAI 호환 플러그인은 물론 Anthropic 호환 클라이언트도 바로 붙는다.

먼저 `curl`로 `/api/v1/chat/completions` 호출이 정상 통과하는지 확인한다. 키는 설정 파일에 박지 말고 환경변수로 넘긴다:

```bash
export OPENROUTER_API_KEY="your_openrouter_key"

curl -sS https://openrouter.ai/api/v1/chat/completions \
  -H "Authorization: Bearer $OPENROUTER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "stealth/tinsel-alpha",
    "messages": [
      {"role": "user", "content": "같은 폴더의 config.json을 읽어 키 개수를 출력하는 3줄짜리 Python 코드를 작성해 줘"}
    ],
    "max_tokens": 1024,
    "temperature": 0.2
  }'
```

응답 JSON의 `reasoning` 필드를 확인하자. `mandatory: true` 때문에 3줄짜리 요청에도 사고 과정이 딸려 온다. `reasoning`과 `content`를 분리하지 않는 클라이언트면 채팅창에 사고 텍스트가 그대로 출력되어 코드 블록 파싱이 꼬일 수 있다.

Claude Code에 보조 모델로 물리려면 Claude Code가 뒤에 `/v1/messages`를 자동 결합하는 점을 맞춰 `ANTHROPIC_BASE_URL`을 `https://openrouter.ai/api`로 잡는다:

```bash
# 현재 터미널 세션에서만 유지
export ANTHROPIC_BASE_URL="https://openrouter.ai/api"
export ANTHROPIC_AUTH_TOKEN="$OPENROUTER_API_KEY"
export ANTHROPIC_API_KEY=""
export ANTHROPIC_MODEL="stealth/tinsel-alpha"

claude -p "package.json의 scripts 항목을 점검하고 파일 수정 없이 정리 제안만 출력해"
```

`ANTHROPIC_API_KEY`를 빈 문자열로 두고 `ANTHROPIC_AUTH_TOKEN`에 OpenRouter 키를 넣는 이유는, 로컬에 남아 있는 공식 Anthropic 키를 우선 읽어 잘못된 경로로 나가는 걸 막기 위해서다. 테스트 후 원래 모델로 돌아가려면 새 셸을 열거나 네 변수를 `unset`하면 된다.

Cline이나 Roo Code 같은 GUI 플러그인에서는 `OpenRouter` 공급자를 고르고 모델 ID에 `stealth/tinsel-alpha`를 직접 입력한다. 일상 단일 파일 수정에는 컨텍스트를 1M까지 풀지 말고 `65536`이나 `131072` 선에서 돌리는 편이 쾌적하다.

---

## 4. 멀티모달 입력과 실전 작업 분배

`modality`가 `text+image+file+audio+video->text`로 다섯 가지 입력이 전부 열려 있다. 프론트엔드 에러 스크린샷, PDF 명세서, 짧은 화면 녹화 영상을 그대로 넣어 텍스트 요약을 뽑을 수 있다.

다만 모델 설명대로 본질은 소형 워커다. 수십 개 파일을 바닥부터 설계시키면 앞뒤 맥락을 놓치기 쉽다. 역할을 나누는 편이 훨씬 잘 맞는다:

- 추론력이 강한 주력 모델이 수정 목록과 인터페이스 제약을 먼저 짠다.
- 300줄 파일을 읽고 규칙대로 20줄 고친 뒤 단위 테스트를 돌리는 반복 작업은 `stealth/tinsel-alpha`에 넘긴다.
- 긴 PDF나 음성 회의록은 먼저 이 모델로 구조화 요약을 뽑아 주력 모델에 넘긴다.

무료 1M 창은 거저 얻는 이점이 맞다. 그렇다고 전체 설계까지 맡기지는 말자. 기존 파일 읽기, 소규모 패치, 테스트 확인이 제 몫이다.

---

## 5. 익명 Stealth 경로의 보안·컴플라이언스 선

무료라도 익명 테스트 경로의 대가는 분명히 짚고 넘어가야 한다.

OpenRouter는 [stealth/tinsel-alpha 모델 페이지](https://openrouter.ai/stealth/tinsel-alpha)와 Stealth Model Terms에서 자사는 단순 라우터일 뿐이며, 뒤편의 익명 제공자가 **피드백 및 평가 목적으로 Prompt와 Completion을 보관한다**고 명시한다. 학습에 쓰지 않는다고 적혀 있어도 데이터 자체는 익명 사업자 측에 남는다. 테스트 모델이라 SLA가 없고 언제든 속도 제한이나 종료가 걸릴 수 있다.

세 가지 선은 확실히 지키자:

- 회사 비공개 소스코드, 운영 DB 접속 정보가 담긴 `.env`, 비식별화되지 않은 고객 로그는 절대 보내지 않는다.
- 개인정보가 포함된 녹음, 영상, 스캔 문서를 5모달 엔드포인트로 넘기지 않는다.
- 개인 오픈소스 스크립트, 공개 문서 정리, 에러 디버깅, 또는 마스킹된 더미 데이터로 툴 콜 체인을 검증하는 용도로만 쓴다.

---

OpenRouter 무료 익명 테스트 모델을 쓸 때 비식별화된 작은 스크립트 검증에만 쓰는 편인가, 아니면 일상 에디터 플러그인에 바로 물려 쓰는 편인가?

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/openrouter-stealth-tinsel-alpha-free-1m-coding-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

