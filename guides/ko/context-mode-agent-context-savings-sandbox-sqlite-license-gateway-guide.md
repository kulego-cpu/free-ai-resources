---
title: "context-mode: 토큰 아끼기를 재현 가능한 공학으로 만들었다, 99.4%는 미끼고 안 숨긴 77.2%가 진짜 증거"
description: "context-mode 는 로컬 플러그인으로 코딩 에이전트의 도구 출력을 컨텍스트 창 밖으로 밀어내고, SQLite FTS5 에 넣어 필요할 건 건져온다. 700 줄 README 와 bench 정의·보안 장을 다 읽고, 저장소와 npm 을 curl 했다. 아끼는 건 사실이지만, 라이선스는 ELv2 소스공개로 OSI 오픈소스가 아니고, Gateway 는 따로 내는 구독 서비스다. 이 두 줄부터 가려야 한다."
author: "FreeAI Hub 운영팀"
category: "架构剖析"
pubDate: 2026-12-13
tags:
  - "context-mode"
  - "MCP"
  - "SQLite FTS5"
  - "coding agent"
  - "context window"
  - "ELv2"
featured: true
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/context-mode-agent-context-savings-sandbox-sqlite-license-gateway-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


<img src="https://img.freeaidog.com/images/blog/context-mode-architecture.webp" alt="context-mode 구조와 경계" />

코딩 에이전트가 큰 파일 하나 읽고, 명령 하나 돌리면, 수백 KB 출력이 그대로 컨텍스트 창에 쏟아진다. 이건 토큰으로 돈 내는 값이다. context-mode 는 이 걸음을 중간에서 잘라낸다. 도구는 그대로 돌되, 전부 출력은 네 기계의 SQLite 인덱스로 들어가고, 에이전트는 시킨 한 토막만 받는다.

별 38078. npm 112 만 다운로드. 만든 건 2026-02-23. 모두 README 가 스스로 밝힌 값. 저장소 페이지랑 npm registry 를 curl 했다. 최신 2.2.17, 마지막 publish 는 어제.별 수로 부풀린 게 아니다, 사람이 매일 쓴다. 그렇다고 매일 쓰인다고 눈 감고 넣어도 되나?

먼저 두 줄을 긋자. 이 글을 그냥 거저 쓰기 안내로 읽히기 싫다. 하나, 라이선스는 ELv2. README 가 스스로 source-available 라 부른다. 소스는 GitHub 에 펼쳐졌지만, OSI 표준 오픈소스는 아니다. 둘, 플러그인이 무료고 로컬인 건 한 얘기, 그 옆에 Context Mode Gateway 가 따로 있다. 계정도 구독도 별개인 hosted 서비스. 이 둘은 버무리지 마라, 아래서 갈라 말하겠다.

## 실제로 출력을 어떻게 잘라내나

프롬프트에 한 줄「큰 파일 덜 읽어요」하고 조르는 거라 생각하나? 너무 부드럽다. 하는 짓은 더 단단하다. PreToolUse hook 이 도구가 실제로 돌기 전에 호출을 잡아챈다. README 의 how it works 가 연쇄를 세세히 적었다.

깔 때 각 에이전트 자기 설치 명령이 MCP 서버와 hook, 몇 skill 을 그 설정 폴더에 넣는다. Claude Code 는 두 줄:

```sh
claude plugin marketplace add mksglu/context-mode
claude plugin install context-mode@context-mode
```

도구 호출마다 PreToolUse hook 이 정한 순서로 한 바퀴 훑는다. 유저 자기 deny list. WebFetch, curl, wget. 인라인 HTTP, build 명령. OUTPUT_CAP, 그 16384 바이트 넘는 통째 파일 Read. 그리고 cat, tail 처럼 한 파일 몽땅 뱉는 shell. 걸리면 hook 이 호출을 세우고, 대신 쓸 ctx 로 시작하는 호출을 짚어 돌려준다. 가령 ctx_execute.

잡힌 일은 MCP 서버가 로컬 sandbox 에서 돈다. 전부 출력은 SQLite FTS5 인덱스로. 에이전트는 뒤로 ctx_search 로 필요한 걸 건진다. 그런데 출력이 컨텍스트에 안 들어갔으면, 에이전트가 자기가 뭘 떨어뜨렸는지 어찌 아나. 압축 뒤 돌아오는 건 거대한 transcript 가 아니라 최대 2048 바이트 상태 블록. 통째로 아홉 도구. 실로 일하는 건 ctx_execute, ctx_batch, ctx_index, ctx_search, ctx_resume — 이 다섯은 매일 손댄다. 나머지 넷은 운영 쪽——ctx_stats, ctx_doctor, ctx_upgrade, ctx_purge, 그중 ctx_doctor 은 깐 뒤 한 번 돌면 된다.

돌리는 법은 이렇다. 보통대로 에이전트에게 큰 파일을 읽힌다. 읽다 절반 hook 에 밀려나 ctx_execute 로 바꾼다. 코드는 sandbox 에서 다 돌고, 찍혀 나온 그거만 컨텍스트에. 다 깐 뒤 `context-mode doctor` 가 항목마다 PASS 나 고칠 명령을 찍는다. 깠으면 정말 네트워크를 안 건드리나? 이 말은 셈을 쳐야 하고, 다음 마디에서 다룬다. 앞선 조건은 Node 24.15.0 이상. Windows 는 Git for Windows 도 얹어라——shell 도구가 Git Bash 를 타고, doctor 가 이를 짚는다.

## 값은 자가 보고, 그리고 볼썽사나운 건 안 숨겼다

이 프로젝트를 진짜로 세우는 데는, 모든 머리 숫자에 잣대를 못 박은 점이 있다.「99% 아꼈다」한마디 던지고 끝내지 않는다.

규칙이 적혀 있다. raw 출력 10KB 이상인 줄만 셈. 줄마다 5 번의 중앙값. ctx_bytes 를 raw_bytes 에 견줘 잰다. 1KB 는 1024 바이트. 해당 36 줄을 여섯 부류로 나눠, 중앙값으로 출력 바이트의 99.4% 를 컨텍스트 밖에 뒀다. bench 는 2.0.0-next.23, macOS arm64, 2026-11-01 에서 돌렸고, 스스로 다시 셈할 결과 파일 링크도 달았다.

여섯 부류 중 Sandbox 99.5%. Hook redirect 99.8%. Session total 98.8%. 하지만 한 부류가 눈에 걸린다——Retrieval, 그러니까 ctx_search 로 건져오기, 겨우 77.2%. 왜 이 약한 데를 굳이 올리나? 이유는 본인이 댄다. 검색 답은 맞춘 원문을 실어 와야 하니, 99% 까진 못 아낀다.

이 77.2% 가 다섯 98 점대보다 더 믿게 한다. 돌려본 사람은 안다.「모든 지표 99%」를 말하기 시작한 순간, 대개 물이 섞인다. 한 부류 약점을 표에 그대로 얹는 건, 공학 성실의 모양이다.

실제 터미널 사진도 있다. ctx_stats 는 82.5% kept out 을 낸다. 이는 전 기간 더하기 이번 세션의 잣대라,「≥10KB 줄 중앙값」의 99.4% 와 딴 얘기. 앞건 작은 출력도 다 넣는다. 이런 잣대 차를 네 평가에 그대로 옮겨 쓸 수 있나?

## 보안 장이 제일 일 잘한다, 다만 Gateway 는 딴 판

플러그인은 zero telemetry, 깔면 오프라인으로 돈다, 고 한다. 난 믿는다.「몇 번เน็ต으로 나가나」를 표로 짜고, 하나하나 소스 파일을 붙였으니. 네 종. agent 에게 ctx_index 로 URL 잡히울 때의 취득 한 번. doctor 돌릴 때 npm dist-tags 를 한 번 읽고, git ls-remote 를 받침에 쓴다. upgrade 때의 npm i -g, 또는 버그 신고 때의 gh issue create. 나머지 한 종은 네 자기 설치 명령.

더 매섭긴 D-PRIVACY-NET-1 지킴 시험. 소스의 HTTP client, socket, DNS 조회, git 통신, gh 와 npm spawn 을 싹 훑는다. 누가 통신점 하나 더 넣으면 시험이 그걸 잡아낸다. 저 표를 참으로 유지하려고. 고작 그거다. 그런데 몇 도구가 이만치 따진다?

그 URL 취득은 SSRF 막음도 한다. README 는 private 이랑 link-local 을 막고, 호스트명이 푼 각 주소를 먼저 검사하고, 검사한 주소에 붙고, redirect 때마다 다시 검사한다, 고 적는다. ctx_purge 는 session, source, project 단위로 인덱스 데이터를 지운다. 로컬이랑 hosted, 이 선을 긋긴 하나? 그으면 됐다.

허나 Gateway 는 판이 딴 길, 위에 섞지 마라. 따로 hosted 서비스고, 계정과 구독이 별개. 플러그인은 tool output 만, 네 기계만, 그 자체로 완결. Gateway 는 대화 전체, 모든 요청, session 이랑 agent 를 넘어 다루고, 기능이 11. 결정 한 줄이 docs 에 있다——Gateway 를 켜면, 네 요청이 그 서버를 지난다, 고. 플러그인 몫 데이터는 로컬에 남지만, 흐름길은 바뀐다. 저「얼마 아꼈다」화면 숫자는 저자 자기 계정 30 일 것, 한 사람의 씀씀이로 봐라.

## 넣어야 하나, 태도를 놓는다

먼저 네가 어느 결인지 가른다. 프로젝트 하나, 기계 한 대, 명령마다 컨텍스트 터지는 게 싫다——그거는 plugin. 로컬, 무료, zero telemetry, 깔면 오프라인. `context-mode doctor` 가 스스로 점검하고, ctx_stats 가 진짜 얼마 막았냈나 알려준다. 여기는 빈 데가 안 보인다.

세션 넘고, 여러 기계, 팀 청구 노린다면, 그건 Gateway. 구독이고, 요청은 저쪽 서버로 통한다. 절대 비밀이 급하면 켜지 마라, 켤 거면 먼저 이 경계를 삼키고.

라이선스도 있다. ELv2 는 source-available. README 는 개인이든 회사든 무료라기도 한다. 허나 그건 MIT 처럼 아무렇게n 고쳐 아무렇게n 파는 것과는 딴판. 진짜로 fork 하고, 두번 개발하고, 자기 회사 제품에 넣을 셈이면, 먼저 그 license 를 읽자.「오픈소스」네 글자로 짐작하지 마라.

네가 쥘 선 하나. 그건 아낀 게 컨텍스트 바이트랑 토큰 값이고, agent 를 똑똑하게는 안 했다. 아끼는 건 사실. 대가는? 도구 출력이 밖으로 밀려나, 모델은 자기가 ctx_search 로 건진 그 토막만 보고 나머진 못 본다. 압축해 버린 건, 다시 ctx_search 안 하면 기억 못 한다.「파일 열 개 읽고, 명령 잔뜩 돌리고, 결과 창에 쌓여 모델 익사」——이 부류는 잘한다. 모델에 전부 보여주고 판단시키는 일, 건져오기가 넉넉할지 네가 따져라.

진짜 손대려면, 이걸 순서로 확인. 먼저 로컬 plugin 만 깔고, 실제 일 조금 돌려, ctx_stats 의 kept-out 이 얼마고, 봐야 할 게 못 건져졌긴 않은지 봐라. Gateway 구독 급히 켜지 마라. 오래 의존할 셈이면, README 가 붙인 bench 파일로 그 잣대로 77.2% 그 부류를 셈해 봐라. ELv2 의상업 조항은, LICENSE 한 독 하고 코드 손댈까 정해라. 이 넷, README 가 둘 답하고, 나머지는 네 일과 네 기계다. 네 그 agent 의 컨텍스트, 정말 이런 출력에 터져 본 적 있나?

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/context-mode-agent-context-savings-sandbox-sqlite-license-gateway-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

