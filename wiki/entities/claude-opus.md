---
title: Claude Opus
type: entity
created: 2026-12-01
updated: 2026-12-01
sources: [anthropic-fable-mythos-5-2, aitimes-217196, youtube-f0hcByvsyjU]
aliases: [Opus, 오퍼스, Opus 5.5]
tags: [클로드, AI모델, Anthropic]
---

# Claude Opus

## 한눈에 요약

- Claude Opus는 Anthropic 모델 사다리에서 Fable 바로 아래 단계의 고성능 모델로, 2026-11 기준 최신판은 Opus 5.5다.
- Anthropic은 대부분의 코딩·지식 업무를 Opus로 시작하라고 권한다.
- 토큰 단가가 Fable 5.2의 절반이라, 비용 대비 성능의 기준점 역할을 한다.

## 모델 사다리에서의 위치

Anthropic의 2026-11 권고는 Opus 5.5를 출발점으로 둔다. 어려우면 [[entities/claude-fable|Claude Fable]]·[[entities/claude-mythos|Claude Mythos]]로 올리고, 쉬우면 Sonnet 5.5·Haiku 5.5로 내린다 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]). Opus 5.5 가격은 100만 토큰당 입력 4달러, 출력 20달러로 Fable 5.2의 절반이다(2026-11 기준) (→ [[sources/aitimes-217196|#58 AI타임스 Fable 5.2]]).

| 평가 (2026-11 기준) | Opus 5.5 | Fable 5.2 |
|---|---|---|
| FrontierCode 2.0 최고 강도 | 45.5% | 49.1% |
| FrontierCode 2.0, 비슷한 점수 낼 때 과제당 비용 | $12.82 (Max) | $6.72 (High) |
| OSWorld 2.1 (컴퓨터 사용) | 87.2% | 89.3% |
| AA-Briefcase Elo | 1800 | 1785 |

(→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]·[[sources/aitimes-217196|#58 AI타임스 Fable 5.2]])

> 여기서 헷갈리기 쉬운데, 토큰 단가는 Opus가 절반인데도 과제당 비용은 Fable High가 절반이다. 같은 점수를 내는 데 Opus Max가 토큰을 훨씬 많이 쓰기 때문이다. 단가표만 보고 모델을 고르면 안 되는 이유다.

이 위키의 초기 자료에서도 Opus는 "똑똑하지만 비싼" 플래닝 담당으로 나온다. 구현은 Sonnet에 넘기는 분업이 소개됐다 (→ [[sources/youtube-f0hcByvsyjU|#20 코덱스 멀티 모델]]).

## 이 위키에서의 등장

- **플래닝 담당 모델** — Opus 플랜 모드에서 설계만 맡는 역할 ([[concepts/multi-model-workflow|멀티 모델 워크플로우]])
- **Fable 5.2의 비교 기준** — 단가 절반, 과제당 비용은 역전 ([[analysis/fable-5-2-vs-frontier-models|Fable 5.2와 경쟁 모델 비교]])

## 함께 읽기

- [[entities/claude-fable|Claude Fable]] — 한 단계 위 모델
- [[concepts/multi-model-workflow|멀티 모델 워크플로우]] — 모델을 역할별로 나눠 쓰는 법
