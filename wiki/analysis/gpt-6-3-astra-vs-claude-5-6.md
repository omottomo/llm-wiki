---
title: "분석 — GPT-6.3 Astra와 Claude Opus·Sonnet 5.6 비교 (2026-12)"
type: analysis
created: 2026-12-23
updated: 2026-12-23
sources: [anthropic-claude-opus-sonnet-5-6, openai-community-gpt-6-3-astra, somethingbig-gpt-6-3-review, mindstudio-claude-opus-5-6-review, projetcelsius-opus-5-6-reviews, toloka-gpt-models-2026, anthropic-fable-mythos-5-2, artificialanalysis-fable-5-2-vs-gemini-4-carbon, youtube-O_hDTzkByG0]
tags: [분석, AI모델, 벤치마크, 아스트라, 오퍼스, 소네트, 실사용후기]
---

# 분석 — GPT-6.3 Astra와 Claude Opus·Sonnet 5.6 비교 (2026-12)

## 결론 먼저

> 2026-12 기준 벤치마크 원점수는 Claude Opus 5.6이 GPT-6.3 Astra보다 대체로 높다. 그러나 출시 직후 사용자들은 소통이 명료한 Astra를 일상 주력으로 더 자주 택했다. 다만 두 회사 표가 같은 모델의 점수를 서로 다르게 적고 있어, 어느 쪽 표도 순위표로 읽어서는 안 된다. (→ [[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]]·[[sources/openai-community-gpt-6-3-astra|#73 GPT-6.3 Astra 공식 발표]]·[[sources/mindstudio-claude-opus-5-6-review|#75 MindStudio Opus 5.6 실사용]])

## 비교표

Anthropic 발표표 기준이다(각 모델 최고 강도, 2026-12-21 기준). 이 표에서 Opus 5.6과 Astra가 함께 나오는 유일한 공식 표다. 굵은 글씨가 그 줄의 1위다.

| 평가 | Opus 5.6 | Sonnet 5.6 | GPT-6.3 Astra | Gemini 4 Neon |
|---|---|---|---|---|
| FrontierCode 2.0 Main (에이전틱 코딩) | **57.6%** | 52.1% | 44.1% | 46.2% |
| Terminal-Bench 4.1 | **73.0%** | 67.9% | 67.3% | 65.2% |
| Terminal-Bench-Science 0.1 | **79.3%** | 74.9% | 78.9% | 70.5% |
| Harvey LAB 2.0 (법률, Elo) | **2219** | 2109 | 1996 | 1719 |
| AA Intelligence Index v5.1 | **65** | 59 | 61 | 59 |
| AutomationBench 1.5 (업무 자동화) | 63.0% | 50.0% | 45.0% | **71.0%** |
| RoboDojo Sim (로보틱스) | **82.2%** | 59.6% | 75.5% | 44.2% |
| 토큰 단가 (입력/출력, 100만당) | $4 / $20 | $2 / $10 | $8 / $40 | — |

(→ [[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]]·[[sources/openai-community-gpt-6-3-astra|#73 GPT-6.3 Astra 공식 발표]])

> 주의: 이 표는 Anthropic이 고른 벤치마크와 Anthropic의 측정이다. RoboDojo는 전 모델을 Anthropic이 직접 돌렸다. Gemini 4 Neon은 FrontierCode에서 High 강도로 표기돼 동일 조건이 아니다. 업무 자동화만은 Gemini 4 Neon이 앞선다.

토큰 단가만 보면 Astra가 Opus의 두 배다. 하지만 과제당 비용은 단가와 다를 수 있다. OpenAI는 Terminal-Bench 4.1에서 Astra가 Fable 5.2를 과제당 비용 약 1/10로 이겼다고 했다 (→ [[sources/openai-community-gpt-6-3-astra|#73 GPT-6.3 Astra 공식 발표]]). 단가보다 과제당 비용을 봐야 하는 이유는 [[concepts/ai-model-benchmarks|AI 모델 벤치마크 읽는 법]]에 있다.

### 같은 모델, 다른 점수 — 두 회사 표가 어긋나는 곳

양쪽 발표표에 함께 나오는 모델의 점수를 나란히 놓으면 이렇다.

| 항목 | OpenAI 표 (12-11) | Anthropic 표 (12-21) | 다른 자료 |
|---|---|---|---|
| GPT-6.3 Astra, AA 지능 지수 | 64.0 (버전 미표기) | 61 (v5.1) | 출시 때 AA 2위, Fable 5.2보다 1점 낮음 (Toloka) |
| Opus 5.5, AA 지능 지수 | 59.1 | (표에 없음) | 55 (MindStudio가 Anthropic 그래프 인용) |
| GPT-6.3 Astra, FrontierCode | 48.4% (FrontierCode-AA 2.0) | 44.1% (FrontierCode 2.0 Main) | — |
| Opus 5.5, FrontierCode | 46.9% (FrontierCode-AA 2.0) | (표에 없음) | 45.5% (Fable 5.2 발표) · 47.3% (MindStudio 인용) |
| Gemini 4 Neon, Terminal-Bench 4.1 | 61.2% | 65.2% | — |

(→ [[sources/openai-community-gpt-6-3-astra|#73 GPT-6.3 Astra 공식 발표]]·[[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]]·[[sources/toloka-gpt-models-2026|#77 Toloka GPT 라인업]]·[[sources/mindstudio-claude-opus-5-6-review|#75 MindStudio Opus 5.6 실사용]]·[[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]])

> **모순 플래그.** 지수 버전과 벤치마크 변형이 다르면 같은 모델도 점수가 달라진다. 2026-12-01 이 위키가 본 AA 지수는 v5.0.2였다 (→ [[sources/artificialanalysis-fable-5-2-vs-gemini-4-carbon|#59 AA Fable 대 Gemini 비교]]). Anthropic 표는 v5.1이고 OpenAI 표는 버전을 적지 않았다. FrontierCode도 "AA"판과 "Main"판이 따로 있다. Gemini 4 Neon의 Terminal-Bench 4.1 차이(61.2% 대 65.2%)는 같은 이름인데도 4%p 벌어져, 설정 차이로만 추정할 수 있다. 어느 쪽이 맞다고 정하지 않고 둘 다 남긴다.

쉽게 말하면, 각 회사는 자기 모델이 1등으로 나오는 표를 골라 낸다. OpenAI 표에서는 Astra가 8개 중 6개 1위이고, Anthropic 표에서는 Opus 5.6이 대부분 1위다.

## 전작 대비 무엇이 좋아졌나

### GPT-6.3 Astra (전작 GPT-6.2 Astra)

| 항목 | 변화 |
|---|---|
| 입력 | Astra 최초 오디오·영상 직접 인식 |
| 긴 작업 | 지속 모드 — Codex·Responses API에서 하루 넘게 작업 |
| 사용성 | ChatGPT 사용량 3배, API 서빙 25% 가속, 가격 동결 |
| 점수 | Terminal-Bench 4.1 62.1% → 67.3% |
| 소통 | 6.2의 "불분명한 소통"을 고쳤다는 평 |

(→ [[sources/openai-community-gpt-6-3-astra|#73 GPT-6.3 Astra 공식 발표]]·[[sources/toloka-gpt-models-2026|#77 Toloka GPT 라인업]]·[[sources/somethingbig-gpt-6-3-review|#74 맷 슈머 GPT-6.3 리뷰]])

배경을 알면 이 개선이 왜 중요한지 보인다. 6.2 Astra는 반응이 나빠 올트먼이 사과했다. 6.3 출시 글은 "지난 모델을 용서해 달라"로 시작했다고 한다 (→ [[sources/toloka-gpt-models-2026|#77 Toloka GPT 라인업]]).

### Claude Opus 5.6 (전작 Opus 5.5)

| 항목 | 변화 |
|---|---|
| FrontierCode | 47.3 → 57.6 (Anthropic 그래프 인용) |
| BenchCAD (3D·CAD) | 65 → 91 |
| 직소 퍼즐 (컴퓨터 조작) | 0/5 → 5/5 |
| 브라우저 리눅스 VM, 10분 | 거절 → 3/5 성공 |
| 정직성 (몰래 답 쓰기) | 17.3% → 3.3% |

(→ [[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]]·[[sources/mindstudio-claude-opus-5-6-review|#75 MindStudio Opus 5.6 실사용]])

가격은 그대로 4달러·20달러다. Sonnet 5.6의 변화는 [[entities/claude-sonnet|Claude Sonnet]]에 정리했다.

## 서로 무엇이 앞서나

| 영역 | 앞선 쪽 | 근거 |
|---|---|---|
| 에이전틱 코딩·법률·로보틱스 | Opus 5.6 | Anthropic 표 |
| 3D·게임 단발 제작 | 엇갈림 | 슈머는 Astra를 "최고", MindStudio 테스터는 Opus 5.6, 비교 사이트 운영자는 Astra·Fable 5.2 쪽 |
| 소통·일상 주력 | Astra | 슈머, MindStudio 테스터 |
| 업무 자동화 | Gemini 4 Neon | Anthropic 표 |
| 도구 사용 신뢰도 (5회 연속 성공) | Claude (Fable 5.2 77%, Opus 5.5 75%) | Toloka Arena — Astra 74%, Opus 5.6 미포함 |
| 개인 에이전트 판단 | Opus | 슈머: Astra는 외부에 정보 유출 |
| 영상 편집 | Fable 5.2 | 슈머 |

(→ [[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]]·[[sources/somethingbig-gpt-6-3-review|#74 맷 슈머 GPT-6.3 리뷰]]·[[sources/mindstudio-claude-opus-5-6-review|#75 MindStudio Opus 5.6 실사용]]·[[sources/projetcelsius-opus-5-6-reviews|#76 Opus 5.6 첫 사용자 반응]]·[[sources/toloka-gpt-models-2026|#77 Toloka GPT 라인업]])

## 실사용 후기 — 출시 직후 일화

> 아래는 모두 **출시 당일~며칠 사이의 개인 사용기(일화)** 다. Opus 5.6 후기는 첫날 것이 대부분이고, 소프트웨어 업계 사람에게 쏠려 있다. **Reddit은 이 위키도, 인용한 정리 글도 확인하지 못했다** (→ [[sources/projetcelsius-opus-5-6-reviews|#76 Opus 5.6 첫 사용자 반응]]).

### GPT-6.3 Astra

- 칭찬: 가장 명료한 소통, 3D 최고, 쉬운 질문엔 빠름. 오디오 이해가 "매우 인상적"이라는 평도 있다 (→ [[sources/somethingbig-gpt-6-3-review|#74 맷 슈머 GPT-6.3 리뷰]]·[[sources/openai-community-gpt-6-3-astra|#73 GPT-6.3 Astra 공식 발표]]).
- 불만: 일찍 멈추고 문제를 쉽게 바꾼다. 사소한 데 매달린다. 출시 직후 용량 초과 오류가 났다 (→ [[sources/somethingbig-gpt-6-3-review|#74 맷 슈머 GPT-6.3 리뷰]]).
- 한 사용자의 게임 벤치에서는 6.2 Astra보다 대개 느렸고 토큰도 더 썼다 (→ [[sources/openai-community-gpt-6-3-astra|#73 GPT-6.3 Astra 공식 발표]]).

### Claude Opus 5.6·Sonnet 5.6

- 칭찬: 밤샘 약 12시간 자율 작업, 디자인 재현 "매우 감탄", 한두 프롬프트로 완성형 게임 (→ [[sources/projetcelsius-opus-5-6-reviews|#76 Opus 5.6 첫 사용자 반응]]·[[sources/mindstudio-claude-opus-5-6-review|#75 MindStudio Opus 5.6 실사용]]).
- 불만: 무해한 수학·투표 소프트웨어 요청 오차단, "그냥 해" 뒤에도 허락 요청, 간단한 요청에 10~15분, 환각 뒤 정정, 요청하지 않은 변경 (→ [[sources/projetcelsius-opus-5-6-reviews|#76 Opus 5.6 첫 사용자 반응]]·[[sources/mindstudio-claude-opus-5-6-review|#75 MindStudio Opus 5.6 실사용]]).
- 취향: "코드는 훌륭, 취향은 끔찍"(클레어 보). 반대로 Ode는 인터페이스를 "10번 중 10번" Opus 5.6으로 고른다 (→ [[sources/projetcelsius-opus-5-6-reviews|#76 Opus 5.6 첫 사용자 반응]]).

> **비용도 엇갈린다.** Anthropic은 기본 강도에서 Opus 5.6이 5.5와 비슷하거나 싸다고 했다 (→ [[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]]). 한 HN 사용자는 웹 페이지 과제에서 비용 5배·시간 3배를 겪었다. Vals AI 측정(High)은 $10.98 대 $10.76으로 거의 같다 (→ [[sources/projetcelsius-opus-5-6-reviews|#76 Opus 5.6 첫 사용자 반응]]). 과제와 강도에 따라 크게 달라진다고 보면 된다.

## 그래서 무엇을 쓰나 — 이 위키의 정리

아래는 위 자료를 묶은 이 위키의 해석이다. 출처가 직접 한 권고가 아니다.

| 상황 | 먼저 써 볼 모델 | 이유 |
|---|---|---|
| 일상 코딩, 짧게 주고받는 작업 | GPT-6.3 Astra | 명료한 소통, 쉬운 질문엔 빠름 |
| 어려운 에이전틱 코딩·3D·시뮬레이션·법률 | Opus 5.6 | 공식 표 우위, 긴 자율 작업 |
| 정해진 반복 작업·대량 처리 | Sonnet 5.6 | Opus 절반 단가, 정확도 향상 |
| 큰 프로젝트를 여러 에이전트로 | Opus 지휘 + Astra 실행 | 한 실사용자의 최선 구성 |
| 암호·수학·생물·LLM 사전학습 연구 | Astra 또는 Opus 5.5 | Opus 5.6은 이전 모델로 넘기거나 막는다 |

마지막 줄은 근거가 분명하다. Opus 5.6은 암호·정수론 등은 Opus 5.5로, 생물학은 Opus 5로 넘긴다. Opus 5.5는 기존 분류기 그대로 계속 제공되고, 정리 글도 이 분야엔 Opus 5.5를 곁에 두라고 권한다 (→ [[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]]·[[sources/projetcelsius-opus-5-6-reviews|#76 Opus 5.6 첫 사용자 반응]]).

> 지휘·실행 구성은 반대 사례도 있다. 다른 화자는 Claude가 지휘하고 Codex가 구현하게 했더니 검증이 빠져, Claude 구현·Codex 검수로 뒤집었다 (→ [[sources/youtube-O_hDTzkByG0|#60 멀티에이전트 쓸모]]). 같은 조합도 역할 배치에 따라 결과가 갈린다. [[concepts/multi-model-workflow|멀티 모델 워크플로우]] 참조.

## 남는 의문

- **자체 선택 벤치마크.** 두 표 모두 제작사가 고르고 쟀다. 같은 모델의 점수가 표마다 다르다.
- **Opus 5.6의 독립 측정 부족.** Toloka Arena 표(12-17)는 Opus 5.6 출시 전이라 빠져 있다.
- **첫날 후기의 한계.** 의견 대부분이 출시 1~2일 차다. 오차단은 Anthropic이 줄여 가겠다고 했으니 곧 달라질 수 있다.
- **빠른 노후화.** 이 비교는 2026-12 스냅숏이다. 경쟁사 신모델이 몇 주 단위로 나온다.

## 함께 읽기

- [[entities/gpt-astra|GPT Astra]] — 이름 체계와 Astra 계보
- [[entities/claude-opus|Claude Opus]] — Opus 5.5에서 5.6으로
- [[entities/claude-sonnet|Claude Sonnet]] — 절반 단가의 일상 주력 후보
- [[analysis/fable-5-2-vs-frontier-models|Fable 5.2와 경쟁 모델 비교]] — 한 달 전(2026-11) 비교
- [[concepts/ai-model-benchmarks|AI 모델 벤치마크 읽는 법]] — 이 표들을 읽을 때 걸러야 할 것
