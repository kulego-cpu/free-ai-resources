---
title: "Stem Fission은 분리기를 자기지도 음악 기반 모델에 물렸다——4GB VRAM에서 돌아간다"
description: "Meta가 공개한 Stem Fission은 MUSDB18-HQ 4트랙에서 평균 cSDR 14.97 dB, 네 개 트랙 모두 기존의 공개된 학술 기준선과 상용 제품을 앞선다고 주장한다. README, HF 모델 카드, arXiv 초록, 소스를 줄줄이 대조해 보니 급소는 PupuM2D라는 자기지도 기반 모델이었고, 작은 444M 모델은 4GB VRAM으로 온디바이스 분리를 표방했다."
pubDate: 2026-12-29
author: "운영팀"
category: "架构剖析"
lang: ko
tags: ["Stem-Fission", "Music-Source-Separation", "Meta", "Open-Weights", "Local-AI", "PupuM2D"]
featured: true
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/stem-fission-meta-open-weights-4gb-vram-music-separation-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


<img src="https://img.freeaidog.com/images/blog/stem-fission-self-supervised-architecture.webp" alt="Stem Fission 파이프라인, MUSDB18-HQ cSDR 막대, 세 단계 체크포인트" />

Meta가 이번 주 Stem Fission을 오픈소스로 냈다. 한마디로 '로컬 보컬 추출' 판을 다시 짜겠다는 선언이다. 초록이 아주 과감하다. MUSDB18-HQ 4트랙에서 평균 cSDR 14.97 dB, 네 트랙 모두 예전에 공개된 학술 기준선이며 상용 제품이며 다 앞선다는 것. 귀로 듣는 블라인드 평가에서는 분리 결과가 실제 원본 줄거리와 거의 동급이었다고 한다. 큰소리다. 그런데 코드에 가중치, 인코더까지 전부 MIT다. 작은 쪽은 444M뿐이고, 4GB VRAM에 얹는다고 내걸었다. 이 수치들은 논문, HF 카드, 소스, 그리고 저자가 HN에 남긴 답까지 하나씩 대조해 봤다. 다 추적된다.

## 급소는 PupuM2D다

평범한 음악 분리감독학습은 정석대로 간다. 믹싱과 깨끗한 분리 트랙을 짝지어 잔뜩 모아 학습하는 식이다. 막히는 지점은 물리적이다. 분리 마스터가 붙은 고품질 다중 트랙은 귀한 반면, 원본 믹싱만은 웹에 넘친다. 그 벽이 줄곧 서 있다.

Stem Fission은 벽에 정면으로 부딪히지 않는다. 돌아간다. 먼저 자기지도 음악 기반 모델 PupuM2D를, 분리 라벨 하나 없는 방대한 노래로 사전학습시킨다. 그다음 분리기를 이 기반이 뽑아낸 특징에 condition 건다. 복잡하게 들리지만 한 문장이다. 노래는 잔뜩 들었지만 어떻게 쪼개는지는 아무도 가르쳐주지 않은 표현이, 쪼개는 법은 알되 노래는 별로 못 들어본 분리 헤드를 이끈다.

Ablation도 실제로 돌렸다. 백본, 인코더 규모, 대역 수, 시간 문맥을 하나씩 바꿔가며 쟀다. 부록 표가 길어서 나는 중간에 훑다 말았다. 하지만 방향은 읽힌다. 최신이라 자칭하는 밑천은 이 '자기지도 표현을 지도 과제에 흘려넣는' 노선이지, 모델을 무작정 키운 데 있지 않다. 왜 새 기준이라 부를 수 있나. 라벨 붙은 분리 트랙은 귀하는데 라벨 없는 믹싱은 누구나 긁을 수 있고, 여기서는 긁을 수 있는 쪽에 힘을 쏟았기 때문이다.

## cSDR 그 숫자들을 줄씩 확인했다

초록은 MUSDB18-HQ 4트랙 기준이다. 구전되면서 부풀려지기 전에, 숫자는 그대로 옮겨 적는다:

```text
평균 cSDR: 14.97 dB
보컬 15.30 / 드럼 16.84 / 베이스 15.68 / 기타 12.05
가장 엄격한 joint museval 기준으로도 14.48 dB
저자 주장: 각 트랙 모두 기존 공개 학술 기준선과 상용을 상회
```

베이스 15.68은 보컬보다 낮아 보인다. 이 트랙을 못 만든 건가? 아니다. `other`는 MUSDB에서 원래 제일 어려운 축이라 12.05에 그쳤다. 네 트랙을 서로 견주는 건 별 의미가 없고, 진짜 볼 건 같은 기준에서 남들이 보고한 값보다 몇 dB 올랐느냐다. 저자는 Reuben Dunn 등 다섯, 논문 제목은 `Source Separation Using Pre-learned Embeddings`. HF 카드에서 한 줄 확인했다. 인코더 가중치는 PupuM2D에서 파생됐고 이것도 MIT로 나온다.

## 온디바이스, 그 작은 카드로 도는가

내가 진짜 궁금한 지점이다. HF 카드는 세 단계를 낱낱이 펼쳐 놓았다:

```text
v1-Large   1034M  저장 4.1GB  bf16 기준 VRAM 약 7GB   기본
v1-Small    444M  저장 1.8GB  bf16 기준 VRAM 약 4GB   Large보다 약 40배 빠름
dereverb    909M  저장 3.6GB  입력은 이미 분리된 보컬, 잔울림을 벗김
```

쓰기는 명령 한 줄이다. 나는 `uv`를 쓴다. 없으면 README의 `pip install git+` 저 줄도 된다:

```bash
# Python 3.11 이상, README는 GPU를 강하게 권한다고 명시
uv tool install --python 3.12 git+https://github.com/facebookresearch/stem-fission

stem-fission song.wav                              # 보컬/드럼/베이스/기타로 분리
stem-fission one.flac --stems vocals --quality medium
stem-fission song.wav --model v1-Small --device cuda --output-dir stems
```

소스를 뒤지면 진입점은 `stem_fission.cli:main`이다. `--stems`, `--quality`, `--model`, `--device`, `--output-dir` 다 맞물린다. `--device`가 있다는 건 기본은 CUDA에 놓되 다른 곳으로 돌릴 구석을 남겼다는 뜻이다.

하나 짚고 갈 구멍이 있다. README는 "WAV는 그대로 되고, Flac·Mp3만 TorchCodec 시스템 라이브러리가 필요하다"고 쓴다. 그런데 `pyproject.toml`을 보면 `torchcodec>=1.0`이 기본 의존성에 못 박혀 있다. WAV만 먹여도 설치할 때 못 피한다. "그대로 된다"는 말은 현실보다 지나치게 단정하다. README 바깥을 안 읽으면 이 어긋남은 안 보인다.

VRAM 숫자도 그대로 믿지 말자. bf16 기준 표기값이고, 논문에는 카드별 곡선이 없다. 가중치 1.8GB, 추론 4GB, 장부상으로는 남는다. 다만 더 작은 카드에 꾸겨 넣거나, CPU·MPS로 올리면 통하는지, 한 곡에 몇 분 걸리는지 저자가 재지 않았다. 그건 batch와 정밀도를 직접 굴려 봐야 한다. 내가 대신 표를 지어낼 수는 없다.

## 무엇을 안 쪼개는가, 그리고 내가 즐겨찾기에 남기는 이유

네 개 부류. 그뿐이다. kick은 드럼 트랙에 묻혀 있고, 킥·스네어·하이햇을 따로 안 뜯는다. 이걸 저자가 HN에서 직접 시인했다. per-instrument 분리가 오느냐, 커뮤니티가 좋아하는 Roformer처럼 쉽게 파인튜닝 되느냐는 물음에 돌아온 답은 "잔줄기는 다음 버전에서 고려"였다. 문은 열어뒀고, 시한은 안 밝혔다. 또 하나, 창고에 들어 있는 건 돌아가는 참고 구현일 뿐 커널을 극한까지 튼 버전이 아니라고 저자가 적었다. 그러니 공표 속도는 바닥값이다. 뒤에 올 커뮤니티 최적판과 견줄 때 이 말을 깔고 가라.

지금 바로 탈 가치가 있나? 카드에 달렸다. 6GB 이상을 쥔 채 커버나 소스용으로 로컬에서 보컬을 뽑고 싶다면, 쓸 만하다. 문턱은 실제로 내려갔다. 한마디로, 지금은 버릴 듯한 4GB 카드도 노래를 말끔히 분리한다. 이게 전부이고, 나쁘지 않다.

아직 얼마나 더 내려갈까. 하나 걸자. 석 달 안에 누군가 v1-Small을 2GB 안쪽으로 양자화해서 내놓을 것 같다. 그것도 아마 Meta 손이 아닐 테고——Roformer 쪽 사람들이 늘 공식보다 손이 빠르다. 안 믿기면, 좀 있다 이 글을 다시 파헤쳐 봐. 자네 지금 손에 쥔 카드는 뭔가? 말해 주면, 이 표대로 Small이 되는지 같이 셈해보자.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/stem-fission-meta-open-weights-4gb-vram-music-separation-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

