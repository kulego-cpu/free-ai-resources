---
title: 'gemini-use：한도 빼돌리기인 줄 알았다、소스 읽고 오독임을 알았다、App 에 손발을 달아주는 물건'
description: '오늘 11:13 V2EX 올라온 gemini-use、1 star、MIT、main. 대형 업체 한도를 역프록시로 빼내 다른 데에 먹이는 류로 보였다. 아니다. 한도는 App 을 한 발도 안 나선다. App 에 현지 MCP 런타임을 달아 일할 손발을 쥐여주는 쪽이다. README 를 읽고、path-guard.ts 행번호를 봤고、curl 로 star 랑 라이선스 확인했다. 아래 --bridge 연동은 README 그대로 옮긴 것. 다만 실제 구독엔 안 붙였고、build 랑 daemon 도 안 돌렸고、Tailscale 도 안 만졌다. 보증하는 것과 못하는 것, 한 줄씩 그었다.'
pubDate: 2026-12-10
category: 'guide'
tags:
  - 'MCP'
  - 'Gemini'
  - '클라이언트 연동'
  - '소스분해'
  - '로컬 도구'
author: '小可'
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/gemini-use-local-mcp-gemini-app-prosthetic-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


Gemini 구독을 한동안 켜뒀다. 그런데 코딩 일은 다 Antigravity 에 넘기고、App 쪽 한도는 그냥 논다. 오늘 V2EX 11:13 에 글이 하나 떴다. 저자 realwxg. 첫 마디가 나를 찔렀다. 한도는 있는데 못 쓴다. Gemini App 의 현지 능력이 너무 얇다. 폴더 바꾸면 재인증、개발 서버도 못 받는다、git 은 아예 글쎄. 그가 만든 게 gemini-use、App 에 현지 MCP 런타임을 달아주는 물건이다.

처음엔 오독했다. 한도를 역프록시로 빼내 다른 클라이언트에 먹이는 건 지긋지긋하다. 가벼우면 정지、무거우면 회색지대. 두 줄 읽기도 전에 딱지를 붙였다. 댓글에 cnnblike 가 skill 로 만들어 antigravity 에 바로 못 붙이냐 묻는다. 저자 realwxg 가 부인한다. 역프록시 안 된다、agy 가 App 속 한도를 쓰게 못 한다、gemini 쪽에 mcp 를 바깥으로 다는 것뿐、공식이 구독 공유를 열기 전까진. 잠깐、이건 내가 짚은 것과 딴판이다. 한도를 훔치는 게 아니다、한도는 App 에 있다. gemini-use 는 한도를 쥔 쪽이 일하게 만든다. 선입견은 내 쪽이었다.

못박자. 이 글은 반만 했다. README 읽기、path-guard.ts 행번호 보기、curl 로 star 랑 라이선스 확인. 내 구독엔 안 붙였다、npm install 이랑 build 랑 test 하나도 안 돌렸다、daemon 도 안 띄웠다、Tailscale 도 안 만졌다. 붙여서 매끄럽게 도느냐를 실측 없이 내가 뭐라 하겠나. 안 지어낸다.

## 1. 나를 돌려세운 두 디테일

README 에 도구 25 개. 표는 안 읽는다. 몇 번 씹은 둘만 집는다.

하나는 git_checkpoint. AI 손 대기 전 스냅샷을 뜨되、stash 는 안 탄다. 임시 GIT_INDEX_FILE 을 만들고 추적·미추적 합쳐 담는다. 되돌림은 더 절제됐다. git clean -fd 만、하필 그 -x 는 안 붙인다. 이 -x 가 왜 값어치 있나. .env 한 줄 날리는 게 변경 한 번보다 코딩하는 사람에겐 아프다. 데여본 사람만이 이 선을 긋는다.

다른 하나는 소스를 보게 했다. 오늘 올라온 1 star 물건이、입만 열면 내 기계에서 shell_exec 돌리고 파일 쓴다. README 번지르르해도 통째로 못 삼킨다. 그래서 src/security/path-guard.ts 를 열었다. 148 줄. 55 줄에서 fs.realpathSync 가 실제 경로를 풀고、103 줄에서 밖 가리키는 심링크에 SYMLINK_ESCAPE 를 던지고、47 줄엔 allowAllPaths 우회 스위치. 뜻은 분명하다. 손으로 안 켜면、모든 읽고 쓰기 realpath 로 화이트리스트에 용접되고、링크는 못 뛴다. 왜 이미 있는 파일시스템 MCP 를 안 쓰고 PathGuard 를 쓸까. 화이트리스트랑 롤백을 자기 손에 쥐고 범용 구현 못 믿어서겠지、이건 짐작. 한 군데는 더 깊다. 저장소 쪽 `.gemini-use.yaml` 은 defaultProvider 같은 무해한 키만 받고、allowedRoots、security、providers 는 모조리 무시. 출처 모를 저장소 clone 해도 동봉 설정으로 자기 권한을 못 올린다. 기본 거절은 생성자에 박혀 있다、allowAllPaths 초깃값 false. 다른 건 충분히 안 봐서 드물다 안 친다. 다만 이 줄은 화면에서 내 눈으로 봤다.

## 2. 붙이는 법、설정은 README 그대로

전제부터、빼면 걸린다. Node 는 22.13.0 이상、내장 node:sqlite 를 써서 C++ 빌드를 피하고 싶어서다. git 이랑 rg 도 PATH 에 있어야 한다. 빌드 세 걸음、README 그대로：

```bash
npm install && npm run build && npm test
mkdir -p ~/.config/gemini-use
cp config.example.yaml ~/.config/gemini-use/config.yaml
```

macOS 랑 Linux 는 --bridge 를 쓴다. App 이 /health 를 더듬어 상주 daemon 을 재사용하게. README 설정은 이렇다：

```json
{
  "mcpServers": {
    "gemini-use": {
      "command": "/usr/local/bin/node",
      "args": ["/path/to/gemini-use/dist/index.js", "--bridge"],
      "env": { "GEMINI_USE_DAEMON_URL": "http://localhost:3847/mcp" }
    }
  }
}
```

daemon 은 기본 3847. bridge 는 /health 를 먼저 ping 하고、직접 띄울지 기존에 얹을지 정한다. 명령이랑 포트랑 항목 다 README 에 검은 글씨로 있다. 이대로 베끼면 한 번에 붙나？README 는 아무것도 약속 안 한다. 난 안 띄워봤다、근데 경로랑 모드명은 소스의 GEMINI_USE_DAEMON_URL 과 맞는다.

## 3. 약점과 문턱、보기 먼저 움직여라

개봉하면 바로 도는 물건 아니다. 고개를 표시한다.

macOS 가 첫 고개. App 이 띄운 daemon 은 Seatbelt 샌드박스를 물려、키체인이랑 시스템 TLS 검증이 같이 막힌다. gh 나 SSH 는 x509: OSStatus -26276 을 뱉거나、그냥 HTTP 401. 피하려면 제 터미널에서 먼저 npm run daemon 띄우고 --bridge 를 얹는다. 처음 붙일 때 어디서 죽나、난 이 샌드박스에 건다.

Windows 는 더 딱딱하다. Desktop 1.24.1 은 현지 stdio 를 안 받고、Remote HTTPS 랑 OAuth 만. Tailscale Funnel 로 상주 HTTPS 도메인을 따고、admin 에서 MagicDNS 랑 HTTPS 켜고、ACL 의 nodeAttrs 에 funnel 을 넣는다；페어링은 기본 잠겨、5 분 창 열고 8 자리 비밀번호 친다. 에디터에 한 모금 먹이려고 터널 한 채를 먼저 세운다、값어치 있나. 저자가 이 줄 늘어놓는 건 고생 좋아서가 아니라、Desktop 이 문이 이 하나뿐이어서다.

star 도 정확히 재보고 싶었다. api.github.com 을 curl 해 값을 보려는데、돌아온 건 403、미인증은 한도도 안 준다. 이 기계엔 gh 도 없다. 돌아가자、저장소 페이지 HTML 을 curl 해 박힌 json 에서 퍼냈다、1 star、MIT、기본 main. 또 둘은 아무도 대신 못 한다. 오늘 올라와 1 star、거의 아무도 안 굴렸다. 댓글은 cnnblike 한 물음에 저자 한 답뿐. 1 star 라 아무도 검증 안 했나、적어도 지금은 못 찾았다. 더 캐낼 열기도 없어、이 차가움을 인정한다. 다음은 allowAllPaths 라는 비상구. shell_exec 의 늘 허용이랑 같이 열면、기계 전체 폴더랑 명령을 모델에 맡기는 셈이다. 난 안 연다.

## 4. 붙이나、내 선

판단. gemini-use 는 논 Gemini 구독을、내 기계에서 코드 쳐 쓰는 자리로 바꿔준다. 한도 중계소가 아니다. 한도가 진짜 남고 MCP 랑 샌드박스에 반나절 쏟을 각오면、위 설정 베껴 붙일 만하다. Cursor 나 Cline 에 돌리려는 사람、저자 본인이 그 길 막았다、단념해. Windows 는 저 Tailscale 줄부터 재고、 못 세우면 무리하지 마.

붙인다면 화이트리스트는 고칠 폴더만、allowAllPaths 는 그냥 둬、큰 변경 전 git_checkpoint 로 물러설 길 남겨. 그 25 개 정말 매끄럽게 도냐、나에겐 카드도 구독도 없어、보증 못 한다. 이 한 줄이 이 글에서 제일 기억했으면 하는 경계다. 그 논 구독、1 star 때문에 반나절 쓸래、아니면 체념하고 주력 Antigravity 에 둘래？

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/gemini-use-local-mcp-gemini-app-prosthetic-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

