---
title: Claude Fable
type: entity
created: 2026-12-01
updated: 2026-12-23
sources: [anthropic-fable-mythos-5-2, aitimes-217196, artificialanalysis-fable-5-2-vs-gemini-4-carbon, youtube-rCl_DAxP2cI, openai-community-gpt-6-3-astra, somethingbig-gpt-6-3-review, toloka-gpt-models-2026, anthropic-claude-opus-sonnet-5-6]
aliases: [Fable, 페이블, Fable 5.2, claude-fable-5-2]
tags: [클로드, 페이블, AI모델, Anthropic]
---

# Claude Fable

## 한눈에 요약

- Claude Fable은 Anthropic의 최상위 언어 모델 계열로, 어려운 코딩·추론·과학 작업용이며 2026-11 최신판은 Fable 5.2다.
- 같은 기반 모델의 제한 완화판인 Mythos와 짝을 이룬다. Fable은 사이버·생물학 안전장치를 강하게 건 대중용이다.
- Anthropic 스스로 "대부분의 일은 Opus로 시작하라"고 권한다. Fable은 그 위에 올려 쓰는 단계다.
- 2026-11 기준 독립 지수에서 1위지만, 최고 강도로 돌리면 과제당 비용도 가장 비싸다.

## Fable 5.2에서 무엇이 바뀌었나

5.2는 5.1 대비 코딩·추론·비전이 고르게 올랐다. 출력도 최대 30% 빨라졌다고 테스터들이 말한다 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]). 가장 큰 폭은 에이전트형 작업에서 나왔다.

| 항목 | Fable 5.1 | Fable 5.2 | 변화 |
|---|---|---|---|
| FrontierCode 2.0 (에이전틱 코딩) | 32.4% | 49.1% | +16.7%p |
| Remote Labor Index (지식 노동) | 17.9% | 41.3% | 2배 이상 |
| RoboDojo Sim (로보틱스) | 27.6% | 64.9% | 2배 이상 |
| Chartography (차트 인식) | 44.8% | 73.4% | +28.6%p |
| 가격 (입력/출력, 100만 토큰당) | $10 / $50 | $8 / $40 | 20% 인하 |
| 안전장치 차단 빈도 | 기준 | 약 55% 감소 | 오탐 감소 |

수치는 2026-11 기준 Anthropic 자체 측정이다 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]·[[sources/aitimes-217196|#58 AI타임스 Fable 5.2]]). 5.1 가격은 독립 보도와 대조해 확인한 값이다.

쉽게 말하면 "더 잘하고, 더 싸지고, 덜 막는다"는 세 방향의 개선이다. 다만 Medium 강도(Claude 앱·Claude Code 기본값)에서 토큰을 덜 쓰게 된 점도 실사용 비용에는 크게 작용한다 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]).

## Fable과 Mythos, 그리고 대체 응답

**Fable과 Mythos는 같은 모델이다.** 차이는 누구에게 얼마나 풀어 주느냐다. Fable은 모든 사용자에게 열고, Mythos는 사이버·생명과학 검증 프로그램을 통과한 기관에만 준다 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]).

Fable에서 안전장치에 걸린 질문은 거절되지 않고 하위 모델로 넘어간다. 이를 **대체 응답(fallback)** 이라고 한다. 사이버 질의는 Opus 4.8이, 생물학 질의는 Opus 5가 대신 답한다 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]).

```mermaid
flowchart TD
  BASE[같은 기반 모델] --> FABLE[Fable 5.2<br/>안전장치 강화 · 모든 사용자]
  BASE --> MYTHOS[Mythos 5.2<br/>검증 기관 전용]
  FABLE -->|사이버 질의 차단| O48[Opus 4.8 대체 응답]
  FABLE -->|생물학 질의 차단| O5[Opus 5 대체 응답]
```
*그림 1. Fable·Mythos의 관계와 안전장치 대체 응답 경로 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]])*

> 여기서 헷갈리기 쉬운데, 외부 벤치마크의 Fable 점수에는 이 대체 응답이 섞여 있을 수 있다. Artificial Analysis는 "Default Fallback"을 켠 상태로 쟀다고 표기한다 (→ [[sources/artificialanalysis-fable-5-2-vs-gemini-4-carbon|#59 AA Fable 대 Gemini 비교]]).

## 언제 쓰라고 하나

Anthropic의 권고는 사다리 구조다. 대부분의 코딩·지식 업무는 [[entities/claude-opus|Claude Opus]] 5.5로 시작한다. 막히면 Fable·Mythos로 올리고, 쉬우면 Sonnet·Haiku로 내린다 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]). Opus 5.5의 토큰 단가가 Fable의 절반이기 때문이다 (→ [[sources/aitimes-217196|#58 AI타임스 Fable 5.2]]).

Fable 5.2는 직접 일하는 대신 **조언자(Advisor)** 나 **지휘자(Orchestrator)** 로 붙일 수도 있다 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]). 어려운 판단만 Fable이 하고 손 작업은 싼 모델에 맡기는 방식이다. [[concepts/multi-model-workflow|멀티 모델 워크플로우]]의 Opus 플랜·Sonnet 구현 분업과 같은 발상이다.

## 2026-12 신모델들과 나란히 놓으면

한 달 뒤 나온 경쟁 모델들도 Fable 5.2를 비교 기준으로 삼았다. OpenAI 표에서 Fable 5.2는 FrontierCode-AA 2.0(48.8%)과 AA 지능 지수(64.8)에서 GPT-6.3 Astra보다 높다. 나머지 6개에서는 Astra가 앞선다 (→ [[sources/openai-community-gpt-6-3-astra|#73 GPT-6.3 Astra 공식 발표]]). Toloka Arena 도구 사용 신뢰도(5회 연속 성공)에서는 Fable 5.2가 77%로 Astra(74%)보다 높다. 대신 토큰을 약 두 배 썼다 (→ [[sources/toloka-gpt-models-2026|#77 Toloka GPT 라인업]]).

실사용에서는 **영상 편집**이 Fable의 강점으로 남았다. 같은 편집 스킬·같은 영상을 준 비교에서 컷·그래픽·이야기 감각이 GPT-6.3보다 "극적으로" 나았다는 평이다. 반면 건물 붕괴 물리 게임은 GPT-6.3 버전이 더 그럴듯했다 (→ [[sources/somethingbig-gpt-6-3-review|#74 맷 슈머 GPT-6.3 리뷰]]).

> Opus 5.6의 LLM 사전학습 지식 제한은 Fable 5.2와 같은 방식이다. 두 모델 모두 사전학습·모델 구조·커널 작성에 대해 아는 것을 제한하도록 학습됐다고 한다 (→ [[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]]).

## 이 위키에서의 등장

- **2026-11 프런티어 모델 비교의 기준점** — 경쟁 모델과 점수·비용을 나란히 놓은 분석 ([[analysis/fable-5-2-vs-frontier-models|Fable 5.2와 경쟁 모델 비교]])
- **벤치마크 해석 사례** — 자체 측정·추론 강도·대체 응답이 점수를 어떻게 흔드는지 ([[concepts/ai-model-benchmarks|AI 모델 벤치마크 읽는 법]])
- **2026-12 신모델의 비교 기준** — GPT-6.3 Astra 발표표의 상대 ([[analysis/gpt-6-3-astra-vs-claude-5-6|GPT-6.3 Astra와 Claude 5.6 비교]])
- **대규모 서브에이전트 지휘** — 1,000개 이상을 조율한 사례 ([[concepts/subagents-agent-teams|서브에이전트 & 에이전트 팀]])
- **컴퓨터 유즈 실사용 비교 (2026-09)** — 1회 실측에서 당시 Fable(5.1 추정)은 GPT-6 Astra보다 오클릭이 잦았다. 그림 그리기도 거칠었다 (→ [[sources/youtube-rCl_DAxP2cI|#63 Astra vs Fable 컴퓨터 유즈]]). OSWorld 2.1 표에서는 Fable 5.1이 Astra보다 높아 결과가 엇갈린다 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]) ([[concepts/computer-use|컴퓨터 유즈]])

## 함께 읽기

- [[entities/claude-mythos|Claude Mythos]] — 같은 모델의 검증 기관 전용판
- [[entities/claude-opus|Claude Opus]] — Anthropic이 기본값으로 권하는 한 단계 아래 모델
- [[analysis/fable-5-2-vs-frontier-models|Fable 5.2와 경쟁 모델 비교]] — GPT·Gemini와 한 표로
- [[entities/anthropic|Anthropic]] — 개발사
