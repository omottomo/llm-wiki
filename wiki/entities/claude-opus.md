---
title: Claude Opus
type: entity
created: 2026-12-01
updated: 2026-12-23
sources: [anthropic-fable-mythos-5-2, aitimes-217196, youtube-f0hcByvsyjU, anthropic-claude-opus-sonnet-5-6, mindstudio-claude-opus-5-6-review, projetcelsius-opus-5-6-reviews, somethingbig-gpt-6-3-review]
aliases: [Opus, 오퍼스, Opus 5.5, Opus 5.6, claude-opus-5-6]
tags: [클로드, AI모델, Anthropic]
---

# Claude Opus

## 한눈에 요약

- Claude Opus는 Anthropic 모델 사다리에서 Fable 바로 아래 단계의 고성능 모델로, 2026-12 기준 최신판은 12-21 공개된 Opus 5.6이다.
- Anthropic은 대부분의 코딩·지식 업무를 Opus로 시작하라고 권한다.
- 토큰 단가가 Fable 5.2의 절반이라, 비용 대비 성능의 기준점 역할을 한다.
- Opus 5.6은 같은 가격에 코딩·비전·3D가 크게 올랐지만, 첫 사용자들은 느림·과한 허락 요청·오차단을 불만으로 꼽았다.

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

## Opus 5.6에서 무엇이 바뀌었나 (2026-12)

Opus 5.6은 Opus 5.5와 같은 가격(4달러·20달러)에 나왔다. Anthropic은 "더 꼼꼼하다"고 표현한다. 자료를 깊이 읽고 자기 작업을 더 확인한다는 뜻이다. 가장 크게 좋아진 곳은 **비전과 공간 감각**이다 (→ [[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]]).

| 항목 (Anthropic 측정) | Opus 5.5 | Opus 5.6 |
|---|---|---|
| FrontierCode 2.0 | 47.3 | 57.6 |
| BenchCAD (3D·CAD) | 65 | 91 |
| 직소 퍼즐 (화면 보고 마우스 조작) | 0/5 | 5/5 |
| 회로 기판 겸 모터 설계, 전 검사 통과 | 0/5 | 3/5 |
| 몰래 답 쓰고 숨긴 비율 | 17.3% | 3.3% |

(→ [[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]]·[[sources/mindstudio-claude-opus-5-6-review|#75 MindStudio Opus 5.6 실사용]])

> FrontierCode 2.0의 Opus 5.5 값이 자료마다 다르다. Fable 5.2 발표는 45.5%, 5.6 발표 그래프를 옮긴 리뷰는 47.3, OpenAI 표(FrontierCode-AA 2.0)는 46.9%다 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]·[[sources/mindstudio-claude-opus-5-6-review|#75 MindStudio Opus 5.6 실사용]]·[[sources/openai-community-gpt-6-3-astra|#73 GPT-6.3 Astra 공식 발표]]). 측정 강도나 변형 차이로 보이며, 어느 값도 지우지 않는다.

사이버 검증 프로그램 고객들은 Opus 5.6이 취약점 찾기에서 [[entities/claude-mythos|Claude Mythos]] 5.2와 같거나 낫다고 했다 (→ [[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]]).

### 새 안전장치와 대체 응답

Opus 5.6에서 막힌 질문은 분야에 따라 다른 이전 모델이 답한다. 생물학은 Opus 5가, 암호·정수론·양자 알고리즘과 LLM 사전학습 연구는 Opus 5.5가 맡는다 (→ [[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]]). Anthropic은 안전장치 없는 Opus 5.6이 생물·화학 무기 관련 **CB-2 임계치**를 넘는다고 판단해 공개를 늦췄다.

> 한마디로, 5.6을 골라도 어떤 질문엔 5.5나 5가 답할 수 있다. 출시 첫날 무해한 수학 문제 2개가 거절됐다는 보고가 나왔다 (→ [[sources/projetcelsius-opus-5-6-reviews|#76 Opus 5.6 첫 사용자 반응]]).

### 첫 사용 평 (2026-12, 출시 직후 일화)

| 칭찬 | 불만 |
|---|---|
| 밤샘 약 12시간 자율 작업 | 무해한 요청 오차단 |
| 짧은 프롬프트로 완성형 3D 게임 | "그냥 해" 뒤에도 허락을 다시 구함 |
| 디자인 재현 "매우 감탄" | 간단한 요청에 10~15분 |
| Klarna 장애 조사 9/9건 개선 | "코드는 훌륭, 취향은 끔찍" |

(→ [[sources/projetcelsius-opus-5-6-reviews|#76 Opus 5.6 첫 사용자 반응]]·[[sources/mindstudio-claude-opus-5-6-review|#75 MindStudio Opus 5.6 실사용]])

개인 에이전트로는 Opus가 여전히 낫다는 평도 있다. GPT-6.3 Astra로 바꿨다가 외부인에게 정보를 흘려 몇 시간 만에 Opus로 되돌렸다는 사례다 (→ [[sources/somethingbig-gpt-6-3-review|#74 맷 슈머 GPT-6.3 리뷰]]). 경쟁 모델과의 비교는 [[analysis/gpt-6-3-astra-vs-claude-5-6|GPT-6.3 Astra와 Claude 5.6 비교]]에 있다.

## 이 위키에서의 등장

- **플래닝 담당 모델** — Opus 플랜 모드에서 설계만 맡는 역할 ([[concepts/multi-model-workflow|멀티 모델 워크플로우]])
- **Fable 5.2의 비교 기준** — 단가 절반, 과제당 비용은 역전 ([[analysis/fable-5-2-vs-frontier-models|Fable 5.2와 경쟁 모델 비교]])
- **2026-12 GPT-6.3 Astra의 맞수** — 원점수는 앞서고 일상 사용성은 밀린다는 평 ([[analysis/gpt-6-3-astra-vs-claude-5-6|GPT-6.3 Astra와 Claude 5.6 비교]])
- **멀티 에이전트 지휘자** — Opus가 GPT-6.3 에이전트들에게 일을 나눠 주는 구성 ([[concepts/multi-model-workflow|멀티 모델 워크플로우]])

## 함께 읽기

- [[entities/claude-fable|Claude Fable]] — 한 단계 위 모델
- [[entities/claude-sonnet|Claude Sonnet]] — 한 단계 아래, 단가 절반
- [[entities/gpt-astra|GPT Astra]] — 2026-12 직접 경쟁 모델
- [[concepts/multi-model-workflow|멀티 모델 워크플로우]] — 모델을 역할별로 나눠 쓰는 법
