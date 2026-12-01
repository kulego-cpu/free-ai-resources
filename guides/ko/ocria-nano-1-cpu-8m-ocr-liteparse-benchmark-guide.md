---
title: "8.1M 파라미터·순수 CPU 코어당 426ms: OCRia-nano-1 로컬 문서·표 파싱 성능 및 라이선스 함정 해부"
description: "GPU 없이 스캔 PDF와 표를 빠르게 파싱할 수 있는 LlamaIndex 8.1M CPU 파이프라인 OCRia-nano-1을 분석합니다. ParseBench-2 6개 차원 점수, 3개 CPU 파서가 차트에서 나란히 3.1점을 기록한 이유, LICENSE 부속서 A의 상용 제한 조항까지 짚어봅니다."
pubDate: 2026-12-01
author: "FreeAI Dog 편집부"
category: "실전 심화"
tags: ["OCRia-nano-1", "LiteParse", "CPU 추론", "OCR", "문서 파싱", "ONNX", "WASM", "가성비 하드웨어"]
featured: true
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/ocria-nano-1-cpu-8m-ocr-liteparse-benchmark-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


# 8.1M 파라미터·순수 CPU 코어당 426ms: OCRia-nano-1 로컬 문서·표 파싱 성능 및 라이선스 함정 해부

외장 GPU가 없는 구형 PC에서 스캔 PDF를 대량 처리하는 작업은 늘 번거롭다.

기본 내장된 Tesseract는 페이지당 평균 751ms가 걸리고 병합 셀이 섞인 표에서는 P90 지연이 2420ms까지 치솟으며 마크다운 표 구분선도 자주 깨진다. 그렇다고 4B급 문서 비전 언어 모델을 쓰자니 로컬 메모리가 부족하고 CPU만으로 이미지 추론을 돌리기엔 연산 비용이 버겁다.

LlamaIndex가 최근 Hugging Face에 공개한 `OCRia-nano-1`은 4B 교사 모델 `OCRia-1`을 500분의 1 수준인 **8.1M 파라미터**로 증류한 순수 CPU 전용 파이프라인이다. 가중치와 ONNX Runtime 전체 용량을 합쳐도 60~75MB 남짓이다.

저장소 구조와 `ParseBench-2` 데이터셋 명세, 그리고 `LICENSE` 부속서 원문까지 대조해 실제 성능과 적용 경계를 정리했다.

---

## 1. 단독 실행 스크립트는 없다: 반드시 LiteParse와 함께 구동

Hugging Face 저장소를 클론해도 `modeling_*.py`나 단독 파이썬 추론 스크립트는 들어 있지 않다. 모델 카드 안내대로 이 가중치는 오픈소스 로컬 파서 `LiteParse`의 OCR·레이아웃 백엔드로만 동작한다.

LiteParse는 디지털 원본 PDF의 공간 텍스트를 PDFium으로 페이지당 2~5ms 내에 읽어 내며, 스캔 이미지만 렌더링 후 OCR 백엔드로 넘긴다. CLI 설치 후 모델 풀 명령을 실행하면 sha256 해시 검증을 거쳐 가중치를 내려받고 기본 백엔드로 자동 전환된다:

```bash
pip install liteparse
lit models pull ocria-nano
lit parse scan.pdf --format markdown
```

기존 엔진과 비교하려면 `--ocr-backend tesseract` 옵션을 붙이고, 페이지 레이아웃 좌표 JSON이 필요하면 `--extract-blocks` 플래그를 사용하면 된다.

---

## 2. 8.1M 가중치 분해: 3.9M 문자 인식 + 4.27M 표 레이아웃 분석

가중치 목록을 펼쳐 보면 거대한 단일 비전 모델 대신 역할을 극도로 쪼갠 7개 모듈 파이프라인임을 알 수 있다:

```text
det.onnx         -> 텍스트 라인 분할 검출기, Depthwise 분리 합성곱, 0.08M
router.onnx      -> 언어 스크립트 및 상하 반전 판별 라우터, 0.04M
rec_latin.onnx   -> 라틴 문자 int8 CTC 인식기, 791자 지원, 0.80M
rec_world.onnx   -> 약 17개 언어 스크립트 CTC 인식기, 0.98M
rec_rtl.onnx     -> 아랍어·히브리어 우횡서 인식기, 0.71M
rec_cjk.onnx     -> 한국어·중국어·일본어 전용 CTC 인식기, 1.27M
tablenet.bin     -> LayoutNet: 텍스트 유닛 기반 6층 트랜스포머 + CNN 분기, 4.27M
```

앞선 6개 검출·인식 모델의 합은 고작 3.9M이다. 절반 이상의 비중을 차지하는 4.27M 규모 `LayoutNet`이 CNN 이미지 특징과 텍스트 좌표를 6층 경량 트랜스포머에 통과시켜 13개 레이아웃 블록을 분류하고 `colspan`·`rowspan`이 살아 있는 HTML 표까지 복원한다.

<img src="https://img.freeaidog.com/images/blog/ocria-nano-routing.webp" alt="OCRia-nano-1 텍스트 라인 검출 및 다국어 라우터 색상 분류 예시" />

데스크톱·서버는 네이티브 ONNX Runtime을 쓰며, 브라우저와 엣지 런타임은 `@llamaindex/liteparse-wasm`이 Rust 기반 `tract` 엔진으로 실행한다. 영문만 처리하고 레이아웃 분석을 끌 때 `{ scripts: ["latin"], layout: false }` 옵션을 주면 다운로드 용량이 1.5MB까지 줄어든다:

```typescript
import init, { LiteParse, OcriaNano } from "@llamaindex/liteparse-wasm";

await init();
const ocria = await OcriaNano.fromUrl();
const parser = LiteParse.withOcriaNano({ ocrEnabled: true, outputFormat: "markdown" }, ocria);
const result = await parser.parse(pdfBytes);
```

---

## 3. ParseBench-2 성적표와 '차트 3.1점' 동점의 실체

기술 보고서 `ocria-nano-1-report.pdf`는 동일한 16 vCPU 컨테이너에서 코어당 워커 1개씩을 배치하고 5개 호스트의 무작위 300페이지 평균 처리량을 측정해 비교했다:

| CPU 파싱 파이프라인 | ParseBench-2 총점 | 표 점수 | 레이아웃 | 차트 | 16코어 페이지/초 | 단일 코어 평균/P90 ms |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| LiteParse + Tesseract | 48.7 | 36.2 | 49.4 | 1.2 | 14.2 | 751 / 2420 |
| Marker 2.2.0 fast | 52.5 | 43.6 | 61.0 | 3.1 | 24.7 | 578 / 1111 |
| Indra 1.1.2 | 55.1 | 47.6 | 65.2 | 3.1 | 29.6 | 440 / 871 |
| LiteParse + OCRia-nano-1 | 59.2 | 59.5 | 72.4 | 3.1 | 27.8 | 426 / 862 |
| OCRia-1 4B GPU 교사판 | 87.0 | 89.9 | 89.2 | 77.4 | 미측정 | 미측정 |

<img src="https://img.freeaidog.com/images/blog/ocria-nano-accuracy-cost.webp" alt="ParseBench-2 기준 OCRia-nano-1과 타 CPU 파서 간 정확도 및 속도 비교" />

표에서 가장 먼저 의문이 드는 지점이 있다. `Marker 2.2.0 fast`, `Indra 1.1.2`, `LiteParse + OCRia-nano-1`처럼 구조가 전혀 다른 세 엔진이 차트 항목에서 소수점까지 똑같이 `3.1`점을 받았다.

공식 벤치마크 저장소 `run-llama/ParseBench`의 채점 규칙을 뜯어보면 이유가 풀린다. `ParseBench-2`는 2,645개 문서에서 추출한 4,317페이지 테스트셋을 Text, Formatting, Tables, Charts, Layout, Forms 6개 차원으로 단순 평균 내며, 숫자 오독이나 표 헤더 누락 시 심각도 상한 감점을 적용한다. 특히 568페이지로 구성된 `charts` 하위셋의 정답지는 각 차트에 대응하는 **전체 수치 데이터 테이블**이다.

순수 CPU OCR 파이프라인에는 막대 높이나 꺾은선 추세를 보고 표 수치를 역산해 내는 비전 디코더가 없다. 차트를 만나면 축 눈금과 범례 텍스트만 긁어내는 것이 전부라, 어떤 CPU 파서든 정답 수치표와의 일치율이 바닥 점수인 3.1점대에 걸리게 된다. 로컬에서 직접 점수를 재현하려면 아래 명령을 실행하면 된다:

```bash
uv run parse-bench run liteparse_ocria_nano --dataset parsebench-2
```

실질적 강점은 표와 레이아웃이다. Tesseract 조합 시 36.2점에 머물던 표 점수가 59.5점으로 뛰었고, 단일 코어 평균 426ms·P90 862ms로 속도도 두 배 이상 빨라졌다. LayoutNet을 끄면 초당 37.2페이지까지 빨라지지만 총점은 51.2점으로 내려앉는다.

실무 투입 전 체크할 기준 차이는 두 가지다. 서버 네이티브 ONNX Runtime 평균치인 426ms와 달리 브라우저 WASM 단일 스레드 환경에서는 노트북 실측 기준 페이지당 1000~4000ms가 걸린다. 또한 필기체 메모와 심하게 뭉개진 스캔 문서는 LiteParse 문서 자체에서도 한계로 못 박고 있어 실제 업무 문서의 P90 변동 폭은 테스트셋보다 클 수 있다.

---

## 4. Apache-2.0 껍데기와 LICENSE 부속서 A의 상용 제한

저장소 상단의 파란 `Apache 2.0` 배지만 보고 상용 제품에 그대로 넣으면 위험하다. 모델 저장소 `LICENSE` 끝부분을 읽어보면 실행 껍데기와 가중치 라이선스가 철저히 분리돼 있다.

**Attachment B**에 명시된 실행 엔진 측은 자유롭다. `LiteParse`는 Apache-2.0, `ONNX Runtime`은 MIT, 브라우저용 `tract`는 Apache-2.0 또는 MIT를 따른다.

반면 `OCRia-nano-1` 가중치에는 변형된 **Open RAIL-M** 약관이 걸려 있으며, 실질적 상용 제한은 파일 끝 **Attachment A 제2절 Commercial**에 숨어 있다. 전년도 매출 200만 달러 초과, 누적 투자·부채 조달 200만 달러 초과 기업은 연구 목적 외 무료 상용 이용이 불가하며, 회사 규모와 무관하게 LlamaParse와 경쟁하는 상용 파싱 서비스에 통합하는 행위도 금지된다.

개인 지식베이스나 초기 스타트업의 내부 RAG 파이프라인은 대개 면제 범위에 들어가지만, 사내 대규모 자동화 파이프라인이 경쟁 서비스 조항에 닿는지 등 경계선 해석은 약관 문구만으로 단정 짓기 어려우니 상용 배포 전 LlamaIndex 또는 법무 검토를 거치는 편이 안전하다.

---

## 5. 로컬 파이프라인의 현실적 역할 분담

8.1M CPU 모델 단독으로 통계 차트, 복잡한 수식, 난해한 필기체 스캔까지 해결하려 들면 기대에 못 미친다. GPU 없는 서버에서 `LiteParse`와 `ocria-nano`를 1차 필터로 배치해 대다수 인쇄 문서와 일반 재무표를 빠르게 마크다운으로 소화하고, 차트 비중이 높거나 판독 난도가 높은 페이지만 선별해 4B급 VLM이나 클라우드 API로 넘기는 2단계 라우팅이 가장 비용 효율적이다.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/ocria-nano-1-cpu-8m-ocr-liteparse-benchmark-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

