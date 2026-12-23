---
title: Google Gemini
type: entity
created: 2026-12-01
updated: 2026-12-23
sources: [anthropic-fable-mythos-5-2, artificialanalysis-fable-5-2-vs-gemini-4-carbon, anthropic-claude-opus-sonnet-5-6, openai-community-gpt-6-3-astra, mindstudio-claude-opus-5-6-review, toloka-gpt-models-2026]
aliases: [Gemini, 제미나이, Gemini 4 Carbon, Gemini 4 Neon, Gemini Helium]
tags: [제미나이, AI모델, 구글]
---

# Google Gemini

## 한눈에 요약

- Google Gemini는 구글의 대형 언어 모델 계열로, 2026-11 기준 최상위판은 Gemini 4 Carbon이다.
- Fable 5.2 출시 직전 독립 지능 지수 1위였고, Fable 5.2에 5점 차로 밀려 2위가 됐다.
- 업무 자동화 평가에서는 여전히 Fable 5.2보다 높고, 최고점 기준 과제당 비용은 Fable의 약 1/3이다.

## Fable 5.2와 겨룬 지점

[[entities/artificial-analysis|Artificial Analysis]]의 지능 지수에서 Gemini 4 Carbon High는 60점이다. Fable 5.2 Max는 65점이다(2026-12-01 기준) (→ [[sources/artificialanalysis-fable-5-2-vs-gemini-4-carbon|#59 AA Fable 대 Gemini 비교]]). 둘만 비교하면 9개 평가 중 Gemini가 3개에서 앞선다. 업무 자동화(AutomationBench-AA), 터미널 작업(Terminal-Bench 4.1), 문서 처리(GDP.pdf)다 (→ [[sources/artificialanalysis-fable-5-2-vs-gemini-4-carbon|#59 AA Fable 대 Gemini 비교]]).

Anthropic 발표 표에서도 AutomationBench는 Gemini 4 Carbon(53.9%)이 Fable 5.2(51.4%)보다 높다 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]). 토큰 단가는 입력 4달러·출력 20달러로 Fable의 절반이다 (→ [[sources/artificialanalysis-fable-5-2-vs-gemini-4-carbon|#59 AA Fable 대 Gemini 비교]]).

## 2026-12 비교표의 Gemini 4 Neon·Gemini Helium

2026-12 두 회사 발표표에는 Carbon 대신 **Gemini 4 Neon**이 비교 대상으로 나온다. Anthropic 표에는 **Gemini Helium**도 있다 (→ [[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]]·[[sources/openai-community-gpt-6-3-astra|#73 GPT-6.3 Astra 공식 발표]]). 두 모델이 Carbon과 어떤 관계인지는 이 위키가 확인한 자료에 없다.

| 평가 (2026-12 기준) | Gemini 4 Neon | Gemini Helium | 같은 표 1위 |
|---|---|---|---|
| AutomationBench 1.5 (업무 자동화) | **71.0%** | 52.0% | Gemini 4 Neon |
| Terminal-Bench 4.1 | 65.2% | 60.0% | Opus 5.6 73.0% |
| AA Intelligence Index v5.1 | 59 | 55 | Opus 5.6 65 |

(→ [[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]])

업무 자동화에서 Gemini가 앞서는 흐름은 Fable 5.2 때와 같다. 다만 OpenAI 표는 Gemini 4 Neon의 Terminal-Bench 4.1을 61.2%로 적었다 (→ [[sources/openai-community-gpt-6-3-astra|#73 GPT-6.3 Astra 공식 발표]]). 같은 모델·같은 벤치마크인데 두 표가 4%p 다르다.

평소 Gemini 4 Neon을 주력으로 쓰는 테스터들은 "쓰기 편하고 즐겁다"는 이유로 Neon을 계속 고른다고 했다 (→ [[sources/mindstudio-claude-opus-5-6-review|#75 MindStudio Opus 5.6 실사용]]). Toloka Arena(2026-12-17)에서 Gemini 4 Carbon은 GPT-6.3 Astra와 같은 74%로 공동 5위다 (→ [[sources/toloka-gpt-models-2026|#77 Toloka GPT 라인업]]).

> 이름이 비슷하지만 [[entities/google-gemma|구글 Gemma]]와는 다르다. Gemma는 기기에서 직접 돌리는 공개 경량 모델이고, Gemini는 클라우드로 쓰는 대형 모델이다.

## 이 위키에서의 등장

- **Fable 5.2의 직접 경쟁자** — 점수·비용·속도 비교 ([[analysis/fable-5-2-vs-frontier-models|Fable 5.2와 경쟁 모델 비교]])
- **2026-12 비교표의 제3자** — GPT-6.3 Astra·Opus 5.6 비교에서 업무 자동화 1위 ([[analysis/gpt-6-3-astra-vs-claude-5-6|GPT-6.3 Astra와 Claude 5.6 비교]])

## 함께 읽기

- [[analysis/fable-5-2-vs-frontier-models|Fable 5.2와 경쟁 모델 비교]] — 한 표로 보는 차이
- [[entities/google-gemma|구글 Gemma]] — 같은 회사의 온디바이스 모델
