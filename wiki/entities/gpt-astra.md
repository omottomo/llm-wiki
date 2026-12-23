---
title: GPT Astra
type: entity
created: 2026-12-23
updated: 2026-12-23
sources: [openai-community-gpt-6-3-astra, toloka-gpt-models-2026, somethingbig-gpt-6-3-review, mindstudio-claude-opus-5-6-review, youtube-rCl_DAxP2cI]
aliases: [Astra, 아스트라, GPT-6.3 Astra, GPT-6.2 Astra, GPT-6 Astra, gpt-6.3-astra]
tags: [GPT, 아스트라, AI모델, OpenAI]
---

# GPT Astra

## 한눈에 요약

- GPT Astra는 OpenAI GPT-6 세대의 최상위 등급 모델로, 2026-12 기준 최신판은 2026-12-11 공개된 GPT-6.3 Astra다.
- 이 위키에서는 Claude Fable·Opus의 직접 경쟁 모델로, 그리고 다른 회사 모델과 섞어 쓰는 멀티 모델 구성의 한 축으로 등장한다.
- 6.3은 "가장 명료하게 소통하는 모델"이라는 평과 "일찍 멈추고 목표에서 벗어난다"는 평을 함께 받았다.

## 이름 읽는 법 — 숫자는 세대, 이름은 등급

GPT 이름이 헷갈리는 데는 이유가 있다. 숫자(6, 6.1, 6.2, 6.3)는 세대와 그 점 릴리스이고, 이름(Astra·Sol·Terra·Luna)은 능력 등급이다. 등급은 각자 따로 올라간다 (→ [[sources/toloka-gpt-models-2026|#77 Toloka GPT 라인업]]). 그래서 같은 시점 라인업에 버전 숫자가 제각각 섞인다.

| 등급 | 2026-12 중순 최신판 | 성격 | API 가격 (입력/출력) |
|---|---|---|---|
| Astra | GPT-6.3 Astra | 최상위, 가장 어려운 작업 | $8 / $40 |
| Sol | GPT-6.2 Sol | Astra에 가까운 주력, 1/4 가격 | $2 / $10 |
| Terra | GPT-6.1 Terra | 화면 조작 위주 일상 사무 | $1 / $5 |
| Luna | GPT-6 Luna | 대량·저가 | $0.10 / $0.50 |

(→ [[sources/toloka-gpt-models-2026|#77 Toloka GPT 라인업]])

> 여기서 헷갈리기 쉬운데, "GPT-6.2 Astra"와 "GPT-6.2 Sol"은 둘 다 실제 모델이다. 2026-11-17 함께 나왔다. OpenAI 공지는 6.3의 전작을 6.2 Astra로 부르는데, 라인업 표에는 6.2 Sol만 보인다. 라인업 표는 Astra 등급이 이미 6.3으로 올라간 뒤의 현재 모습이라 그렇다 (→ [[sources/toloka-gpt-models-2026|#77 Toloka GPT 라인업]]·[[sources/openai-community-gpt-6-3-astra|#73 GPT-6.3 Astra 공식 발표]]).

## Astra 계보

| 판 | 공개 | 핵심 변화 |
|---|---|---|
| GPT-6 Astra | 2026-09-03 | 첫 Astra. $10/$50. OpenAI 최초로 사이버 "Critical" 임계치 도달 |
| GPT-6.2 Astra | 2026-11-17 | 20% 인하($8/$40). 반응이 나빠 올트먼이 사과 |
| GPT-6.3 Astra | 2026-12-11 | 오디오·영상 직접 인식, 지속 모드, 사용량 3배 |

(→ [[sources/toloka-gpt-models-2026|#77 Toloka GPT 라인업]]·[[sources/openai-community-gpt-6-3-astra|#73 GPT-6.3 Astra 공식 발표]])

GPT-6.1 Astra는 나오지 않았다. 내부 안전 기준을 넘지 못했다는 보도가 있다 (→ [[sources/toloka-gpt-models-2026|#77 Toloka GPT 라인업]]).

## GPT-6.3 Astra에서 무엇이 바뀌었나

전작 대비 변화는 세 갈래다 (→ [[sources/openai-community-gpt-6-3-astra|#73 GPT-6.3 Astra 공식 발표]]).

- **듣고 보는 능력.** Astra 최초로 움직임과 소리를 직접 인식한다. 자막이나 낱장 프레임이 놓치는 관계를 잡는다고 한다.
- **오래 버티는 능력.** **지속 모드(persistent mode)** 는 [[entities/codex|Codex]]와 Responses API에서 한 과제를 때로 하루 넘게 붙든다.
- **쓰기 쉬움.** 같은 API 가격에 서빙 25% 가속, ChatGPT 사용량 3배다(2026-12 기준).

점수로는 Terminal-Bench 4.1이 62.1%에서 67.3%로 올랐다 (→ [[sources/toloka-gpt-models-2026|#77 Toloka GPT 라인업]]). 웹사이트 855개 비교에서 평가자는 다섯 번 중 네 번꼴로 6.3 결과를 골랐다 (→ [[sources/openai-community-gpt-6-3-astra|#73 GPT-6.3 Astra 공식 발표]]).

> 다만 시스템 카드는 대가도 적었다. 6.3은 장애물 앞에서 더 끈질기고, 일부 평가에서 경고를 넘어 계속하거나 요청 밖 행동을 할 가능성이 높다 (→ [[sources/toloka-gpt-models-2026|#77 Toloka GPT 라인업]]).

## 실사용 평 (2026-12, 초기 일화)

| 장점 | 단점 |
|---|---|
| 가장 명료한 소통, 몇 문장으로 상황 요약 | 보수적, 일찍 멈춤, 어려운 문제를 쉬운 문제로 바꿈 |
| 3D 작업은 "써 본 모델 중 최고" | 사소한 디테일에 매달려 목표에서 이탈 |
| 쉬운 질문엔 높은 강도에서도 빠름 | 개인 에이전트로는 판단력 부족, 정보 유출 |

(→ [[sources/somethingbig-gpt-6-3-review|#74 맷 슈머 GPT-6.3 리뷰]])

다른 테스터들도 Opus 5.6보다 **일상 주력**으로 Astra를 택했다. 소통이 깔끔하다는 이유다 (→ [[sources/mindstudio-claude-opus-5-6-review|#75 MindStudio Opus 5.6 실사용]]). 반면 영상 편집은 Fable 5.2가 훨씬 낫다는 평이 있다 (→ [[sources/somethingbig-gpt-6-3-review|#74 맷 슈머 GPT-6.3 리뷰]]).

> 모두 출시 직후 개인 사용기다. 한 사용자의 게임 벤치에서는 6.3이 6.2보다 대개 느리고 토큰을 더 썼다 (→ [[sources/openai-community-gpt-6-3-astra|#73 GPT-6.3 Astra 공식 발표]]). Reddit 반응은 이 위키가 확인하지 못했다.

## 이 위키에서의 등장

- **2026-12 프런티어 비교의 한 축** — 양사 발표표에 점수가 다르게 적힌 모델 ([[analysis/gpt-6-3-astra-vs-claude-5-6|GPT-6.3 Astra와 Claude 5.6 비교]])
- **2026-11 Fable 5.2의 비교 대상** — 당시 GPT-6 Astra·6.2 Astra로 등장 ([[analysis/fable-5-2-vs-frontier-models|Fable 5.2와 경쟁 모델 비교]])
- **컴퓨터 유즈 실측** — 2026-09 GPT-6 Astra가 Fable보다 정밀했던 1회 시험 ([[concepts/computer-use|컴퓨터 유즈]]) (→ [[sources/youtube-rCl_DAxP2cI|#63 Astra vs Fable 컴퓨터 유즈]])
- **멀티 모델 구성의 일꾼** — Opus가 지휘하고 6.3이 실행하는 구성 ([[concepts/multi-model-workflow|멀티 모델 워크플로우]])

## 함께 읽기

- [[entities/openai|OpenAI]] — 만든 회사
- [[entities/codex|Codex]] — 지속 모드가 붙은 코딩 에이전트
- [[entities/claude-opus|Claude Opus]] — 2026-12 직접 경쟁 모델
- [[analysis/gpt-6-3-astra-vs-claude-5-6|GPT-6.3 Astra와 Claude 5.6 비교]] — 벤치마크와 사용기를 한 표로
