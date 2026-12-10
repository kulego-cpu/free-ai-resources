---
title: gemini-use 아키텍처 해부：사흘에 아홉 판을 뽑아 Gemini App 에 현지 의수를 끼운 1 star 런타임
description: gemini-use 를 README, DESIGN. md, 아홉 개 release, 소스 트리와 맞대어 갈랐다. 한도는 건드리지 않는다. 한도를 쥔 Gemini App 에 크로스플랫폼 MCP 런타임을 물리는 쪽이다. 도구는 15 에서 25 로 자랐고, v0.1.0 검토가 자백한 심링크 탈출과 저장소발 RCE 를 하나씩 어떻게 용접해 막았으며, 내장 OAuth 짝짓기에서 issue 세 번과 다섯 번이 무엇을 드러냈고, 이게 도대체 누구한테 맞는지까지 담았다.
pubDate: 2026-12-10
author: FreeAI Hub 운영팀
category: 架构剖析
tags:
  - MCP
  - Gemini
  - Agent Architecture
  - OAuth
  - Source Teardown
  - Architecture Notes
featured: false
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/gemini-use-local-mcp-gemini-app-prosthetic-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


사흘 동안 별 하나짜리 저장소를 눈여겨봤다. gemini-use.

V2EX, 오늘 아침 11:13, 저자 realwxg 가 올렸다. 첫눈에 알겠다 싶었다. 또 대형 업체 한도를 역프록시로 빼내 다른 클라이언트에 먹이는 류겠거니. 이건 지긋지긋할 정도 봤다. 가벼우면 계정 정지, 무거우면 회색지대.

README, DESIGN. md, 아홉 개 release, 소스 트리 끝까지 읽고 나서 방향이 정반대임을 알았다.

한도는 건드리지 않는다. package. json 에 저자가 아주 딱 부러지게 적었다. The local prosthetic body for Gemini App. App 에 현지 의수를 하나 끼워준다. 한도는 그대로 App 손에 있다. gemini-use 가 하는 일은, 그 손이 현지 파일과 터미널과 git 을 마침내 만지게 만드는 것이다.

<img src="https://img. freeaidog. com/images/blog/gemini-use-architecture. webp" alt="gemini-use 런타임 3단 분리 위상과 PathGuard 경계" />

## 하나, 말할 값어치는 릴리스 속도다

저장소 개설 12-07, 오늘 12-10 에 이미 v0.7.3 에 닿았다. 사흘에 아홉 개 release, 열다섯 번 commit.

번지르르한 README 만 걸고 석 달을 꿈쩹 않는 묻힌 자리는 수없이 지나쳤다. 여긴 아니다.

도구 수가 곧 페이스다. v0.4.0 은 15 개. v0.6.0 에서 21 개. v0.7.0 에서 한 번에 25 개. 각 release changelog 에 무슨 도구를 더하고, 어떤 구멍을 메우고, 테스트 몇 개를 쌓았는지 또렷하다. 저자는 자기 일로 진짜 굴리고 그 김에 오픈소스로 열었다.

DESIGN. md 가 본기로 만든 이유다. 저자 손으로 쓴 P0 에서 P2 규격이다. 거기에 v0.1.0 검토가 잡은 일곱 문제를 감추지 않고 늘어놓는다. 엔진 하드코딩, 경로 심링크 탈출, 한도 없는 메모리 이어붙이기, 고아 프로세스 트리 잔류, fs_edit 정규식의 달러 기호 파손, git stash create 가 미추적을 빼먹는 것, 그리고 저장소 쪽 설정의 RCE.

제 첫 판의 구멍을 한 줄씩 설계 문서에 박아둔다. 그 태도 자체로 갈아볼 값어치가 있다.

## 둘, PathGuard：화이트리스트는 용접, 탈출문은 하나뿐

src/security/path-guard. ts, 148 줄.

시작할 때 화이트리스트 모든 루트에 fs. realpathSync 를 돌려 정규화한다. 기존 파일은 실경로를 곧받고, 신규는 위로 거슬러 가장 가까운 존재하는 상위에서 검증한다. 심링크로 밖 뛰려는 건가？103 줄에서 SYMLINK_ESCAPE 를 던진다.

POSIX 루트 슬래시, Windows 드라이브 최상단, APFS 와 NTFS 의 대소문자 비구분. 하나하나 따로 처리했다. startsWith 하나 붙여넘긴 울타리가 아니다.

유일한 뒷문이 allowAllPaths. 생성자에서 처음부터 false, 49 줄에 박혀 있다. 손으로 안 열면, 읽고 쓰기 매번 화이트리스트에 용접된 채다.

저장소발 RCE 를 막은 손이 더 빼어나다. 출처 모를 저장소를 열어도, 그 동봉 `. gemini-use. yaml` 은 무해한 세 키만 덮어쓴다. defaultProvider, defaultIsolation, maxOutputChars.

allowedRoots, allowAllPaths, security, providers, mcpServers, stateDir. 권한을 올리거나 명령을 밀어넣을 법한 항목은 모조리 무시하고, stderr 에 경고 한 줄 남긴다.

왜 이걸 하나 집어 말하나. 악의 저장소가 제 설정으로 제 권한을 올릴 수 없다는 뜻이니까. 목줄은 늘 네 전역 설정 손에 있다.

## 셋, Git 안전망：직감에 반하는 세 가지 세부

git_checkpoint 는 stash 를 타지 않는다.

임시 GIT_INDEX_FILE 을 만들고 read-tree HEAD, add -A, write-tree, commit-tree 를 순서대로 돈다. 추적·미추적 한데 묶어 refs/gemini-use/checkpoints/ 아래 ref 하나에 담는다. 끝까지 네 stash 스택은 안 건든다.

git_rollback 은 더 절제됐다. git clean -fd 만, 하필 -x 는 안 붙인다.

이 -x 가 말할 만하다. 왜？ . env 한 줄 날리는 건, 코딩하는 사람에겐 변경 한 번보다 더 아프다. 이 안 붙이기는 진짜로 데여본 사람만이 가감한다.

git_diff 는 매개변수 주입을 막는다. v0.7.1 에서 일부러 고쳤다. base ref 가 대시로 시작하면 INVALID_INPUT 으로 튕긴다. 함께 --no-ext-diff 와 --no-textconv 를 강제해 git_inspect 와 맞춘다. 이건 release 의 Security Fix 에 실렸다.

shell 도 같은 솜씨다. macOS 와 Linux 는 zsh, bash, sh 를 차례로 찾아, EXIT trap 으로 현재 경로를 0600 임시파일에 적어 cwd 를 기억한다. 시간 넘기면？process. kill 에 음수 pgid 를 때려 자식 통째로 쓸어담는다.

Windows 는 pwsh 나 powershell 을 고른다. taskkill 에 /T /F 를 붙여 트리째 거두고, 거기에 windowsHide 로 깜빡 검정창까지 끈다. 고아 프로세스 구멍이 이렇게 메워졌다.

한도 없는 메모리는 로그 버퍼에 떨어진다. 램엔 머리 20% 와 꼬리 80% 만 남기고, 전체 이벤트 흐름은 jsonl 로 내린다. 재기동 때 좀비 프로세스를 대조하고, Unix 계열은 ps, Windows 는 tasklist. 작업 상태는 Node 내장 node:sqlite 에 실으니 C++ 빌드가 제로다. 대가로 Node 는 22.13.0 이상이다.

## 넷, 내장 OAuth：커뮤니티 issue 가 오히려 README 를 앞선다

v0.7.0 은 내장 OAuth 2.0 을 한 벌 통째로 실었다. 원격 HTTPS 를 Windows 데스크톱에 붙이려고.

README 그대로 규격명을 읽어보면, 장난이 아님이 곧 알린다. RFC 9728 oauth-protected-resource. RFC 8414 authorization-server./oauth/register 는 DCR./oauth/authorize 는 PKCE S256 강제, RFC 8707 resource 덧붙이고, CSRF 도 얹는다. token 과 revoke 도 빠짐없다.

짝짓기 창은 기본 잠긴다. 붙으려면 터미널에서 5분 잠깐 창을 손으로 열어야 한다. 여덟 자리 일회용 passcode 를 대조, Crockford Base32 부호. 들여다보면 잠그고, 승인 즉시 스스로 닫는다. Token 은 oauth. db 에 해시만, 평문은 땅에 안 남긴다.

진짜로 납득시킨 건, 커뮤니티가 올린 세 issue 다.

issue 세 번, @huaiyanchen 보고. Windows 데스크톱 1.24.1 의 OAuth 짝짓기가 어찌 해도 안 통한다.

저자의 v0.7.2 손질이 일품이다. 정확한 콜백 셋을 열어줬다. oauth-redirect, oauth-redirect-sandbox, oauth-redirect-test, 모두 googleusercontent 아래. 다만 비어있지 않은 /r/ 와 /a/ 경로에 엄격히 묶는다.

범위야기 *. googleusercontent. com 는？ 여전히 거부. userinfo 나 fragment 를 담은 URL 도 거른다. 김에 한 클라이언트의 redirect_uris 상한을 5 에서 10 으로 올렸다.

내 판단：저자는 대충 범위야기 하나 터는 짓을 안 했다. 데스크톱을 붙이는 것과, 콜백에 길바닥 내주지 않는 것. 그 사이에서 빈틈없는 경계를 깎아냈다.

issue 다섯 번은 더 결이 곱다. OAuth 클라이언트는 confidential 과 public 으로 갈린다. v0.7.3 은 둘에 판연히 다른 갱신 정책을 준다.

client_secret 을 가진 기밀 클라이언트, Gemini Desktop App 을 포함, refresh token 을 안정으로 두고, 갱신마다 돌리지 않게 됐다. 왜？ 분산 백엔드가 병렬 재시도할 때, 허위로 reuse_detected 토Connections를 끊어넘기는, 딱 그걸 다스린다.

public 의 PKCE 클라이언트는 반대로, 엄격한 단발 갱신을 지킨다. 재사용을 잡는 순간, 토큰 가문째 폐기. 더해 family_created_at 열로 갱신 가문을 90 일에 못박는다.

public 과 confidential 을 갈아 다루는 것. OAuth 교본 베껴서는 안 나온다. 두 클라이언트가 각각 어디서 새는지, 그가 끝까지 생각한 증거다.

## 다섯, 진짜 설정 부하：macOS 는 한 줄, Windows 는 한 벌

macOS 가 제일 가볍다. App 은 현지 MCP 에 바로 붙고, --bridge 가 권장. 현지 /health 를 더듬고, 없으면 상주 daemon 을 띄우고, 여러 세션이 돌려쓴다.

```json
{
  "mcpServers": {
    "gemini-use": {
      "command": "/usr/local/bin/node",
      "args": ["/path/to/gemini-use/dist/index.js", "--bridge"],
      "env": {
        "GEMINI_USE_DAEMON_URL": "http://localhost:3847/mcp"
      }
    }
  }
}
```

빌드 세 걸음, README 그대로.

```bash
npm install
npm run build
npm test
```

못 피하는 고개가 있다. daemon 을 App 이 바로 띄우면, macOS Seatbelt 샌드박스를 물려받는다. 로그인 열쇠걸이에도, 시스템 TLS 신뢰저장소에도 못 닿는다. gh 나 SSH 를 돌리면 x509: OSStatus -26276, 아니면 순순한 HTTP 401 이 온다.

저자의 회피는, 제 터미널에서 먼저 npm run daemon 을 띄우고, --bridge 를 거기에 태우는 것. 첫 접속, 난 여기 막힌다 건다.

Windows 가 본진이다. 데스크톱 1.24.1 은 원격 HTTPS MCP 와 OAuth 만 받고, 현지 stdio 문은 아직 안 열렸다. 쓰려면 Tailscale Funnel 을 끌어내 상주 HTTPS 이름을 따야 한다.

```text
node ./dist/index.js remote init
node ./dist/index.js oauth pair
node ./dist/index.js oauth status
node ./dist/index.js oauth revoke-all
```

remote init 한 커맨드 뒤에서 네 가지 한다. tailscale funnel --bg 3847 띄워 고정 이름 얻고, 해시만 두는 oauth. db 초기화하고 icacls 로 NTFS 권한 조이고, 로그인 조용히 자동시작하는 GeminiUseDaemon 계획 작업 걸고, 443 막히면 8443 으로 물러난다.

운영 쪽은 oauth 와 service 두 짝이 다 있다. revoke-all 은 오프라인에서도 모든 원격을 한 번에 튕긴다.

이게 값어치 있나. 난 계산했다. 논 구독 하나를 위해, 터널 한 벌과 OAuth 와 자동시작을 먼저 세운다. 저자가 Windows 을 이만큼 길게 늘어놓는 건, 그가 떠들썩한 걸 좋아서 아니다. 공식 데스크톱이 이 하나만 남겼기 때문이다.

## 여섯, 누구한테 맞나, 그리고 반드시 외울 커맨드 하나

먼저, 이 판단의 자료가 어디까지인가. 맞대본 건 저자의 README, DESIGN. md, package. json, 아홉 release changelog, 거기에 issue 세 번부터 다섯 번까지 본문.

release notes 는 통째로 테스트 통과 수와 고친 항목이다. v0.7.1 은 테스트가 70 에서 79 로, 라고 적는다. v0.4.0 은 13 suite, 32 사례.

처리량이나 지연의 압력 기준은？ 하나도 안 붙였다. 이 부분, 지금 정말 수가 없다. 이 글 검수표로 쓰지 마라.

커뮤니티도 아직 거의 아무도 안 붙였다.1 star, 1 fork, issue 칸은 다섯까지. 혼자 사흘 아홉 판을 뽑고, 열기는 아직 첫날.

누구한테 맞나. Gemini 한도 정말 남고, App 을 한마디 묻는 데서 현지 작업대로 바꾸고 싶은 사람. App 에 agy, Claude Code, Codex, Kimi, Aider, t3code 를 직접 돌리고 싶은 사람. App 에 의수를 끼우는 것. 이게 진짜 자리다.

누가 일찍 접어야 하나. 한도를 역프록시로 빼내 Cursor 나 Cline 에 돌리려는 사람. 저자 본인이 댓글에서 그 길을 막았다. 한도는 App 을 안 나선다. 되는 건 gemini 에 MCP 를 밖으로 다는 것뿐.

마지막 한 마디 딱 소리나게. 이건 인터페이스 공짜로 빼먹는 편법 아니다. 한도는 넉넉한데 손이 없는 클라이언트의, 현지 의수다. 설계 밀도는, 진짜 아키텍처 해부에 값한다.

다만 진짜 공망에 붙일 거면, 손 대기 전 하나 확인해라. oauth revoke-all 자리, 외우고 있나. 사흘 자란 OAuth 짝짓기 화면, 기본 잠긴 창을 둘 배짱이 있다. 그럼 한 번에 뽑아 선을 끊는 문도, 반드시 남겨뒀을 것이다.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/gemini-use-local-mcp-gemini-app-prosthetic-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

