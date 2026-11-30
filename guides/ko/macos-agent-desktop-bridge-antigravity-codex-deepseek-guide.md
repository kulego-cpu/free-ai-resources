---
title: "리버스 프록시 계정 정지와 작별하기: Desktop Bridge 기반 Antigravity·Codex와 DeepSeek Harness·WorkBuddy 네이티브 연동 가이드"
description: "비공식 프록시 계정 차단에 지치셨나요? 데스크톱 네이티브 세션을 활용하는 codex-deepseek-harness-bridge 구조, 컴패니언 인젝션, 데스크톱 큐 워커, 저비용 멀티 에이전트 협업 실전 분석."
pubDate: 2026-11-30
author: "FreeAI Dog 편집부"
category: "실전 심화"
tags: ["Antigravity", "Codex", "DeepSeek Harness", "WorkBuddy", "에이전트 협업", "로컬 게이트웨이", "차단 방지", "멀티 에이전트"]
featured: true
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/macos-agent-desktop-bridge-antigravity-codex-deepseek-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


# 리버스 프록시 계정 정지와 작별하기: Desktop Bridge 기반 Antigravity·Codex와 DeepSeek Harness·WorkBuddy 네이티브 연동 가이드

새벽 두 시.

터미널 화면에 차가운 빨간색 에러 문구가 다시 떠올랐다:

```text
HTTP 403 Forbidden: Account suspended due to abnormal API traffic pattern
```

계정이 또 날아갔는가?

그렇다. 이번 달에만 벌써 세 번째다.

가상 결제 카드를 구매해 본 개발자라면 이 과정이 얼마나 번거로운지 잘 알고 있을 것이다: 발급받은 카드 중 하나는 차단당하고, 다른 하나는 50달러를 충전하자마자 카드사 리스크 필터에 걸려 동결되어 고객센터와 환불을 다투는 데 꼬박 2주가 걸렸다. 힘들게 구성해 둔 사설 리버스 프록시 역시 프록시 풀이 수시로 먹통이 되어 새벽에 일어나 노드를 교체하는 일이 다반사였다.

자동화 스크립트로 동시 요청을 조금만 높이거나 수십 개 파일의 긴 컨텍스트를 한꺼번에 전송하는 순간, 원격 리스크 감지 시스템이 트래픽 패턴 이상을 즉각 감지하여 계정을 영구 정지시킨다.

결제한 구독 요금이 날아가는 것도 문제지만, 작성 중이던 핵심 비즈니스 로직이 한가운데서 중단되는 점이 가장 뼈아프다.

모니터 앞에 앉아 바탕화면을 멍하니 바라보았다.

메인 모니터에는 Antigravity와 Codex가 실행 중이다. 전체 프로젝트 코드베이스를 깊이 이해하고 다양한 IDE 플러그인을 활용할 수 있어 추론 능력이 뛰어나다. 하지만 공식 토큰 소모 비용이 부담스럽다.

보조 모니터에는 DeepSeek Harness와 WorkBuddy 데스크톱 클라이언트가 켜져 있다. 공식 클라이언트는 넉넉한 공식 쿼터를 제공하며 실행 안정성도 우수하다. 독립적인 단위 테스트나 일반 스크립트 작성 작업은 거의 제로에 가까운 비용으로 처리할 수 있다.

내 컴퓨터에 정상적인 정식 클라이언트들이 이미 로그인되어 있는데, 왜 굳이 계정 정지 위험을 감수해야 할까?

Antigravity를 총괄 아키텍트로 두고 보조 모니터의 Harness와 WorkBuddy에 실무 코딩 작업을 직접 위임할 수는 없을까?

이 방식은 TLS 리버스 프록시를 일절 건드리지 않으며 브라우저 핑거프린트도 조작하지 않는다. 구조는 매우 단순하다: 총괄 에이전트는 작업 분해와 검수만 맡고, 실제 통신은 로컬에 로그인된 공식 데스크톱 앱이 직접 수행한다.

한계도 명확하다——내 컴퓨터에 설치되지 않은 클라이언트는 제어할 수 없다. 머신을 넘나드는 분산 원격 제어는 지원되지 않는다.

오픈소스 프로젝트 `codex-deepseek-harness-bridge` 최신 버전이 얼마 전 공개되었다.

이 구성이 실제 업무 환경에서 유의미하게 돌아가는지 직접 테스트해 보았다.

---

## 1. 네이티브 데스크톱 인젝션이 공격 표면을 바꾸는 원리

기존의 로컬 멀티 에이전트 프레임워크는 대개 어떤 방식으로 동작했을까?

대부분 로컬 포트를 하나 띄우고 OpenAI 호환 규격을 흉내 낸다.

내부적으로는 브라우저 핸드셰이크를 모방하고 TLS 핑거프린트를 조작하며 Session 토큰을 탈취해 웹 엔드포인트를 호출한다. 그 결과 계정이 수시로 차단당하고 멀티턴 대화 시 컨텍스트가 엉키는 오류가 빈번했다.

이러한 접근법에는 두 가지 치명적 약점이 존재한다:

첫째, TLS 핑거프린트와 주기적 하트비트 패턴이다. 서비스 제공업체의 리스크 탐지 시스템은 비표준 핸드셰이크를 거의 완벽하게 잡아낸다.

둘째, 세션 트리 관리 실패다. 웹용 인터페이스는 복잡한 프로젝트의 다중 분기 작업을 고려하지 않았기에 병렬 작업이 늘어나면 문맥 혼선이 발생한다.

`codex-deepseek-harness-bridge` 의 접근법은 완전히 다르다.

원격의 비공개 네트워크 인터페이스를 일절 호출하지 않는다.

모든 조율 동작을 macOS 로컬 운영체제 프로세스 내부로 한정한다.

DeepSeek Harness의 경우, `cordis.patch.yml` 파일에 가벼운 Node.js 컴패니언 스크립트를 마운트하여 Harness 내부 플러그인 형태로 동작시킨다. 총괄 에이전트의 작업 지시는 로컬 IPC 파이프를 통해 전달되며, Harness는 정식 로그인 세션으로 직접 통신한다.

WorkBuddy의 경우, 독립적인 `desktop-queue` 백그라운드 데몬을 상주시킨다. 작업이 들어오면 로컬 작업 큐에 적재되고 네이티브 데스크톱 창이 깨어나 코드를 생성한다.

총괄 에이전트는 작업 분해와 최종 검수만 담당한다.

실제 코드 작성을 수행하는 주체는 내 컴퓨터에 정식 로그인된 공식 클라이언트다.

서버 관점에서 바라볼 때 이는 정식 데스크톱 클라이언트에서 발생하는 지극히 정상적인 상호작용으로 인식된다. 다만 이는 기술적 추론일 뿐 제공업체의 내부 리스크 규칙을 확언하는 것은 아니라는 점을 염두에 두어야 한다.

실제로 이 구성으로 열흘 이상 작업 중이지만 단 한 번의 경고도 발생하지 않았다.

그럼에도 주의해야 할 점이 있다: AI 총괄 에이전트는 한 번에 5~6개의 작업을 고속 병렬로 전달할 수 있어 인간의 타이핑 속도를 훨씬 뛰어넘는다.

작업 주기가 지나치게 빠르면 트래픽 패턴으로 자동화 징후를 감지당할 수 있지 않을까?

따라서 게이트웨이 레이어에 직접 속도 제한 로직을 추가했다: 단일 클라이언트당 동시 실행 작업을 최대 2개로 제한하고 작업 전송 사이에 1초에서 3초 사이의 무작위 지터 지연을 강제 삽입했다. 이 완충 장치가 없다면 자동화 패턴으로 의심받을 여지가 여전히 존재한다.

---

## 2. 터미널 실전 구축: 듀얼 게이트웨이 빌드 및 인젝션

본 아키텍처는 Antigravity와 Codex 중 어느 것을 총괄 에이전트로 설정해도 원활히 구동된다.

macOS 환경에서 Node 22.13 이상이 준비되었다면 다음 단계를 진행한다.

### 1. 소스 클론 및 모듈 빌드

장기 보관할 로컬 디렉터리에 메인 브리지와 WorkBuddy 게이트웨이 소스를 다운로드한다:

```bash
# 메인 브리지 저장소 클론
git clone https://github.com/xingBaGan/codex-deepseek-harness-bridge.git
cd codex-deepseek-harness-bridge

# 서브디렉터리에 WorkBuddy 게이트웨이 클론
git clone https://github.com/dudu555-djiao/codex-workbuddy-gateway.git

# 의존성 설치 및 빌드
npm ci
npm run build
cd codex-workbuddy-gateway && npm ci && npm run build && cd ..

# 절대 물리 경로 확인
pwd -P
```

터미널에 출력된 절대 경로를 메모해 둔다. 예시 경로는 `/Users/cool/bridge/codex-deepseek-harness-bridge` 라고 가정한다.

### 2. Harness 데스크톱 컴패니언 스크립트 마운트

DeepSeek Harness 데스크톱 앱을 완전히 종료한다.

설정 파일 `~/.dsh/profiles/desktop/cordis.patch.yml` 을 열거나 새로 생성한다. 최상위 리스트에 아래 항목을 추가한다:

```yaml
- insert:
    - id: codex-desktop-bridge-bootstrap
      name: "/Users/cool/bridge/codex-deepseek-harness-bridge/desktop-host-companion/index.mjs"
```

실제 물리 디렉터리 경로를 본인 환경에 맞게 입력해야 한다.

저장 후 Harness 앱을 다시 실행한다. 터미널에서 동작 상태를 검증한다:

```bash
test -s "$HOME/.dsh/codex-bridge/desktop-host.json" && echo "Harness companion ready"
```

터미널에 `Harness companion ready` 가 출력되면 컴패니언 스크립트가 프로세스에 성공적으로 주입된 것이다.

### 3. 총괄 에이전트 MCP 등록

Antigravity를 총괄 에이전트로 활용하려면 프로젝트 경로를 인자로 넘겨 전용 설치 스크립트를 실행한다:

```bash
node scripts/install-antigravity.mjs "/Users/cool/projects/my-web-app"
```

실행 후 `agy plugin list` 를 확인하여 `desktop-bridge` 플러그인이 활성화되었는지 점검한다.

Codex를 사용하는 경우 해당 스크립트를 실행한다:

```bash
node scripts/install-codex.mjs "/Users/cool/projects/my-web-app"
```

스크립트가 `deepseek-harness` 와 `workbuddy` 두 개의 MCP 엔드포인트를 자동으로 등록한다.

---

## 3. 실전 연동: 3개 런타임 협업 테스트

플러그인 설정이 끝나면 총괄 에이전트 새 세션을 연다.

파일을 훼손하지 않는 안전한 테스트 명령을 입력한다:

```text
설치된 MCP 도구를 사용하여 DeepSeek Harness와 WorkBuddy의 사용 가능 모델을 조회하세요.
대상 워크스페이스에 프로젝트 파일을 변경하지 않고 DESKTOP_OK만 반환하는 테스트 작업을 위임하세요.
실행이 완료될 때까지 대기한 후 양쪽 클라이언트의 실제 상태를 보고하세요.
```

터미널 로그를 통해 작업 조율 과정을 선명하게 확인할 수 있다.

최초 콜드 스타트 시점에는 약 30초 가까이 소요되었으나 웜업 이후에는 7~8초 만에 처리가 완료되었으며 양쪽 모두 `DESKTOP_OK` 를 정상 반환했다.

초기 실행 시간에 왜 이런 차이가 발생할까?

컴패니언 프로세스가 Electron 호스트 내부에서 최초 세션 트리를 초기화하는 데 준비 시간이 필요하기 때문이다.

### 보조 에이전트의 이탈을 방지하는 시스템 프롬프트 작성법

여러 에이전트가 동시에 협업할 때 가장 경계해야 할 상황은 무엇일까?

총괄 에이전트가 참지 못하고 직접 코드를 작성해 버리거나 보조 에이전트가 의도를 잘못 파악하여 핵심 파일을 덮어쓰는 사고다.

실무 테스트 결과, 총괄 에이전트의 시스템 프롬프트에 명확한 원칙을 세워야 한다:

```markdown
당신은 총괄 아키텍트이자 사령관이며, 전체 아키텍처 결정, 모듈 인터페이스 정의, 핵심 알고리즘 설계, 최종 코드 검수를 전담합니다.

지휘 하에 두 개의 상주 데스크톱 런타임이 동작합니다:
1. Antigravity Desktop: 일상적인 주력 개발자. 복합 파일 수정, 프레임워크 설계, 고난도 디버깅 담당.
2. DeepSeek Harness Desktop: 독립 모듈 구현, 단위 테스트 작성, 자동화 스크립트 생성 담당.
3. WorkBuddy Desktop: DeepSeek-V4.1-Flash 모델로 고정하여 대량 데이터 가공, 프로토콜 변환, 문서 작성 등 경량 병렬 작업 담당.

실행 원칙:
- 총괄 에이전트가 독립 구현 가능한 모듈 코드를 직접 작성하는 것을 엄격히 금지합니다.
- 작업 위임 시 대상 파일 경로와 검수 단언을 명확히 명시해야 합니다.
- 하위 작업이 완료되면 총괄 에이전트는 생성된 결과물을 직접 확인하고 빌드 테스트를 수행해야 합니다.
```

이 규칙을 프롬프트에 설정해 두면 멀티 에이전트 협업이 안정적으로 통제된다.

---

## 4. 실전 트러블슈팅: 현장에서 마주치는 4가지 에러 로그

구축 과정에서 자주 마주치는 네 가지 함정과 실제 에러 로그를 정리했다:

### 1. Harness workspace outside roots 차단 오류

작업을 처음 위임할 때 터미널에 나타나는 에러 문구:

```text
Error: workspace outside roots: /Users/cool/projects/my-web-app
at validateWorkspaceRoot [desktop-bridge/index.mjs:42:11]
```

컴패니언 플러그인의 보안 화이트리스트 검증에서 발생하는 오류다.

해결 방법: `~/.gemini/config/plugins/desktop-bridge/mcp_config.json` 을 열고 `DSH_MCP_DESKTOP_WORKSPACE_ROOTS` 항목에 프로젝트의 절대 경로를 추가한다. 여러 경로는 콜론 `:` 으로 구분한다.

### 2. WorkBuddy 대기열 무응답 현상

작업이 전송된 후 대기 상태에 머물러 있다면 백그라운드 로그를 확인해야 한다:

```text
[workbuddy-daemon] Connection refused: localhost:48921 [daemon unresponsive]
```

백그라운드 데몬 프로세스가 비정상 종료된 경우다.

게이트웨이 폴더에서 상태 점검 명령을 실행한다:

```bash
./codex-workbuddy-gateway/bin/workbuddy-service status
```

상태가 stopped로 나온다면 WorkBuddy 데스크톱 앱을 완전히 종료했다가 다시 실행하면 포트 바인딩이 복구된다.

### 3. Node 환경변수 누락으로 인한 비정상 크래시

nvm으로 Node 버전을 관리하는 환경에서 발생하는 에러:

```text
/bin/sh: line 1: node: command not found
[desktop-bridge] Failed to spawn workbuddy process with exit code 127
```

IDE가 MCP 프로세스를 실행할 때 셸 alias가 제거된 간소화된 시스템 PATH를 참조하기 때문이다.

`codex-workbuddy-gateway/.env` 파일을 열고 `WORKBUDDY_NODE_BIN` 변수에 `/usr/local/bin/node` 와 같이 시스템의 절대 물리 경로를 명시해야 한다.

### 4. 대규모 작업 위임 시 총괄 에이전트 타임아웃

장시간 소요되는 테스트 명령을 위임하면 연결이 끊길 수 있다:

```text
Error: MCP tool execution timeout after 60000ms
```

기본 MCP 도구 타임아웃은 60초로 제한되어 있어 이를 넘기면 총괄 에이전트가 실패로 처리한다.

무거운 작업은 단계별로 쪼개어 위임하거나 백그라운드 로그 덤프 방식으로 비동기 처리되도록 구성해야 한다.

---

## 5. 결론 및 오픈 엔지니어링 과제

원칙은 단순하다: 값비싼 모델은 의사결정에 집중하고, 반복적인 코딩은 가성비 좋은 로컬 데스크톱 런타임에 맡긴다.

내 작업 환경에서는 업무량에 따라 플래그십 토큰 소모량을 약 70%가량 절감하고 있다. 가상 결제 카드 차단이나 프록시 교체로 인한 스트레스가 사라진 점이 가장 만족스럽다.

그러나 여전히 해결해야 할 과제가 남아 있다: 총괄 에이전트와 보조 에이전트 사이의 컨텍스트 분리 문제다.

보조 에이전트가 수정한 코드를 검수하기 위해 총괄 에이전트는 파일 전체를 다시 읽어야 한다.

파일 크기가 작을 때는 문제없지만 2,000줄을 넘어가는 대형 파일의 경우 재검수마다 수천 토큰이 소모된다.

로컬 에이전트 간에 전체 파일을 다시 읽지 않고도 가벼운 증분 컨텍스트 동기화를 구현할 좋은 아이디어가 있다면 의견을 공유해 주기 바란다.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/macos-agent-desktop-bridge-antigravity-codex-deepseek-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

