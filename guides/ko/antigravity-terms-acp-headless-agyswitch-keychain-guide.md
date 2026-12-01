---
title: "Antigravity 새 약관이 그은 3대 금지선: Magpie 브리지 403 차단 원인과 무통신 Keychain 전환기 AgySwitch 실측"
description: "Magpie 등 역방향 프록시 연결로 HTTP 403 계정 정지를 겪으셨나요? Google Antigravity 최신 약관의 허용·금지 조항을 원문 대조하고, 네트워크 요청 제로의 Swift 기반 macOS 키체인 전환 도구 AgySwitch v0.2.6을 심층 검증합니다."
pubDate: 2026-12-01
author: "FreeAI Dog 편집부"
category: "실전 심화"
tags: ["Antigravity", "Claude Code", "ACP", "Keychain", "AgySwitch", "차단 방지", "macOS", "워크플로"]
featured: true
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/antigravity-terms-acp-headless-agyswitch-keychain-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


# Antigravity 새 약관이 그은 3대 금지선: Magpie 브리지 403 차단 원인과 무통신 Keychain 전환기 AgySwitch 실측

어제 점심 식사를 마치고 자리에 돌아온 직후였다.

터미널 창에 붉은 에러가 뜨면서 진행 중이던 긴 세션이 한가운데서 끊겼다.

```text
unexpected status 403 Forbidden: Forbidden: Antigravity [local agy CLI]:
"type":"permission_error","message":"agy bridge: Google has disabled this account's access to Antigravity for violating the Terms of Service"
```

단순한 429 속도 제한이 아니었다.

`403 permission_error`. Antigravity 서비스 접근 권한 자체가 즉각 정지되었다.

어제 V2EX `#1260911` 스레드에서도 똑같은 사고가 보고됐다. Claude Code에 Magpie 브리지를 물려 질문을 단 하나 던졌는데, 점심 뒤에 돌아오자마자 403 차단 메시지가 떴다는 내용이다.

코딩 세션이 끊긴 것보다 개발자들을 더 공포에 떨게 한 소문이 있었다. Antigravity 권한이 정지될 때 같은 계정의 Gmail과 Google Drive까지 연쇄 정지되는 것 아니냐는 우려였다.

어제 오후 나는 몇 달 치 중요 메일을 전부 로컬로 백업할 뻔했다.

그리고 오늘 정오, Google이 `antigravity.google/terms` 공식 약관을 개정 발표했다. 세 가지 금지 행위와 네 가지 허용 경로가 조문으로 못 박히면서, 왜 프록시 래퍼가 즉사하고 순정 클라이언트 사용은 안전한지 명확히 갈렸다.

---

## 1. 개정 약관 원문 대조: 3대 금지선과 4가지 허용 경로

오늘 점심 공식 약관 페이지를 열어 개정 문구를 한 글자씩 대조해 보았다. 명시적으로 Prohibited로 규정된 행위는 딱 세 가지다:

```text
Prohibited Actions [antigravity.google/terms]:
a. using credentials [such as OAuth tokens] outside the official Antigravity runtime
b. modifying or bypassing the runtime, or repurposing the harness as a raw model proxy
c. sharing, pooling, or reselling individual entitlements across multiple users
```

첫째, **OAuth 자격 증명 추출 및 외부 호출**. 토큰을 빼내어 서드파티 중계 서버나 외부 도구에서 직접 요청을 보내는 행위는 즉시 약관 위반이다.

둘째, **런타임 변조 및 단순 모델 프록시 개조**. 공식 하네스를 우회하거나 변조해 외부 에이전트 루프용 범용 `/v1/chat/completions` 모델 API처럼 쓰는 방식도 금지되었다.

셋째, **할당량 풀링 공유 및 재판매**. 개인용 구독 자격을 여러 명이 공동 사용하거나 재판매하면 차단된다.

그렇다면 커뮤니티가 가장 두려워했던 Google 본 계정 연좌 정지는 어떻게 정리됐을까? 제재 조항에 분명한 문장이 명시됐다:

```text
Violations may result in suspension of your Antigravity access with an appeal path for re-enablement.
This will have no impact on your broader Google account.
```

약관 위반 시 Antigravity 접근만 정지되며 이의 신청 경로가 제공된다. Gmail이나 Drive 등 본체 Google 계정 서비스에는 영향이 없다고 선을 그었다.

금지선 바로 아래에는 개발자들이 합법적으로 활용할 수 있는 허용 화이트리스트가 이어진다:

```text
Permitted Usage [antigravity.google/terms]:
running the unmodified Antigravity harness through its supported interfaces --
wrapping with a third-party UI via ACP, calling as a tool or subagent, headless CLI, or official extensions.
```

허용되는 연동 방식은 네 가지다. 가장 실용적인 구성은 변조 없는 순정 `agy`를 하단에 두고 ACP 프로토콜을 통해 T3 Code나 paseo 같은 서드파티 UI를 씌우는 방식이다. 다른 오케스트레이터에서 공식 지원 인터페이스를 통해 `agy`를 서브 에이전트로 호출하는 구조도 허용된다. Mac mini에 SSH로 접속해 `agy` CLI를 헤드리스 모드로 실행하는 것 역시 명시적으로 허가되었다. 커스텀 에이전트, MCP 서버, Skills, Rules, Hooks 등 공식 확장 기능 또한 모두 안전 영역에 속한다.

Magpie 같은 브리지가 403 차단을 맞고 순정 `agy acp`가 무사했던 이유가 바로 여기에 있다. 핵심 기준은 순정 공식 런타임 바깥으로 인증 토큰을 빼냈는지 여부다.

---

## 2. OAuth 프록시 없이 여러 Pro 계정을 안전하게 순환하는 법

규정 경계가 정리되자 실무에서 체감되는 불편함이 다시 부각됐다.

고강도 개발을 진행하면 Google AI Pro 단일 계정의 5시간 또는 주간 할당량은 금세 소진된다. 그렇다고 Ultra 플랜을 결제하기에는 비용 부담이 커서, 할인 기간에 Pro 계정을 2~3개 마련해 번갈아 쓰는 개발자가 많다.

문제는 한도에 걸릴 때마다 `/logout`을 치고 브라우저 OAuth 인증을 다시 밟는 작업이 너무 번거롭다는 점이다. 로컬 OAuth 프록시 중계가 금지된 이상, 안전하게 계정을 전환할 다른 방법은 없을까?

오늘 V2EX `#1261215` 댓글에서 macOS 전용 메뉴 바 유틸리티 `AgySwitch`가 화제에 올랐다.

흥미로운 대목은 개발자가 며칠 전 앱 내부에 있던 잔여 할당량 조회 네트워크 기능을 전부 잘라냈다는 사실이다. 내부 엔드포인트 호출이 약관 리스크가 될 수 있다는 소식을 듣자마자 통신 코드를 전면 삭제했다고 한다. 현재 `v0.2.6`은 약 2.5MB 크기의 순수 Swift 및 SwiftUI 앱으로, 외부 의존성과 아웃바운드 네트워크 요청이 아예 제로다.

<img src="https://img.freeaidog.com/images/blog/agyswitch-menu-overview.webp" alt="AgySwitch macOS 메뉴 막대 계정 전환 및 3종 클라이언트 리로드 화면" />

시스템 키체인을 다루는 도구를 검증 없이 설치할 수는 없다. 저장소 코드를 내려받아 세 가지 핵심 경계를 먼저 감사했다.

### 1. 디스크 평문 저장 없는 무손실 Keychain 스냅샷

macOS용 `agy`는 로그인 키체인의 `gemini / antigravity` 항목에 `go-keyring-base64:` 접두사가 붙은 자격 증명을 저장한다.

AgySwitch는 토큰 평문을 디스크 JSON 파일로 떨어뜨리지 않는다. 보조 계정의 전체 암호화 스냅샷은 macOS 로그인 키체인 내 전용 네임스페이스에 격리 저장된다. 로컬 디렉터리의 `registry.json`에는 별칭, 표시용 이메일, 쿨다운 타임스탬프만 기록하며 폴더 권한 `0700`, 파일 권한 `0600`, `flock` 배타적 잠금으로 보호한다.

계정 전환 시 키체인에 값을 되쓸 때도 셸 인자가 아니라 `/usr/bin/security -i`의 표준 입력 파이프를 거친다. 명령행 인자로 넘기면 `ps aux` 조회에 그대로 노출되지만, stdin 파이프 방식은 프로세스 인자 감시를 피할 수 있다.

또한 전환 직전에 `agy`가 백그라운드에서 조용히 갱신했을 수 있는 현재 계정의 최신 토큰을 스냅샷에 역동기화한다. 이 과정이 빠지면 며칠 뒤 이전 계정으로 돌아왔을 때 Refresh Token이 만료되어 재로그인해야 한다.

### 2. 기존 프로세스의 역덮어쓰기 경합과 Electron 환경변수 오염

예전에 나도 수동으로 키체인을 바꿔치기했다가 황당한 버그를 겪었다. 터미널에는 분명 B 계정 전환 완료로 떴는데, 30분 뒤 확인해 보니 여전히 A 계정 할당량이 깎이고 있었다.

범인은 프로세스 메모리 캐시였다.

`Antigravity.app` 데스크톱 앱, T3 Code가 띄운 `agy acp` 백엔드, 기존 터미널 `agy` 프로세스는 모두 시작 시점에만 키체인을 읽는다. 구형 프로세스를 정리하지 않고 키체인만 덮어쓰면, 기존 프로세스가 종료되면서 메모리에 들고 있던 옛날 토큰을 키체인에 다시 덮어써 버린다.

터미널 부모 프로세스에서 GUI 앱을 재실행할 때는 오염된 Electron 및 Node 환경변수가 상속되어 앱이 실행 즉시 충돌하는 문제도 잦다.

AgySwitch는 리로드 흐름에서 이 문제를 꼼꼼히 막아냈다. 상속된 Electron·Node 환경변수를 제거한 뒤 `Antigravity.app`을 재시작하고, 사용 중인 T3 Code 창을 닫지 않은 채 `agy acp` 백엔드만 핫 리스타트한다. 구형 CLI 프로세스 정리 후에는 키체인을 바이트 단위로 재검증해 옛 프로세스의 역덮어쓰기를 현장에서 차단한다.

### 3. 로컬 로그 감시 중 겪은 "스레드 번호 429" 오탐

하단의 '할당량 소진 시 자동 전환' 토글은 네트워크 패킷을 쏘지 않는다. `~/.gemini/antigravity-cli/log/` 경로의 `cli-*.log`와 `acp-server-*.log`만 읽기 전용으로 추적한다.

커밋 기록을 살펴보니 재미있는 실제 버그 사례가 보였다. glog 포맷 로그에서 스레드 ID가 우연히 `429`로 찍히는 경우가 있는데, 초기 정규식은 `429` 문자열만 보고 API 한도 초과로 오판해 작업 도중 계정을 바꿔 버렸다고 한다. 이후 glog 스레드 번호·일반 설정 필터와 30초 디바운스, 전환 직후 구형 로그 스트림 추적 해제 로직이 추가되면서 연쇄 오작동이 잡혔다.

---

## 3. 소스 감사부터 시작하는 macOS 실전 설치

Apple Silicon 기반 macOS 14.0 이상을 쓴다면 배포 바이너리를 바로 실행하기보다 먼저 소스를 감사하고 로컬 빌드하는 편이 안전하다.

### 소스 보안 감사 및 로컬 컴파일

Xcode 또는 Swift 5.9 이상이 설치된 환경에서 진행한다:

```bash
git clone https://github.com/wanghao-SunSky/AgySwitch.git
cd AgySwitch

# 네트워크 호출 코드 및 서드파티 패키지 유무 확인
grep -rnE "URLSession|NWConnection|URLRequest|Socket" Sources/
cat Package.swift

# 단위 테스트 실행 후 Applications 폴더로 직접 빌드 설치
swift test
./scripts/build_app.sh --install
open -a /Applications/AgySwitch.app
```

위 `grep`을 실행하면 `Sources/` 내부에서 어떠한 `URLSession`이나 소켓 호출도 나오지 않는다. `Package.swift`에도 외부 의존성이 비어 있다. 로컬 컴파일한 앱은 브라우저 격리 속성이 붙지 않아 Gatekeeper 경고 없이 바로 실행된다.

컴파일 도구를 깔기 번거롭다면 `SHA256SUMS.txt` 해시 검증이 포함된 공식 설치 스크립트를 사용할 수 있다:

```bash
curl -fsSL https://raw.githubusercontent.com/wanghao-SunSky/AgySwitch/main/scripts/install.sh | bash
```

Releases 페이지에서 DMG를 직접 내려받아 수동 설치했다가 손상 경고가 뜬다면 격리 속성을 한 번 해제하면 된다:

```bash
xattr -cr /Applications/AgySwitch.app
```

실행하면 상단 메뉴 막대에 `⇄` 아이콘이 나타난다. 우측 상단 `+` 버튼을 누르면 현재 계정을 백업한 뒤 공식 `agy` 브라우저 OAuth 로그인 창이 열리며, 로그인을 마치고 저장 버튼을 누르면 등록이 끝난다. 코딩 중 할당량이 바닥나면 `⌘↩` 단축키로 즉시 대기 중인 다음 계정으로 전환된다.

---

## 4. 여전히 남아 있는 4가지 현실적 한계선

약관 기준이 선명해지고 로컬 전환 도구가 깔끔하다고 해서 모든 리스크가 사라지는 것은 아니다. 검증을 마친 뒤 짚어야 할 한계는 네 가지다.

첫째, Apple Silicon Mac 전용이라는 점이 가장 먼저 걸린다. `/usr/bin/security` 파이프와 SwiftUI 메뉴 막대에 의존하므로 macOS 14.0 이상 `arm64` 환경만 지원한다. 구형 Intel Mac, Windows, Linux에서는 실행할 수 없으므로 해당 OS에서는 단일 계정 컨텍스트 분리나 타 모델 병행 운용이 현실적이다.

둘째, 자동 전환 기능은 `agy` 로그 출력 형식에 종속된다. 추후 공식 CLI 업데이트로 `QUOTA_EXHAUSTED` 문구나 로그 경로가 바뀌면 자동 감지는 멈추며 수동 `⌘↩` 전환으로 돌아가야 한다.

셋째, 동일 IP 환경에서 몇 개까지 계정을 돌려야 안전한지는 아무도 장담하지 못한다. 약관은 순정 `agy`와 ACP를 허용하는 한편 계정 풀링을 금지하고 있으며, 그 사이의 구체적 판정 기준은 비공개 리스크 알고리즘 영역이다. V2EX `#1261201`에서는 본인 명의 Pro 계정 2~3개를 일반 작업 속도로 번갈아 쓰는 수준은 비교적 무난하다는 경험담이 많았지만, 동일 IP에서 출처 불명의 계정 열댓 개를 동시에 돌리면 개인 전환이 아니라 상업적 풀링으로 간주될 소지가 크다. 전환 빈도는 보수적으로 유지해야 한다.

가장 중요한 마지막 원칙은, 이미 프록시 우회로 403 정지를 당한 계정은 이의 신청으로 풀린 뒤 절대로 다시 프록시 도구에 물리지 않는 것이다. `#1260911` 후기에서도 재차 위반으로 걸린 계정은 복구가 거의 불가능하다고 경고한다.

도구는 단지 매일 `/logout`을 치는 수고를 덜어줄 뿐이다. 아직 OAuth 토큰을 가로채는 외부 브리지 프록시를 쓰고 있다면 오늘 당장 걷어내고 약관이 정식 허용한 `agy acp`나 헤드리스 실행 경로로 복귀하는 편이 안전하다.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/antigravity-terms-acp-headless-agyswitch-keychain-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

