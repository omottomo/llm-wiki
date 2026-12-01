---
title: "Artificial Analysis — Fable 5.2 대 Gemini 4 Carbon 비교 리더보드"
label: "#59 AA Fable 대 Gemini 비교"
type: source
credibility: high
volatility: hot
created: 2026-12-01
updated: 2026-12-01
sources: []
tags: [페이블, 제미나이, 벤치마크, AI모델, 비용절감]
---

## 한 줄 요약
독립 벤치마크 기관 [[entities/artificial-analysis|Artificial Analysis]]의 실시간 비교 페이지로, [[entities/claude-fable|Claude Fable]] 5.2와 [[entities/google-gemini|Google Gemini]] 4 Carbon을 추론 강도별로 같은 잣대에서 재 본 점수·비용·속도 데이터다.

## 핵심 내용
- 지능 지수 v5.0.2(평가 9종 종합)에서 Fable 5.2 Max가 65점으로 1위다. Gemini 4 Carbon은 High 60점이 최고다(2026-12-01 기준).
- 둘만 놓고 보면 9개 평가 중 Fable이 6개, Gemini가 3개(업무 자동화·Terminal-Bench 4.1·GDP.pdf)를 이긴다.
- **최고점은 비싸다.** Fable 5.2 Max는 지수 과제 1건에 26.54달러가 들고, Gemini 4 Carbon High는 7.76달러다. 약 3.4배 차이다.
- 추론 강도를 낮추면 계산이 뒤집힌다. Fable 5.2 Medium은 56점에 3.80달러로, Gemini의 어떤 설정보다 싸다.
- 출력 속도는 Fable 5.2가 초당 약 108토큰, Gemini 4 Carbon이 50~65토큰이다.

## 주요 주장 / 데이터

### 지능 지수와 과제당 비용 (2026-12-01 기준)

| 모델·강도 | 지능 지수 | 과제당 비용 | 과제당 시간 |
|---|---|---|---|
| Fable 5.2 Max | 65 | $26.54 | 41.7분 |
| Fable 5.2 Xhigh | 62 | $14.83 | 24.9분 |
| Fable 5.2 High | 62 | $9.08 | 15.2분 |
| Fable 5.2 Medium | 56 | $3.80 | 6.7분 |
| Fable 5.2 Low | 54 | $3.10 | 5.5분 |
| Gemini 4 Carbon High | 60 | $7.76 | 34.1분 |
| Gemini 4 Carbon Medium | 58 | $6.59 | 26.2분 |
| Gemini 4 Carbon Low | 54 | $7.19 | 28.6분 |

- 리더보드 상위 5: Fable 5.2 Max 65, Fable 5.2 Xhigh 62, GPT-6.2 Astra Max 62, Fable 5.2 High 62, GPT-6.2 Astra Xhigh 62.
- Fable이 앞선 평가: AA-Briefcase v1.1, FrontierCode-AA 2.0(49.1%), AA-Omniscience v1.1, HLE-Diamond(80.2%), CritPt v2 Hard(76.5%), Terminal-Bench-Science 0.1(73.3%).
- Gemini가 앞선 평가: AutomationBench-AA(77.8% 대 76.4%), Terminal-Bench 4.1(66.2% 대 61.6%), GDP.pdf(29.6% 대 24.2%).
- 토큰 단가: Fable 5.2 입력 $8·출력 $40, Gemini 4 Carbon 입력 $4·출력 $20. 컨텍스트 창은 둘 다 100만 토큰이다.
- 모델명에 "Default Fallback"이 붙어 있다. Anthropic 기본 대체 응답이 켜진 상태로 쟀다는 뜻이다.

## 기존 위키와의 연결
- 강화: [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]의 FrontierCode 49.1%를 제3자가 재현
- 강화: [[sources/aitimes-217196|#58 AI타임스 Fable 5.2]]의 지수 65 대 60 수치
- 신규: [[concepts/ai-model-benchmarks|AI 모델 벤치마크 읽는 법]] — 점수와 과제당 비용을 함께 봐야 하는 근거
- 모순: 없음. 공식 발표의 Terminal-Bench-Science 74.6%와 이 페이지의 73.3%는 측정 주체 차이로 본다

## 외부 검증 (2026-12-01, 웹)
- 출처 자체: artificialanalysis.ai 도메인, 독립 벤치마크 기관의 공개 리더보드 확인. 같은 시기 별도 기사(artificialanalysis.ai/articles/claude-fable-5-2)는 404 — https://artificialanalysis.ai/models
- 지수 65 대 60, 5점 차 — 확인 — https://officechai.com/ai/anthropic-jumps-to-top-of-artificial-analysis-intelligence-index-with-fable-5-2-beats-gemini-4-carbon-by-5-points/
- 과제당 비용 약 3.4배 — 확인 — https://fourweekmba.com/ai-fable-5-2-leads-ai-index-at-65-3-4x-gemini-4-carbons-cost/
- Gemini 4 Carbon이 1위(58.3)라는 X 게시물은 리더보드와 맞지 않는다는 반론이 있음 — 같은 URL. 이 페이지 수치를 따른다
- GPT-6.2 Astra 점수 — 출처마다 다름: SmartScope는 62, FourWeekMBA는 GPT-6 Astra Max 57로 적는다. 모델 버전이 달라 생긴 차이로 보인다 — https://smartscope.blog/en/blog/gemini-4-carbon-claude-fable-5-2-gpt-2026/
- 판정 집계: 확인 2 · 불일치 0 · 검증 불가 1(GPT 계열 점수)

## 출처 정보
- raw: raw/artificialanalysis-fable-5-2-vs-gemini-4-carbon.md
- URL: https://artificialanalysis.ai/models/comparisons/claude-fable-5-2-vs-gemini-4-carbon · https://artificialanalysis.ai/models
- 작성: Artificial Analysis (개인 저자·게시일 표기 없음)
- 수집일: 2026-12-01 — 실시간 리더보드라 이후 수치가 바뀔 수 있다
