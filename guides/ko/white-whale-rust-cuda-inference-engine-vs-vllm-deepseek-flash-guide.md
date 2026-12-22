---
title: "누군은 Rust와 CUDA로 DeepSeek Flash 추론 엔진을 맨바닥부터 짜놓고, 자기 엔진 쓰지 말아야 할 때를 문서로 따로 떼어 공개했다"
description: "화이트웨일 White Whale 은 RTX PRO 6000 두 장에서 DeepSeek-V4.1 Flash 을 돌리는 ground-up Rust와 CUDA 추론 엔진이다. README 에는 동시성과 컨텍스트 길이로 쪼갠 decode 비교표가 통째로 실려 있고, 저자가 직접 튜닝한 vLLM 보다 삼십 퍼센트에서 갑절까지 앞서는 줄이 많다. 다만 내가 멈춰 선 건 표가 아니다. 그 옆의 HYPERFLARE.md 에서 NVIDIA 쪽이 더 빠른 칸을 행마다 짚어주며, 언제 다른 쪽을 골라야 하는지까지 쓴다. 공개된 수치와 면책을 한 줄씩 훑어, 어디가 빠르고 허들이 몇이며 추적할 값어치가 있는지 가려본다."
author: "FreeAI Hub 站长"
pubDate: 2026-12-22
category: 架构剖析
tags: ["white-whale", "deepseek-v4.1-flash", "rust", "cuda", "vllm", "inference-engine", "kv-offload"]
lang: ko
featured: true
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/white-whale-rust-cuda-inference-engine-vs-vllm-deepseek-flash-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


# 누군은 Rust와 CUDA로 DeepSeek Flash 추론 엔진을 맨바닥부터 짜놓고, 자기 엔진 쓰지 말아야 할 때를 문서로 따로 떼어 공개했다

먼저 백날 변명부터 하자. 이 기계는 내가 돌릴 수가 없다.

RTX PRO 6000 Blackwell 두 장, 각각 96GB, 시작할 때 `sm_120` 을 강제 검사한다. 구형 카드는 아예 부팅이 안 된다. 그러니 내가 찍은 터미널 화면은 없다. 없는 건 없다고 말한다.

내가 할 수 있는 건 하나뿐이다. 저자 theogravity 가 공개한 것을 숫자 하나하나 세어보는 것. 저 decode 표, TTFT 중앙값, GSM8K 점수, 그리고 README 에 스스로 써넣은 세 가지 면책. 하나도 빼지 않았다.

수치는 전부 그의 원문 증거, 판단은 내 것이다. 성립 조건은 분명히 밝힌다. 언제든 원문으로 돌아가 확인할 수 있다. 이 정도 정직이면 충분하지 않은가?

동호인이 맨바닥부터 엔진을 짜서 vLLM 과 SGLang 이 지키는 땅에 덤비는 것. 그 자체는 뉴스가 아니다. 내가 한 편을 쓴 건 딴 이유다. 자기 가 vLLM 보다 빠르다고 보인 직후, 같은 페이지 옆에 White Whale or Hyperflare 라는 문서를 걸어두고, NVIDIA 쪽이 더 빠른 곳을 솔직히 인정하면서, 흰고래가 누구에게 맞고 누구에게 안 맞는지 한 줄씩 긋는다.

유사 엔진의 README 를 꽤 많이 읽었다. 거의 전부 자기 이긴 것만 늘어놓는다. 그중에 언제 자기를 갈아치울 지를 표로 그려주는 놈은 몇이나 될까?

<img src="https://img.freeaidog.com/images/blog/white-whale-rust-cuda-inference-engine-vs-vllm-deepseek-flash-guide.webp" alt="흰고래의 계층 오프로드와 저자의 장부" />

## 먼저 하드웨어 장부를 꺼낸다, 저가 기계용으로 쓴 게 아니다

requirements 표를 행마다 옮겨 적었다. 포기 기준 라인을 솔직히 적어놨기 때문이다.

GPU 행이 결정적이다. RTX PRO 6000 Blackwell 두 장을 강제하고, 아키텍처 번호 `sm_120`, 시작할 때 검사한다. 본체에 다른 카드를 꽂아도 상관없고, `WW_GPUS` 로 그 두 장만 고르면 된다. 드라이버 615.71.09 로 검증됐고 CUDA 13.4 로 보고된다. 엔진이 쓰는 13.5 런타임도 그 드라이버에서 돈다. 컨테이너 쪽은 Docker 29.10.1 에 Compose v5.8.0, NVIDIA Container Toolkit 1.20.2 가 필요하고, `nvidia` 런타임 등록도 미리 해둬야 한다.

메모리 행이 제일 볼만하다. 기본은 256GB 가정. 192GB 와 128GB 도 되지만, 설정 두세 줄을 더하고, 게다가 더 느리다고 저자가 쓴다. 스토리지는 용량을 그대로 냈다. 모델 팩 약 328 GiB, 여기에 접두 계층과 핫스왑의 약 192 GiB, NVMe 위.

한마디로 이건 이십만 위안짜리 워크스테이션이다. 지금 손에 갖췄는가. 거의 못 갖춘다.

소비자용 카드로 대형 모델을 돌리는 튜토리얼인 줄 알고 왔다면, 첫 requirements 에서부터 안 맞는다. 진짜 대상은 Blackwell 카드를 이미 쥔 사람, Anthropic 프로토콜 직결을 원하는 사람, 긴 컨텍스트 에이전트 루프에서 vLLM 의 cold prefill 에 물린 사람이다.

이 창지는 내가 먼저 뚫어둔다. 명령 세 번째 단계까지 친 뒤에야 못 산다는 걸 깨닫는 사람을 막으려고.

## 실제로 그대로 칠 수 있는 일련

기동은 Docker 경유. 모델 팩은 고정 revision, `aae4c056` 에 못 박아 내린다:

```text
hf download diffbot/DeepSeek-V4.1-Flash-1214-EXL3-3bpw-2x-RTX-PRO-6000 \
  --revision aae4c05689a832b9e9c2ab682c4674a1537bd6a2 \
  --local-dir /mnt/models/dsv41-flash-1214-exl3
```

그다음 `.env` 를 쓴다. 두 군데, 멈춰 볼 가치가 있다:

```text
WW_API_KEY=$(openssl rand -hex 32)
WW_GPUS=1,2
WW_MODEL_DIR=/mnt/models/dsv41-flash-1214-exl3
WW_HOST_PREFIX_DIR=$HOME/.cache/white-whale/prefix
chmod 600 .env
```

저 빈 key 주석을 봐달라. 비워두면 `0.0.0.0` 에 인증 없는 서버가 선다.

설정을 옮겨 적는 사람 대신, 나는 여걸 몇 번이고 봐두고 싶다. 흰고래는 Anthropic Messages 와 OpenAI Chat 두 계통을 포트 8001 로 내준다. key 가 비었고 리버스 프록시나 방화벽에서 접근 제어를 안 더했으면, 같은 대역의 아무 기계나 네 GPU 를 공짜로 집어간다.

컨테이너는 `1000:1000` 으로 돈다. 세밀한 멀티테넌트 ACL 을 내장하지 않았다. 경계는 결국 저 bearer key 와, 네 네트워크 계층이 뭘 강제하느냐에 걸려 있다.

이건 흰고래만의 버릇이 아니다, self-host 추론 서버는 대부분 그렇다. 다만 "빈 key 는 열린 서버" 를 이 정도로 적나라하게 쓴 건 좋은 일이다. 최소한 기본값을 안전하다고 착각은 안 하니까.

켜고 자체 점검한다:

```text
docker compose up -d --wait
curl -s http://127.0.0.1:8001/health
curl -fsS http://127.0.0.1:8001/v1/models -H "Authorization: Bearer $WW_API_KEY"
docker exec -it white-whale white-whale top
```

마지막 `white-whale top` 은 초당 한 번 갱신되는 터미널 계기판이다. 생성 속도, prompt 처리 속도, 진행 중인 각 요청, 캐시와 drafter 적중률, 두 장의 GPU, 전부 한 화면에 눕는다.

여기서 부풀리지 않는다. 자가 제작 엔진이라서 자기 프로브에 이런 전용 뷰를 구워 넣을 수 있다. 남의 엔진이 안 주는 것이다.

## 표의 결론보다 재는 방법이 훨씬 중요하다

숫자의 값어치는 전부 어떻게 쟀는가로 갈린다. README 가 솔직히 적었다.

같은 checkpoint, 같은 두 장, 엔진마다 두 번의 cold 부팅으로 평균을 내고, 굵은 게 이긴 쪽. 여기까진 규율 있다. 그러나 바로 다음 문장이 첫 자백이다. 흰고래는 2026-12-21 에 `white-whale:c346924` v1.5.0 에서 잤다. vLLM 수치는 12-20 과 12-16 에서 온 것이고, 다시 돌리지 않았다. 맞은 칸은 같은 날 같은 환경에서 뽑은 게 아니다.

그는 숨기지 않았다.

decode 표를 보자. 4k 에서 400k, 동시성 C1 부터 C6 으로 퍼진다. 단일 흐름 C1 몇 개를 뽑는다. 4k 컨텍스트에서 423 대 278, `+52%`. 32k 에서 603 대 276, `+118%`. 400k 긴 컨텍스트에서 423 대 265, `+60%`.

엄청난가. 엄청나다. 다만 표머리 세 번째 면책이 곧 찬물을 끼얹는다.

이 비교는 두 엔진 다 greedy, 그러니 T=0 으로 돌린다. 그리고 T=0 은 흰고래의 drafter 에게 딱 유리하다.

drafter 는 추론 디코딩에서 뒤따를 token 을 맞추는 갈림줄이다. 흰고래는 그 폭 `WW_SPEC_K_SOLO` 를 기본 6 으로 놓고, `WW_CONFIDENCE_POLICY` 에 0.4 와 survival 0.2 같은 신뢰 게이트를 깐다. greedy 에선 채택률이 올라가고, 장부상 tok/s 도 따라 오른다.

그러니 이 "갑절 빠름" 은 샘플링 전제를 뒷받침한다. 평범한 요청을 던져서 그대로 주워담을 수 있는가.

prefill 쪽이 더 웅변이다. cold 단일 prompt 에서, 60k, 196k, 505k 세 칸, 흰고래는 vLLM 을 3, 6, 9 퍼센트 앞선다. 맨바닥부터 쓴 엔진은, 긴 prompt 을 통째로 삼키는 일에서 성숙한 거대 실장에 간신히 동률이다. 벌어지는 건 decode 쪽 하나뿐.

진심이 제일 보이는 건 진 줄이다. planning 의 C3, `T = 1` 에서 흰고래 292.5, vLLM 302.4. 흰고래가 3% 진다. 그는 덧붙인다. 이 격차는 v1.4 시절 −19% 였다가, v1.5.0 의 decode-KV 재사용으로 −3% 까지 좁혔다고.

품질점 GSM8K-200 과 HumanEval-164, 사고 끄고 greedy, 흰고래 99.0 과 98.2, 맞은 쪽 98.5 와 97.6. 거의 동률, 아주 근소하게 위. 그는 이것을 압승이라 안 썼다.

TTFT 중앙값은 확실히 한두할 빠르다. 에이전트 턴에서 도구 호출 0.144 초, 사용자 호출 0.193 초, 맞은 쪽은 0.178 과 0.249.

## 왜 400k 가 도는가, 설정 항목에서 거꾸로 짚기

VRAM 을 더하면 192GB. 그런데 가중치 팩만 약 328 GiB, 게다가 사십만 토큰까지 간다. 이 장부는 VRAM 안에서 어쩔 수 없이 안 맞는다.

흰고래의 답은, 상주하면 안 되는 걸 전부 옮기는 것이다.

DeepSeek 급은 MLA 잠재공간 어텐션을 써서, KV 가 표준 멀티헤드보다 아주 작게 줄어든다. 이게 긴 컨텍스트의 지반이고, 감사 글에는 FlashMLA 와 DeepGEMM 의 SM120 스케줄링이 올라 있다.

그 지반 위에서 흰고래는 계층 오프로드 한 묶음을 돌린다. MoE 전문가와 KV 를 호스트 메모리와 NVMe 로 내린다.

`WW_MOE_CACHE_GIB` 는 장마다 80 GiB 전문가 슬롯 캐시를 주고, 1536 MiB 의 VRAM 여유를 남긴다. `WW_HOST_PAGE_POLICY` 는 GPU 상주 밖의 host 페이지에 cold 표시를 한다. `WW_EXPERT_EVICTION` 은 LFU 로 퇴거한다.

여기에 NVMe 로 약 192 GiB 의 접두 계층과 live KV 스왑. `WW_COLD_RESIDENT_FIRST` 는 cold 전문가가 상주 중이면 VRAM 에서 먼저 돌 순서를 정한다.

잇어 보면 강점과 약점은 같은 사건의 두 얼굴이다.

많은 전문가와 KV 를 메모리와 NVMe 계층으로 옮기기에, 같은 캐시된 prompt 를 다시 고치는 에이전트 루프에서 반복 업무를 대량으로 건너뛴다. 아까 그 긴 컨텍스트 고통시의 백분율이 여기서 나왔다.

하지만 완전히 새 prompt 를 한 번에 삼키는 순간, 계층 이동 비용이 곧 얼굴을 내밀고, prefill 은 vLLM 과 동률이 고작이다.

다음 얘기로 그대로 이어진다. 정확한 KV 바이트 수는 안 낸다. 층별 파라미터 개수를 저자가 안 적었고, 못 얻는 건 만들어내지 않는다. 다만 기계의 갈피는 README 와 설정 주석에서 읽힌다.

## 그가 직접 쓴 약점: 언제 다른 쪽을 골라야 하는가

HYPERFLARE.md 가 전체에서 제일 볼만하다.

저자는 크게 인정한다. 같은 두 장에서, NVIDIA 의 Hyperflare 가 TrellisMX 의 2.65bpw 빌드로 몇 군데 더 빠르다고. cold prefill, 긴 컨텍스트 decode, `T = 1` 의 모든 행.

구경 주의도 못 박는다. 2.65bit 와 3bit 는 다른 가중치 정밀도이지, 같은 것을 두 번 돌린 게 아니다. 그 표를 엄격한 동조건 비교로 읽지 말아달라.

경계는 선명하게 긋는다. 흰고래가 이기는 건, 하나의 prompt 에서 마지막 발화를 되돌려 고치는 일, greedy 나 지정 온도가 필요한 실행, 그리고 Anthropic Messages 프로토콜을 그대로 먹려는 클라이언트. Hyperflare 가 이기는 건 순수 처리량, 샘플링 디코딩, cold 기동 배치.

이건 홍보문이 아니다. 선정 설명서를 정성껏 써서 손에 넘기는, 저 형태다. 이 사이트를 이 년 해왔는데, 이렇게 쓰는 프로젝트는 한 손으로 셀 정도다.

구멍 하나 더 짚는다. `sm_120` 은 Blackwell 에만 있는 아키텍처 번호다. 손에 40 계열 Ada 나 30 계열이 있으면, 기동 강제 검사에서 문전에서 쫓겨나고, flag 를 건드려도 못 돌아간다. 이건 requirements 의 enforced at startup 줄이 말하는 것이고, 내 짐작이 아니다. 구형 카드로 돌리려던 사람, 지금 포기해라.

## 그래서 흰고래는 추적할 값어치가 있는가

경계 붙은 판단을 낸다. 설교는 안 한다.

독자의 구십구 퍼센트에게, 이 허들 자체가 흰고래를 "구경하고 배우기" 칸에 넣는다. RTX PRO 6000 두 장도 없고, 256GB 도 없고, 520 GiB 빠른 NVMe 도 없다. 정말로 소비자용 카드를 쥐어짜고 싶다면, 앞서 쓴 Delta Engine 의 3090 한 장 메모리 계단이 땅에 붙는다.

그러면 읽을 값어치가 없나?

나는 반대다. 즐겨찾기하고 곱게 읽을 값어치는, 저 tok/s 가 아니라 저 설계 태도다. 맨바닥부터 쓴 엔진이, "맞은 쪽은 다시 안 돌렸고, 내 비교는 내 drafter 에게 유리하고, planning 에선 3% 지고, 옆에 NVIDIA 것이 더 빠르다" 를 첫 페이지에 펼쳐 놓는다. 주변이 전부 더 빨리 더 싸게 더 똑똑하게 외치는 판에, 면책과 반증을 먼저 까는 그 태도는 몇 퍼센트 더 쌓는 것보다 배울 값어치가 있다.

누가 따라야 하나. 세 개를 놓는다. Blackwell 워크스테이션 카드를 가진다. 캐시된 prompt 를 돌려고치는 에이전트를 돌린다. Anthropic 프로토콜 직결을 원한다. 셋이 다 맞으면, 흰고래는 딱 그 용도로 쓴 몇 안 되는 엔진이다. 하나도 안 맞으면, 태도만 보고 다음으로 넘어가라.

물음은 네 손으로 돌아온다. 손에 쥔 카드는 뭔가? 스스로 전문가를 옮기는, 그 사십만 토큰짜리 일이 있나?

증거는 전부 원문에서 확인할 수 있다. 저장소 `https://github.com/theogravity/white-whale`, 모델 팩 `https://huggingface.co/diffbot/DeepSeek-V4.1-Flash-1214-EXL3-3bpw-2x-RTX-PRO-6000`, 비교 대상 NVIDIA 엔진 `https://github.com/NVIDIA/hyperflare-inference`.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/white-whale-rust-cuda-inference-engine-vs-vllm-deepseek-flash-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

