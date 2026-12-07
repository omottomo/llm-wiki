---
title: "앤트로픽 'Fable 5.2', AI 성능 평가 1위 탈환 — AI타임스"
label: "#58 AI타임스 Fable 5.2"
type: source
credibility: medium
volatility: cold
created: 2026-12-01
updated: 2026-12-01
sources: []
tags: [클로드, 페이블, AI모델, 벤치마크, 비용절감]
---

## 한 줄 요약
AI타임스가 [[entities/claude-fable|Claude Fable]] 5.2 출시를 전하며, 독립 평가 기관 [[entities/artificial-analysis|Artificial Analysis]]의 지능 지수 1위 탈환과 과제당 비용 효율을 중심으로 정리한 국내 기사다.

## 핵심 내용
- Fable 5.2 Max가 Artificial Analysis 지능 지수(AAII) 65점으로 Gemini 4 Carbon(60)을 제치고 1위에 올랐다고 전한다(2026-11 기준).
- 공식 발표에 없던 **독립 평가 수치**를 함께 묶었다. HLE-Diamond, 출력 토큰 사용량, 9개 평가 중 1위 개수 등이다.
- FrontierCode 2.0에서 Fable 5.2 High(45.3%, 과제당 6.72달러)가 Opus 5.5 Max(45.5%, 12.82달러)와 거의 같은 점수를 절반 비용에 냈다고 짚는다.
- 다만 업무 자동화 평가는 Gemini 4 Carbon이, 일부 지식 노동 평가는 Opus 5.5가 앞섰다는 점도 함께 적었다.
- FrontierCode 비교는 모델마다 추론 설정이 달라 완전한 동일 조건 비교가 아니라고 기사 스스로 단서를 단다.

## 주요 주장 / 데이터
- AAII: Fable 5.2 Max 65, Gemini 4 Carbon 60, Fable 5.1 49(+16). Max·Xhigh·High가 1~3위를 독식했다고 한다.
- Fable 5.2 High는 62점이고, Opus 5.5 Max보다 출력 토큰을 약 40% 덜 쓴다고 한다.
- HLE-Diamond: Fable 5.2 80%, Gemini 4 Carbon 69%. 지식 문항은 75% 대 59%.
- Remote Labor Index: Fable 5.2 41.3%로 Fable 5.1(17.9%)의 두 배를 넘는다.
- 컨텍스트 창은 100만 토큰이다(2026-11 기준).
- 사전 테스터 평: Vercel은 다른 모델로 몇 주 걸리던 프로젝트를 며칠에 끝냈고, Datadog은 여러 모델에 작업을 나눠 맡기는 능력을 높이 샀다.
- 출시 시점에 일부 사용자로 제한된 Gemini 4 Carbon과 달리 Fable 5.2는 일반 유료 사용자·개발자에게 바로 열렸다.

## 기존 위키와의 연결
- 강화: [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]의 가격·벤치마크 수치를 그대로 재확인
- 강화: [[concepts/multi-model-workflow|멀티 모델 워크플로우]] — "일반 업무는 절반 가격 Opus, 어려운 일만 Fable" 권고
- 신규: [[entities/artificial-analysis|Artificial Analysis]], [[concepts/ai-model-benchmarks|AI 모델 벤치마크 읽는 법]]
- 모순: 없음. 다만 지능 지수 순위는 이후 변동했다. 2026-12-01 현재 리더보드에서는 GPT-6.2 Astra Max가 62점으로 Fable 5.2 Xhigh·High와 동점이다

## 출처 정보
- raw: raw/aitimes-217196.md
- URL: https://www.aitimes.com/news/articleView.html?idxno=217196
- 매체/기자: AI타임스 / 임대준
- 게시일: 2026-11-10
- 수집일: 2026-12-01 — 매체가 전재·AI 활용을 금지해 사실·수치만 요약 추출본으로 보관
