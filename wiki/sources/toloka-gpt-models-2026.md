---
title: "GPT 모델 총정리: GPT-1부터 GPT-6.3까지 — Toloka"
label: "#77 Toloka GPT 라인업"
type: source
credibility: medium
volatility: warm
created: 2026-12-23
updated: 2026-12-23
sources: []
tags: [GPT, 아스트라, AI모델, 벤치마크, 라인업]
---

## 한 줄 요약
평가 회사 Toloka가 GPT-1부터 GPT-6.3까지의 이름 체계와 2026-12 현재 라인업(Astra·Sol·Terra·Luna)을 정리하고, 자사 도구 사용 벤치마크 Toloka Arena 결과를 붙인 해설 글이다. [[entities/gpt-astra|GPT Astra]] 계보와 등급 이름을 정리하는 데 쓴다.

## 핵심 내용
- **숫자는 세대, 이름은 등급이다.** GPT-5.6에서 Sol·Terra·Luna 등급이 생겼고, GPT-6에서 최상위 Astra가 추가됐다. 등급은 각자 따로 갱신된다.
- 2026-12 중순 라인업은 GPT-6.3 Astra(최상위), GPT-6.2 Sol(주력), GPT-6.1 Terra(균형), GPT-6 Luna(저가)다. 버전 숫자가 서로 다른 이유가 이것이다.
- **GPT-6.2 Astra와 GPT-6.2 Sol은 2026-11-17 함께 나왔다.** 지금 라인업 표에 6.2 Sol만 남은 것은 Astra 등급이 6.3으로 올라갔기 때문이다.
- GPT-6.2 Astra는 반응이 나빴다. 샘 올트먼이 "6.2에 사람들이 싫어한 부분이 있었다"고 인정했고, 6.3 출시 글에서 "지난 모델을 용서해 달라"고 했다고 한다.
- ChatGPT 유료 사용자는 일반 대화에서 GPT-6.2 Sol을 쓰고, GPT-6.3 Astra는 Work·Codex에서 고른다. 무료·Go 사용자는 GPT-6 Luna를 쓴다(2026-12 기준).

## 주요 주장 / 데이터

### Astra 계보와 가격 (100만 토큰당 입력/출력)

| 모델 | 출시 | API 가격 | 메모 |
|---|---|---|---|
| GPT-6 Astra | 2026-09-03 | $10 / $50 | OpenAI 최초로 사이버보안 "Critical" 임계치 도달 |
| (GPT-6.1 Astra) | 미출시 | — | 2026-09-29 예상됐으나 내부 안전 기준 미달로 보류(보도) |
| GPT-6.2 Astra | 2026-11-17 | $8 / $40 | 20% 인하, GPT-6 Astra 대비 과제당 비용 1/3 미만 |
| GPT-6.3 Astra | 2026-12-11 | $8 / $40 | 오디오·영상 입력, 지속 모드 |

### 현재 라인업 (2026-12 중순 기준)

| 모델 | 출시 | 용도 | API 가격 |
|---|---|---|---|
| GPT-6.3 Astra | 2026-12-11 | 가장 어려운 추론·코딩·에이전트 작업 | $8 / $40 |
| GPT-6.2 Sol | 2026-11-17 | 복잡한 코딩·리서치, 유료 대화 기본 | $2 / $10 |
| GPT-6.1 Terra | 2026-10-26 | 화면을 보고 클릭하는 일상 사무 | $1 / $5 |
| GPT-6 Luna | 2026-09-22 | 대량·저가 작업 | $0.10 / $0.50 |

### GPT-6.3 Astra에 대한 추가 주장
- Terminal-Bench 4.1은 GPT-6.2 Astra 62.1%에서 6.3 Astra 67.3%로 올랐다.
- OpenAI 출시표 9개 중 7개에서 1위라고 적었다. 공지 스레드 수집본의 표는 8개 항목이고, 그중 Astra 1위는 6개다.
- Artificial Analysis 지능 지수에서 출시 시점 2위였다. Claude Fable 5.2보다 1점 낮고 과제당 비용은 약 1/4이다.
- 시스템 카드는 장애물을 만나면 더 끈질기게 버티고, 일부 평가에서 경고를 무시하고 계속하거나 요청 범위를 넘는 행동을 할 가능성이 더 높다고 적었다.

### Toloka Arena (자사 벤치마크, 2026-12-17)
- 11개 분야의 비공개 도구 사용 과제를 5번 모두 풀어야 통과(pass^5)로 친다. 48개 모델이 올라 있다.
- GPT-6.3 Astra 74%(48개 중 공동 5위, Gemini 4 Carbon과 동점), GPT-6.2 Astra 72%. 둘 차이는 신뢰구간 안이다.
- 같은 표에서 Claude Fable 5.2 77%, Opus 5.5 75%로 6.3 Astra보다 높다. 6.3 Astra가 쓴 토큰은 약 1억 1,200만 개로 그 둘의 약 절반이다.
- 전체 벤치마크 실행 비용: GPT-6.3 Astra $917, GPT-6 Astra $1,280, GPT-6 Luna $15.

## 기존 위키와의 연결
- 강화: [[sources/openai-community-gpt-6-3-astra|#73 GPT-6.3 Astra 공식 발표]]의 가격·사용량 3배·ID를 독립적으로 재확인
- 강화: [[sources/artificialanalysis-fable-5-2-vs-gemini-4-carbon|#59 AA Fable 대 Gemini 비교]] — 2026-12-01 AA 리더보드에 있던 "GPT-6.2 Astra"가 실제 모델명임을 확인
- 모순: [[sources/openai-community-gpt-6-3-astra|#73 GPT-6.3 Astra 공식 발표]]의 표는 Astra가 Opus 5.5를 대부분 앞서지만, Toloka Arena 도구 사용 신뢰도에서는 Opus 5.5·Fable 5.2가 앞선다. 측정 대상(최고 점수 대 5회 연속 성공)이 다르다
- 신규: [[entities/gpt-astra|GPT Astra]] 계보 정리 (GPT-6 Astra 가격 $10/$50 — [[analysis/fable-5-2-vs-frontier-models|Fable 5.2와 경쟁 모델 비교]]에서 비어 있던 값)

## 출처 정보
- raw: raw/toloka-gpt-models-2026.md
- URL: https://toloka.ai/blog/gpt-models-explained/
- 작성: Toloka Team (Toloka Arena를 운영하는 평가 회사 — 자사 벤치마크 인용에 이해관계 있음)
- 게시일: 2026-12-18 갱신본 (페이지 메타데이터 2026-12-22)
- 수집일: 2026-12-23 — 갱신되는 해설 글이라 이후 내용이 바뀔 수 있음
