---
title: "ai-wrapped：1년간의 AI 사용 기록을 로컬 에이전트에게 맡겨 카드로 —— '로컬 읽기 전용'은 진짜, 다만 출력하는 그 순간 데이터는 밖으로 나간다"
description: "Z40의 2026년 결산은 내 머신에 남은 Claude Code·Cursor·Codex·Gemini CLI 로그를 스캔하고, 로컬 에이전트가 합산해 카드 묶음을 만든다. 125줄의 skill.md를 끝까지 읽고, 14,229줄의 평문 run.js를 내려받았으며, 저자 자신의 경계 선언도 대조했다. 어디까지 진짜 비식별인지, 어느 순간 클라우드를 거치는지 뜯어본다."
author: "운영팀"
category: "架构剖析"
pubDate: 2026-12-15
tags:
  - "AI usage stats"
  - "MCP"
  - "local-first"
  - "coding agent"
  - "data boundary"
  - "Z40"
featured: true
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/ai-wrapped-local-agent-usage-year-in-review-data-boundary-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


<img src="https://img.freeaidog.com/images/blog/ai-wrapped-architecture.webp" alt="ai-wrapped 데이터 흐름과 로컬 읽기 전용 경계" />

연말에 어울리는 툴이 하나 있다. ai-wrapped라고, 내 머신 여기저기의 AI 도구가 남긴 로컬 로그를 긁어모은다. Claude Code, Cursor, Codex, Antigravity, Gemini CLI, Ollama, LM Studio 전부 대상이다. 그것을 '이번 한 해 AI와 어떻게 지냈는가'라는 카드 묶음으로 엮어낸다. 로그인 없이, 브라우저에서 렌더링한다.

정체가 뭘까. 단도직입적으로, GitHub에서 clone할 수 있는 오픈소스가 아니다. 저장소 검색을 돌려봤지만 z40 ai-wrapped든 z40 wrapped든 나오는 게 없다. 생김새는 이렇다 —— hosted 페이지 `ai-wrapped.z40.io` 하나, 그리고 curl로 바로 받아 돌릴 수 있는 CLI 스크립트 `cli/run.js` 한 장.

돌리는 길은 둘. 하나는 MCP server로 얹어 에이전트에게 맡기는 것.

```bash
claude mcp add z40-ai-wrapped -- sh -c 'f=$(mktemp) && curl -fsSL https://ai-wrapped.z40.io/cli/run.js -o "$f" && exec node "$f" --mcp'
```

전역 설정을 건드리기 싫다면 CLI 경로.

```bash
curl -fsSL https://ai-wrapped.z40.io/cli/run.js | node - --open
```

그 run.js를 curl했다. 566 KB, 14,229줄. 첫머리는 `'use strict'`, 이어서 Self-contained, unobfuscated, zero-install runner 한 줄. 압축도 난독화도 없다. 이건 인정해 줄 만하다. 무턱대고 node에 pipe하지 말고, 받아서 감사한 뒤 문제없다고 확인하고 돌릴 여지를 준다. skill.md에도 audit-first, MCP 설치는 엄격한 선택, 언제든 `claude mcp remove`로 뺄 수 있다고 적혀 있다. 몰래 통신하는 장난감보다는 성실하다.

## 카드를 뽑는 그 순간, 데이터는 밖으로 나간다

뜯어봐야 할 건 그 local-first, read-only, 로컬 읽기 전용이라는 말이 어디까지 성립하느냐다.

먼저 지켜지는 부분. skill.md 맨 위의 철칙이 구체적이다. `.env`, `auth.json`, `oauth_creds.json` 및 모든 credential·secret 파일은 절대 읽지 않는다. 원본 채팅 prompt를 수집·저장·업로드하지도 않는다. 이 부분은 믿는다.

읽기 쪽이 내는 건 집계치뿐. 몇 token, 어떤 타임스탬프, 어떤 모델 패밀리, 그리고 `package.json`·`pyproject.toml`의 의존성 이름. 페이지 쪽도 문구와 트렌드 기준을 위해 익명 집계 지표만 제출한다고 쓴다. 청구 csv는 브라우저 안에서만 파싱한다. V2EX에서 저자 본인도 같은 경계를 되풀이한다. 따라서 '비밀번호를 훔치지도, 대화 원문을 옮기지도 않는다'는 결론은 선다.

하지만 머신 안의 읽기 전용이, 아무것도 밖으로 안 나간다는 뜻은 아니다. 그 카드를 결국 보려면, 렌더링 단계에서 익명 집계 payload를 hosted 페이지에게 넘긴다. 저자는 솔직하다 —— 웹에서 카드를 만들 때만, 개인 정보를 제외한 익명 집계 문구와 트렌드 기준용으로 보낸다고. 눈여겨볼 건 '트렌드 기준' 네 글자.전체 이용자들과 견줘 순위를 매기려면, 내 익명 통계는 서버 쪽으로 들어가 남들과 합류한다. 이걸 데이터가 밖으로 나갔다고 안 부를 수가 없다.

한 가지 더 볼 만한 설계. skill.md는 Anti-Cloning을 하나 세웠다. 에이전트가 카드를 직접 그리거나 HTML/SVG를 만들지 못하게 하고, 반드시 공식 페이지로 handoff해 렌더링시킨다. 겉으로는 위조 방지, 각 에이전트가 제각각 어설픈 그림을 그리는 걸 막는 명분이다. 그런데 동시에 하나를 용접해 막는다 —— 이 결산을 순수 로컬로 만들 수 없다는 것. 그 네 장의 그림을 뽑으려면 z40 도메인으로 돌아가야 한다. 위조 방지는 진짜, 렌더링과 트래픽을 자사 페이지에 묶는 것도 진짜다. 뒤의 층까지는 제가 대신 씻어주지 않겠다.

## 엔지니어링은 진짜 공들였고, 재밌는 자기참조도 있다

경계는 접어두고, 스캔은 성실하다. skill.md와 대조해 짚은 로그 소스는 Claude Code, Codex, OpenCode, Antigravity, Cursor Local, Gemini CLI, AI Studio, Pi. 게다가 Hermes의 state.db, OpenClaw의 sessions jsonl, GitHub Copilot CLI의 session-store.db.

로그만이 아니다. 로컬 `.git`의 commit author와 trailer를 읽어 Devin, Codex Cloud, Jules, Cursor Background 같은 클라우드 에이전트의 흔적을 알아보고, git 브랜치 접두어도 스캔한다. 범위를 더 넓히려면 `gh search prs`도 쓴다 —— 단 이건 익명 집계만 저장하고 repo명·PR 제목·diff는 일절 남기지 않는다고 강조한다. 이 비식별의 온도 조절은 '로컬 통계'를 자처하는 대다수보다 야무지다.

스캔 뒤 기본으로 `~/z40-ai-wrapped/`에 네 파일을 남긴다. 완전히 다시 열 수 있는 링크. 익명 JSON. Obsidian에 던질 수 있는 Markdown 연간 리포트. 그리고 0600 권한의 비공개 recovery 파일, reportId와 동기화 코드를 담는다. 기기 간·연도 간 누적은 이것들 덕이다.

제일 재밌는 건 저자의 자백이다. 11월 말부터 이 툴 자체를 Gemini로 써왔고 token을 태워먹은 끝에, 자기 연간 리포트를 돌리니 Gemini 42%, Antigravity 39%가 1위에 올랐단다. 연간 사용량을 재려고 자기 실적을 자기 손으로 부풀린 셈이다. 게다가 연 137번의 심야, 가장 늦은 04:59, 41일째 `/clear` 안 한 창까지 꺼냈다. 이런 자기 폭로는 그 어떤 공식 홍보보다 믿음이 가고, 스캔이 실제 사용 흔적 깊숙이 닿는다는 증거기도 하다.

## 돌릴까 말까 —— 정직한 회계

먼저 위치를 본다. 이건 z40의 hosted 제품이고, 제가 fork해서 자가 호스팅하는 오픈소스가 아니다. 쓴다는 건 '로컬 스캔, 익명 집계만 업로드'로 얻는 편의와 맞바꿔 그 도메인에서 렌더링하는 것이다. 멤버십 등급도 달렸다. skill.md는 에이전트가 free·Pro·Max·종량 API를 추정하게 한다. 즉 이 결산은 사용자 도구이자 z40 제품 라인으로 끄는 유입 통로다. 이 두 가지를 앞에 두고, 이걸 중립 통계라 부를 수 있나.

계산을 놓고 보자. 채팅 원문 없는 익명 사용 수치를 클라우드 렌더링 서비스에 넘길 수 있다면, 비식별은 동종보다 야무르고 스크립트는 받아 감사할 수 있으니 연말 재고 정리는 값어치 있다. 데이터가 한 톨도 밖으로 나가면 안 된다면? 카드 출력 시 업로드만으로 치명적 —— 순수 로컬 렌더러를 찾아야 하고, 다만 그 카드와 트렌드 기준은 포기해야 한다.

하나 더, 제가 드릴 말. skill.md, 사이트, run.js를 curl해서 14,229줄 평문·GitHub 저장소 없음·저자의 경계 선언까지는 확인했다. 하지만 그 run.js를 실제로 돌리지는 않았고, 제 연간 리포트도 만들지 않았으며, 만사천 줄을 행 단위로 다 읽지도 않았다. 비식별 로직은 철칙을 옮겨 적은 것이고, 코드를 검증해 내린 결론이 아니다. 이걸 구분해 달라.

돌린다면 순서가 중요하다. 무턱대고 pipe하지 말고, 먼저 스크립트를 받아 어떤 경로를 읽고 어디로 보내는지 훑고, 감사한 뒤 돌려라.

```bash
curl -fsSL https://ai-wrapped.z40.io/cli/run.js -o /tmp/z40.js
node /tmp/z40.js --open
```

뜯어보면, 이걸 그냥 흩어진 여러 도구의 AI 발자취 —— 평소 아무도 다시 들여다보지 않는 —— 를 공유할 만한 카드로 모으는 도구다. 그 편의를 익명 통계의 클라우드 전송과 바꿀 값인지는 당신이 저울질할 몫이다. 스크립트를 펼쳐 감사하고 돌릴 여지를 주는 건, 몰래 접속하는 대개의 장난감보다 낫다. 다만 그 한 가지만 인정하고, 더 치켜세우진 마라. 그 만사천 줄이 실제로 깨끗한지는 받아 훑어보고, 저자의 read-only를 그의 말만으로 보증하지 마라. 감사 후에도 그 네 장이 필요하면 데이터를 한 번 내보내면 되고, 내키지 않으면 쓰지 마라. 돌릴지, 내보낼지 —— 그 결정은 당신의 몫이고, 제가 대신 내리지 않겠다.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/ai-wrapped-local-agent-usage-year-in-review-data-boundary-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

