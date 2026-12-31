---
title: "GTX 1650가 RTX가 된다 — 젠슨의 칼질은 UEFI 프리드라이버로 되돌린다, 6.4k 스타 저장소를 증거 패키지까지 뜯었다"
description: "nv-uefi-unlocker는 NVIDIA 드라이버가 올라오기 전에 움직여, 공장에서 잘라낸 SM과 TPC와 GPC와 반속 텐서 경로를 되돌린다. VBIOS 플래시 없음, 전원을 끄면 완전 복원. 오늘의 실증은 TU106版 GTX 1650이 14→36 SM으로 열리고, 죽어 있던 텐서 경로가 45 TFLOPS 이상으로 살아나는 것. 저장소를 클론해 호환 매트릭스와 #449 증거 패키지를 확인했다. 리드백 로그, Cyberpunk 프레임별 CSV 10개, 부팅 상태만 바꾼 PyTorch 학습 A/B, 총 663초 대 162초. 내가 검증한 것과 작자 보고를 전할 수밖에 없는 것을 나눠 놓는다."
pubDate: 2026-12-31
author: "운영팀"
category: "工程拆解"
lang: ko
tags: ["nv-uefi-unlocker", "NVIDIA", "UEFI", "Consumer-GPU", "Local-AI", "Turing"]
featured: false
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/nv-uefi-unlocker-gtx1650-tu106-gpc-tpc-unlock-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


<img src="https://img.freeaidog.com/images/blog/nv-uefi-unlocker-3080-unlocked-proof.webp" alt="RTX 3080 언락 후 실물 스크린샷 — 저장소 증거 패키지 재인코딩본" />

## 당신의 카는 AI를 반속으로 돌리고 있다

저장소 README의 첫 문장이 이렇다. 12월 31일 아침 한 줄이 더 붙었다. TU106版 GTX 1650, 장치 ID `10de:1f0a`가 v2.3.0-rc7의 `gpc_unlock = all-off`와 `tpc_unlock = all-off`로 14 SM에서 36 SM으로, 7에서 18 TPC, 3/3 GPC, 절단 0으로 열린다. CUDA 코어 157% 증가. Turing은 모든 SM에 텐서 어레이와 RT 코어를 넣었으므로, SM이 돌아오면 텐서와 RT 자원도 전부 돌아온다. GTX 16 간판을 건 카가 처음으로 온전한 텐서와 RT 능력을 갖췄다.

누가 재었나, 어떻게 재었나, 검증할 수 있나. 이 세 가지를 안고 6.4k 스타 저장소를 클론했다. 본체는 Rust workspace이고 loader, romcore, sim, tools가 크레이트별로 나뉜다. docs 아래에는 이백여 개의 증거 디렉터리가 있고, 오늘 정오에도 #449 증거 아카이브를 커밋하고 있었다. 층층이 읽은 뒤에야 펜을 들었다.

## 원리: 드라이버가 올라오기 전의 창

NVIDIA는 공장에서 fuse-shadow로 일부 SM을 물려 반속으로 달게 한다. 드라이버가 뜨면 규정대로라는 것. 이 도구는 UEFI 단계에서 움직인다. NVIDIA 드라이버가 잠그기 전에. VBIOS는 만지지 않고, 플래시에 쓰지도 않는다. 모든 변경은 휘발성이다. 매冷부팅마다 loader가 USB 스틱에서 재생하고, 완전한 전원 차단이면 공장 상태로 돌아간다. 되돌릴 수 있다는 게 이득이고, 매번 스틱 부팅이나 영구 설치 부팅을 거쳐야 하는 게 값이다.

왜 드라이버 전이냐. 뜨고 나면 서명 검증과 상태 잠금이 걸려 많은 레지스터 경로에 손대기 어렵다. RTX 40 경로는 OS 안에서 드라이버 활성화 창을 노리는 삼단 레이스, `ssdiag --ovr-race`로 간다. 별개의 기술이다. 장부에서 다룬다.

## 장부: 세대별로 뭘 여는가

매트릭스는 README와 docs/compatibility.md에서 옮겨 적었다:

| 세대 | 텐서 반속 해제 | SM / TPC / GPC 언락 | 비고 |
|---|---|---|---|
| RTX 20 Turing | ✅ FP16·FP32acc 최대 약 2× | ✅ 2080 Ti 34→36 TPC 즉 68→72 SM. 2060 모바일은 EFI로 30→34. TU104版 2060 KO Ultra는 GPC 통째 부활로 30→44 SM | BAR1은 64 GiB까지 확장 |
| RTX 30 Ampere | ✅ FP16/BF16/TF32 반속 해제 | ❌ DSOV가 Row-0/1 re-sense를 막음. GA102 실험 아름에 실물 성공 없음 | 다이 언락은 Ampere에서 단념 |
| RTX 40 Ada | ✅ FP8까지, 최대 약 2× | ⚠️ OS 내 OVR 삼단만, plain `[REC]` 절단만 회수: 4050 20→24, 4080 76→80, 4090 128→130 SM | GPC 통째와 `[OPT]`는 회수 불가 |
| GTX 16 | 텐서 경로는 공장에서 죽어 있음 | ✅ 1650 14→16 SM, 1650 SUPER 20→24 SM. TU106版 1650 `1f0a` 특례가 전부 열려 14→36 | 아래 절 참조 |

읽기 쉽게 헷갈리는 것부터. 해제되는 건 공장에서 fuse로 반속을 물린 FP32 누산 텐서 경로다. FP16acc, INT8, FP32는 본디 풀스피드라 언락에 넣지 말 것. 다이 언락도 모든 TPC를 만지는 게 아니라, 건강한 `[OFF]`만 되돌린다. `[DEF]`와 DISABLE_CP는 만지지 말 것. 억지로 열면 드라이버가 터지거나 불법 주소가 뜬다. Pascal 이전, GA100, Hopper, RTX 50에 대해서는 README가 바로 사형선을 긋는다. Blackwell 부트 체인에는 SEC2 섹션이 없어 입구 자체가 없다.

그 30→44는 처음에 내가 잘못 적었다. TU106 만혈은 36 SM인데 44가 어디에 들어가나. TU106 데스크톱 2060 성적으로 기록해 계산을 다시 해도 맞지 않았다. 답은 turing-tpc-unlock-matrix.md 9행에 있다. Palit RTX 2060 KO Ultra, 장치 `1e89`, 다이는 TU104-150-A1, 만혈 24 TPC 즉 48 SM이라 44가 들어간다. #415의 실물 기록에서는 GPC0가 통째로 비활성화돼 있던 것이 2단 PCIe FLR로 부활해 30→44 SM과 22 TPC, WMMA가 29.76에서 77.83 TFLOPS, OCCT 0 에러. TU104 다이를 얹은 2060은 TU106 다이를 얹은 1650과 같은 브랜드와 다이의 엇갈림이다. 이 우회로를 글에 남긴 건 의도다. 같은 매트릭스 9행에 세대별 만혈 산수가 줄 서 있고, TU106은 18 TPC에 36 SM, TU104는 24에 48. 다이 크기를 이 행과 대조하면 압축된 표에 속지 않는다.

## 1650 한 장: 속인 간판의 실증

저장소에서 가장 이야기성 있는 카다. GTX 16 간판에 4GB VRAM, 90W 전력 한도, 장치 ID `10de:1f0a`. 그런데 다이는 온전한 TU106이다. 공장 상태에서는 11개 TPC가 잘렸다. GPC0가 통째 비활성화, 또 5개 TPC가 fuse-shadow로 개별 절단, 리드백은 `STATUS before=[0x3f,0x15,0x5]`. 수율 플래그는 0, `DEFECTIVE`와 `DISABLE_CP`가 둘 다 0. 이 칼질은 인위적이다.

언락 후 텐서 경로는 죽음에서 삶으로. 공장 상태 HMMA는 0.79 TFLOPS, FP16 eager는 FP32보다 3.3배 느리다. 텐서 어레이가 장식이었다는 뜻이다. 저장소 수치로는 언락 후 HMMA가 45.41과 48.25에 이르고, Secure Boot 켠 재측정은 57.35와 61.43. 게임 쪽에서 Cyberpunk DLSS Transformer2는 20.19에서 71.39 fps, RT Medium은 11.87에서 32.41로.

이 수치를 믿을 수 있나. 증거 패키지를 털었다. `docs/evidence/issue449-1f0a-tu106-gpc-tpc-1230/`에 35개 파일이 있다. Cyberpunk 프레임별 CSV 10개, 79KB짜리 loader 로그, diag-readback.txt, SHA256SUMS.txt. 보고자 ZuzeTt, 12월 30일 제출, Gentoo에 620.85.02 GSP 드라이버. 리드백 체인이 명문으로 남는다. `TPC-EDIT RESULT OK - active TPC 7 -> 18, SM 14 -> 36`, `active_gpcs=3`, PLM 8개 게이트 전부 `OPEN`, OS 안에서 CUDA의 `multiProcessorCount`가 14에서 36으로. 진단 스크립트의 2줄 `[FAIL]`도 설명돼 있다. 36/36 만혈 상태에서 임계값 단언이 오탐한 것. 내 한계도 분명히 한다. CSV를 프레임별로 재계산하진 않았고, 학습을 내 기계에서 재실행하지도 않았다. 확인한 건 파일이 갖춰져 있다는 것, 로그 서술이 일치한다는 것, SHA-256 색인이 저장소 안에서 대조된다는 것. 피크 수치 자체는 아직 보고자의 주장이다.

<img src="https://img.freeaidog.com/images/blog/nv-uefi-unlocker-3060-12gb-throughput.webp" alt="RTX 3060 12GB 언락 전후 이미지 생성 처리량 비교 실물 스크린샷 — 저장소 증거 패키지 재인코딩본" />

## 가장 무거운 한 장: 부팅 상태만 바꾼 학습 A/B

증거 패키지의 후속 학습 보고서는 벤치 스크린샷보다 설계가 깨끗하다. 같은 3M 파라미터 byte-level Transformer, WikiText-103 원시 바이트, 6000 스텝 49.15M 토큰, AdamW, 시드 1337. 두 실행 사이에서 움직이는 건 부팅 상태 하나다. 한 번은 스틱 없이 stock 14 SM, 한 번은 언락 36 SM. 코드도 같고, 90W 전력 한도도 같고, LACT 커브도 고정. 정밀도는 자동이다. `--precision auto`가 FP32/FP16/BF16 마이크로벤치를 돌려 최속 dtype을 스스로 고른다.

먼저 동정밀 대조. FP32 eager는 139.71에서 91.39 ms/스텝, 1.53배. compile 경로는 105.57에서 64.94, 토큰 처리량은 76,499에서 126,148, 1.65배. FP16 행에 진짜 이야기가 실려 있다. stock에서 FP16 eager는 461.15 ms/스텝, FP32보다 3.3배 느리고, 마이크로벤치는 FP32를 골랐다. 텐서가 죽었는지는 이 행 하나로 답이 나온다. 이 행에서 나는 반쯤 멈췄다. 언락 후 같은 자동 선택이 FP16을 골라, eager는 8.6배 빨라지고, compile 후 25.55 대 FP32의 64.94, 약 2.5배로 역전한다.

6000 스텝 전체의 장부는 분자까지 갖춰져 있다. 총 시간은 663.18초에서 161.96초, 4.09배. 순 계산 구간은 642.41초 대 151.25초, 4.25배. 스텝 평균 107.086에서 25.213 ms. 저장소 스스로 분해를 붙여 헷갈리지 말라고 한다. 동정밀 하드웨어 언락이 약 1.6배, 거기에 FP32에서 FP16 AMP로의 전환이 얹힌다. 후자는 stock에서는 쓸 수 없었다. FP16이 FP32보다 느렸으니까. 품질은 안 무너졌다. val_loss 차이는 0.11%. 이 차이를 믿을 만한가. 시드 하나, 49M 토큰 예산이고, 저장소의 Limitations가 다중 시드 오차 막대 부재를 명기한다. 0.11%는 노이즈로 읽지 품질 향상으로 읽지 말 것. VRAM 피크는 오히려 685.3 MiB에서 399.7 MiB로 내려갔다.

이 A/B는 "텐서 경로가 살아 있는가"를 미신에서 공학 변수로 끌어내렸다. 4GB VRAM과 128bit 버스는 여전히 딱딱한 천장이고, 36 SM분 텐서 처리량을 채우는 병목은 대역폭과 용량 쪽에 있다. 그래도 방향은 검증됐다.

커뮤니티 쪽 재현도 있다. 3060 12GB는 v2.1.6에 617.42 드라이버에서 해상도별로 이미지 생성 처리량이 약 62%에서 75% 올라가고, 전력은 147.9W에서 170.2W. 3080 기본형 소유자는 댓글로 50% 이상을 보고. 저장소는 15명의 22장 스크린샷을 전부 아카이브하고, 장마다 원 링크와 SHA-256을 남긴다. 위의 두 장은 그 색인에서 왔고, 나는 로컬에서 재인코딩했다. 원본 지문은 저장소의 sources.json에서 대조할 수 있다.

## 손에 넣는 길: 읽기 전용 사전 점검부터 USB까지

```bash
# 읽기 전용 사전 점검, 아무것도 바꾸지 않음
# Windows: ssdiag-x86_64-windows.exe --inventory   관리자 불필요
# Linux:   python3 tools/diag-unlock.py --inventory root 불필요

# Turing 대상이 GSP 경로를 택한다면, 관리자 PowerShell에서 한 번 돌리고 재부팅
.\enable-turing-unlock.ps1

# 대상 기계의 압축 해제 폴더에서 스틱을 만든다. 스크립트가 세대를 자동 판별
.\make-usbroot.ps1          # Windows PowerShell
bash make-usbroot.sh        # Linux / WSL / Git Bash
# 복수 세대 기계는 명시: -Family 40 / 30 / 20 / 16, 쉼표 병기, -Family all이 전 세대
```

생성된 `usbroot/` 내용을 FAT32 스틱 루트에 복사하고, `v67-*.bin` 언락 파일을 남긴다. 메인보드 원타임 부트 메뉴로 들어간다. 버전 화면에서 스페이스나 엔터, 30초 무조작이면 중단하고 시스템 부트로더로 돌려보낸다. 대상 GPU가 암전되거나 마지막 프레임에서 얼어 붙는 건 정상이다. 로그는 스틱 루트의 `loader.log`. OS 안에서는 release 페이지에 따로 붙는 `ssdiag`로 상태 확인——본체 zip에 안 들어간다. 미서명 커널 드라이버를 품고 있어 통째로면 백신 오탐의 씨가 되기 때문이다. 매冷부팅마다 재생이 필요하다.

실패 프로토콜도 README에 있다. STOP이나 이상, 블랙아웃 정지에서 같은 세션으로 재시도하지 말 것. 전원을 완전히 끄고, 스틱을 빼고, 그 부트 항목을 피한 뒤 복구 문서를 따를 것. Windows가 안 뜨고 `0xc000009a`를 뱉는 경우엔 lowmem 핸드오프 문서가 따로 있다.

## 함정 장부, FAQ에서 한 줄씩

S3 절전은 비호환. 복구 경로가 loader를 지나지 않아 언락이 빠진다. S4나 냉부팅으로. Secure Boot는 꺼야 하거나 EFI 자가 서명 신뢰 경로로. 문서는 A/B/C 세 경로와 `make-secureboot-cert` 자동화를 준비해 뒀다. `[DEF]` 억지 개방은 드라이버를 떨어뜨린다. 얌전히 `[OFF]`만 회수할 것. OVR TPC 언락 후의 무난한 비활성화·재활성화 사이클은 Code 43을 뱉는다. Thunderbolt eGPU 전용 절이 있다. Linux에서 로그가 전부 초록인데 향상이 없을 때의 분기도 준비돼 있다. 내장 디스크 영구 설치는 스틱을 생략해 주지만, 그 FAT32 영역은 OS 안에서 쓰기 가능하고 무결성 보호가 없다. 신뢰 못 할 사용자에게 만지게 하지 말 것, 축소나 파티션 작업 전에 BitLocker 복구 키를 준비할 것, 문서에 명기돼 있다. `pmxdrv.sys` 보안 모델에는 필독 공개 절이 있고, 미서명 커널 드라이버라는 건 어디에도 숨겨져 있지 않다.

## 공학 골격과 내가 읽은 곳까지

이 저장소는 주말 스크립트처럼 보이지 않는다. Rust workspace가 크레이트 단위로 나뉘고, loader, romcore, sim, tools가 각자 차선을 가진다. falcgen은 프로토콜 층에서 payload를 생성하는 도구고, pe-sbat은 Secure Boot 경로 B의 네이티브 패처. 에뮬레이터 smoke test도 있다. 이백여 개 증거 디렉터리가 플랫폼, 세대, 보드별로 정리되고, 실패 사례까지 남는다. GA10x의 `ResenseBlocked`는 매트릭스에 그대로 새겨져 있다. 12월 29일부터는 16/20/40 전세대 언락 대회까지 열렸고, 공식 표현은 실리콘 복권이다.

Rust 전 행 리뷰는 하지 않았다. Python 쪽 진단 스크립트도 통독에서 멈췄다. TFLOPS와 fps는 전부 작자와 커뮤니티 보고고, 내가 확인한 건 증거 체인의 완결성, raw CSV와 로그가 저장소에 있다는 것, SHA-256이 대조된다는 것. 숨은 수확은 TU106版 1650에만 실재하고, TU116과 TU117에는 진짜로 RT도 텐서도 없다. 4GB VRAM이면 3M 모델은 학습할 수 있어도 제대로 된 LLM은 못 돌린다.

되돌릴 수 있다. 그건 진짜다. 값도 진짜다. 매冷부팅 재생, Secure Boot를 움직여야 함, S3 절전은 언락을 빠뜨림. 해보려면 예비 카를 집고, 먼저 읽기 전용 사전 점검. 주력 카는 건드리지 말 것.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/nv-uefi-unlocker-gtx1650-tu106-gpc-tpc-unlock-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

