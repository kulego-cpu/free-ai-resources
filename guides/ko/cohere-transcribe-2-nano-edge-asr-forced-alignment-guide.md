---
title: 'Cohere Transcribe 2와 Nano 분해: 4.00 GiB와 870 MiB에 14개 언어 인식과 단어 단위 정렬을 담았다'
description: 'Cohere Labs가 Apache 2.0 라이선스로 Cohere Transcribe 2와 Nano를 공개했다. 한 번의 인코딩으로 10 ms 단어 타임스탬프를 뽑아내고 강제 정렬기까지 된다. 모델 페이지와 config.json, FLEURS 표를 대조해 인코더 설계와 중국어 CER 실상, 몇 가지 하드 제약을 따져본다.'
pubDate: 2026-12-08
category: 'guide'
tags:
  - '음성인식'
  - 'Cohere'
  - '강제정렬'
  - '엣지ASR'
  - 'Apache2.0'
author: '小可'
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/cohere-transcribe-2-nano-edge-asr-forced-alignment-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


로컬에서 회의록이나 자막축을 만들려면 예전엔 세 단계를 엮어야 했다. Whisper로 글자를 뽑고, Wav2Vec2로 정렬하고, 마침표를 다시 얹었다. 이걸 묶기만 해도 환경 세팅에 반나절이 사라진다. 의존성, 버전 고정, API 변경 추적, 어느 하나 손 안 가는 게 없다.

Cohere Labs는 두 모델을 Hugging Face에 올렸다. 2B인 `cohere-transcribe-2.0`, 그리고 450M 동생 `cohere-transcribe-2.0-nano`. 둘 다 Apache 2.0이다. 두 저장소의 파일 목록과 `config.json`을 훑었다. 주력판의 `model.safetensors`는 4.00 GiB. 동생은 870 MiB에 그친다.

먼저 선을 긋자. 그대로 옮겨 써서 사고 나지 않게 하려고. 손에 H100이 없어서 `vLLM` 처리량은 못 돌렸고, 4.00 GiB 가중치를 내려서 FLEURS를 다시 돌려보지도 않았다. 아래 구조 필드와 용량, 오류율 수치는 공식 `README.md`와 `config.json`을 대조해 하나씩 옮겨 적었다. 로컬에서 재현 못 한 건 백서 수치라고 분명히 밝힌다. 이 수가 네 기계에 그대로 들어올까? 대부분 할인해서 봐야 한다.

<img src="https://img.freeaidog.com/images/blog/cohere-transcribe-2-pareto-wer-rtfx.webp" alt="Open ASR Leaderboard에서 Cohere Transcribe 2와 Nano의 단어 오류율과 처리량 파레토 비교" />

---

## 1. 연산 자원 전부 인코더 쪽에 쏟아부었다

`config.json`을 열면 클래스 이름이 `CohereAsrV2ForConditionalGeneration`이다.

인코더는 FastConformer 48층, 숨은 차원 1280, 어텐션 헤드 8개, 합성곱 커널 폭 9. 앞단은 128차원 log-mel을 8배 다운샘플링해 먹는다. 디코더는 8층으로 줄고 숨은 차원 1024. Q 헤드 8개에 KV 헤드 4개, 어휘표는 16384. 무게가 확실히 앞쪽에 기운다.

이 기우는 헛되지 않다. 단어 타이밍이 인코더 뒤에 매달린다. 10 ms 경계 헤드는 로컬 `transformers`로 가고, 80 ms Bayes-risk CTC 헤드는 `vLLM`에 넘긴다. 저장소에는 1.64 MB짜리 alignment tokenizer도 따로 들어 있다.

이미 글이 있고 시간축만 필요할까? 그러면 디코더를 건너뛰자. `model.model.encoder`로 음향 특성을 뽑고 `model.get_alignment_logits`를 한 번 거치면 축이 나온다. 그 8층 자기회귀를 굳이 깨울 이유가 뭐가 있나?

---

## 2. 중국어는 순위표만큼 강하지 않다

영어 총합에선 이 둘이 상위권에 선다. Open ASR 아홉 집합 평균 영어 WER을 나란히 놓으면 주력판 4.97%, 동생 5.77%, `whisper-large-v3`은 8.24%로 밀린다. FLEURS 14개 언어 평균은 앞쪽 2.99%, 뒤쪽 4.51%.

그 FLEURS 표를 맨 오지막 열, 중국어 zh까지 끌면 바람이 바뀐다.

주력판 중국어는 6.84% CER, 아직 볼 만하다. `Qwen3-ASR-1.7B`는 7.39%, whisper는 7.61%로 둘 다 앞선다.

진짜 벽은 중국어다. 주력판 6.84%인데 동생은 8.83%로 뛴다. `Qwen3-ASR-0.6B`는 7.73%, `thewhisper-large-v3-turbo`는 7.96%인데, 동생은 하나도 못 이긴다. 14개 언어 평균은 그리스어, 아랍어, 네덜란드어로 억지로 끌어내린 꼴이다. 중국어 받아쓰기만 한다면, 이 셈이 맞나?

---

## 3. 아픈 순서대로 나열한 몇 가지 제약

스트리밍은 없다. 통째로 넣고 나서야 글자가 나온다. 35초를 넘으면 무음 지점에서 자동 분할하고 `audio_chunk_index`로 다시 잇는다. `vLLM` 길은 VAD로 쪼개 WebSocket에 흘리는 가짜 스트리밍이니 진짜로 믿지 않는 게 좋다.

여러 사람 회의는 한 덩어리 글로 나온다. 클러스터링을 안 붙이면 누가 말했는지 어떻게 알까? 단어 타임스탬프도 다 믿지 말자. 평가는 영어, 프랑스어, 네덜란드어 세 언어뿐. 중국어와 일본어는 단어가 아니라 token 단위로 시간을 썬다. `vLLM`에 올리면 80 ms로 물러나고, 10 ms는 순수 `transformers`만 준다.

짧은 음성은 또 다른 함정이다. 3초 미만이면 자동 감지를 끄고 `language="zh"`로 못 박는 게 낫다. Common Voice에서 자동 감지는 주력판 오류율을 0.90 포인트 올리고 동생은 2.29까지 뛴다.

핫워드 표? 그것도 없다. 조건 제어는 언어 코드와 `transcript_mode` 두 개만 받는다. 앞쪽은 언어를 잠그고, 뒤쪽은 둘 중 하나다. verbatim은 감탄사와 말더듬을 남기고, clean은 지워버린다.

---

## 4. transformers에서 강제 정렬 쓰는 법

모델 코드는 이미 `transformers` main에 합쳐졌다. Python 3.11 이상이 필요하다. 로컬에서 디코더를 건너뛰고 가진 글자에 축만 얹고 싶다면 공식 예시를 따르자:

```python
import torch
from transformers import AutoModelForSpeechSeq2Seq, AutoProcessor

model_id = "CohereLabs/cohere-transcribe-2.0-nano"
processor = AutoProcessor.from_pretrained(model_id)
model = AutoModelForSpeechSeq2Seq.from_pretrained(model_id, device_map="auto")

# 순수 강제 정렬: 디코더를 건너뛰고 기존 전사문에 축을 맞춘다
inputs = processor.apply_transcription_request("meeting.wav", language="zh").to(model.device, dtype=model.dtype)
with torch.inference_mode():
    enc = model.model.encoder(inputs["input_features"], attention_mask=inputs["attention_mask"], output_hidden_states=True)
    logits = model.get_alignment_logits(enc, inputs["input_features"], inputs["attention_mask"])

aligned = processor.align_word_timestamps(
    "今天下午三点核对部署脚本",
    logits,
    inputs["attention_mask"],
    language="zh",
    audio_chunk_index=inputs["audio_chunk_index"],
)
print(aligned["chunks"])
```

PyTorch을 통째로 넣기 귀찮다면? 모델 카드의 엣지 생태계에 길이 몇 개 있다. `mlx-audio`는 Apple Silicon에서 네이티브 MLX를 돌린다. `CrispASR`은 두 모델의 GGUF 양자화 가중치를 내놓았다. Second State는 Rust 이식판 `cohere_transcribe_rs`를 냈다.

---

## 5. 쓸지 말지는 뭘 사느냐에 달렸다

네가 사는 건 바로 그 정렬 헤드다. 영어, 여러 언어 섞임, 긴 오디오에 단어 타임스탬프와 강제 정렬까지 얹으면, 이 4.00 GiB 주력판은 손에 잘 붙는다. 외부 정렬 모델 그 번거로움을 한 번에 덜고, Apache 2.0이라 상용 라이브러리에도 바로 넣을 수 있다.

다만 표준 중국어 오프라인 받아쓰기로 좁히고 용량을 1 GB에 담고 싶다면 동생은 손대지 않는 게 낫다. 8.83% 중국어 CER이 거기 놓여 있고, `Qwen3-ASR-0.6B`는 7.73%다. 여러 사람 회의도 기대하지 마라, 애초에 diarization이 없다. 외부 분리 그 VRAM 셈, 계산도 없이 결정할 텐가?

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/cohere-transcribe-2-nano-edge-asr-forced-alignment-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

