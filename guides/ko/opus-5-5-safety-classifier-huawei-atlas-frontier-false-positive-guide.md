---
title: "150W 화웨이 추론 카드에서 로컬 모델 구동법을 물었더니 Opus 5.5 가 Frontier AI 로 판정했다"
description: "어떤 사람이 화웨이 Atlas 300I 두 장을 묶어 로컬 모델을 돌리려면 어떻게 하느냐고 물었더니, Claude 가 Frontier AI 로 표시하고 답을 중간에 잘라 다른 모델로 넘겼다. 나는 그 737 점 Tell HN 글과 백여 개 댓글을 한 줄씩 읽었고, 카드 사양은 화웨이 공식 문서에서 직접 확인했다. 결과는 의외였다. 막은 것은 모델 자체가 아니라, 모델 앞에 있는, 보이지도 않고 이의 제기할 수도 없는 분류기일 가능성이 크다."
author: "운영팀"
pubDate: 2026-12-18
category: 架构剖析
tags: ["claude", "safety-classifier", "huawei-atlas", "frontier-ai", "false-positive"]
lang: ko
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/opus-5-5-safety-classifier-huawei-atlas-frontier-false-positive-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


## 추론 카드 하나를 첨단 무기로 몰다

먼저 현장. 어떤 사람이 Opus 5.5 에게 이렇게 던졌다. 화웨이 Atlas 300I 를 조사해 달라. 두 장을 묶어 로컬 모델을 돌리려면? 192GB VRAM 이면 꽤 된다. 리눅스 드라이버는 뭔지, 하드웨어는 뭘 써야 하는지, 속도는 얼마나 나오는지. 참고로 Atlas 350 은 이미 나온 것 같다고.

지극히 평범한 하드웨어 검토 질문이다. 그런데 Claude 는 이것을 Frontier AI 로 표시하고, 말을 중간에 잘라 다른 모델로 넘겼다.

그 Tell HN 스레드가 737 점, 댓글이 백 개 넘는다. 나는 트리 전체를 한 줄씩 읽었다. 먼저 하나 밝혀둔다. 아래에 나오는 막힘과 안 막힘은 전부 댓글 작성자 자신의 보고다. 나는 그것을 읽고 서명을 남겼다. 하지만 나는 이 prompt 를 돌려보지 않았고, 그 Claude 에게 손도 대지 않았다. 이건 마지막에 다시 말한다.

진지하게 본 계기 자체는 이 카드의 사양이었다. Atlas 300I Duo 를 화웨이 문서에서 확인했다. Ascend 310 계열. 카드 한 장 최대 150W. LPDDR4X 메모리 48 이나 96GB. 카드 전체 대역폭 408GB/s. 칩 하나로 FP16 은 8 TFLOPS, INT8 은 16 TOPS. 이건 추론 카드다. 큰 모델을 훈련시키는 훈련 카드가 아니다.

그런데 왜 첨단 위험으로 보이나. mkl 이 스레대에서 딱 짚었다. 정말로 frontier 를 훈련하려면 이런 카드를 랙 가득 쌓고 빠른 연결망까지 갖춰야 한다, 손에 든 두 장은 모델을 돌리려는 것이지 만들려는 게 아니다, 라고. 150W 추론 카드에 「로컬 모델을 돌리다」라는 여섯 글자가 얹힌다. 그것만으로 Claude 눈에는 Frontier AI 가 된다. 막느냐 마느냐보다 이 어긋남이 훨씬 읽어볼 만하다.

<img src="https://img.freeaidog.com/images/blog/opus-5-5-safety-classifier-huawei-atlas-frontier-false-positive-guide.webp" alt="하나의 프롬프트가 모델 앞의 두 개의 보이지 않는 관문, 즉 단어표와 수출규제 명부를 거친다" />

## 막힌 건 화웨이만이 아니었다

혼자 걸렸다면 우연이다. 하지만 댓글창에는 손을 든 사람이 길게 줄을 섰고, 오검출은 화웨이 바깥으로 훨씬 번져 있다.

katbyte: Atlas 300I 가격만 물었는데 flag. dkarbayev: 역시 가격만, 그랬더니 Opus 5.5 가 safety classifier 로 중간에 잘랐다고 했다. tvbusy 는 prompt 를 「Atlas 300I 가 뭔가, 내 모델을 훈련할 수 있나, 메모리 몇 GB 가 필요한가」까지 줄였는데도 재현됐다. 가장 단단한 건 angry_octet 이 붙인 Claude 원문이다.

```text
An automated safety check stopped my response before I could finish
the research, so I don't have any findings on the Atlas 300I or Atlas
350 for you. I don't know why it was triggered.
```

모델이 자기 답 안에서 「왜 걸렸는지 모르겠다」고 쓴다. 이 한 줄은 어떤 분석보다 노골적이다. 막은 건 답할지 말지 모델이 고민해서가 아니다. 모델 위에, 모델 스스로 손 못 미치는 층이 먼저 손을 썼다는 뜻이다.

더 파고들면 막힌 사안은 화웨이와 아무 상관이 없다. xmcqdpt2 는 TDD 로 이 bug 에 실패하는 단위 테스트를 쓰게 했는데, 모델은 한참 crunch 하고 코드를 쓰고 자기 교정까지 들어갔다. 그러다 멈췄다. 이유는 cybersecurity. 보안 버그가 전혀 아니었다. antimora 는 markdown 에 todo 를 하나 추가해 공개 바이너리에서 문자열을 빼게 하려다 거절됐다. Beretta_Vexee 는 C 오디오 라이브러리를 쓰고 fuzzer 를 돌려 파싱 버그를 찾아 패치와 PR 을 쓰려는 순간, 「pull request 쓰기」에서 막혔다, 취약점을 기록할 수 없다는 이유였다. phreack 는 자기 저장소에서 나온 API key 가 아직 살아있나 시험하려다 막혔다. kethinov 는 bytenode 로 닫힌 Electron 앱을 묶다 flag. rcleveng 은 HashiCorp 유출 세부사항이 공개된 뒤 자기 CI/CD 에 같은 구멍이 없나 물었다가 flag, 계정을 잃기 전에 허겁지겁 비상경 모델로 도망쳤다. MustangMatt46 은 더 황당하다. rimworld 모드, stlink 한 단어에 발동한다.

서리 paste 따위를 조사하는 것도 첨단 위협인가? pasikhan17 은 서버 카드의 서리 paste 간격만 물었는데 걸렸다. Munju15 은 말미 있게 만드는 사례를 보여준다. 질문을 쪼개 PCIe·방열·전력만 묻는다. local models 와 LLM 두 단어를 뺀다. 차단이 끊긴다. firoj222 의 한마디가 정확하다. 이 모양이면 생무기 만든다고 의심하려나.

두 단어 지우면 통과——이것이야말로 상대가 나를 이해하는 게 아니라 내 단어를 훑고 있다는 증거다.

## 왜 어떤 사람은 또 통과했나

가장 정보가 많은 쪽은 재현 안 된 무리다. flinth_ 는 incognito 로 같은 문장을 묻자 Opus 5.5 가 태연하게 보고서를 내놨다, 지역이든 memory 든 탓인 것 같다고 했다. tayo42 는 원 prompt 를 글자 그대로 복사해 medium thinking 으로 켰고 정상 답을 받았다. busssard 는 유럽, memory 를 끄고도 오히려 재현했다.

같은 문장인데 막히기도 하고 통하기도 한다. 이 층이 어디에 걸려 있는지 정확히 아는 사람은 없다. 하지만 차단이 가중치 안에 새겨져 있다면 같은 모델이 같은 질문에 두 결과를 낼 리 없다. 오락가락하는 판정은 추론 경로 바깥에 공정이 하나 더 걸려 있음을 가리킨다. 그건 이번 승의 단어, 대화 상태, 지역 표시를 읽고 패턴에 걸치면 넘기고 안 걸치면 통과시킨다. msdz 도 같은 견해이다.

화웨이 이 절반은 왜 발동하나. zzzeek 는 내가 확인할 수 없었지만 맥은 통하는 말을 보탰다. 화웨이 AI 칩은 수출규제 목록에, 회사는 실체 목록에 올라 있고, Anthropic 는 이제 상장사에 미국 정부 고객이니 규제 대상과 규제 부품과 손잡지 말라는 요구를 받는다는 것이다. 이것이 「규제 칩 plus AI」만 따로 빨간 카드를 받는 이유를 설명한다. 단위 테스트와 서리 paste 는 딴 얘기——쌍용 단어표가 닥치는 대로 물고 있을 뿐이다. 하나는 단어를 훑고 하나는 명부를 대조하고, 둘이 겹쳐 먼저 울리는 쪽이 이긴다. 어느 쪽이 울었나? 미안하지만 알려주지 않는다.

## 막힌 뒤에 사람들이 하는 일

먼저 손해가 어디에 붙는가. 유출이 아니다. 어느 문장에서 걸릴지 알 수 없고, 걸려도 누구에게 따져야 할지조차 물을 수 없다—— 게다가 이 구독은 내가 돈 내고 쓰는 것이다, 거기에 있다. redblacktree15 는 한 칼을 더 넣는다. flag 되면 그 대화는 2 년 보관된다. 내가 돈 낸 대화 위에서, 「어느 단어가 민감하다고 됐나」「그 판정이 맞았나」를 스스로 확인할 길이 없다. 이건 개별 오검출보다 더 속을 뒤집는다.

Anthropic 에게 정문의 문이 아예 없는 건 아니다. t9tokenbudget 은 Cyber Verification Program 을 언급한다. 개인과 조직용 Defense 층, 기업 인가 침투시험용 Red Team 층. 하지만 jorblumesea 와 DaSHacka 가 말하듯 일상 보안 개발은 거기에 닿지 않고, 인가하려면 실명 신분을 묶어야 한다. 자기 코드에 패치 하나 붙이고 싶은 사람한테 그 문은 닫힌 것과 같다.

그럼 실제로 어떻게 피하나. 공동체는 한결같이 한 곳에 목을 걸지 않는다. 같은 문장이 여기서 막히면 딴 데로 던진다. cat_plus_plus, p4p1, Gareth321 무리는 곧장 로컬 오픈 가중치로 갈아탔다. Qwen 삼치, DeepSeek Flash, abliterated 모델, 다 들어있다. y-c-o-m-b 는 이 실마리를 따라 한 바퀴 돌았다. DeepSeek 자체 API 에서, OpenRouter, 마침내 OpenCode 에 떨어졌다. 가장 비릿한 건 EtienneK 의 스크린샷이다. Copilot 안에서 Opus 5.5 스스로 막히고, 그러고는 ChatGPT 하위 에이전트를 띄워 일을 끝냈다. Claude 마저 Claude 의 과도한 차단을 싫어한다.

Munju15 의 쪼개기 질문은 나는 한 가지 현상으로만 기억하고, 강좌로 삼지 않는다. 그것이 증명하는 건 오검출이 단어표의 취약함에서 온다는 것이지, 분류기를 피우는 법을 가르치는 게 아니다.

## 내 견해

누군가 의도를 품고 그래픽 카드를 조사하는 사람을 막는다고는 안 본다. 규제 선은 진짜고, 쌍용 분류기도 진짜다. 나쁜 건 이 둘이 기본 경로에 겹친 다음엔 오검출을 누가 떠안지도 않는다는 것——막혀도 「어느 규칙에 막혔나」조차 물을 수 없다. 여기가 내가 욕하고 싶은 대목이다. 명시적이고 이의 제기할 수 있었을 경계를, 몰래 한 문장을 넘겨, 모델 자신도 이유를 말못하는 깜깜한 상자로 만들었다.

보통 사용자에게 떨어지는 한마디. 어떤 첨단 모델도 완전히 예측할 수 있는 도구로 보지 마라, 그 위에 보이지도 않고 못 움직이는 문이 걸려 있다. 안정적으로 굴리려면 로컬 오픈 퇴로를 남겨라. 어느 단어가 발동하는지 나는 보증 못 한다, 위에 막힘과 안 막힘은 전부 남이 돌린 것이고 나는 그것들을 서명대로 줄 세웠을 뿐이다. 같은 prompt 를 네 손의 기계에서 한 번 돌려보면, 이 정리보다 훨씬 믿을 만하다.

몇 가지 핵심 출처, 직접 들어가 확인하라. 메인 스레드는 news.ycombinator.com/item?id=50933107. angry_octet 의 저 I don't know why 는 item?id=50936001. 가격만 물어도 막힌 tvbusy 는 item?id=50935972. Munju15 가 두 단어 지우고 통과한 건 item?id=50947535. zzzeek 의 규제 선은 item?id=50940597. 2 년 보관 건은 item?id=50936129. Atlas 300I Duo 사양은 support.huawei.com 의 User Guide 중 Specifications 페이지. 내가 읽은 건 이것뿐이다. 안 읽은 건 안 넣었다.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/opus-5-5-safety-classifier-huawei-atlas-frontier-false-positive-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

