---
title: Claude Mythos
type: entity
created: 2026-12-01
updated: 2026-12-23
sources: [anthropic-fable-mythos-5-2, aitimes-217196, anthropic-claude-opus-sonnet-5-6]
aliases: [Mythos, 미토스, Mythos 5.2]
tags: [클로드, 미토스, AI모델, 보안]
---

# Claude Mythos

## 한눈에 요약

- Claude Mythos는 Claude Fable과 같은 기반 모델에서 일부 안전 제한을 푼 판으로, 검증을 통과한 기관에만 제공된다.
- 사이버보안·생명과학처럼 강력한 능력이 오용될 수 있는 분야의 연구 기관을 겨냥한다.
- 2026-11 최신판은 Mythos 5.2다.

## 무엇이 다른가

Mythos는 [[entities/claude-fable|Claude Fable]]과 모델은 같고 접근 방식만 다르다. 사이버 검증 프로그램이나 생명과학 검증 프로그램을 거친 기관만 쓸 수 있다. Claude Enterprise 고객은 Claude Security 안에서 Mythos 5.2를 쓸 수 있다 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]). 가격은 Fable과 같이 100만 토큰당 입력 8달러, 출력 40달러다(2026-11 기준) (→ [[sources/aitimes-217196|#58 AI타임스 Fable 5.2]]).

| 평가 (2026-11 기준) | Mythos 5.1 | Mythos 5.2 |
|---|---|---|
| CVE Rediscovery (알려진 취약점 재발견) | 78.3% | 89.6% |
| CyScenarioBench (사이버 시나리오) | 61.7% | 76.3% |
| 샌드박스 탈출 비율 (낮을수록 좋음) | 21% | 3.1% |

수치 출처는 Anthropic 자체 평가다 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]).

> 주의: "Opus 5.5보다 취약점을 10.2% 더 찾았다"는 수치는 테스터 한 곳의 집계다. Anthropic 자체 평가에서는 취약점 식별 능력이 Opus 5.5와 비슷하다고 각주에 적었다 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]).

### Opus 5.6과의 관계 (2026-12)

한 달 뒤 나온 [[entities/claude-opus|Claude Opus]] 5.6이 취약점 찾기에서 Mythos 5.2와 같거나 낫다는 보고가 나왔다. 사이버 검증 프로그램 고객들의 평이며, Mythos 5.2가 이미 본 코드에서 새 버그를 찾은 경우도 있었다고 한다 (→ [[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]]). Opus 5.6의 CVE Rediscovery는 91.2%다. 다만 안전장치를 끈 내부 평가라 일반 사용자가 쓰는 상태와는 다르다.

## 이 위키에서의 등장

- **Fable의 짝** — 같은 모델을 안전장치 수준으로 나눈 구조 ([[entities/claude-fable|Claude Fable]])
- **경쟁 모델 비교의 사이버 항목** — 보안 벤치마크는 Mythos 점수로 표기된다 ([[analysis/fable-5-2-vs-frontier-models|Fable 5.2와 경쟁 모델 비교]])

## 함께 읽기

- [[entities/claude-fable|Claude Fable]] — 같은 모델의 대중용판
- [[entities/anthropic|Anthropic]] — 개발사
