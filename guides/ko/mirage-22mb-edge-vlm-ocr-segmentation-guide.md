---
title: '22 MB에 시각 이해와 OCR까지: Cactus Mirage 2-bit 혼합 양자화 구조와 한계'
description: '5130만 파라미터를 21.6 MB짜리 mirage.cact로 압축해 삼성 갤럭시 S26 NPU 기준 74 ms 추론을 내세운 Cactus Mirage. 공식 블로그, Hugging Face config.json, HN 50785139 실사용 반응을 대조해 혼합 비트폭 용량 계산, 512px 축소 손실, 라틴 문자 전용 OCR 한계를 짚어봅니다.'
pubDate: 2026-12-07
category: 'guide'
tags:
  - '온디바이스비전'
  - '2-bit양자화'
  - 'OCR'
  - 'CactusCompute'
  - '엣지추론'
author: '小可'
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/mirage-22mb-edge-vlm-ocr-segmentation-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


Cactus가 `Mirage`를 공개한 날 바로 `Cactus-Compute/mirage`에서 `mirage.cact`를 내려받았습니다. 용량은 21.6 MB입니다.

21.6 MB 안에 VLM, 객체 탐지, 인스턴스 분할, OCR, 폼 추출까지 5개 기능이 한꺼번에 들어 있습니다. 꽤 과감한 설계입니다.

제 책상에는 삼성 갤럭시 S26 실기가 없어서 공식 수치인 NPU `74 ms`, CPU `107 ms` 지연 시간을 직접 재검증할 수는 없었습니다. 아래 아키텍처 필드는 모두 Hugging Face `config.json`과 대조했고, 지연 시간과 VQAv2 점수는 `cactuscompute.com/blog/mirage`, 커뮤니티 반응은 Hacker News 스레드 `50785139`에서 가져왔습니다.

HN에는 이미 브라우저 샌드박스와 로컬 스크립트로 돌려본 사람들이 꽤 있습니다. 반응은 냉정합니다. 사용자 `exe34`는 고양이를 비췄더니 `baby`라는 라벨이 나왔다고 적었습니다. 이런 오탐을 그대로 프로덕션에 올릴 수 있을까요. 다른 사용자 `sky2224` 역시 OCR 성능이 20 MB 미만의 RapidOCR보다 훨씬 떨어진다고 지적했습니다.

<img src="https://img.freeaidog.com/images/blog/mirage-22mb-architecture-overview.webp" alt="Cactus Mirage 온디바이스 5-in-1 비전 기능 및 씬 그래프 출력 구조" />

---

## 1. 21.6 MB 안에 숨은 혼합 비트폭 계산

Cactus 팀은 `51.3 million` 파라미터를 `2-bit Cactus Quants`로 약 `22 MB`에 담았다고 밝히며, 실제 `mirage.cact` 파일 크기는 `21.6 MB`입니다.

전체 가중치를 순수 2-bit로 계산하면 이론상 `12.825 MB` 남짓입니다. 나머지 9 MB 가까이는 어디서 나왔을까요. 답은 혼합 비트폭입니다.

`Cactus-Compute/mirage`의 `config.json`을 열어보면 `cact_bits_map` 항목이 보입니다:

```json
"cact_bits": 2,
"cact_bits_map": {
  "embedding": 4,
  "mhc": 4,
  "default": 2
}
```

신경망 전체를 2-bit로 깎아낸 것이 아닙니다. 토큰 임베딩 레이어와 4갈래 `mHC` 잔차 라우팅 행렬은 4-bit를 유지합니다. 인코더의 밴드형 합성곱 `HConvGLU` 채널과 일부 부동소수점 텐서는 아예 `16-bit` 정밀도로 남아 있습니다. 비중이 큰 밀집 행렬만 강하게 압축하고, 민감한 라우팅과 합성곱 경로는 높은 비트폭으로 받쳐주는 방식입니다. 전부 2-bit로 잘라냈다면 씬 그래프 생성 자체가 곧바로 무너졌을 가능성이 큽니다.

---

## 2. 512px 캔버스 축소와 HConvGLU 경량화

모바일 연산 한계에 맞추기 위해 Mirage는 인코더 앞단에서 두 가지를 강하게 잘라냈습니다.

첫 번째는 입력 해상도 고정입니다. `config.json`에 `"canvas": 512`가 명시돼 있고, `[32, 64, 128, 256, 512]` 5단계 `stem`을 거쳐 `16 × 16` 크기 `256`개 특징 셀로 줄어듭니다. 4K 데스크톱 스크린샷이든 고해상도 스캔 문서든 모델에 들어가기 전 무조건 512픽셀로 축소됩니다. x86 브라우저에서 약 1초짜리 로컬 POC를 돌린 HN 사용자 `c0wb0yc0d3r`도 정확도가 낮은 원인을 바로 짚었습니다. 큰 이미지를 그렇게 줄여버리면 이미 뭉개진 디테일을 추론 단계에서 되살릴 방법이 없습니다.

두 번째는 `HConvGLU`입니다. 일반 512차원 채널 믹싱은 `512 × 512` 행렬이 필요하지만, Mirage는 고정 Walsh-Hadamard 변환으로 3개의 밴드형 합성곱을 감싸 그룹당 `512 × 65` 가중치만 저장해 파라미터를 약 8배 줄였습니다. 뒤이은 12개 어텐션 블록은 `attn_kv_heads`가 `1`인 GQA와 임시 작업용 레지스터 토큰 `4`개로 구성됩니다.

디코더 쪽도 현실적으로 타협했습니다. 8개 디코더 레이어는 같은 회사의 `Needle`, `Whistle`과 바이너리를 공유하며 `18432`개 `Engram` 슬롯과 `4`개 `mHC` 레인을 사용합니다. 박스·마스크·문자를 전부 자기회귀 디코더가 한 토큰씩 뱉는 구조가 아니라, 탐지 헤드가 최대 `64`개 객체 박스와 `32`개 텍스트 영역을 출력하고 마스크는 프로토타입을 공유합니다. 실제 문자 해독은 독립된 4개 `CTC reader` 블록이 맡으며 `read_width`는 `320`으로 제한됩니다. 이보다 넓어지면 온디바이스 CTC 속도가 급격히 느려집니다.

---

## 3. 한글·한자는 못 읽고 범용 인식도 거칠다

가장 아픈 단점부터 짚겠습니다. 이 모델은 한국어, 중국어, 일본어를 전혀 읽지 못합니다.

`CTC` 텍스트 모듈은 라틴 문자 `306`개 슬롯만 지원합니다. 출력 가능한 ASCII 95자, 발음 구별 기호가 붙은 라틴 문자 일부, Latin Extended-A 128자, 문장부호 21자가 전부입니다. 한국어 영수증이나 간판 사진을 넣으면 깨진 문자열만 나옵니다.

장면 설명 역시 영어, 독일어, 프랑스어, 스페인어, 이탈리아어, 네덜란드어, 폴란드어 7개 유럽어만 지원합니다. 공식 데모에 실린 COCO `231049` 정지 표지판 예시에서도 프랑스어 악센트를 `ARRÉT`로 잘못 읽었습니다. 우연이 아니라 학습 범위 자체의 한계입니다.

텍스트 전용 LLM과 연결하는 실험도 Cactus 팀이 직접 `VQAv2` 검증셋 128장·256문항으로 테스트했습니다. Mirage가 뽑은 JSON을 `Qwen3-0.6B`에 넘긴 결과, `reasoning` 추적 문구까지 넣었을 때 `31.3`점이 나왔고 오히려 `reasoning`을 빼고 구조화 필드만 넘기자 `33.1`점으로 올랐습니다. 더 민망한 대조군도 있습니다. 전혀 상관없는 다른 이미지의 JSON을 넣었는데도 언어 사전 확률만으로 `22.2`점이 나왔습니다.

결국 `22.2`점 기준선을 빼면 시각 정보에서 온 순수 이득은 10점 남짓에 불과합니다. Cactus 팀 역시 글 말미에서 더 큰 텍스트 모델로 바꿔 실험해도 일관된 향상은 없었고 출력 포맷 붕괴만 잦았다고 인정했습니다.

HN에서는 범용성 지적도 이어졌습니다. `fzysingularity`와 `v9v` 모두 극도로 좁은 도메인이나 자체 증류 없이는 결과가 거칠다고 평했습니다. 또한 `aqua_coder`는 웹 데모에서 새 이미지를 올릴 때마다 모델 가중치를 다시 내려받는 캐싱 버그를 지적했습니다.

---

## 4. Python 연동과 Enum 추출 인터페이스

범용 인식 정확도는 아쉽지만 `extract`의 열거형 추출 인터페이스는 꽤 실용적입니다. 딕셔너리로 후보군을 넘기면 선택된 항목과 확률 분포를 바로 반환해 주어 번거로운 정규식 파싱을 줄여줍니다.

공식 `README.md` 기준 설치 후 첫 호출 시 엔진과 가중치가 자동 캐싱됩니다:

```bash
pip install -U cactus-compute
```

원하는 필드와 폴리곤 마스크 추출, 열거형 판단 코드는 다음처럼 작성합니다:

```python
import cactus

vision = cactus.Mirage()

# 0~1000 정규화 좌표 기준으로 박스, 점수, 폴리곤 마스크만 추출
record = vision.describe(
    "photo.jpg",
    sections=["objects", "text"],
    fields=["bbox", "score", "mask"],
    mask_format="polygons",
)
print(record)

# 구조화 폼 판단: 선택 항목과 확률 반환
decision = vision.extract("photo.jpg", {
    "sign": {"enum": ["stop", "yield", "speed limit"]}
})
print(decision["form"]["sign"])
```

네이티브 C 앱에서는 `cactus_load`로 `mirage.cact`를 올리고 `cactus_describe`에 RGB 배열을 넘기면 됩니다. `Needle`, `Whistle`, `Mirage` 세 모델을 한 엔진 인스턴스에 공존시킬 수 있지만, 세 가중치를 동시에 상주시켰을 때 실제 앱 로직에 남는 메모리가 얼마나 될지는 따져봐야 합니다.

---

## 5. 지금 당장 쓸 수 있는 영역

21.6 MB로 가능한 범위와 불가능한 범위는 위 수치로 대략 드러납니다. 512px 캔버스로 줄이면 12pt 코드 스크린샷 한 줄 높이가 고작 6픽셀 수준으로 뭉개집니다. 전체 PDF나 고해상도 터미널 화면 OCR은 무리입니다. 한국어·중국어·일본어 OCR이 필요하다면 20 MB 미만의 RapidOCR을 쓰는 편이 훨씬 낫습니다.

제 기준은 명확합니다. 범용 비전 작업에는 당장 쓰지 않을 생각입니다. 저장 공간이 극도로 빠듯한 해외 엣지 장비에서 영어 표지판 1차 분류나 고정 카메라 환경의 제한된 폼 enum 판별만 처리해야 한다면 Apache 2.0 라이선스로 열 줄짜리 `extract` 테스트를 돌려볼 만합니다.

실제로 테스트할 계획이라면 데모에 올라온 선별된 COCO 샘플 대신 실제 서비스 현장의 거친 사진으로 직접 한계를 확인해 보시기 바랍니다.

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/mirage-22mb-edge-vlm-ocr-segmentation-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

