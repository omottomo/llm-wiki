---
title: Artificial Analysis
type: entity
created: 2026-12-01
updated: 2026-12-23
sources: [artificialanalysis-fable-5-2-vs-gemini-4-carbon, aitimes-217196, youtube-fWb6j9N6Q6Q, openai-community-gpt-6-3-astra, anthropic-claude-opus-sonnet-5-6, toloka-gpt-models-2026, mindstudio-claude-opus-5-6-review]
aliases: [AA, AAII, Artificial Analysis Intelligence Index]
tags: [조직, 벤치마크]
---

# Artificial Analysis

## 한눈에 요약

- Artificial Analysis는 여러 회사의 AI 모델을 같은 조건에서 직접 측정해 점수·비용·속도를 공개하는 독립 벤치마크 기관이다.
- 대표 지표인 지능 지수(AAII)는 평가 9종을 묶은 종합 점수로, 모델 출시 기사에서 "1위 탈환" 같은 표현의 근거가 된다.
- 회사 발표 수치와 달리 제3자가 쟀다는 점이 가치다. 다만 측정 설정(추론 강도, 대체 응답 여부)을 함께 봐야 한다.

## 무엇을 재나

지능 지수 v5.0.2는 평가 9종으로 구성된다. 코딩, 지식 노동, 과학 추론, 업무 자동화 등을 고루 섞었다 (→ [[sources/artificialanalysis-fable-5-2-vs-gemini-4-carbon|#59 AA Fable 대 Gemini 비교]]). 같은 모델도 추론 강도별로 따로 줄을 세우고, 과제당 비용·시간·출력 속도를 함께 낸다.

> 실시간 리더보드라 순위가 자주 바뀐다. 2026-11-10 기사는 "Fable 5.2가 1~3위 독식"이라고 썼다. 2026-12-01 현재는 GPT-6.2 Astra가 62점 동점으로 끼어 있다 (→ [[sources/aitimes-217196|#58 AI타임스 Fable 5.2]]·[[sources/artificialanalysis-fable-5-2-vs-gemini-4-carbon|#59 AA Fable 대 Gemini 비교]]).

### 제작사 발표표에 옮겨진 지수는 버전이 다르다 (2026-12)

지능 지수는 이제 제작사 출시표에도 오른다. 그런데 같은 모델의 값이 표마다 다르다.

| 모델 | OpenAI 표 (12-11, 버전 미표기) | Anthropic 표 (12-21, v5.1) |
|---|---|---|
| GPT-6.3 Astra | 64.0 | 61 |
| Claude Fable 5.2 | 64.8 | (없음) |
| Claude Opus 5.5 | 59.1 | (없음) |
| Claude Opus 5.6 | (출시 전) | 65 |
| Gemini 4 Neon | 61.5 | 59 |

(→ [[sources/openai-community-gpt-6-3-astra|#73 GPT-6.3 Astra 공식 발표]]·[[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]])

> 모순 플래그: 같은 Astra가 64.0과 61, 같은 Neon이 61.5와 59다. Opus 5.5도 OpenAI 표는 59.1, Anthropic 그래프를 옮긴 리뷰는 55다 (→ [[sources/mindstudio-claude-opus-5-6-review|#75 MindStudio Opus 5.6 실사용]]). Anthropic 표는 v5.1을 밝혔고, 12-01 이 위키가 본 리더보드는 v5.0.2였다. 버전이 바뀌며 점수가 다시 매겨진 것으로 추정되지만, 원 리더보드로 확인하진 않았다.

Toloka는 출시 시점 AA 지수에서 GPT-6.3 Astra가 2위, Fable 5.2보다 1점 낮았다고 전한다 (→ [[sources/toloka-gpt-models-2026|#77 Toloka GPT 라인업]]). OpenAI 표의 64.0 대 64.8과 맞는 설명이다.

## 이 위키에서의 등장

- **독립 비교의 근거** — Fable 5.2와 Gemini 4 Carbon을 같은 잣대에서 비교 ([[analysis/fable-5-2-vs-frontier-models|Fable 5.2와 경쟁 모델 비교]])
- **2026-12 발표표 모순의 한가운데** — 지수 버전에 따라 같은 모델 점수가 달라진 사례 ([[analysis/gpt-6-3-astra-vs-claude-5-6|GPT-6.3 Astra와 Claude 5.6 비교]])
- **벤치마크 해석법의 예** — 점수와 과제당 비용을 함께 보는 방식 ([[concepts/ai-model-benchmarks|AI 모델 벤치마크 읽는 법]])
- **오픈 모델 순위의 근거** — 2026-12 분야별 오픈 모델 영상이 가장 많이 기대는 순위표다. 다만 옮겨 온 점수가 원 순위표와 어긋난 예도 있다(Kimi K3.1 지수: 영상 46.6, 독립 보도 46) ([[concepts/open-weight-models|오픈 웨이트 모델]]) (→ [[sources/youtube-fWb6j9N6Q6Q|#62 분야별 오픈모델 1위]])

## 함께 읽기

- [[concepts/ai-model-benchmarks|AI 모델 벤치마크 읽는 법]] — 이 기관 수치를 어떻게 읽을지
