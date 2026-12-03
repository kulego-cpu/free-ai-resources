---
title: "2B 파라미터·5GB 가중치로 복잡 레이아웃 PDF 로컬 파싱: IBM Granite Docling V2 2B 실측과 VRAM 계산"
description: "Hugging Face 1차 모델 카드와 가중치 파일을 바탕으로 IBM의 오픈소스 문서 파싱 VLM granite-docling-v2-2b를 분석한다. 8GB VRAM과 Mac MLX 환경에서의 5.01GB 가중치 현실 장벽, DocLang 구조화 출력, 20,502페이지 벤치마크를 점검한다."
pubDate: 2026-12-03
author: "Xiaoke · FreeAI Dog 핵심 개발팀"
category: "일반 하드웨어"
tags: ["GraniteDocling", "로컬OCR", "PDF파싱", "DocLang", "MLX", "온디바이스"]
featured: true
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/granite-docling-v2-2b-local-ocr-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


# 2B 파라미터·5GB 가중치로 복잡 레이아웃 PDF 로컬 파싱: IBM Granite Docling V2 2B 실측과 VRAM 계산

어제 Hugging Face 트렌딩에서 `ibm-granite/granite-docling-v2-2b`를 봤을 때 첫 반응은 "또 OCR 장난감 하나 나왔나"였다. 마침 책상 위에 스캔본 투자설명서가 펼쳐져 있었다. 2단 구성에 병합 셀, 줄 안에는 LaTeX 수식까지 섞여 있다. 기존 Tesseract에 PaddleOCR을 엮은 파이프라인은 3페이지 표에서 무너졌다. 좋다, 이걸로 한번 들이받아 보자.

먼저 저장소 파일 목록을 내려받아 봤다. Apache 2.0 라이선스에 베이스는 `granite-4.0-1b`다. `model.safetensors`가 `5118.5 MB`, 저장소 전체가 `5.01 GB`다.

---

## 1. 5GB 가중치를 일반 하드웨어에서 계산해 보면

"2B 모델이면 4GB VRAM에서 거뜬하다"는 글이 많은데, 그건 어림짐작이다.

`granite-docling-v2-2b`의 기본 `model.safetensors`는 `5.01 GB`다. 이걸 기본 정밀도로 6GB VRAM 노트북용 RTX 3060에 올리면 이미지 인코더와 KV 캐시가 붙는 순간 바로 OOM이 난다.

8GB VRAM 데스크톱 카드는 원본 가중치를 안정적으로 올릴 수 있지만 동시 배치 처리 여유는 적다. 8GB 메모리 MacBook Air에서 BF16을 그대로 돌리면 스왑에 걸린다. MLX 양자화 버전으로 바꾸거나 IBM이 함께 공개한 `500M` 버전 `granite-docling-v2-500m`으로 내리는 편이 낫다.

---

## 2. Markdown이 아니라 DocLang XML을 뱉는다

출력 형식은 약간 반직관적이다. Markdown이 아니라 좌표가 붙은 XML 덩어리, 모델 카드에서 `DocLang`이라 부르는 포맷을 뱉는다.

페이지 안의 모든 요소에 좌표가 달린다. 심지어 그림 속 작은 글씨까지 `512 x 512` 격자 기준 `x0 y0 x1 y1`으로 잡힌다. 표는 OTSL 셀 토큰을 쓰고 수식은 바로 LaTeX로 변환한다.

<img src="https://img.freeaidog.com/images/blog/granite-docling-v2-doclang.webp" alt="Granite Docling V2 DocLang 2단 문서 및 좌표 포함 XML 마크업 비교" />

왜 한 단계를 더 거칠까? 태그와 좌표가 모두 단일 토큰이라 생 HTML을 뱉는 것보다 토큰 소모를 크게 줄여주기 때문이다. 형식이 엄격해 프로그램으로 기계적 검증이 가능하며, `docling-core`를 통해 Markdown, HTML, JSON으로 무손실 변환된다.

다만 한 가지 의문이 남는다. 페이지당 좌표 태그가 수백 개씩 몰리는 초고밀도 재무제표 스캔본에서는 출력 길이가 길어져 지연 시간이 늘어나지 않을까? 모델 카드에는 극단적 밀집 표의 지연 분포가 없어 실제 재무제표 PDF를 돌려봐야 알 수 있다.

---

## 3. 20,502페이지 벤치마크의 핵심 수치

모델 카드는 10개 벤치마크를 합산한 총 `20,502`페이지 결과를 제시한다. `granite-docling-v2-2b`의 콘텐츠 `1 - NED` 점수는 `95.8%`이고, 편집 거리는 이전 세대 `granite-docling-258M`의 `23.3%`에서 `4.2%`로 줄었다.

언어 지원은 한국어, 중국어, 일본어와 영문 혼용 페이지가 강화됐다. 손글씨 양식도 읽지만 저자들도 인쇄체 정확도가 확실히 더 높다고 밝힌다.

처리량 수치는 극단적이다. H100 단일 카드에서 vLLM과 MTP 추측 디코딩을 켜면 초당 10페이지, 끄면 초당 7페이지다. 소비자용 그래픽카드에서는 이 숫자를 기대하지 말자. 로컬 지식 베이스 PDF 슬라이싱 용도라면 페이지당 1~2초 지연으로 충분하다.

<img src="https://img.freeaidog.com/images/blog/granite-docling-v2-speed-bench.webp" alt="Granite Docling V2 2B 및 500M 20,502페이지 정확도 대비 H100 처리량 비교" />

---

## 4. 로컬에서 가장 짧게 확인하는 방법

모델 카드는 `transformers`, `vllm`, `mlx` 지원을 명시하고 있다. Linux나 Windows의 NVIDIA 환경에서 먼저 한 페이지만 시험해 보려면 의존성을 설치하고 프로세서부터 당겨오면 된다.

```bash
pip install -U transformers torch pillow docling-core
python3 -c "from transformers import AutoProcessor, AutoModelForVision2Seq; AutoProcessor.from_pretrained('ibm-granite/granite-docling-v2-2b')"
```

로컬 디스크에 5GB 여유를 내지 않고 결과만 빠르게 보고 싶다면 Hugging Face의 공식 `granite-docling-v2-playground`에 복잡한 표 몇 장을 올려볼 수 있다.

미리 선을 그어두자면 이 모델은 순수 문서 파싱 전용이다. 사진 속 고양이와 강아지를 두고 수다 떠는 범용 VQA 모델로 쓰면 안 된다. 내가 무엇을 파싱할지부터 정해야 한다. 깔끔한 영문 레이아웃 위주라면 굳이 `2B`를 올릴 필요 없이 `500M` 버전으로 충분하다.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/granite-docling-v2-2b-local-ocr-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

