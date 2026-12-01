---
title: AI 모델 벤치마크 읽는 법
type: concept
created: 2026-12-01
updated: 2026-12-01
sources: [anthropic-fable-mythos-5-2, aitimes-217196, artificialanalysis-fable-5-2-vs-gemini-4-carbon]
aliases: [AI benchmark, LLM benchmark, reasoning effort]
tags: [벤치마크, AI모델, 비용절감]
---

# AI 모델 벤치마크 읽는 법

## 한눈에 요약

- AI 모델 벤치마크는 정해진 과제 묶음을 풀게 해 정답률이나 점수로 모델 성능을 비교하는 시험이다.
- 새 모델 발표의 "1위", "N%p 향상"은 거의 다 벤치마크 수치다. 그런데 같은 이름의 점수도 누가, 어떤 설정으로 쟀는지에 따라 크게 달라진다.
- 읽을 때 확인할 것은 네 가지다. 측정 주체, 추론 강도, 대체 응답 여부, 과제당 비용.
- 점수 1위 모델이 내 일에 가장 좋은 선택이라는 보장은 없다. 비용과 분야별 우열을 같이 봐야 한다.

## 왜 숫자를 그대로 믿으면 안 되나

모델 회사는 출시 때 자기에게 유리한 벤치마크를 골라 표로 낸다. 거짓이라는 뜻은 아니다. 다만 같은 표 안에서도 조건이 다를 수 있다. Fable 5.2 발표 표의 FrontierCode 2.0 점수는 Fable이 Xhigh 강도, Gemini 4 Carbon이 Medium 강도로 표기돼 있다 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]). 기사도 "추론 설정이 달라 완전한 동일 조건 비교가 아니다"라고 짚었다 (→ [[sources/aitimes-217196|#58 AI타임스 Fable 5.2]]).

한마디로, 표의 숫자는 "이 조건에서 이렇게 나왔다"는 기록이지 순위표가 아니다.

## 확인할 네 가지

| 확인 항목 | 뜻 | Fable 5.2에서의 예 |
|---|---|---|
| 측정 주체 | 회사 자체 측정인가, 제3자 측정인가 | 공식 표는 대부분 자체 측정, 외부 기관은 검토하지 않았다고 각주에 명시 |
| 추론 강도(effort) | 모델이 답하기 전에 얼마나 오래 생각하게 했나 | Low~Max 5단계, Max 65점·Medium 56점 |
| 대체 응답(fallback) | 안전장치에 걸린 질문을 다른 모델이 대신 답했나 | Artificial Analysis는 기본 대체 응답을 켠 채 측정 |
| 과제당 비용 | 그 점수를 내는 데 실제로 든 돈 | Max $26.54, Medium $3.80 |

(→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]·[[sources/artificialanalysis-fable-5-2-vs-gemini-4-carbon|#59 AA Fable 대 Gemini 비교]])

**추론 강도**가 특히 중요하다. 같은 모델이라도 오래 생각하게 하면 점수가 오르고 토큰과 시간이 늘어난다. Fable 5.2는 Max에서 과제당 41.7분, Low에서 5.5분이 걸렸다 (→ [[sources/artificialanalysis-fable-5-2-vs-gemini-4-carbon|#59 AA Fable 대 Gemini 비교]]). 비유하자면 시험 시간을 무제한으로 준 학생과 10분만 준 학생의 점수를 나란히 놓는 셈이다.

## 단가가 아니라 과제당 비용

토큰 단가는 토큰 한 개의 값일 뿐이다. 실제 비용은 단가 × 쓴 토큰 수다. Opus 5.5는 단가가 Fable 5.2의 절반이다. 그런데 FrontierCode 2.0에서 비슷한 점수(45%대)를 낼 때 과제당 비용은 Opus 5.5 Max가 12.82달러, Fable 5.2 High가 6.72달러였다 (→ [[sources/aitimes-217196|#58 AI타임스 Fable 5.2]]).

> 반대로, 최고점을 노리면 이야기가 달라진다. 지능 지수 과제당 비용은 Fable 5.2 Max가 26.54달러, Gemini 4 Carbon High가 7.76달러로 약 3.4배다 (→ [[sources/artificialanalysis-fable-5-2-vs-gemini-4-carbon|#59 AA Fable 대 Gemini 비교]]). "더 싸다"와 "더 비싸다"가 둘 다 참일 수 있다. 어느 강도끼리 비교했는지가 결론을 가른다.

## 종합 지수는 평균일 뿐

종합 1위가 모든 분야 1위는 아니다. Fable 5.2는 Artificial Analysis 지능 지수 1위지만, 업무 자동화·터미널 작업·문서 처리 평가에서는 Gemini 4 Carbon에 졌다 (→ [[sources/artificialanalysis-fable-5-2-vs-gemini-4-carbon|#59 AA Fable 대 Gemini 비교]]). 내 작업과 가장 닮은 개별 평가를 찾아 보는 편이 낫다.

## 함께 읽기

- [[analysis/fable-5-2-vs-frontier-models|Fable 5.2와 경쟁 모델 비교]] — 이 읽는 법을 실제로 적용한 비교
- [[entities/artificial-analysis|Artificial Analysis]] — 대표적인 독립 측정 기관
- [[concepts/multi-model-workflow|멀티 모델 워크플로우]] — 비용을 보고 모델을 나눠 쓰는 실전
