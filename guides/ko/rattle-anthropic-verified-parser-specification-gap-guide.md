---
title: "Anthropic 의 Rattle 은 parser 를 종단 검증이라 하지만, 이튿날 버그 셋이 나왔다——검증은 뭘 검증한 건가"
description: "Anthropic 이 12 월 17 일에 Rattle 을 공개했다. Rust 같은 의존형 언어로, 파는 건 종단 정확성 형식 검증에 컴파일의 O3 백엔드까지 자체로 검증했다며 하루에 1.3 만 별을 찍었다. 이튿날 누군가 그 문법에 정상으로 보이는 파일을 거르는 버그가 셋 있다고 올렸다. 나는 README 를 읽고 그 글을 조항별로 따라가고 HN 의 644 점 스레드도 뒤졌다. 제일 흥미로운 건 버그 유무가 아니다. README 스스로 소스에서 중간표현까지 구간은 trusted 라고 적었다는 점이다."
author: "운영팀"
pubDate: 2026-12-19
category: 架构剖析
tags: ["rattle", "anthropic", "formal-verification", "dependently-typed", "parser"]
lang: ko
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/rattle-anthropic-verified-parser-specification-gap-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


## 하루에 1.3 만 별, 이튿날 버그 셋

12 월 17 일, Anthropic 이 Rattle 을 열었다. Apache-2.0, 하루에 13406 별, 781 fork. 첫 줄 정위는 이렇다. Rust 같은 의존형 언어.

판이 단단하다. 함수는 requires 와 ensures 로 계약을 적고, 컴파일은 실행 바이트까지 따라가 증명한다. O3 백엔드조차 자체로 얹어 LLVM O3 에 견준다. 노린 건 debug 빌드를 Rust 보다 10 배 빠르게, 한 줄 고쳐 100 밀리초 미만에 바이너리 뽑기.

이걸 굳이 헐어보는 까닭은 뭘까. Anthropic 이 야심을 크게 적었고, 하필 오래된 물음의 제일 아픈 지점에 발을 걸었다. 검증이라 자칭한 것에 아직도 버그가 있을 수 있나.

있다. 이튿날 누가 찾았다.

specification-derived compiler development 을 하는 modulovalue 가 12 월 18 일에 글을 올렸다. 제목이 곧다. Anthropic 의 검증된 Rattle parser 의 버그 셋. 나는 하나씩 따라갔다. 셋은 이렇다.

- 문자 리터럴 앞에 allow 힌트 속성을 놓으면 match 통째가 깨진다. 같은 힌트를 숫자 앞에 놓으면 멀쩡하다.
- spec 이란 이름의 trait. spec 은 딴 데선 평범한 이름인데 앞자리에서만 계약 키워드가 된다. 이것을 마지막 bound 에 놓고 그 뒤에 bound 를 하나 더 붙이면, trait 선언이 깨진다.
- bounds 뒤에 for 로 시작하는 target 계약 절을 쓴다. 파서가 그것을 다른 higher-ranked bound 로 삼켜 파일이 거절된다. bounds 없는 자리로 옮기면 또 돈다.

셋 다 control 이 딸린다. 토큰 몇 개만 바꾸면 거절당던 게 통과한다. 이 세부사항은 지어낼 수 없다. 누가 진짜 문법을 들이밀어 본 것이다.

<img src="https://img.freeaidog.com/images/blog/rattle-anthropic-verified-parser-specification-gap-guide.webp" alt="검증은 코드와 규격의 일치만 잠그고 규격과 의도는 못 잠근다" />

## 검증됐는데 버그, 이게 모순인가

곧이 곧대로 넘어가긴 이르다. 여기엔 버그보다 값진 얘기가 있다.

검증됐다는 도대체 뭘 검증하나. 나는 README 와 그 글을 짚어보다 납득했다. modulovalue 의 말이 곧다. Rattle 이 증명하는 건 parser 가 자기 specification 과 맞다는 것, 그리고 그 specification 은 실행 가능한 프로그램으로 쓴 문법이다. 증명은 서고 parser 도 정말 규격대로 돈다. 다만 규격이 적은 뜻과, 쓴 사람이 머릿 노린 뜻이 조금 어긋난다. 거절되는 프로그램은 정의상 Rattle 이 아니다.

그러면 책임은 어디에 있나. 파서가 틀린 건가, 규격이 애초 새는 건가. 엄밀히는 파서가 안 틀렸다. 규격이 저자가 노린 문법 경계를 다 못 적었을 뿐이다.

그는 수학자의 옛 사자 잡는 농담을 끈다. 작은 우리를 만들고, 제가 그 안에 들어가고, 그러고는 세상의 나머지를 우리 밖으로 정의한다. 그러면 사자는 우리 안, 나는 밖. Rattle 의 정확성 증명이 좀 이 냄새다. 증명할 것을 닫힌 정의 안에 가두고, 울 밖은 안 건드린다.

그리고 Rattle 스레 README 에서 이 층을 꽤 솔직히 적었다. 나는 한 줄에서 손이 멈췄다. 이렇게 적혀 있다. surface language 는 아직 의미론이 정의돼 있지 않다, 그러니**소스에서 중간표현 MIR 로 내리는 구간은 trusted**다. 저들이 쓴 말이다. 전 구간을 증명했다곤 안 한다. threat model 이란 문서까지 따로 두고 trusted base 와 아는 구멍을 나열한다.

여길 똑바로 짚어야 한다. Anthropic 은 거짓말 안 했다. 경계를 표시했다. README 에 명문으로. 오해를 부르는 건 formally verified parser 라는 간판 그 자체다. 평범한 사람은 검증됐다 세 글자를 보고, 이건 버그 없겠거니 뜬다. 하지만 그게 실제로 채워주는 건 고작——코드가 내가 적은 규격에 맞는다, 그 선까지.

이 둘이 얼마나 먼가. 검증은 말한 걸 지키는 걸 보증한다. 말이 노린 그대로인지는 보증 못 한다.

## 애초에 굴러가는 걸 쓰면 되지 않나

흠만 잡으면 편파가 된다. 반대 면도 얹어야 일방 때리기가 안 된다.

HN 의 644 점, 댓글 300 여 개에서 pjmlp 가 날카롭게 물었다. 말하길, 정말 영리했다면 Anthropic 은 하나도 자체로 안 만들고 Lean, Dafny, Idris, FStar 를 쓰면 됐다. 의존형과 형식 검증은 Rattle 보다 훨씬 오래됐다. 다만 그러면 화제를 놓친다, 고. 게다가 굴러가는 것도 저마다 약점이 있어, bigint 를 안 다루는 게 있고, 코드 생성이 C 나 C++ 백엔드로 떨어지는 게 있다. 그러니 이번 건은 Rust 물살을 타는 면이 적잖다, 고.

이 모자를 씌울지는 내가 정할 게 아니다. 다만 반대 읽기도 놓자. saagarjha 는 정반대로 읽는다. 좋은 신호다, Rust 가 주는 정확성 보증이 Anthropic 에게 부족해 스스로 위를 얹으려는 거라고. 게다가 창고 규모도 장표가 아니다. AnTT 쪽은 Lean 의 Mathlib 을 거의 통째로 옮겨 라이브러리로 만들고 23 만 개 정리를 번역·검사했다고 건다. x86-model 쪽은 형식 모델 위에서 Linux, GCC, nginx, Doom 을 돌린다.

또 하나, 기술 설전보다 설명력이 있다고 본 장사 셈이 있다. Cornell 의 abirich 가 한 마디로 깠다. Claude 가 Rust 컴파일을 마냥 안 기다리면 더 많은 토큰을 뱉어 더 많은 코드를 쓴다. 컴파일러가 거기 걸리는 건 Anthropic 에게 남는 장사가 아니라고.

음모론인가? 나는 대신 단정하지 않는다. 다만 이건 왜 거대 모델 만드는 회사가 검증 붙은 언어를 만드나, 를 잇는다. README 에 그 전망도 적혀 있다. LLM 이 코드 대부분을 쓸 시절엔 형식 검증이 정확성과 안전의 핵심 기술이라고.

덤으로 눈치챈 세부. 그들은 그 의존형 이론과 증명기를 AnTT 로 이름지었다. ant 는 개미, Anthropic 의 ant 와 걸친다. 그 작명 놀음이 오히려, 이건 공들여 포장한 공개가 아니냐, 하고 눈을 하나 더 뜨게 한다.

## 내 생각

나는 Rattle 을 영업 거품이라 안 본다. 반대로 누명이라지도 않는다. 실력이 있는 언어다. LLM 이 쓴 코드를, 기계가 옳고 그름을 판할 틀에 밀어넣는 것——AI 가 코드를 대량으로 쓰는 지금 이 방향은 옳다. 뒤좇는 대개보다 실하다.

다만 검증됐다는 세 글자의, 더할 나쁜 없는 반면교사이기도 하다. modulovalue 의 셋은 정리 하나도 엎지 않았다. 엎은 건, 검증됐다는 독자의 상상이었다.

검증은 프로그램이 규격에 맞음을 잠근다. 규격이 의도에 맞음은 못 잠근다. Rattle 스스로 소스에서 MIR 구간을 trusted 로 적었다. trusted base 를 문서에 싣도록 정직한 창고는, 그 자체로 전 구간 종단 검증이 얼마나 힘든지를 보여준다. 검증 만드는 사람조차 README 에서 다 검증했단 소리를 못 할 만큼.

pjmlp 의 화제편승론이랑, saagarjha 의 보증부족론이랑, 나는 억지로 화해시키지 않는다. 판단은 한 문장. 방향은 옳고 규모는 진짜, 다만 검증을 통행증 삼는 건 오독이고, 그 오독의 절반은 자기 간판이 심어준 암시다. 이걸 좇으려면 README 의 종단 정확성 한 줄에서 멈추지 마라. 38 행의, 전면부 컴파일은 trusted 라고 쓴 데로 곧장 날아가라. 진짜 말이 거기 떨어져 있다.

셋의 내막은 modulovalue 글이 나보다 상세하고, README 38 행도 거기 그대로 있다. 정말 따질 거면, Rattle 이 다 증명했나, 아니면 어딘가를 슬쩍 신뢰로 돌렸나. 답은 창고 안에 있다. 거기 읽는 게 나보다 빠르다.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/rattle-anthropic-verified-parser-specification-gap-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

