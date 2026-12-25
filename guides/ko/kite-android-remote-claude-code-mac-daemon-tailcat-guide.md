---
title: "Claude Code를 책상 위 맥에 붙은 채로 지키고 있나? Kite는 그 대화와 승인을 안드로이드 폰으로 잇는다"
description: "Kite는 안드로이드 앱과 맥 위 작은 데몬의 조합이다. 데몬은 네 로그인과 플러그인과 설정 그대로 Claude Code를 돌리고, 폰은 흐르는 대화를 보며 도구 승인에 답한다. 폰은 Claude에 로그인하지 않고, Tailscale의 Tailcat으로 맥에 닿으니 모바일 회선에서도 포트를 하나도 안 연다. MIT에 49 커밋, 저자가 직접 밝히듯 Anthropic이 아닌 독립 프로젝트다. 이 글은 어떻게 잇는지, 세 줄 설치, auto 모드가 날카롭게 베는 지점, 그리고 저자 자신이 아직 없다고 적어둔 항목들을 뜯는다."
author: "小可"
category: "实战进阶"
pubDate: 2026-12-25
lang: ko
featured: true
tags: ["claude-code", "android", "tailscale", "remote-dev", "agent", "local-tooling"]
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/kite-android-remote-claude-code-mac-daemon-tailcat-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


# Claude Code를 책상 위 맥에 붙은 채로 지키고 있나? Kite는 그 대화와 승인을 안드로이드 폰으로 잇는다

Claude Code는 좋다. 다만 딱 하나 딱한 구석이 있다.

돌리는 기계에 자기를 묶어둔다. 긴 작업을 켜면 터미널에 붙어있거나 나중에 와서 보는 둘 중 하나다.

Kite는 바로 그걸 푼다. 맥에 작은 데몬을 띄워, 네가 이미 로그인하고 플러그인까지 깔아둔 상태 그대로 Claude Code를 굴린다. 폰 쪽은 흐르는 대화를 보고 도구 승인에 답한다. 폰은 Claude 로그인에 일절 손대지 않는다. Tailscale의 Tailcat으로 맥에 돌아가니, 모바일 회선에서도 포트 하나 안 연다.

저자 zhan9san이 또렷이 적었다. 독립 프로젝트, MIT, Anthropic 작품이 아니다. 이미 있는 Claude Code 구독에 얹고, 저들 약관 안에서 돈다. 빈틈은 파지 않는다. 쿠키를 거꾸로 뜯는 야생판보다 훨씬 깔끔하지 않은가.

## 실제로 네 맥을 어떻게 뒷단으로 삼나

양쪽 끝뿐이다.

맥 쪽은 데몬이 상주해, 네 설정과 플러그인과 로그인 그대로 Claude Code를 돈다. 폰 쪽은 안드로이드 앱으로, 데몬 출력을 대화로 흐르게 한다. Claude가 도구를 부르거나 물어보면, 폰에 승인 카드 한 장 뜬다.

이어짐은 Tailcat을 탄다. Tailscale 가문의 본업이다. 공인 IP 불필요, 포트포워딩 불필요, 자동 암호화. 저자의 "Claude Code는 맥에서 날고, 폰은 그 줄을 쥔다"는 말, 딱 맞다.

## 맥에선 세 줄, 그대로 옮겨 친다

전제는, 맥에 Claude Code가 깔리고 로그인돼 있고 Homebrew가 있는 것. 폰은 Android 8.0 이상.

맥에선 이 셋.

```sh
brew install zhan9san/tap/kite
brew services start kite
kite pair
```

`kite pair`가 QR이랑 링크를 뱉는다. 폰에서 releases의 `kite.apk`를 받아 열고, 그 코드를 스캔한다. Google Play 서비스 없으면 `kite pair`가 찍어준 링크를 붙여라. 그 다음 New chat, 폴더 고르고, Claude한테 일 시키고, 승인은 폰에서 탭한다.

일상 명령도 갖췄다.

```sh
kite status      # 데몬이 지금 뭘 하는지
kite logs        # 로그 추적
brew upgrade kite && kite restart   # 갱신
```

맥 여러 대면 각각 `kite pair`를 돌리고, 폰 위쪽 기계 이름을 눌러 바꾼다.

한 폴더로 묶고 싶나. 이 설정 파일에서 root를 찍어라.

```sh
# ~/Library/Application Support/Kite/config.json
{ "root": "~/code" }
# 이후
kite restart
```

root를 안 걸면 폰은 home 아래 아무 폴더에서든 세션을 튼다. 그 판을 좁힐지 넓힐지는, 그 기계에 뭘 얹어놨느냐에 달린 거겠지.

## 제일 봐야 할 곳: auto 모드와 원격 접근

README 그 WARNING은 글자마다 읽을 값어치가 있다. 저자가 감추지 않았다.

Kite는 초기 베타이고, 실체는 네 맥의 원격 접근권을 넘기는 일이다. 짝 지운 폰을 쥔 사람이라면, 너로서 그 기계에서 명령을 실행할 수 있다. 더 나쁜 건, 세션 기본이 Claude Code의 auto 모드라, 많은 도구 호출이 먼저 물으니도 않고 그냥 돈다. 폰을 잃으면, 수습은 맥 쪽에 있다. `kite devices`를 치고 그 id를 `kite devices revoke`로 끊어라.

이걸 모아 읽으면 장부가 나온다.

폰은 승인 입구일 뿐이다. 그런데 auto 모드 탓에, 실제로 실행되는 대부분은 네 손을 아예 안 지난다. 폰에서 손을 떼면, 짝 지운 세션은 계속 네 맥을 움직인다.

그래서 내 말은 딱 부러진다. Kite를 운영 비밀이나 클라우드 자격증명이나 SSH 개인키가 있는 기계에 올리지 마라. root는 작은 폴더 하나에 못 박아라. 화면 잠금을 걸어라, Kite는 자체 앱 잠금이 없어서 그것에 기대거든. 이건 Kite의 결함이 아니다. 이미 shell을 칠 수 있는 대리자에게 원격 통로 하나 더 얹는 본디 대가다. 주머니 속 그 폰, 이 믿음을 둘 만할까.

## 저자 스스로 아직 아닌 것들도 적었다

README 한 칸을 통째로 비어 있는 것만 모아 적어뒀다.

푸시 알림이 없다. Claude가 끝났나, 너를 기다리나, 알아서 울려주지 않는다. 앱 열고 봐야 한다. 알림 기다리는 줄은 지금 안 통한다. 폰에서 모델이랑 모드도 못 바꾼다. 앱 내 잠금도 없다. 또 하나, 자리 돌아와 `claude --resume` 치면, 폰에서 시작한 대화가 목록에 안 뜨는 경우 있다. 저자가 issue 21에 걸어뒀다.

이 용도에서 찌르는 건 알림 없는 것. 원격 조작기는 만들었는데, 그 원격이 소리가 안 난다.

## 결국 누가 넣어야 하나

넣을 사람. 이미 Claude Code에 돈 내고, 맥에서 긴 작업을 돌리고, 자리를 뜨면서도 다음 승인쯤은 보고 싶다. 폰을 리모컨, 맥을 본체, 그 역할 나누기를 Kite가 준다. 세우긴 가볍고 세 줄로 끝난다.

아직 말 사람. 윈도우나 리눅스뿐인 쪽은 안 된다, 지금은 맥 전용. Claude Code 구독 없는 쪽은 해당 없다, 무료 한도 안 주고 이미 있는 로그인 옮겨줄 뿐. 운영 기계를 내놓겠다면 위 auto 장부 먼저 셈해라.

정 쓸 거면 이렇게 굴러라.

민감한 자격증명 없는 맥 한 대 먼저 고른다. brew로 넣고, `kite pair`를 여분 기기에 붙이고, root는 버려둘 폴더로 좁히고, 승인 흐름이랑 `kite status`, `kite logs` 다 돌아가는 걸 확인한 뒤 일상에 말하라. 폰엔 잠금 걸고, `kite devices revoke`를 익혀둬 잃은 날 딱 끊을 수 있게.

거창한 결론 빼고 말하면, Kite는 어려운 뼈를 노리지 않는다. 작은 틈을 메울 뿐이다. 이미 로그인된 Claude Code에, 폰까지 가는 한 길, 포트랑 내망 안 건드리는 그 길이 없었을 뿐이다. 데몬이랑 Tailcat이 그 길을 깐다. 명령은 공개, 못 하는 데도 README에 적었다. 49 커밋 개인작이 저만큼 솔직히 밑바닥을 까는 일은 드물다. 책상에 묶인 채 얼마나 됐나, brew 한 줄, 안 써볼 이유가 있나.

저장소 `github.com/zhan9san/kite`, Tailcat `github.com/tailscale/tailcat`, V2EX 원글 `v2ex.com/t/1267634`, 전부 원문에서 확인할 수 있다.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/kite-android-remote-claude-code-mac-daemon-tailcat-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

