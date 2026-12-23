---
title: "분석 — Fable 5.2와 경쟁 모델 비교 (2026-11)"
type: analysis
created: 2026-12-01
updated: 2026-12-23
sources: [anthropic-fable-mythos-5-2, aitimes-217196, artificialanalysis-fable-5-2-vs-gemini-4-carbon, youtube-rCl_DAxP2cI, toloka-gpt-models-2026, openai-community-gpt-6-3-astra]
tags: [분석, 페이블, AI모델, 벤치마크, 비용절감]
---

# 분석 — Fable 5.2와 경쟁 모델 비교 (2026-11)

## 결론 먼저

> Claude Fable 5.2는 2026-11 기준 종합 1위 모델로, 에이전트형 코딩·지식 노동·로보틱스에서 전작과 경쟁 모델을 크게 앞선다. 다만 업무 자동화는 Gemini 4 Carbon이 앞서고, 최고 강도로 돌리면 가장 비싸다. 그래서 Anthropic조차 일상 업무는 Opus 5.5로 시작하라고 권한다. (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]·[[sources/artificialanalysis-fable-5-2-vs-gemini-4-carbon|#59 AA Fable 대 Gemini 비교]])

## 비교표

공식 발표 표 기준, 각 모델 최고 강도다(2026-11 기준). 굵은 글씨가 그 줄의 1위다.

| 평가 | Fable 5.2 | Opus 5.5 | GPT-6 Astra | Gemini 4 Carbon |
|---|---|---|---|---|
| FrontierCode 2.0 (에이전틱 코딩) | **49.1%** | 45.5% | 42.8% | 41.1% |
| FrontierSWE v2 | **69.9%** | 62.3% | 65.5% | 61.2% |
| AutomationBench (업무 자동화) | 51.4% | 42.5% | 41.4% | **53.9%** |
| OSWorld 2.1 (컴퓨터 사용) | **89.3%** | 87.2% | 79.5% | 81.5% |
| Remote Labor Index (지식 노동) | **41.3%** | 21.3% | 20.8% | — |
| Humanity's Last Exam (도구 사용) | **74.2%** | 67.7% | 57.2% | — |
| RoboDojo Sim (로보틱스) | **64.9%** | 39.4% | 29.8% | — |
| Chartography (차트 인식) | **73.4%** | 64.4% | 71.0% | 72.5% |
| 토큰 단가 (입력/출력) | $8 / $40 | $4 / $20 | — | $4 / $20 |

(→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]·[[sources/artificialanalysis-fable-5-2-vs-gemini-4-carbon|#59 AA Fable 대 Gemini 비교]])

> 주의: 이 표는 Anthropic이 고른 벤치마크와 Anthropic의 측정이다. Gemini 4 Carbon의 FrontierCode 점수는 Medium 강도로 표기돼 있어 동일 조건이 아니다. GPT-6 Astra 가격은 이 위키가 확인한 자료에 없다. 2026-12 흡수한 자료로는 출시가가 입력 10달러·출력 50달러다. GPT-6.2 Astra부터 8달러·40달러로 내렸다 (→ [[sources/toloka-gpt-models-2026|#77 Toloka GPT 라인업]]).

> 컴퓨터 사용(OSWorld)은 실사용과 방향이 엇갈린 기록이 있다. 2026-09 한 유튜버의 1회 실측에서는 당시 Fable(5.1 추정)이 GPT-6 Astra보다 오클릭이 잦고 그림도 거칠었다 (→ [[sources/youtube-rCl_DAxP2cI|#63 Astra vs Fable 컴퓨터 유즈]]). 버전과 조건이 달라 직접 비교는 어렵다. 자세한 내용은 [[concepts/computer-use|컴퓨터 유즈]].

### 전작(Fable 5.1) 대비

가장 크게 뛴 곳은 에이전트형 작업이다. FrontierCode는 32.4%에서 49.1%로, Remote Labor Index는 17.9%에서 41.3%로, RoboDojo는 27.6%에서 64.9%로 올랐다 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]). 가격은 20% 내렸고 안전장치 오차단은 약 55% 줄었다. 자세한 표는 [[entities/claude-fable|Claude Fable]]에 있다.

### Opus 5.5 대비

점수만 보면 Fable 5.2가 대부분 앞서지만 격차는 4~7%p 수준인 항목이 많다. 반면 단가는 두 배다. 그런데 과제당 비용은 역전된다. FrontierCode 2.0에서 Fable 5.2 High는 45.3%를 6.72달러에, Opus 5.5 Max는 45.5%를 12.82달러에 냈다 (→ [[sources/aitimes-217196|#58 AI타임스 Fable 5.2]]). 지식 노동 Elo는 Opus 5.5(1800)가 Fable 5.2(1785)보다 조금 높다 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]).

### Gemini 4 Carbon 대비

독립 측정인 Artificial Analysis 지능 지수에서 Fable 5.2 Max 65점, Gemini 4 Carbon High 60점이다. 둘만 놓으면 9개 평가 중 6 대 3으로 Fable이 앞선다 (→ [[sources/artificialanalysis-fable-5-2-vs-gemini-4-carbon|#59 AA Fable 대 Gemini 비교]]). Gemini가 이긴 3개는 업무 자동화, Terminal-Bench 4.1, 문서 처리(GDP.pdf)다.

비용은 강도에 따라 뒤집힌다. 최고점끼리는 Fable이 과제당 약 3.4배 비싸다. 반면 Fable 5.2 Medium(56점, $3.80)은 Gemini 4 Carbon Medium(58점, $6.59)보다 싸고 네 배 가까이 빠르다 (→ [[sources/artificialanalysis-fable-5-2-vs-gemini-4-carbon|#59 AA Fable 대 Gemini 비교]]).

### GPT-6 Astra 대비

공식 표에서 GPT-6 Astra는 비교 항목 대부분에서 Fable 5.2보다 낮다. 로보틱스(29.8% 대 64.9%)와 지식 노동(20.8% 대 41.3%) 격차가 특히 크다 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]).

> 다만 2026-12-01 현재 Artificial Analysis 리더보드에는 후속판 GPT-6.2 Astra가 올라와 있다. Max 62점으로 Fable 5.2 Xhigh·High와 동점이다 (→ [[sources/artificialanalysis-fable-5-2-vs-gemini-4-carbon|#59 AA Fable 대 Gemini 비교]]). 출시 기사의 "1~3위 독식"은 한 달도 안 돼 깨진 셈이다 (→ [[sources/aitimes-217196|#58 AI타임스 Fable 5.2]]).

> **후속(2026-12).** 2026-12에는 GPT-6.3 Astra(12-11)와 Claude Opus 5.6·Sonnet 5.6(12-21)이 열흘 간격으로 나왔다. OpenAI 표에서도 Fable 5.2는 AA 지수(64.8)와 FrontierCode-AA 2.0(48.8%)에서 1위를 지켰다 (→ [[sources/openai-community-gpt-6-3-astra|#73 GPT-6.3 Astra 공식 발표]]). 이후 비교는 [[analysis/gpt-6-3-astra-vs-claude-5-6|GPT-6.3 Astra와 Claude 5.6 비교]]에 있다.

## 그래서 언제 Fable 5.2를 쓰나

Anthropic의 권고를 정리하면 이렇다 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]).

| 상황 | 권장 |
|---|---|
| 일반 코딩·지식 업무 | Opus 5.5부터 |
| Opus로 부족한 어려운 기술 작업 (발표 사례: 대규모 마이그레이션, 수학 형식화, 하드웨어 설계) | Fable 5.2 |
| 보안 연구·생명과학 (검증 기관) | Mythos 5.2 |
| 더 가벼운 작업 | Sonnet 5.5·Haiku 5.5 |

비용을 아끼려면 Fable을 최고 강도로 돌리기보다 High나 Medium으로 쓰는 쪽이 낫다. 위 수치상 Max는 점수 몇 점을 위해 비용을 세 배 가까이 쓴다. 어려운 판단만 Fable에 맡기는 조언자·지휘자 구성도 같은 맥락이다. [[concepts/multi-model-workflow|멀티 모델 워크플로우]]에서 다룬 Opus 플랜·Sonnet 구현 분업이 한 단계 위로 올라간 형태다.

## 남는 의문

- **자체 측정 의존.** 비교표 대부분이 Anthropic 측정이다. 외부 검증 기관이 블로그·시스템 카드를 검토하지 않았다고 Anthropic 스스로 밝혔다 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]).
- **대체 응답 섞임.** 독립 측정에서도 안전장치에 걸린 질문은 Opus 4.8·Opus 5가 답했을 수 있다. 사이버·생물 분야 점수를 해석할 때 걸린다.
- **빠른 노후화.** 이 비교는 2026-11 스냅숏이다. 경쟁사 신모델이 한 달 단위로 나온다.

벤치마크를 읽는 일반 원칙은 [[concepts/ai-model-benchmarks|AI 모델 벤치마크 읽는 법]]에 정리했다.

## 함께 읽기

- [[entities/claude-fable|Claude Fable]] — 전작 대비 변화와 Mythos와의 관계
- [[concepts/ai-model-benchmarks|AI 모델 벤치마크 읽는 법]] — 이 표를 읽을 때 걸러야 할 네 가지
- [[entities/google-gemini|Google Gemini]] — 직접 경쟁자
- [[entities/claude-opus|Claude Opus]] — 단가 절반의 기본 선택지
- [[analysis/gpt-6-3-astra-vs-claude-5-6|GPT-6.3 Astra와 Claude 5.6 비교]] — 한 달 뒤(2026-12) 후속 비교
