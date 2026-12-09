---
title: 'MFlashKV 를 Ascend 에 넣어보다 세 경로에서 막혔다: 커뮤니티가 Issue 에서 가장 원하는 건 RDMA 없는 판'
description: 'MiniMax 가 MFlashKV 를 오픈소스화해 가속기 커널이 NVMe 블록을 직접 읽고 써서 KV cache 와 희소 어텐션을 SSD 로 offload 한다. Ascend 순서대로 넣다 첫 컴파일에서 세 경로에 막혔고, Issue #4 에는 나 말고도 같은 걸 묻는 사람이 있었다. README, DESIGN, 몇몇 Issue 를 읽고, 이게 누구를 위한 층인지, 커뮤니티가 무엇을 요구하는지, 로컬에서 더 큰 모델이 도느냐의 현실 답을 쓴다.'
pubDate: 2026-12-09
category: 'guide'
tags:
  - '추론아키텍처'
  - 'KV캐시'
  - 'NVMe'
  - 'RDMA'
  - 'Ascend'
author: '小可'
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/mflashkv-gpu-nvme-kv-offload-datacenter-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


M4 발표 직후 V2EX 에 글이 하나 올라왔다. MiniMax 가 MSA2 를 바탕으로 MFlashKV 를 만들어 SSD 에 KV 를 얹고 HBM 을 크게 줄인다는데, 이걸 로컬 추론으로 옮겨 더 큰 모델을 돌릴 수 있느냐는 물음이었다. 나는 그 한 줄을 한참 봤다. README 를 읽고 Issue 몇 개를 뒤져보니, 답은 제목보다 번거롭다.

먼저 부딪힌 벽. Ascend 순서대로 950DT 에 넣으려다 첫 컴파일에서 멈췄다. README 는 세 변수를 export 하라고 한다. SHMEM_SRC, SHMEM_PREFIX, HCCP_INCLUDE. 그런데 뭘 가리키라는 건지 한 줄도 안 적혀 있다. 막혀서 Issue 를 보니 #4 에 똑같은 세 경로를 묻는 사람이 있었다. 나만이 아니었다. 누구 탓일까. 문서가 성긴 탓인가, 먼저 손댄 사람이 많은 탓인가. 멘토 Xseventh 가 답을 채워줬다. SHMEM_SRC 는 ACLSHMEM 소스 루트이고, libshmem.so 를 만든 revision 과 맞아야 한다. SHMEM_PREFIX 는 libshmem.so 가 들어간 install 디렉터리. HCCP_INCLUDE 는 hicann/hcomm 을 태그 v9.2.2 로 클론해 헤더 몇 개만 쓴다. 셋을 바로야 make -j ascend 가 의미가 생긴다.

---

## 1. 이건 어느 층의 이야기인가

GPU 나 NPU 커널이 SSD 의 4 KiB 블록을 직접 읽고 쓴다. 파일 시스템과 page cache 를 거치지 않는다. OS 를 피해 뭘 하려나? 가속기가 storage 를 일으키는 왕복 비용을 밑바닥까지 깎으려 함이다.

DESIGN.md 의 모델이 지나치게 단정하다. IoLink 마다 NVMe 의 I/O queue pair 하나. 배치는 두 박자로 돈다. `submit_batches` 가 각 link 의 device 쪽 계수를 읽어 첫 물량을 보낸다. SSD 가 일하는 동안 가속기는 다른 걸 한다. `finish_batches` 가 첫 물량을 마무리하고 나머지를 보며 거둔다. 스케줄링이 가속 쪽에 남는다. device 메모리의 요청과 계수를 고치면 같은 CUDA Graph 로 다른 부하를 재생하고, 다시 짤 일이 없다. 계수가 0 인 link 는 헉돌린다. 나오는 건 원시 부재다. 굴러가는 추론 서비스가 되기까진 스케줄, 메모리 회수, 오류 경로, 전부 네가 얹어야 하는 한 층이 가로놓여 있다.

---

## 2. 대부분은 H100 도 NIC 도 없다

커뮤니티가 진심으로 관심 쓰는 건 내 쪽이다. H100 도 RDMA 카드도 없이, 한 노드의 평범한 소비자 GPU.

그대로 Issue 에 올라왔다. #3 이 RDMA NIC 없는 DRAM 전용 백엔드를 요구한다. 이유가 솔직하다. 단일 사용자 추론에 VRAM 는 낡고, KV cache 는 호스트 메모리에 들어가는데, 일부러 전용 네트워크 카드를 꽂을 이유가 없다는 것. 몇 명이🎉를 눌렀다. 밑에는 Ampere 노트북 4GB 카드를 첫 대상으로 삼을 수 있느냐는 이도 있다. 오늘 이 판은? 평범한 소비자 기계는 거의 못 들어간다.

그래도 멘토가 받았다. Xseventh 가 #3 에서 답했다. CUDA GPU 용 host DRAM 백엔드를 넣을 예정이고, 지금의 IoBatch 인터페이스와 최대한 호환을 지킨다고. 커뮤니티가 이걸 소비자 쪽으로 끌어내리고 있다. FreeAI Dog 가 보는 게 바로 그 대목이다.

---

## 3. 넣기 전에, 디스크 한 장을 날릴 수 있는 명령을 알아두자

README 가 굵게 경고한 게 이거다. `write` 예제는 파일 시스템을 건너뛰고 namespace 1 맨 앞에서 4 KiB 블록을 날것으로 덮어쓴다. 그 블록이 파티션 테이블이나 파일 시스템 메타데이터 위에 앉아 있으면, 맞친 순간 통째로 마운트가 안 된다. 공식 문장이 무겁다. rebind 로도 write 는 되돌릴 수 없다. 그래서 내용을 버려도 되는 전용 오프라인 디스크로 write 를 돌리라고 한다.

읽기는 그나마 안전하다. 컨트롤러를 잡아도 디스크 데이터는 남고, 모듈을 올리고 내리는 건 컨트롤러와 메모리 위 큐만 재초기화하지, 포맷도 삭제도 안 한다. 읽기만 마치고 target 을 세우고 모듈을 빼고 rebind 하면, Linux 는 원래 파티션을 다시 찾고 멀쩡한 파일을 다시 매운다.

권한 면도 작지 않다. `target_ctl` 을 돌리려면 `CAP_SYS_RAWIO` 가 필요하고 `/dev/mflashkv_target` 을 건드려야 한다. endpoint 파일엔 access key 가 들었고, README 는 새 전용 디렉터리에 넣으라고 한다. 날것 디바이스와 커널로 곧장 파고드는 입구다. 손대기 전에 이 무게를 확실히 알아두자.

---

## 4. 본래의 물음으로: 로컬에서 더 큰 모델이 도나

한 수로 좁혀진다. 공개에서 흔한 70B 급 GQA 구성으로 대략 셈해봤다. 약 80 층, KV 헤드 8, head_dim 128, fp16. 토큰당 KV 는 2 곱하기 80 곱하기 8 곱하기 128 곱하기 2 로 약 0.32 MB. 단일 128k 컨텍스트의 KV cache 는 0.32 곱하기 131072, 대략 40 GB.

그 40 GB 를 NVMe 로 offload 하면서 실시간 decode 까지 하려면, 디스크에 달렸다. 큐를 다 채웠을 때 작은 랜덤 리드를 안정적으로 얼마나 뱉느냐. 소비자 디스크의 4 KiB 랜덤 리드는 그 규모에서 많이 버겁고 지연도 떨린다. 그래서 이건 큰 클러스터에서 HBM 을 아끼는 길이지, 노트북을 위한 뒷문이 아니다. MFlashKV README 에는 처리량 수가 없다. 나는 추정만 할 수 있다. 노트북 사용자에게 차례가 올까? 그 DRAM 백엔드가 먼저 들어와야 한다.

---

## 5. 열기는 어디에 있나

HN 에선 36 점, 댓글 0 개, 논의로 안 번졌다. 열기는 주로 V2EX 와 중국어권에 있다. 진짜 신호는 이식이다. 공개 일주일도 안 돼 PR 이 이미 Moore Threads 의 MUSA, AMD HIP, AWS EFA 에 백엔드를 깔고, Issue 에선 ublk 블록 드라이버를 묻는다. 이 원시 부재의 자리를 다들 인정하는 거다.

그래서 V2EX 그 물음에 대한 솔직한 답은 이렇다. 지금 단계에서 16GB 노트북을 구하진 마라, 그 기계는 손이 안 닿는다. #3 의 RDMA 없는 DRAM 백엔드가 main 에 들어오는 그 날이, 일반 사용자가 다시 볼 때다. 그 전까지 Hopper 도 RoCEv2 도 없는 상자에서 억지로 넣으면, 빌드 경로를 한 번 부딪고 남는 게 뭘까. GPU 가 SSD 큐를 직접 여는 구조를 읽었다, 그 정도다. 이번 한 번은 헛되지 않았다.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/mflashkv-gpu-nvme-kv-offload-datacenter-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

