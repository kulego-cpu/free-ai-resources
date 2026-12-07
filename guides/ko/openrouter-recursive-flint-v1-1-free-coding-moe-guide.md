---
title: 'OpenRouter 무료 코딩 MoE 실사 확인: recursive/flint-v1.1:free 스펙과 클라이언트 연동'
description: '2026-12-03 OpenRouter에 올라온 recursive/flint-v1.1:free는 총 39.8B·활성 약 2.5B 규모의 Apache 2.0 MoE 모델을 262,144 컨텍스트와 BF16 원정밀도로 제공합니다. 실시간 endpoints JSON을 통해 도구 호출 지원, 암묵적 캐싱 비활성 비용, Cherry Studio·Cline 설정을 정리합니다.'
pubDate: 2026-12-07
category: 'guide'
tags:
  - 'OpenRouter'
  - '무료API'
  - 'MoE'
  - 'Cline'
  - 'CherryStudio'
author: '小可'
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/openrouter-recursive-flint-v1-1-free-coding-moe-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


2026-12-03 오전, OpenRouter에 무료 코딩 라우트 두 개가 올라왔습니다. `recursive/flint-v1.1:free`와 최신 버전으로 자동 연결되는 별칭 `~recursive/flint-latest:free`입니다.

오늘 `/api/v1/models`와 `endpoints` API를 직접 조회해 봤습니다. 개인 키로 처리량 부하 테스트를 돌리지는 않았고, API 응답의 `latency_last_30m`과 `throughput_last_30m`도 현재 `null`입니다. 아래 스펙은 모두 실시간 JSON 응답 기준으로 확인했습니다.

무료 풀에서 `bf16` 원정밀도를 띄운 경우는 꽤 드뭅니다. 대부분의 무료 엔드포인트는 4-bit로 압축됩니다. 대신 `supports_implicit_caching`이 `false`로 설정돼 있습니다. Cline에 물려 수십 턴짜리 긴 대화를 돌리면 후반부에 막힐 가능성이 큽니다.

---

## 1. 먼저 볼 endpoints JSON 네 가지 필드

`Flint 1.1`은 Recursive가 Apache 2.0 라이선스로 공개한 오픈 웨이트 MoE 모델로, 총 파라미터 39.8B 중 스텝당 약 2.5B만 활성화됩니다. 추론 연산량 자체가 적기 때문에 무료 티어에 `bf16`을 열어두는 계산이 나온 셈입니다.

`openrouter.ai/api/v1/models/recursive/flint-v1.1:free/endpoints` 응답에서 볼 핵심 필드는 네 가지입니다:

- 컨텍스트와 출력 상한: `context_length`는 262,144이고 `max_completion_tokens`는 235,929까지 열려 있습니다. 중간 규모 저장소 트리와 스택 트레이스를 한 번에 넣기 충분합니다.
- 도구 호출 지원: `supports_tool_choice` 아래 `none`, `auto`, `required`, `function` 네 항목이 전부 `true`입니다. `supported_parameters`도 `tools`, `response_format`, `reasoning`을 모두 포함합니다.
- 정밀도와 검열 정책: 상위 제공자는 `Recursive`, 태그는 `recursive/bf16`, `is_moderated`는 `false`이며 최근 하루 가용률 `uptime_last_1d`는 100입니다.
- 암묵적 캐싱 여부: `supports_implicit_caching`이 `false`입니다. 프리픽스 KV Cache가 자동 재사용되지 않습니다. 긴 에이전트 루프에서 버틸 수 있을지는 컨텍스트가 커질수록 바로 드러납니다.

인터넷에 도는 `SWE-bench`나 `Terminal-Bench` 고득점은 로컬에서 재검증하지 않았습니다. 여기서는 API 필드만 사실로 다루고 외부 벤치마크 수치는 보증하지 않습니다.

---

## 2. 요청 제한과 캐시 미지원이 겹칠 때

클라이언트에 붙이기 전에 요청 제한부터 계산해야 합니다. OpenRouter `:free` 라우트는 분당 최대 20회로 고정돼 있고, 계정 잔액이 10달러 미만이면 하루 50회, 10달러 이상 충전한 계정만 하루 1,000회까지 허용됩니다.

문제는 이 제한이 `supports_implicit_caching: false`와 겹칠 때 발생합니다.

Cline이나 OpenCode에서 코드 몇 줄을 고치려면 파일 읽기, 테스트 실행, 로그 확인까지 한 작업당 일고여덟 번씩 왕복합니다. 10달러를 충전하지 않은 계정은 작은 작업 대여섯 개만 돌려도 하루 50회 한도가 바닥납니다. 게다가 암묵적 캐싱이 꺼져 있어 턴마다 터미널 출력 2,000토큰만 추가돼도 앞단 10만 토큰 컨텍스트의 prefill을 매번 처음부터 다시 계산합니다. 요금은 0원이지만 피크 시간대 대기열까지 겹치면 체감 속도가 확 떨어집니다. 이 대기를 감수할 수 있는지가 관건입니다.

단발성 스크립트 생성, 에러 로그 분석, 혹은 유료 메인 라인이 429로 막혔을 때 대체하는 0원 백업 라우트로는 쓰기 좋습니다. 하루 종일 메인 IDE 구독을 대체하기에는 일일 50회 한도가 턱없이 부족합니다.

---

## 3. Cherry Studio와 Cline 설정 방법

표준 OpenAI 호환 프로토콜을 따르므로 로컬 프록시를 따로 띄울 필요가 없습니다. `base_url`과 모델 ID만 입력하면 바로 연결됩니다.

Cherry Studio나 Cline의 커스텀 OpenAI 호환 설정 예시는 다음과 같습니다:

```json
{
  "provider": "openai-compatible",
  "base_url": "https://openrouter.ai/api/v1",
  "api_key": "sk-or-v1-여기에_OpenRouter_키_입력",
  "model": "recursive/flint-v1.1:free",
  "fallback_model": "~recursive/flint-latest:free",
  "max_tokens": 8192
}
```

폴백 설정도 함께 넣었습니다. 클라이언트가 대체 모델을 지원한다면 `~recursive/flint-latest:free`를 fallback 자리에 두는 편이 낫습니다. `recursive/flint-v1.1:free`는 2026-12-02 가중치로 동작이 고정되고, `~recursive/flint-latest:free`는 새 버전이 나오면 자동으로 따라가므로 라우트 변동 시 설정 파일을 덜 건드리게 됩니다.

에디터에 키를 넣기 전 `curl`로 연결만 먼저 확인하려면 한 줄이면 됩니다:

```bash
curl -sS https://openrouter.ai/api/v1/chat/completions \
  -H "Authorization: Bearer $OPENROUTER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "recursive/flint-v1.1:free",
    "messages": [{"role": "user", "content": "Output only HTTP 200 OK."}],
    "max_tokens": 32
  }'
```

주의할 점은 `max_tokens`를 비워 두지 않는 것입니다. 기본 출력 허용치가 23.6만 토큰에 달하므로 프롬프트에 따라 긴 추론 루프에 빠지면 단일 요청이 타임아웃 전체를 잡아먹을 수 있습니다. 클라이언트에서 8192~16384 사이로 묶어 두는 편이 안전합니다.

---

## 4. 이 엔드포인트는 백업용이 맞다

OpenRouter 무료 풀의 다른 1M 컨텍스트 비공개 라우트와 비교하면 Apache 2.0 오픈 웨이트, 4-bit 열화가 없는 `bf16` 서빙, 4가지 상태가 모두 열린 `tool_choice`가 장점입니다.

단점도 분명합니다. 미충전 계정의 50 RPD로는 연속 오케스트레이션이 불가능하고, 암묵적 캐싱 부재로 긴 컨텍스트에서 첫 토큰 응답이 느려지기 쉬우며, `input_modalities`가 `text` 전용이라 에러 스크린샷 첨부는 바로 실패합니다. 고동시성 처리 여부는 공식 `latency_last_30m`이 여전히 `null`이라 데이터가 없으므로 결론을 내리지 않겠습니다.

`recursive/flint-v1.1:free`는 백업 라우팅 테이블에 넣어 두고, 메인 모델이 429를 뱉을 때 단일 파일 함수 작성이나 터미널 로그 점검용으로 돌리는 것이 가장 현실적입니다. 종일 멀티파일 리팩터링에 쓰려면 먼저 본인 환경에서 첫 토큰 지연부터 재보시기 바랍니다.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/openrouter-recursive-flint-v1-1-free-coding-moe-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

