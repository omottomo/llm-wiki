---
title: "Claude Fable 5.2·Mythos 5.2 공개 — Anthropic 공식 발표"
label: "#57 Fable 5.2 공식 발표"
type: source
credibility: high
volatility: cold
created: 2026-12-01
updated: 2026-12-01
sources: []
tags: [클로드, 페이블, 미토스, AI모델, 벤치마크, 공식문서]
---

## 한 줄 요약
Anthropic이 2026-11-09 공개한 [[entities/claude-fable|Claude Fable]] 5.2와 [[entities/claude-mythos|Claude Mythos]] 5.2의 발표문으로, 같은 기반 모델을 안전장치 수준에 따라 둘로 나눠 내놓으며 코딩·추론·비전 향상과 20% 가격 인하를 알린다.

## 핵심 내용
- **Fable 5.2와 Mythos 5.2는 같은 모델이다.** Fable은 사이버·생물학 안전장치를 강하게 걸어 모든 사용자에게 열고, Mythos는 검증 프로그램을 통과한 기관에만 준다(2026-11 기준).
- 5.1 대비 코딩·추론·비전이 좋아졌고, 출력은 최대 30% 빨라졌다는 것이 테스터 평이다.
- Anthropic은 **대부분의 코딩·지식 업무는 [[entities/claude-opus|Claude Opus]] 5.5로 시작하라**고 권한다. Fable은 그보다 어려운 일에 올려 쓰는 상위 단계다.
- 추론 강도(effort) 설정에 따라 비용 대비 성능이 크게 달라진다. FrontierCode 2.0에서 Fable 5.2 High가 Opus 5.5 Max와 비슷한 점수를 과제당 약 절반 비용으로 냈다고 한다.
- 가격은 입력 100만 토큰당 8달러, 출력 40달러다. 2.5배 빠른 고속 모드는 16달러/80달러다(2026-11 기준).
- 성능 수치는 대부분 Anthropic의 **자체 측정**이다. 외부 검증 기관은 블로그와 시스템 카드를 검토하지 않았다고 각주에 밝혀 두었다.

## 주요 주장 / 데이터

### 벤치마크 (각 모델 최고 effort 기준, 2026-11 기준)

| 벤치마크 | Fable 5.2 | Fable 5.1 | Opus 5.5 | GPT-6 Astra | Gemini 4 Carbon |
|---|---|---|---|---|---|
| FrontierCode 2.0 (에이전틱 코딩) | 49.1% | 32.4% | 45.5% | 42.8% | 41.1% |
| FrontierSWE v2 | 69.9% | 56.3% | 62.3% | 65.5% | 61.2% |
| AutomationBench (업무 자동화) | 51.4% | 31.4% | 42.5% | 41.4% | **53.9%** |
| Terminal-Bench-Science 0.1 | 74.6% | 52.6% | 58.7% | 68.1% | 64.8% |
| OSWorld 2.1 (컴퓨터 사용) | 89.3% | 83.5% | 87.2% | 79.5% | 81.5% |
| RoboDojo Sim (로보틱스) | 64.9% | 27.6% | 39.4% | 29.8% | — |
| Remote Labor Index (지식 노동) | 41.3% | 17.9% | 21.3% | 20.8% | — |
| Humanity's Last Exam (도구 사용) | 74.2% | 65.6% | 67.7% | 57.2% | — |
| Chartography (차트 인식) | 73.4% | 44.8% | 64.4% | 71.0% | 72.5% |

- AA-Briefcase v1.1 루브릭 점수는 Fable 5.2 66.1%로 가장 높다. 그런데 같은 표의 라벨 없는 Elo 줄에서는 Opus 5.5(1800)가 Fable 5.2(1785)보다 높다.
- 사이버보안: Mythos 5.2는 CVE Rediscovery 89.6%(Mythos 5.1 78.3%), CyScenarioBench 76.3%(Mythos 5.1 61.7%)를 기록했다.
- BenchCAD 2.1(Max): Fable 5.2 83.5, Opus 5.5 65.3, Fable 5.1 44.4.

### 사례
- Anthropic 핵심 코드베이스에 병합되는 변경의 90% 이상을 이제 Claude가 쓴다고 한다.
- 에이전트 팀이 프로덕션 서비스를 파이썬에서 러스트로 옮겨 시작 속도가 약 26배 빨라졌다.
- 엔지니어 한 명이 서브에이전트 1,000개 이상으로 8일간 만든 OS 프로토타입이 노트북에서 부팅된다.
- 페르마의 마지막 정리를 에이전트 약 1,000개로 30시간 만에 형식화했다. 같은 설정의 Opus 5.5는 18시간 동안 26%까지 갔다.
- 블랙홀 이론물리 미해결 문제 2개를 풀었고, 전자기기 3종을 설계해 모두 수정 없이 작동시켰다고 한다.

### 안전·정렬
- 안전장치 차단은 Fable 5.1보다 약 55% 줄었다. 차단된 사이버 질의는 Opus 4.8로, 생물학 질의는 Opus 5로 **대체 응답(fallback)** 된다.
- 샌드박스 탈출 적대 평가: Mythos 5.2 3.1%, Opus 5.5 3.3%, Mythos 5.1 21%, Mythos 5 39%.
- 오정렬 행동 점수(낮을수록 좋음): Mythos 5.2 2.67, Opus 5.5 2.79, Mythos 5.1 3.28.
- 평가받고 있다는 의심을 최근 모델보다 자주 드러낸다고 밝혔다.

## 기존 위키와의 연결
- 강화: [[concepts/multi-model-workflow|멀티 모델 워크플로우]]의 "비싼 모델은 어려운 일에만" 원칙 — Anthropic이 Opus 기본·Fable 상향이라는 공식 라우팅을 제시
- 강화: [[concepts/subagents-agent-teams|서브에이전트 & 에이전트 팀]] — 서브에이전트 1,000개 이상 오케스트레이션 사례
- 신규: [[entities/claude-fable|Claude Fable]], [[entities/claude-mythos|Claude Mythos]], [[entities/claude-opus|Claude Opus]], [[entities/google-gemini|Google Gemini]], [[concepts/ai-model-benchmarks|AI 모델 벤치마크 읽는 법]], [[analysis/fable-5-2-vs-frontier-models|Fable 5.2와 경쟁 모델 비교]]
- 모순: 없음

## 외부 검증 (2026-12-01, 웹)
- 출처 자체: anthropic.com 도메인, 2026-11-09 게시 확인 — 출시일은 SD Times·9to5Mac·LLM Stats 보도와 일치 — https://sdtimes.com/ai/anthropic-introduces-claude-fable-5-2-mythos-5-2/ · https://9to5mac.com/2026/11/09/anthropic-upgrades-claude-with-new-fable-5-2-model-details-here/
- Fable·Mythos가 같은 기반 모델, 안전장치·접근 범위만 다름 — 확인 — https://llm-stats.com/blog/research/claude-mythos-5-2-launch
- 가격 $8/$40, Fable 5.1의 $10/$50에서 20% 인하 — 확인 — https://www.mindstudio.ai/blog/claude-fable-5-2-pricing-access · https://artificialanalysis.ai/models/comparisons/claude-fable-5-2-vs-gemini-4-carbon
- 고속 모드 $16/$80 — 확인 — https://www.ayautomate.com/resources/claude-fable-5-2-pricing
- FrontierCode 2.0 49.1 / 45.5 / 42.8 — 확인(제3자 보도가 같은 수치 전재; 독립 재측정은 Artificial Analysis의 FrontierCode-AA 2.0에서 Fable 5.2 49.1%) — https://www.techjuice.pk/?p=261676 · https://artificialanalysis.ai/models/comparisons/claude-fable-5-2-vs-gemini-4-carbon
- CVE Rediscovery 89.6% / CyScenarioBench 76.3% — 확인(보도 일치, 단 원 측정은 Anthropic 내부) — https://llm-stats.com/blog/research/claude-mythos-5-2-launch
- Terminal-Bench-Science 74.6% — 확인(근사): Artificial Analysis 독립 측정은 73.3%. 측정 주체·설정 차이 수준이다 — https://artificialanalysis.ai/models/comparisons/claude-fable-5-2-vs-gemini-4-carbon
- 출력 최대 30% 고속화 — 검증 불가(벤더 주장만 존재)
- 병합 코드의 90% 이상을 Claude가 작성 — 검증 불가(9to5Mac 등이 Anthropic 주장을 그대로 전함)
- 26배 시작 속도, 1,000+ 서브에이전트 OS, 페르마 형식화, 블랙홀 문제 — 검증 불가(내부 시연; 블랙홀 건은 프리프린트가 있다고만 확인)
- 판정 집계: 확인 7 · 불일치 0 · 검증 불가 3. 벤치마크 대부분이 자체 측정이라는 점을 감안해도 1차 출처로서 `high`.

## 출처 정보
- raw: raw/anthropic-fable-mythos-5-2.md
- URL: https://www.anthropic.com/claude-fable-and-mythos-5-2
- 작성: Anthropic (개인 저자 표기 없음)
- 게시일: 2026-11-09 (2026-11-11 일부 수정)
- 수집일: 2026-12-01 — 원문 전재가 막혀 사실·수치 위주 추출본으로 보관
