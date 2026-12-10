---
title: weight-quant-audit 아키텍처 해부：0 star 저장소의 committed 데이터로 llama.cpp 단골 양자화수를 하나씩 뒤집는다
description: 12-07 개설, commit 하나, 0 star. 이름은 audit, 속은 11,868 줄 Python에 results 통째 올려넣은 것. 난 clone해 날것 JSON을 다시 계산했다. 단골 세 수는 자기 데이터에서 못 버텼다. Mac에서 진짜 도는 두 수는 셋째 칸에 뒀다.
pubDate: 2026-12-10
author: FreeAI Hub 운영팀
category: 架构剖析
tags:
  - llama-cpp
  - GGUF
  - quant-tier
  - negative-result-audit
  - source-teardown
  - architecture-notes
featured: false
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/weight-quant-audit-llama-cpp-quant-tier-falsification-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


먼저 자리를 정한다. weight-quant-audit은 깔 수 있는 CLI가 아니다. 코드를 달아둔 부정 결과 보고서다. llama.cpp 계에서 제일 도는 양자화 골라수를 하나씩 돌려, 진 것도 쓰고, 긴 것도 같은 README에 나란히 실었다.

그 태도만으로 갈아볼 값이 된다. 그래서 난 clone해, 소스를 읽고, pyproject에 부딪히고, results의 JSON을 열어 다시 계산했다. 아래 수는 전부 저장소 안 값과 맞물린다.

<img src="https://img.freeaidog.com/images/blog/weight-quant-audit-architecture.webp" alt="weight-quant-audit 출처·감사 파이프라인·판정을 3단으로 그린 다이어그램" />

## 하나, 이 저장소는 무엇이고 어떻게 검증했나

개설 12-07, 마지막 push 12-08. 0 star, watcher 하나, issue 0, commit 하나. 0 star인데 왜 열어볼 값이 되나. 계속 보라. 수를 캐려면 평소 gh api를 친다. 근데 이 기계엔 GitHub CLI가 없어 zsh가 command not found를 뱉는다. 돌아간다. curl로 api.github.com을 때려 star 0, fork 0, created 12-07을 받았다.

열어 규모를 본다. 이름은 audit, 실은 최상위 Python 16개 파일, 내가 세어 11,868 줄. 거기에 results 디렉터리를 json, csv, png, RESULTS.md 세 권까지 통째 commit했다. 모델 가중치는 안 넣고, 날것의 계측 데이터만 넣었다. 핵심이 여기, N 카드를 안 만져도 재검이 된다.

먼저 마음을 놓이게 한 건 part_a_audit.py. 3줄 주석이 Strictly CPU-only로 못박는다. 15줄에서 CUDA_VISIBLE_DEVICES를 비우고, 152줄은 `assert not torch.cuda.is_available`의 강제 어서트. 세 겹이 Part A를 CPU에서 못 새게 한다. 일부러 CPU 전용으로 만든 것이다.

제일 독이 되는 함정은 pyproject.toml. 20에서 24줄이 torch 원천을 download.pytorch.org/whl/cu128에 못박는다. README대로 uv sync하면, Mac은 CUDA 바퀴를 꺼내다 깨진다. Part A를 돌리려면 먼저 torch를 CPU나 MPS 빌드로 갈아타야 한다. README는 이 말을 안 했다. 난 의존성을 읽다 부딪혔다.

## 둘, 스스로의 데이터로 뒤집힌 단골 세 수

첫째, Hessian 가중 SVD-LoRA. 저자가 밀었던 수단, 오차 큰 텐서에 저랭크 덧댐을 얹어 품질을 산다는 줄거리. part_c_part3_pareto.json을 열고, Llama IQ3_S의 pareto_table을 본다. 받침대 3.6823 GB, wiki Mean KLD 0.09733. top6 r=16은 3.376 MiB를 더하고, 다시 계산한 Mean KLD는 0.097345, 움직임 **0.015%**. 즉 안 움직였다. 전층 r=16은 더 매섭다. 18 MiB 더하고 Mean KLD가 오히려 **3.1%** 오른다. 바이트를 먹는데 품질이 되밀린다. 이 덧댐이 뭘 위한 건가. README는 flat/worse로만 어름어름 쓴다. 이 두 백분율은 내가 표에서 파낸 것이다.

둘째, attention의 gauge rebalancing. 저자는 각 층 QK와 VO의 Frobenius 규범을 정확한 GQA로 균한다. qwen25_7b_rebalance_audit.json의 equivalence 대목, FP32 mean_kl_nats는 8.85e-12. top1_agreement는 100%. 완전 무손, 떨어지는 돈처럼 보인다. 그런데 k-quant를 지나면 가면이 벗겨진다. Q4_K_M과 Q2_K의 Mean KLD 차는 -1.05%에서 +0.54%. 모두 배수 표준오차 안에 든다. 왜 무너지나. k-quant는 32원소마다 독립 scale을 두니, 네 스칼라 재배치를 서브블록이 하나씩 삼킨다. 비중도 다시 센다. Qwen2.5-7B에서 q/k/v/o는 파라미터의 10.79%, SwiGLU MLP가 87.40%. 한 셈도 안 되는 곳을 무손으로 건드려, 전체를 밀 수 있나. 못 민다.

셋째, QuaRot의 Hadamard 잔차 회전. 계평판은 거의 무손, 그냥 넣으라. 이 저장소는 weight-only의 k-quants로 돌려 **48/48 전부 악화**를 냈다. Llama는 11.5%에서 199.1%, Qwen은 13.8%에서 115.0%. 기구까지 파냈다. 회전은 imatrix의 대각 이방성을 평탄화, Qwen의 ffn_gate/up max/median이 42,994에서 8.4로 떨어진다. 모든 텐서를 가우시안 잡음바닥으로 밀어넣는 셈. 무손 FP32 RMSNorm까지 양자화 가중치에 접어넣어, 잡음 에너지가 1.31에서 1.91배로 뛴다. 저자는 이를 Gaussian Noise-Floor Trap라 부른다. 손 없다며 튜토리얼에 수없이 적힌 단골수가, 어찌 weight-only에서 엎어지나.

## 셋, 돌고 돌아 Mac에서 진짜 도는 건 두 수뿐

첫째, 진단으로 이끄는 native `--tensor-type`, 전체를 한 단 올리지 말 것. 저자는 part_c_g3_layer_ablation.json으로 오차가 깊은 층에 몰림을 뽑았다. 마지막 층 blk.31의 ffn_down만 q6_K로 올린다. 결과, 층 전체 down_l2_eq 하폭의 153.2%와 215.8%를, 한 층이 재현한다. 첫 층 blk.0을 대조로? 같은 바이트에 오히려 12.33% 나쁘다. 그럼 오차는 어디에 실리나. 깊은 층. top6 층만 층별 오차합의 73.15%를 먹는다. 배합은 한 줄. IQ3_S에서 오차 큰 ffn_down을 1에서 3개, q4_K로 손으로 올린다. 7.4에서 22.3 MiB뿐, GPU 추가 비용은 없다. 그러나 통째 IQ3_M로 올리면 71에서 98 MiB를 먹는다. 같은 이익에 바이트는 4에서 8배 적다. Qwen의 L27/26=q4_K는 wiki KLD -4.83%, Code -10.95%. 통째 올린 IQ3_M은 -1.80%에서 +3.19%. 이건 M1에서 네가 직접 검할 수 있다. llama-quantize는 Metal에서 돈다, 3090 필요 없다.

둘째, 고르는 눈은 PPL이 아니라 KLD를 본다. Track 1은 Qwen4-35B-A3B로 양자화 사다리 통째를 돌렸다. BF16의 wiki PPL 7.4062, UD-Q2_K_XL는 오히려 낮다, 6.9497. PPL이 내렸다, 기쁜가. 아니다. 같은 단에서 Top-1 agreement는 100%에서 86.04%로 떨어진다. Mean KLD는 0에서 0.1223 nats로 오른다. 양자화는 logits 분포를 납작해지고 낮은 확률 token을 밀어올린다. log-likelihood는 예뻐지는데 top-1은 벌써 빗나갔다. PPL만으로 고르면, 한 번은 속는다. 계 순위표의 많은 곳이 바로 PPL로 늘어섰다.

## 넷, 그 업스트림 버그는 저자의 보고로 인용한다

README는 llama-quantize의 내부 버그를 보고한다. `--tensor-type`으로 ffn_down 하나만 덮어쓰면, llama-quantize의 `i_ffn_down % 3` 카운터가 어긋난다. 결과, 마땅히 Q6_K여야 할 하류 층이 몰래 Q4_K로 내려앉는다. 피법은 ffn_down을 통째 pin하는 것.

이 버그가 지금도 master에 있나. 난 할 수 데까지 확인했다. llama.cpp master의 tools/quantize/quantize.cpp를 내리고, 980줄. `--tensor-type`은 이름 부분일치로 정함을 확인했다. 그 mod 3 카운터는, 지금 master에선 직접 못 잡았다. 저자가 못 박은 건 server-cuda-v1.1.1. 이 버그는 대체로 그 버전의 배치만 찌른다. 그래서 저자 보고로 인용, 구술을 분명히 한다. master 미확인, v1.1.1에서 저자 재현. Air에서 ffn_down을 건드린다면, 안전상 전부 pin. 비용은 없다.

## 다섯, 구술·경계, 그리고 나의 판단

먼저 잣대 조건을 깔자. 이 데이터 쓸 수 있는 이유가 여기. eval은 전부 저자의 Docker 속 llama.cpp를 돈다. 이미지 tag는 server-cuda-v1.1.1. 이건 llama.cpp의 배포 번호가 아니라 이미지의 표식이다. 그래서 공식 releases 페이지를 뒤져도 안 나온다. 명령은 `llama-perplexity --chunks 64 -c 512 --kl-divergence`에 고정. 각 말뚝 64 × 255 = 16,320개의 채점 token. 기준은 정확한 BF16 logits. 말뚝은 두 갈래, WikiText-2에 생산 Python 코드 한 쪼가리. 기계는 RTX 3090 한 장. README는 긍정 발견·뒤집힌 가설·부정 결과를 등량으로 싣는다고 못박았다.

소스도, 메타도, results의 JSON도 다 내려 맞췄다. 둘·셋의 백분율은 내린 텐서에서 내가 다시 계산한 수, README를 옮긴 게 아니다. README 본문은 flat/worse로 어름어름. 0.015%와 +3.1% 같은 반전 폭까지 꺼내려면 표를 직접 파야 한다. clone해 같은 절차를 밟으면 수는 맞는다. Track 2b와 Track 1의 GPU 달리기, committed JSON을 인용한 것, 내가 3090에서 다시 돈 게 아니다. 경계는 여기.

나의 판단. 이 저장소는 골라내는 일을 다 해놓고도, 설치할 CLI로는 안 묶었다. 단골수를 하나씩 부검하는 보고서에 가깝다. 부정 결과를 안 숨긴다. 48/48 전멸, 그대로 쓴다. 그거 하나로 0 star 자리보다 값어치 있다. JSON을 한 시간 씹어볼 값이 되나. 난 다 씹고, 떨어지는 것만 골라 건넸다.

내가 다음에 시도할 건, IQ3_S의 마지막 몇 층 ffn_down을 q4_K로 올리기. 바이트는 4에서 8분의 1, KLD도 내린다. 이건 3090 없어도, M1에서 돈다. Hadamard 원클릭 무손, PPL로만 순위 매기기, 그 두 함정은 이 저장소의 실측 데이터가 대신 밟아줬다. 고르는 눈, 난 지금 KLD만 믿는다. PPL은 안 산다.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/weight-quant-audit-llama-cpp-quant-tier-falsification-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

