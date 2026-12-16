---
title: "ilogs：작은 언어 모델을 무손실 압축기로 단조하기 —— 내건 26배는 결국 unzip 그 순간에 갈린다"
description: "Voyage AI의 ilogs는 가지치기한 작은 LM과 압축 엔진을 공동 최적화해, 길고 겹침 많은 agent 로그를 겨냥한다. 공식 블로그는 paq8px -8 대비 26배 빠르고 압축률이 1.4배 좋다고 밝힌다. 나는 그 블로그 전문과 GitHub README, 벤치마킹 기준을 한 줄씩 훑었다. 빠름이 어디서 오는지, 26배가 누구 대비인지, 12.7에서 14.6 비율이 어떻게 만들어졌는지, byte-identical이 푸는 진짜 문제를 이 글에서 가른다."
author: "운영팀"
category: "架构剖析"
pubDate: 2026-12-16
tags:
  - "lossless compression"
  - "LLM"
  - "agent logs"
  - "speculative decoding"
  - "Voyage AI"
  - "paq8px"
featured: true
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/ilogs-llm-lossless-agent-log-compression-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


<img src="https://img.freeaidog.com/images/blog/ilogs-llm-lossless-agent-log-compression-guide.webp" alt="ilogs 무손실 파이프라인과 작은 LM, 그리고 unzip의 벽" />

agent 로그는 생각보다 빨리 불어난다. README에서 Voyage AI는 그 HuggingFace 사건을 직접 짚는다. 사고 하나가 petabytes급 agent trace를 쏟아냈다고. 감사하고 누가 코드를 망쳤는지 짚으려면 일단 로그를 남겨야 한다. 그런데 남기는 건 곧 저장비용을 남기는 일이다. gzip이나 zstd도 이 겹침 많은 텍스트를 어느 정도 줄인다. 언어 모델은 더 세게 짓누른다. 문제는 속도다. GB당 몇 시간이면, 카드까지 태운다. ilogs는 그 LLM 무손실 압축을 쓸 만한 급으로 끌어내리려고 나왔다.

먼저 내가 뭘 했부터 밝힌다. 15일짜리 블로그 전문을 다 읽었고, `github.com/voyage-ai/ilogs`의 README·라이선스·모델 정보를 까봤다. 다만 `pip install ilogs`는 하지 않았다. 내 로그를 압축하지도 않았고, 그 26배를 재현하지도 않았다. 아래 나오는 26배·1.4배·12.7·14.6은 전부 저자 블로그와 문서가 스스로 밝힌 수치다. 내 몫은 쪼개서 설명하는 것이지 보증하는 게 아니다.

## 장부가 어떻게 맞는가

흔한 LLM 압축 발상은 별게 아니다. 모델이 다음 토큰의 확률 분포를 예측하고, 산술 코딩이 실제 텍스트를 그 확률대로 비트로 싸맨다. 예측이 맞을수록 부호가 짧아진다. 큰 모델이 사전식 방식을 이기는 이유가 여기 있다.

막히는 건 복원이다. 무손실이라 받는 쪽은 모든 바이트를 한 치 틀림없이 되살려야 한다. 그래서 unzip에서는 모델이 토큰을 하나씩 순서대로 뱉을 수밖에. 태생이 직렬인데, 왜 병렬이 안 되는 건가? 블로그도 딱 잘라 말한다, naive한 방식은 decoding one token at a time라고. 느림은 바로 그 숨 한 번에 걸려 있다.

ilogs가 unzip에 발을 들일 수 있는 건 세 가지가 겹쳐서다. 하나만 딱 빼면 통할까? 안 된다. 근본은 먼저 모델을 작게 만드는 것. 큰 모델은 한 스텝이 비싸서, 그 뒤에 아무리 병렬화해도 새는 양동이에 물 붓기다. README의 `imodels/ilogs-lm`은 직접 가지치기하고 되살려 단 작은 LM이고, 첫 실행 때 내려받는다. 모델이 작아져야 speculation이 뜻을 갖는다 —— 원래 토큰 하나씩 순서로 뱉던 걸, 이제는 앞으로 미리 덩어리로 찍고 맞으면 채택한다. 마지막 겹은 모델과 엔진의 공동 최적화. 시간을 깎을 때 압축률까지 같이 무너뜨리지 않으려는 노림수다. 이 셋은 더셈이 아니라 곱셈이다.

맞붙인 기준선은 paq8px의 `-8` 단계. 고전 무손실 압축에서 느림으로 이름난 강자라, 압축률은 높지만 돌리면 시간 단위다. 보고된 숫자는 26배 빠르고 압축이 1.4배 낫다, 재는 건 agent 로그와 Wikipedia. 여기에 별도표가 따라야 한다. 26배는 애초에 터무니없이 느린 paq8px 대비이지, zstd 대비가 아니다. 게다가 블로그 스스로 한 줄 붙인다 — Times are estimates. 모든 방식은 8코어 16스레드, 언어 모델 계통엔 H100을 한 장 더 얹었다. 추정이지 실측이 아니다. gzip 점수와 도돌이켜 세우는 게 공정할까?

## 비율은 작은 표본에서 늘려 잡은 값

1GB를 실제로 다 흘려 재진 않았다. eval set을 짜서, 긴 coding session 6개를 OpenCode·Claude Code·Codex로 고르게 나누고, Wikipedia를 8조각, 조각당 대략 1MB. Wikipedia는 총량의 4분의 1. 거기서 1GB로 늘려잡는다. 나는 여기서 잠깐 멈췄다. 1MB급 표본을 GB급으로 늘리면, 압축률이 선에 올라탈까? 겹침 많은 로그는 스케일이 클수록 한계수익이 줄어든다. 이 대목은 본문에서 안 풀었다. 약한 고리로 봐도 된다.

README는 체감되는 비율을 준다. 기본 단계 압축률 12.7, `--long`이면 14.6, 대가는 약 7배 느림.

```bash
pip install ilogs
ilogs app.log                    # app.log.ilog를 쓰고 app.log는 남긴다
ilogs --long app.log             # 비율은 높지만 약 7x 느림
ilogs --list app.log.ilog        # 쓴 모델·크기·비율 표시
```

평가는 두 편과도 겨룬다 —— 고전 압축기와 신경 압축기 17종. 신경 쪽은 대개 사전학습 모델에 산술 코더를 얹고, 일부는 압축하면서 학습한다. 어느 쪽이 값어치일까? ilogs는 pareto 개선을 자처한다 —— 같은 시간에 더 나은 비율, 같은 비율에 더 빠름. 일반화를 보여주는 건 Loghub 짝이다. 시스템 로그 14종 중 약 10종은 학습 때 못 본 것. 못 본 것도 정말 압축이 될까? 여기서야 비로소 실력이 판가름 난다.

## byte-identical이 감사 라운드에 앉는 근거

byte-identical은 진짜다. README가 딱 못 박는다. NVIDIA 카드에 약 12GB 여유, Apple 실리콘 GPU, 혹은 순수 CPU. 세 환경이 뽑아내는 아카이브가 바이트 단위로 완전히 같다. Mac 쪽은 M5 Max 48GB로 재서, 써낸 archive가 H100과 까탈 하나 없다. 반면 tufazip, ts_zip, NNCP, Yan 같은 기준선들은 애초에 Mac에서 안 돈다.

왜 이게 밑천이 되나. 무손실 압축의 최악은 '다른 기계에서 풀면 다르게 나오는' 것. 특히 감사 로그로 찍어두려면, 몇 해 뒤 다른 기계로 되살릴 때 한 바이트만 달라도 사슬 전체가 죽는다. CPU 길은 exact하지만 very slow로 표기해 둔다 —— 결국 '누구나, 느리더라도 되살릴 수 있다'는 안전판을 하나 깔아둔 셈이다.

감사 라인에 넣으려면, 방어책은 충분한가? 매 프레임마다 길이 검사랑 CRC32를 통과한다. `--verify`는 아카이브를 쓰기 전에 스스로 풀어서 대조하고, `--rm`과 함께면 기본으로 켜진다. `ilogs --doctor`는 한 기계가 아카이브를 정확히 재현하는지 점검한다. 텍스트는 모델로, 바이너리나 아주 작은 입력은 그대로 xz로 빠진다. 모든 입력을 모델에 밀어넣는다고는 안 했다 —— 실제로 뭘 모델에 못 넣나?

```text
assert ilogs.decompress(ilogs.compress(raw)) == raw
# 매 프레임 length + CRC32 · --verify 쓰기 전 복원 대조 · --doctor 기계 간 일치 검증
```

## 탈까 물러날까, 경계를 여기

먼저 문턱을 본다. 이건 'GPU나 Apple 칩으로 압축률을 사는' 노선이다. 본판을 CPU로 돌리면 README가 스스로 very slow라 썼다. 수백 GB의 agent 로그가 쌓이면, 아낀 저장은 CPU 시간으로 되돌려 낸다. 이 장부는 오프라인 냉 로그 보관에선 값어치 있고, 즉시 검색해야 하는 더운 로그엔 억지로 얹지 마라. Apache-2.0, Python 3.11+, torch 2.5+. README에 status: Early research, 저장소 별은 23개. 초기 연구물이지, 성숙한 도구란 말은 안 된다.

내가 안 한 부분을 다시 짚는다. 설치·실행·내 로그 압축·26배와 1.4배 재현, 하나도 안 했다. 내가 믿는 건 두 가지. LLM 무손실 압축을 'GB당 몇 시간'이라는 못 쓸 급에서 아래로 눌러놨다는 것, 그리고 byte-identical이라는 공학 약속에 무게가 실린다는 것. 둘은 방법론 쪽이라 제 재현에 의존하지 않는다. 그 구체적인 배수는 네 기계에서 나와야 비로소 수치가 된다.

agent 로그로 디스크가 터질 것 같다면, 진짜 trace 한 줄은 써볼 값어치가 있다. 쓰기 전에 하나를 정리해라 —— 네 디스크에서 막히는 게 저장공간인가, GPU 시간인가. 해법이 완전히 다르다. 먼저 `--long`은 빼고 기본 단계를 돌린다. 그다음 `ilogs --doctor`로 네 기계가 바이트를 정확히 되살리는지 확인하고, 맞아야 규모 얘기를 꺼낸다. 실전에선 첫 토큰에 모델 로드 값이 붙는다. 12GB VRAM이나 Apple GPU가 문서의 쾌적권. 얇은 노트북 CPU뿐이면 zstd로 물러나는 게 현실적이다. 절약될진 네가 직접 곱해봐 —— 로그량에 12.7이나 14.6을 곱하고, unzip이 잡아먹는 GPU 시간을 빼면 된다. 블로그의 배수는 셈이 아니다, 네 기계의 숫자가 셈이다.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/ilogs-llm-lossless-agent-log-compression-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

