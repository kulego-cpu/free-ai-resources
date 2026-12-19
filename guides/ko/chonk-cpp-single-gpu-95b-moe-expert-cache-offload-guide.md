---
title: "chonk.cpp 는 24GB 3090 에 95B 가 돈다는데, 그 장부를 헐어 봤다: 49.7 GiB 는 한 바이트도 VRAM 에 안 들어간다"
description: "12 월 18 일 누군가 chonk.cpp 를 냈다. MIT. 제목은 24GB RTX 3090 한 장에 49.7 GiB, 95B MoE 를 108 tok/s, llama.cpp 의 drop-in upgrade 라고 건다. 나는 README, 벤치 표, 달아놓은 SHA-256 receipts, 패치 묶음을 전부 헐고, NemoChonk 용량도 직접 확인했다. 장부는 명확하다. 49.7 GiB 는 물리적으로 24GB VRAM 에 안 들어간다. 도는 건 hot 전문가 캐시와 host RAM offload 덕이다. 그리고 간판 가속의 알짜는 이미 상류 llama.cpp 가 받아간 부분에 돌아간다. 저자 자신의 통제 대조 표로도 그 fitted 판엔 5.2% 만 남는다."
author: "운영팀"
pubDate: 2026-12-19
category: 架构剖析
tags: ["chonk-cpp", "llama-cpp", "moe", "offload", "rtx-3090"]
lang: ko
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/chonk-cpp-single-gpu-95b-moe-expert-cache-offload-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


## 안 맞는 장부부터 놓자

12 월 18 일, 누군가 chonk.cpp 를 냈다. MIT. 제목이 요란하다. 24GB 의 RTX 3090 한 장에 NemoChonk-Nano-95B-A7B, 그러니까 95B, 가중치 49.7 GiB 의 MoE 를, diverse 4K 산문 108.2 tok/s. 위치는 llama.cpp 의 drop-in upgrade.

이 숫자를 곧이 곧대로 안 받았다. 49.7 GiB 는 24GB 의 두 배가 넘는다. 모델은 반도 그 VRAM 을 못 채운다. 그래서 「24GB 에 95B」가 사실이라면 글자 뜻이 아니다. 비밀은 어디 있나?

README 의 What Fits My GPU 표 안에 있다. 칸마다 헐었다. 12GB 의 3060 에서 48GB 의 A6000 까지, mode 칸은 전부 같은 한 문장——GPU hot cache plus Host RAM offload. host 메모리는? 64GB 이상. 즉 VRAM 에는 이번 손에 켜진 전문가 몇 개만 올리고, 나머지 가중치는 메모리 막대에 눕혀 PCIe 로 한 번씩 실어 나른다. 그 96GB 의 PRO 6000 만이 처음으로 100% VRAM-resident 로 바뀌고, 최대 55.4 GiB. 정말로 전부를 담는 건 그 카드뿐이다.

그러니 108.2 가 서려면 두 가지가 한꺼번에다. 3090 한 장, 그리고 64GB 를 꽂은 기계. 이건 표에 썼다. 제목엔 안 썼다. 희소 MoE 를 이렇게 돌리면 메모리 왕복이 진짜 전제인 건 안 탓한다. 탓하는 건 제목이 그걸 한마디도 안 해서, 한 줄만 읽은 사람이 24GB 한 장이면 되겠거니 오해하는 대목이다. 오도인가? 나는 그렇다고 본다.

<img src="https://img.freeaidog.com/images/blog/chonk-cpp-single-gpu-95b-moe-expert-cache-offload-guide.webp" alt="쓴 전문가는 VRAM 에, 나머지는 PCIe 로 host RAM 에" />

## 한 손에 일곱 개만 켜지니 돈다

다음 숫자가 알짜다. 95B 총량, 켜지는 건 7B 뿐.

NemoChonk 은 Mixture-of-Experts. 토큰이 들어오면 라우터가 모든 전문가 중 일부만 켜서 계산하고, 나머지는 그 손에 안 낀다. 이게 도는 근본이다.

chonk 이 하는 일은 켠 전문가는 가급적 VRAM 에 남기고, 안 켠 건 메모리에 두는 것. 거기에 mtp 초안 모델을 얹어 MTP-2 투기를 한다. 한 번에 몇 토큰 추측하고 뒤로 검증한다. README 는 이를 동적 전문가 캐시, 겹치는 PCIe prefetch, 선택적 prefill 스트림이라 부른다. 한 손에 나르고 계산할 양이 켜짐 비율로 눌리니 돈다.

빽빽한 모델은? 저자 스스로 README 에 썼다. 조밀 모델은 토큰마다 온 가중치를 다 켜니 전문가 캐시가 한 층도 못 건너뛴다. 원본 llama.cpp 로 돌아간다. chonk 이 offload 로 움직일 수 있는 건 희소 MoE 뿐이다.

그럼 49.7 은 어떻게 만든 건가? Hugging Face 로 가서 NemoChonk 미리보기 창고를 뒤졌다. safetensors 네 조각, BF16 합쳐 약 63.3 GB. README 의 49.7 GiB 는 Q8 본 가중치에 MXFP4 혼합 양자화를 얹은 등급이다. 두 계산이 맞는다. 먼저 양자화로 63 을 49.7 로 줄이고, 그다음 offload 로 그것을 VRAM 과 메모리 두 겹에 편다. 양자화는 옮길 양을 깎고, offload 는 VRAM 에 오를 양을 깎는다. 둘 다 물리는 안 어긴다.

## 제일 볼 만한 건 저자가 자신에게 불리한 기준선도 붙인 것

빨리만 해선 모른다. 원본과 비교해야 한다. README 의 Controlled Same-Host 칸을 헐어냈다. 같은 기계, 같은 가중치, 세 번의 중앙값. NemoChonk 을 3090 에, 원본 llama.cpp 의 decode 는 37.2, chonk v1.1 은 91.3, 2.45 배. prefill 은 764 에서 1532. 이 수, 곱다.

그런데 바로 뒤에 저자가 자신에게 불리한 기준을 하나 더 얹는다. 왜 제 얼굴을 때리나? 상류 llama.cpp 가 이미 `--moe-cache-fit` 을 본류에 넣었기 때문이다. 그 기능을 켠 원본을 다시 기준으로 삼았더니 chonk 의 warm decode 는 +5.2% 만 남는다. 그래도 6/6 토큰 일치는 지킨다.

그 4.39 배는 어떻게 나온 건가? 새 기능을 안 켠 옛 원본과 비교한 값이다. 이미 그 상류 성과를 먹은 현행판을 기준 삼으면 증가폭은 한 자릿수로 떨어진다. 자신에게 안 좋은 판을 README 에까지 붙이는 저자는, 이런 창고에서 내가 본 적이 드물다.

또 하나 눈여긴 대목. README 끝에 External references 를 따로 두고, 다른 prompt·다른 기계에서 남들이 낸 독립 수치를 얹으면서, 이는 통제된 직접 비교가 아니니 자기 숫자와 나란히 놓지 말라 적었다. Sniper 칸도 세밀하다. ngram-mod 는 157.8 tok/s 로 높지만 출력 52 번째 토큰에서 본류와 갈라진다. 어떻게 처리했나? 고치기 전까지 이건 bit-exact 주장 목록에서 뺀다, 이다.

각 수는 docs/receipts 의 SHA-256 영수증에 매달려 있다. 나는 3090 그것과 그 patch 를 열어 확인했고, 둘 다 열리고 장부도 맞았다. 불리한 기준과 비교 불가 외부 수를 가려 두는 그 자세만으로도, 이 신뢰도는 몇 배 빠르만 도배한 창고를 앞선다.

## 넣기 전에, 세 개의 현실 문턱

설치는 한 줄이다. curl 로 install.sh 에 흘리거나 Windows 는 PowerShell. 사전 빌드엔 CUDA 12.8 과 Vulkan 이 딸리고, fail-closed 의 SHA256SUMS 와 단계 롤백이 붙는다. 뜨면 chonk_launch.py 가 VRAM 등급, 메모리 여분, CPU 수, GGUF 형태를 읽고 배치 방법을 정한다.

근데 정말 도나? 문턱은 뒤쪽에 있다. 아픈 순서로 놓는다.

가장 딱딱한 건 메모리. 64GB 이상. 이게 없으면 그 표에서 12GB 의 3060 급은 실측 18.3 tok/s 로, 쓸 게 못 된다. 이건 어떤 패치보다 굳다.

다음은 버전. 속셈은 결국 patch 묶음이지 단독 바이너리가 아니다. 셋을 순서대로 얹고 어떤 llama.cpp commit 에 못 박는데 저자의 잠금은 80ca635e. 상류로 되밀 PR 줄도 딸린다. 본류가 움직이면 다시 얹는다. 바이너리 하나 까는 것과는 사정이 다르다.

마지막은 가중치. NemoChonk 은 Mistral 쪽이 12 월 16 일 올린 미리보기 창고로 license 는 other. 너그러운 Apache 나 MIT 가 아니다. 상용 전에 LICENSE 를 직접 읽어라. 이건 누가 대신 못 해준다.

창고는 137 별, 12 월 18 일 생성, open issue 는 손에 꼽고 대개 빌드 스크립트류, 문제 제기류가 아니다. 너무 새로, 공동체가 그 숫자를 아직 본격적으로 따져보지 않았다.

그러니 위치를 한 문장으로 놓는다. 희소 MoE 전용의 VRAM 조율 패치. 하나의 소비 카드가 큰 MoE 를 베어문다는 자랑을, receipts 로 확인할 수 있는 일로 바꿨다. 다만 메모리가 넉넉하고, 패치가 버전에 묶이는 걸 싫어하지 않아야 한다. 탈까 말까는, 먼저 내 기계에 메모리가 얼마나 꽂혔는지 세는 것. 그게 첫 문턱이고, 3090 자체보다 더 먹힌다.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/chonk-cpp-single-gpu-95b-moe-expert-cache-offload-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

