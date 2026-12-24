---
title: "윈도우에서 Rust 쓰면서 PowerShell에 고전 중이고, 이미 Gemini 구독이 있다면? gemini-wsl-mcp는 내 WSL2를 원격 손으로 바꿔준다"
description: "gemini-wsl-mcp는 Gemini 웹과 모바일의 공식 +Custom 커넥터를 써서 내 WSL2나 리눅스를 원격 MCP 서버로 바꾼다. 그러면 Gemini가 그 기계에서 read, write, git, cargo, bash를 돌리고, SSH로 라우터와 VPS까지 건드린다. 이미 있는 구독을 그대로 쓰니 API 비용은 안 늘어난다. MIT에 17 커밋, OAuth 2.0과 PKCE를 쓰고 쿠키를 거꾸로 뜯는 게 아니다. 나는 README를 한 줄씩 읽으며 명령, 커넥터 설정, 12개 도구의 Safe와 Unrestricted 권한 표, 보안 설계를 확인했고, 놓치기 쉬운 전제들을 짚었다."
author: "小可"
category: "实战进阶"
pubDate: 2026-12-24
lang: ko
featured: true
tags: ["gemini", "wsl2", "mcp", "local-dev", "tailscale", "agent", "free-api"]
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/gemini-wsl-mcp-gemini-subscription-local-linux-loop-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


# 윈도우에서 Rust 쓰면서 PowerShell에 고전 중이고, 이미 Gemini 구독이 있다면? gemini-wsl-mcp는 내 WSL2를 원격 손으로 바꿔준다

윈도우에서 Rust를 짠다. 제일 골치 아픈 게 뭘까.

컴파일이 아니다. PowerShell의 따옴표, CRLF, 경로다. Makefile 하나에 헤멘다.

이미 Gemini 웹이나 모바일 구독이 있다면, 예를 들어 Google AI Pro나 Ultra, gemini-wsl-mcp는 볼 만하다. 이건 Gemini의 공식 +Custom 커넥터를 내 WSL2나 리눅스에 꽂는다. 그러면 Gemini가 그 기계에서 edit, build, test, autofix를 돈다. 곁에 SSH로 라우터랑 VPS도 본다.

API 비용은 한 푼도 안 늘어난다. 좋지 않은가.

선은 먼저 긋자. 나는 내 계정으로 OAuth 전 과정을 직접 연결해 보진 않았다. 명령이랑 설정은 README에서 옮겨 적었다. 추리한 데는 조건을 단다.

<img src="https://img.freeaidog.com/images/blog/gemini-wsl-mcp-gemini-subscription-local-linux-loop-guide.webp" alt="Gemini 커넥터를 내 리눅스로 되잇는 경로" />

## 실제로 무슨 길을 잇나

저자 cqkking이 짜는 사슬은 이렇게 돈다.

```text
Gemini 웹 / 모바일 + 공식 Custom 커넥터
    -- HTTPS Streamable HTTP + OAuth 2.0 Bearer -->
HTTPS ingress는 Tailscale Funnel이나 Cloudflare Tunnel이나 Caddy / Nginx
    -- 127.0.0.1:8765 -->
WSL2 / 리눅스 VPS / ARM 보드의 원격 MCP 서버, systemd + 60초 watchdog
    --> 내 개발 환경 read / write / git / cargo / bash
    --> Tailscale SSH나 일반 SSH, SCP로 라우터와 VPS까지
```

Tailscale이 우선이다. 있으면 공인 IP 안 필요, HTTPS 자동, 포트포워딩도 없다.

Tailscale이 싫어도 된다. Cloudflare Tunnel, Caddy, Nginx, 저자가 각각 틀을 깔아뒀다.

마음에 드는 점 하나. stateless HTTP에 디스크에 남기는 OAuth 토큰을 짰다. 그래서 윈도우를 재시동하거나 서비스가 꺼져도 괜찮다. systemd가 다시 올리면, Gemini의 다음 도구 호출이 그대로 이어진다. 다시 인증 안 해도 된다. 이런 자가 복구, 안 반가운가.

## 세 단계, 그대로 옮겨 친다

저자는 install.sh 한 방을 준다.

```bash
git clone https://github.com/cqkking/gemini-wsl-mcp.git ~/gemini-wsl-mcp
cd ~/gemini-wsl-mcp
bash install.sh --workspace /home/$USER/projects
```

기본은 Safe Mode, Tailscale을 자동 감지해 Funnel을 연다. 설치가 Python venv를 만들고, 강한 무작위 자격증명을 뽑고, systemd랑 그 60초 watchdog을 등록하고, 접속 정보를 찍어준다.

그 다음 `gemini.google.com/customize/connectors`로 간다. +Custom을 누른다. MCP Server URL에 내 공개 도메인 + /mcp를 넣는다. 고급 설정을 펼치고 OAUTH_CLIENT_ID랑 OAUTH_CLIENT_SECRET을 붙인다. 승인 화면에서 짝이 준 ADMIN_PIN을 친다. Approve, Connect.

이후엔 Gemini 대화에서 `@네 연결이름`만 붙이면 WSL2 작업장과 원격 기계를 굴린다.

원격 기계를 관리하려면 hosts.json을 고친다.

```json
{
  "router": "root@my-router.tail12345.ts.net",
  "vps-prod": "ubuntu@vps.example.com",
  "vps-custom-port": { "target": "root@203.0.113.10", "port": 2222 }
}
```

## 열두 도구, 권한 표가 곧 요점이다

README는 12개 MCP 도구를 Safe랑 Unrestricted 두 급으로 나열한다.

보고 고치는 계통, list_dir, read_file, search_text, write_file, replace_in_file. Safe는 WORKSPACE_ROOT 안만 건드린다. Unrestricted에서 아무 경로든 열린다.

git_cmd랑 run_dev_cmd는 cargo, pytest, npm, make, go를 다룬다. Safe는 하위 명령 허용 목록으로 통과시킨다.

제일 날 선 게 wsl_shell. 임의의 `bash -lc`를 친다. Safe에선 기본이 닫힘.

ssh_exec, scp_upload, scp_download은 기기 넘나들기. Safe는 올려둔 host만 간다.

이 표는 위험 눈금을 또렷이 박아둔다. 기본 Safe는 "파일은 작업장 안, 명령은 허용 목록, 임의 shell은 닫힘, SSH는 등록한 곳만"을 용접해 걸어잠근다. 클릭 아끼자고 그 층을 벗겨낼 건가? 그건 또 다른 얘기다.

## 보안은 공들였고, 진짜 위험은 가장자리에 있다

기본으로 네 겹을 얹는다.

```text
OAuth 2.0 + PKCE S256에 ADMIN_PIN, 미인증은 전부 막음
Safe의 WORKSPACE_ROOT 경로 제한, subprocess는 shell=False에 허용 목록
.env랑 디스크 토큰은 chmod 600, gitignore로 묶음
TransportSecuritySettings의 Host 고정으로 DNS 재바인딩 차단
```

전송이랑 인증 층에선 단단한 기본기다. 여느 self-host 도구보다 꼼꼼하다.

그러나 진짜 위험은 전송에 없다. 도구의 끝에 있다.

살아있는 bash랑 여러 SSH 대상을 클라우드 모델에게 도구로 넘기는 셈이다. Safe라도, 저장소 파일이나 웹페이지에 심은 악성 지시가 hosts.json의 기계로 ssh_exec을 몰아칠 수 있다. Unrestricted로 바꾸면 활짝 열린다.

내 판단은 README가 아니라 상식에서 왔다. hosts.json에 비밀을 넣지 마라. 클라우드 열쇠나 SSH 개인키가 있는 기계를 거기에 두지 마라. Unrestricted은 버려도 되는 전용 기계에서만 켜라. 이건 shell과 SSH를 쥔 대리자를 공의 입력에 내놓는 본디 대가이고, 연결이 아무리 깨끗해도 지워지지 않는다. 이 위험 장부, 감당할 건가.

## 일상 발판으로 삼기 전에, 전제부터 읽자

아주 새것이다. 17 커밋, 저자 한 사람. 그물을 뒤져도 이것을 매끄럽게 돌려보고 글로 남긴 두 번째 사람이 안 잡힌다. 맛보기로 쓸 만하고, 팀 기반시설로 두긴 이르다, 그렇지 않나.

사람이 먼저 걸리는 게 뭔지.

+Custom 커넥터 그 자체다. 계정과 지역마다 순차로 푼다. Gemini 설정에 +Custom 칸이 아예 없는 계정이 많다. 그 사람에겐 전부 빈말이다. 스크립트 만지기 전에, 내 계정에 입구가 있나부터 봐야 한다. 그게 먼저다.

공개 HTTPS ingress도 필요하다. Tailscale 계정으로 Funnel을 열든, 내 도메인에 Caddy / Nginx / Cloudflare Tunnel을 씌우든. 가정 회선이 CGNAT 안이면 Tailscale이 제일 편하다.

하나 더, Safe는 wsl_shell을 닫는다. 임의 bash를 기대한 사람은 첫손에 막힌다. .env에서 UNRESTRICTED_MODE를 켜고 다시 띄워야 그 자유가 나온다. 그리고 그 스위치가 바로 위 위험 계산의 잠금장치다.

순수 리눅스 데스크탑은 이득이 적다. 원래 shell이 있다. 주로 구하는 쪽은 두 무리, 윈도우 사람, 그리고 폰이나 웹에서 원격 기계를 굴리고 싶은 사람이다.

## 결국 누가 잇는 게 맞나

조건 단 판단, 설교 안 한다.

잇을 사람. 윈도우에서 Rust나 Go를 짜며 PowerShell과 WSL 경로에 지긋지긋하다. 이미 Gemini에 돈을 내고 있다. 폰에서 한 줄 보내 로컬 리눅스에서 build랑 test를 돌리고, 결과를 OpenWrt 라우터에 올려놓고 싶다. 이 모양새가 딱 gemini-wsl-mcp의 과녁이다.

안 잇을 사람. 순수 리눅스 데스크탑. +Custom이 없는 계정. 내 기계를 공 HTTPS에 노출하기 싫은 사람. 앞 둘은 못 넘는 문이다. 마지막은, 네가 스스로 거절해야 마땅하지 않나.

정 쓸 거면 이렇게 움직여라.

먼저 Safe Mode, WORKSPACE_ROOT는 아무렇지 않은 작은 프로젝트 하나로만 감싼다. OAuth 재로그인 없이 이어지는 것과 watchdog이 내 기계에서 진짜 도는지, edit, build, test 순환이 닫히는지 확인한다.

원격 host는 시험기 한 대부터 붙여라. hosts.json에 운영을 적지 마라. 사슬이 안정되면, 그때 전용 기계에서 Unrestricted를 쓸지 교환하라.

뻔히 말하면, 이건 새 발명이 아니다. 이미 공식에 있는 커넥터의, 내 리눅스로 돌아가는 빠진 길을 MCP로 메우고, 최소 권한이랑 자가 재시동 같은 궂은일까지 했다. MIT, 명령 전부 공개, 함정도 README에 적었다. 17 커밋 개인작에서 이 절제는 드물다. 손에 윈도우와 Gemini 조합이 이미 있다면, 반나절 잇고 돌려볼 값어치는 없겠나. 나는 그렇다 쪽이다.

1차 저장소는 `github.com/cqkking/gemini-wsl-mcp`, V2EX 원글은 `v2ex.com/t/1267191`.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/gemini-wsl-mcp-gemini-subscription-local-linux-loop-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

