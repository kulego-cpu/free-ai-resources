---
title: '코딩 에이전트 여섯 개를 터미널 하나로: Corral 순수 Rust 세션 관리자 실측과 함정'
description: '개발자 x0c 가 Corral 을 순수 Rust 로 다시 써서 Claude Code, Codex, OpenCode, Cursor, Pi, Antigravity 의 TUI 를 한 터미널에 넣고 tmux 로 살려둔다. 단일 바이너리, 콜드 스타트 8.9 ms, 유휴 0% CPU. 이름 충돌, A2A 전달, 벤치 기준, 적용 범위를 README 와 V2EX 원글로 대조했다.'
pubDate: 2026-12-08
category: 'guide'
tags:
  - '터미널'
  - '코딩에이전트'
  - 'Rust'
  - '세션관리'
  - 'tmux'
author: '小可'
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/corral-rust-terminal-multi-agent-session-manager-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


Claude Code, Codex, Antigravity, 가끔 OpenCode. 코딩 에이전트 구독을 여러 개동시에 돌린다. 힘든 건 실력이 아니다. 터미널 탭이 한 줄로 늘어서 누가 답을 기다리는지, 누가 끝났는지, 누가 멈췄는지, 둘러봐도 가려지지 않는다. 지난 주 V2EX 에서 x0c 가 올린 Corral 을 봤다. 순수 Rust 터미널 세션 관리자, 딱 이걸 위한 도구다. 별 6 개. 터미널 도구 하나에 걸 가치가 있을까? 일단 넣었다.

먼저 확인 기준을 밝힌다. 아래 설치와 명령과 수치는 GitHub README 와 V2EX 원글에 하나씩 대조했다. 그 8.9 ms 와 0% 유휴 CPU 는 저자가 `corral-tui-rs --bench` 로 잰 값이다. 자기 기계의 실측으로 받아들이려는 건가? 나는 보증 못 한다.

<img src="https://img.freeaidog.com/images/blog/corral-split-panes.webp" alt="같은 저장소의 여러 에이전트 세션을 나란히 띄운 Corral 화면" />

---

## 1. 이름 겹침에 처음부터 걸렸다

첫 번째 함정이 음흉하다. Homebrew 핵심 저장소에 이미 같은 이름의 corral 이 있다. Pony 언어의 무관한 도구다. 반사적으로 `brew install corral` 을 치면 그쪽이 깔린다. 코딩 에이전트랑은 접점이 없다.

tap 이름을 끝까지 쓴다:

```bash
brew install x0c/tap/corral
corral
```

README 가 여기를 굵게 강조한다. 밟는 사람이 있다는 뜻이다. Windows 는 네이티브 ConPTY. PowerShell 에서 `irm ... | iex` 한 줄. WSL 불필요. 밑에서 psmux 가 tmux 를 대신한다.

그 위에 단단한 하한이 있다. tmux 3.2 이상. 아래면 시작을 거부한다. 세션 주입에 `new-session -e` 가 필요한데, 그게 3.2 부터다. 내 tmux 는 3.1 에 묶여 있었다. 첫 실행엔 창도 안 뜨고 아무 일도 없었다. 한동안 도구를 의심하다 겨우 버전 탓을 알았다. 세션 관리자가 tmux 버전 번호에서 죽을 줄 누가 상상이나?

---

## 2. 모델은 하나도 안 깔고, 남의 TUI 를 격자에 담을 뿐

꺼내서 바로 돈다고? 아니다. Corral 자체는 모델을 연결하지 않는다. 대신 과금하지 않는다. 클라우드 격리함도 없다. 하는 일. Claude Code, Codex, OpenCode, Cursor, Pi, Antigravity 의 CLI 진짜 터미널을, tmux 유지 패널에 담는 것.

그래서 조수를 하나 이상 먼저 깔고 로그인해야 한다. 자동 승인이 되는 CLI 에겐 자동 승인 플래그를 채운다. 백그라운드 작업이 확인 대기에서 굳지 않게.

값어치는 연결이 끊겨도 안 죽는 데 있다. 터미널을 닫고 SSH 가 끊겨도, 밑의 에이전트 과정은 원격에서 계속 돈다. Corral 을 다시 열면 그 세션은 백그라운드 실행 중으로 뜬다. Enter 는 재접속. 서로 뺏는 다른 과정은 띄우지 않는다.

---

## 3. 어지러운 세션 더미를 찾는 세 가지

수백 개 세션을 어떻게 찾나? 셋이면 충분하다. Focus 를 넣으면 답 기다림과 도는 것만 남는다. `/` 에 치는 사이 프로젝트명과 제목을 거른다. `Ctrl+F` 는 모든 세션 본문을 전문 검색. 색인은 Rust 안에 타고, 밀리초에 나온다. 게다가 실시간 패널을 건드리지 않는다.

전에 중얼거린 한 마디로 세션을 주우려고 탭을 넘나? 그건 옛 수법. 긴 실행에서 제일 쓰는 건 Your prompts. 지금 에이전트 위에 떠 있고, 누르면 예전 질문으로 점프, Back to latest 로 돌아온다. `Ctrl+T` 는 세션 동작. 내보내기, 복제, 재시작이 늘어서 있다. 문맥과 작업 폴더째 다른 조수에게 깔끔히 넘긴다. Claude halfway 를 Codex 에게 검토시키려면 이 길. 같은 저장소에서 2 에서 4 고르고 Space, Enter. 실시간 분할이 된다.

<img src="https://img.freeaidog.com/images/blog/corral-a2a.webp" alt="corral peers 와 send --ask 와 a2a ledger 를 보여주는 CLI 화면" />

---

## 4. A2A, 에이전트끼리 서로 묻게 하기

이 부분은 새로, 취향이 제일 갈린다. `corral peers` 는 같은 저장소의 형제 세션을 뽑고, `corral send <id> "질문" --ask` 는 다른 에이전트에 폴링 아닌 질문을 던진다. 답하면 자동으로 알리고, 출처 표도 붙는다.

에이전트 사이 전달은 처음엔 거부적이었다. 서로 프롬프트를 밀어넣어 무한 루프가 두렵다. 저자는 안전막을 달았다. 사슬 깊이 4 홉 제한. 언제든 `corral a2a pause` 로 얼린다. `corral a2a ledger` 로 감사. `corral quotas` 는 한도만 훑는다. 다 갖춘 듯 들린다. 다만 에이전트가 오가며 태우는 token 의 끝은 누가 책임지나? 여기엔 감이 없다.

---

## 5. 그 성능 수치는 재현 못 한다

README 에 bench 표가 있다. 1,009 세션 콜드 스타트 8.9 ms. 작은 작업 폴더는 3.2 ms 안팎. 200 프레임 렌더, 중간값 0.09 ms, p95 0.10 ms. 유휴 0% CPU. 크기도 스트림도 화면이 깜빡지 않는다. 숫자를 다 늘어놨다.

8.9 ms 는 깔끔하게 들린다. 하지만 그건 저자의 기계. 손에 있는 한 대를 대표할 이유는? 나는 그 bench 를 안 돌렸다. 말할 수 있는 건, 오래된 M1 Air 에서 세션 전환도 분할도 가볍다. Electron 껍질이 RAM 을 잡아먹는 느낌이 없다. 그거뿐. 소수 둘째 자리 값은 저쪽 기준. 기계를 바꿔선 복제를 기대하지 마라.

---

## 6. 보안과 개인정보는 네 몫

기본은 지역 우선. 세션 열람도 전문 검색도 주간 활동 카드도, 기기 내이력 만 읽는다. 올리는 건 없다. 선택적 제목 생성은 설정한 게이트웨이든 로그인된 조수를 두드린다. 그건 한도를 깎는다. 원격 페어링은 종단 간 암호화. 중계 corral-relay 는 직접 세워야 한다.

둘은 갈라서 봐야 한다. 자동 승인 플래그를 채워 백그라운드를 돌리는 것. 에이전트가 제 재량으로 파일을 바꾸는 폭을 넓힌다. 무인에서 작업 영역을 건드리게 한다, 가능하나? `~/.claude`, `~/.codex` 같은 지역이력 을 읽는다. 조수를 누가 더 앉혔냐, 그만큼 더 읽는다. README 와 PRIVACY 에 적혀 있다.

---

## 여섯 에이전트를 터미널 하나에 가둘까

터미널에 절고, 코딩 CLI 를 몇 개 동시에 돌리고, 데스크톱 껍질이 RAM 을 먹는 게 싫다. 그럼 이 단일 Rust 바이너리는 쓸 만하다. 1,013 커밋. 저자는 다듬고 있다. 그냥 올려둔 화석이 아니다.

IDE 그림당파라면, 조수를 하나만 고집한다면, 남는 게 적다. 별 6 개 개인 프로젝트. 커뮤니티에서 함께 구멍을 밟을 이가 거의 없다. 진짜 bug 가 떨어지면 누구를 묻나? 나는 지금 Claude 와 Codex 두 줄을 이걸로 돌린다. Antigravity 는 때로 계주에 얼굴을 내민다. 무거운 일은 여전히 IDE 에서 한다. 탭을 한 줄로 벌리는 어지럼은 고쳤다. 그림 편집기 의존은 내 문제지 도구가 아니다.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/corral-rust-terminal-multi-agent-session-manager-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

