---
title: "254KB 영어 TTS가 ESP32에 들어간다: Kanti Tiny의 샘플 단위 대조"
description: "Kanti Tiny는 영어 음성 합성을 엔진까지 포함해 254KB로 압축한다. 순수 C99, 실행 시 메모리 할당 없음, 24kHz 모노, Apache-2.0. make test는 고정 시드로 50개 문장의 샘플 수와 체크섬을 비교하고, 데스크톱과 에뮬레이터와 실물 C3/P4가 샘플까지 똑같이 출력한다. 왜 이렇게 작은지, 세 명령어로 한 문장 들어보는 법, 보드 매트릭스 중 어디까지 실측이고 어디는 추정인지, PSRAM 없는 경로가 아직 실물 보드에서 못 돌아간 함정까지 짚는다."
pubDate: 2026-12-30
author: "운영팀"
category: "工程拆解"
lang: ko
tags: ["Kanti-TTS", "Text-To-Speech", "ESP32", "Edge-AI", "Offline-AI", "C99"]
featured: false
---

> 📌 **원문 안내**: 본 가이드는 [FreeAI Dog 공식 플랫폼](https://freeaidog.com/ko/blog/kanti-tts-254kb-cpu-esp32-edge-tts-guide/)에서 최초 발행되었습니다. 실시간 LLM 가용성 레이더 및 인터랙티브 테스트 도구는 공식 사이트를 방문하세요: [https://freeaidog.com/ko/](https://freeaidog.com/ko/).


<img src="https://img.freeaidog.com/images/blog/kanti-tts-254kb-cpu-esp32-edge-tts-guide.webp" alt="Kanti Tiny — 문장을 입력하면 소리가 난다, 엔진 포함 254KB, 데스크톱과 브라우저 청취" />

## 254KB, 엔진 포함

Kanti Tiny는 영어 텍스트-음성 합성을 엔진까지 통째로 254KB에 넣는다. 순수 C99, 실행 중 malloc 한 번 안 부른다. 24kHz 모노 출력, Apache-2.0. 저장소 kantiai/kanti-tts는 12월 27일에 생겼고, Show HN에 올라 이틀 만에 200표를 넘었다.

처음엔 안 믿었다. 이만큼 작은 합성기는 대개 음질을 버리거나 음소만 나열한다. 구현과 테스트를 다 읽고 나서 이 글을 남겼다. 뉴럴망을 무리해 마이컴에 끼우는 길을 택하지 않았다. 다른 길이다. 무거운 작업을 미리 표로 뽑아둔다. 실행 땐 표를 찾고 약간의 산술만 한다. 그리고 시드를 고정한다. 시드를 박으면 모든 단계가 결정적이고, 결과도 샘플 단위로 검증된다.

## 작고, 힙도 건드리지 않는다

두 조각이다. g2p는 음소, kt는 합성. 따로 컴파일한다. `kt_init()`은 딱 한 번 돌아 약 238KB 표를 메모리에 편다. 이후 `kt_say()`를 부를 때마다 콜백 `sink`에 16비트 부호 있는 샘플을 최대 192개 넘긴다. WAV로 써도 되고, 오디오 드라이버로 바로 흘려도 된다.

고정 길이 버퍼, 제자리 쓰기. malloc 없고, 재귀로 스택을 터뜨리지 않고, libc 안에서 몰래 할당하는 경로도 피한다. 왜 따지나. Cortex-M, RISC-V, ESP32는 MMU가 없어서 힙이 본디 귀하다. 실행 동작을 미리 계산할 수 있다. 이건 "모델을 몇 GB로 양자화했나"보다 마이컴의 현실에 가깝다.

## 진짜 볼 곳은 make test

```sh
make test
```

시드 `0x5EED1234`를 쓰고, test/sentences.txt의 50개 문장을 하나씩 합성한다. 각 줄의 샘플 수와 체크섬을 기준값과 대조해서, 전부 맞아야 `50 of 50 sentences match, sample for sample`이 뜬다.

이게 왜 값지냐. 네이티브 데스크톱 빌드, S3와 옛 ESP32의 여러 에뮬레이터, 실물 C3와 P4. 샘플이 똑같이 떨어진다. 칩을 바꿀 때 추측이 아니라 특정 샘플까지 좁힐 수 있다. 펌웨어에 싣고 나중에 보드를 바꿀 여지까지 있는 음성 부품이라면, 이건 벤치마크보다 훨씬 쓸모 있다. 데스크톱에서 맞춘 동작이 그대로 ESP32로 넘어가나? 테스트가 바로 그 전제로 설계됐고, 그렇게 검증한다.

## 세 명령어로 한 문장 듣기

macOS나 Linux에서 C99 컴파일러, Clang이나 GCC, 그리고 GNU Make를 먼저 챙긴다. 그러면:

```sh
git clone https://github.com/kantiai/kanti-tts
cd kanti-tts
make kanti
./kanti "Your coffee is ready." kanti.wav
```

`kanti.wav`를 플레이어로 연다. 자동 재생은 `make say`가 `afplay`, `aplay` 순으로 시도한다. kantiai.com 첫 화면에 입력해서 들어보는 브라우저 상자가 있다. clone할지 정하기 전에 먼저 들어봐도 된다.

## 보드 장부 — 실측과 추정의 선

BOARDS.md는 솔직하다. 실물에서 돈 건 C3와 P4뿐. 나머지는 대부분 에뮬레이터에 명령 개수에서 추정한 값이다. 저자도 에뮬레이터는 실제 칩 속도가 아니라고 미리 밝히고, 보드와 문장과 걸린 초를 issue로 올려달라고 한다. 추정을 실측으로 읽지 말 것.

| 보드 | 탑재 가능 | RAM 바이트 | 음성 1초당 계산 초 | 근거 |
|---|---:|---:|---|---|
| ESP32-P4 PSRAM 탑재 | 예 | 531,696 | 0.50 | 실물 측정, Olimex에서 50문장 전부 일치 |
| ESP32-C3 | 예 | 293,580 | 6.0 | 실물 측정, 표를 flash에, 9번 전부 일치 |
| ESP32-S3 N16R8 | 예 | 535,872 | 0.56~0.97 | 듀얼코어 추정, 8MB PSRAM 에뮬 |
| ESP32-S3 N8R2 | 예 | 535,872 | 0.60~1.09 | 듀얼코어 추정, 2MB PSRAM |
| Teensy 4.1 | 예 | 518,384 | 1.4~7.2 | Cortex-M7 코어 단위 추정 |
| NUCLEO-H743ZI2 | 예 | 518,384 | 1.8~8.9 | Cortex-M7 코어 단위 추정 |
| Pico 2 Arm 코어 | 예 | 518,384 | 7.9~33 | Cortex-M33 코어 단위 추정 |
| Pico 2 RISC-V 코어 | 예 | 518,400 | 14~85 | RISC-V 코어 단위 추정 |
| 옛 ESP32 WROVER | 예 | 518,400 | 5.0~23 | 싱글코어, 느림 |
| ESP8266 / STM32F407 / nRF52840 | 아니오 | | | 안 들어감 |

1 아래면 칩이 재생보다 빠른 것, 듀얼코어 S3가 이 구간이다. P4는 실측 0.50으로 여유 있다. C3는 로엔드 싱글코어, 6.0은 합성에 음성 몇 배의 계산이 든다는 뜻이다. 버튼 누르고 반초 뒤에 읽는 정도는 쓸 수 있지만, 연속 대화는 무리다. Pico 2 RISC-V는 14~85, 사실상 긴 음성 사전 생성용이다.

## PSRAM이 없다면

S3 N8처럼 PSRAM 없는 보드엔 전용 길이 있다. 표를 내 PC에서 펴서 flash에 구워 바로 읽는다. 그러면 그 RAM을 비운다. RAM을 약 238KB 아끼고 flash를 약 46KB 더 쓴다. 듀얼코어에서 `kt.c` 예약이 약 513KB에서 약 275KB로 준다. 이 길도 에뮬레이터에선 50문장이 샘플 단위로 일치한다.

버전 구석도 있다. 데스크톱과 S3는 ESP-IDF v5.5.2에 그 gcc 14.2.0으로 빌드한다. PSRAM 없는 테스트 프로그램은 v6.1.1로 바뀌어 있었다. 함정도 먼저 쓴다. 이 길은 아직 실물 보드에서 못 돌렸다. 속도는 저자가 unknown으로 적어놨다. 컴파일되고 동작을 검증할 수 있는 건, 실물에서 출하할 수 있는 것과 동의어가 아니다. 물음표 하나 남긴다.

## C 밖

Python은 `pip install kanti-tts`, Node나 웹은 `npm install kanti-tts`, 예제는 kanti-sdk. 안드로이드엔 Kanti Voice가 있어서 웹 페이지를 읽어주고 시스템 음성으로도 쓸 수 있다. 코드는 kanti-android-voice. 같은 건 API와 샘플 동작이다. 성능도 같은가? 아니다. 실측 속도는 아직 C3와 P4 숫자뿐, 나머진 직접 돌려야 한다.

## 기대하지 말 것

영어 전용. 중국어는 아직 미지원. 24kHz 모노로, 분명한 합성 목소리다. 클라우드 대규모 모델과 자연도를 비교하지 않는 게 좋다. 사이트 초기 16kHz 음원은 더 거칠다고 저자 스스로 선을 긋는다. flash는 257~281KB 대역이고, 여기에 내 프로그램과 Wi-Fi와 오디오 출력이 얹힌다. 헤드라인 254만 보고 최소 flash 칩을 주문하지 말 것.

제품에 올릴까. 먼저 딱 두 관문. 영어 한정이라는 것, 그리고 그 자연도를 받아들일 수 있는가. 실측 속도는 C3와 P4뿐, 나머진 직접 얹어야 한다. 둘 다 통과해야 공구함에 들어간다. 안 되면 클라우드를 그대로 쓴다.

## 출처

- 사이트와 브라우저 청취 https://kantiai.com/
- 엔진과 테스트 https://github.com/kantiai/kanti-tts
- 보드 호환 docs/BOARDS.md, PSRAM 없는 경로 docs/ESP32-S3.md
- Python과 Node SDK https://github.com/kantiai/kanti-sdk
- 안드로이드 https://github.com/kantiai/kanti-android-voice
- HN 스레드 https://news.ycombinator.com/item?id=51104266

---

> 💡 **원문 출처 및 실시간 모니터링**：
> - 원문 출처: [FreeAI Dog 공식 블로그](https://freeaidog.com/ko/blog/kanti-tts-254kb-cpu-esp32-edge-tts-guide/)
> - 무료 대형 언어 모델 실시간 가용성 및 지연 시간 측정은 [FreeAI Dog 가용성 레이더](https://freeaidog.com/ko/radar/)에서 확인하세요.

