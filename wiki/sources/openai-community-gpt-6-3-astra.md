---
title: "GPT-6.3 Astra 공개 — OpenAI 개발자 커뮤니티 공식 공지와 첫 반응"
label: "#73 GPT-6.3 Astra 공식 발표"
type: source
credibility: high
volatility: cold
created: 2026-12-23
updated: 2026-12-23
sources: []
tags: [GPT, 아스트라, AI모델, 벤치마크, 공식문서, 코덱스]
---

## 한 줄 요약
OpenAI가 2026-12-11 개발자 커뮤니티에 올린 [[entities/gpt-astra|GPT Astra]] 6.3 공식 공지로, 코딩·시각 디자인 향상과 Astra 최초의 네이티브 오디오·영상 이해, 하루 넘게 혼자 일하는 지속 모드(persistent mode)를 알린다. 첫 사용자 댓글도 함께 담겼다.

## 핵심 내용
- GPT-6.3 Astra는 OpenAI의 새 **플래그십**이다. 전작은 GPT-6.2 Astra다.
- **Astra 최초로 움직임과 소리를 직접 인식한다.** 말·배경음·움직임·화면 사건의 관계를 이해해, 자막이나 낱장 프레임이 놓치는 부분을 잡는다고 한다.
- **지속 모드(persistent mode)** 가 [[entities/codex|Codex]]와 Responses API에 생겼다. 어려운 문제를 혼자 붙들고 때로는 하루 넘게 일한다.
- ChatGPT Plus·Pro·Business 사용량은 GPT-6.2 Astra의 **3배**다. API 서빙은 표준·고속 모드 모두 25% 빨라졌다.
- API 가격은 전작과 같다. 100만 토큰당 입력 8달러, 캐시 입력 0.40달러, 출력 40달러다(2026-12 기준). 모델 ID는 `gpt-6.3-astra`다.
- 기존 코드베이스 이해, 프로젝트 관례 준수, 프런트엔드·시각 디자인, 대규모 마이그레이션, 기계·전기 공학, 3D 모델링이 좋아졌다고 한다.

## 주요 주장 / 데이터

### 벤치마크 (OpenAI 발표표, 2026-12 기준)

| 벤치마크 | GPT-6.3 Astra | Claude Opus 5.5 | Claude Fable 5.2 | Gemini 4 Neon |
|---|---|---|---|---|
| Terminal-Bench 4.1 | **67.3%** | 65.8% | 65.8% | 61.2% |
| Vals Code Migration | **89.6%** | 80.5% | 85.8% | 75.8% |
| Vals Index v2.3 | **71.7%** | 68.6% | 70.4% | 69.8% |
| Terminal-Bench-Science | **78.9%** | 63.3% | 74.6% | 70.5% |
| FrontierCode-AA 2.0 | 48.4% | 46.9% | **48.8%** | 44.4% |
| Julius DeepFinance | **64.7%** | 54.8% | 62.0% | — |
| Data Science (내부) | **51.0%** | 38.9% | 43.5% | 45.7% |
| AA Intelligence Index | 64.0 | 59.1 | **64.8** | 61.5 |

- Claude 쪽 비교 대상은 Opus 5.5·Fable 5.2다(Opus 5.6 공개 열흘 전). 추론 강도는 표에 적혀 있지 않다.
- Terminal-Bench 4.1에서 Gemini 4 Neon과 Fable 5.2를 **Fable 과제당 비용의 약 1/10**로 앞섰다고 한다.
- 웹사이트 프롬프트 855개에서 평가자들은 GPT-6.3 Astra가 만든 사이트를 6.2보다 다섯 번 중 네 번꼴로 골랐다(커뮤니티 운영진이 공식 글에서 옮김).

### 첫 반응 (댓글, 출시 당일·일화)
- "꽤 빠르다", 작은 게임을 곧바로 만들었다는 후기가 있다. Blender와 함께 영상을 만든 예도 올라왔다.
- 오디오 실험자는 Codex에서 쓴 오디오 이해가 "매우 인상적"이었다고 했다. 다만 ChatGPT 로그인 연동 앱에서는 오디오·영상이 아직 막혀 있었다.
- 한 사용자는 자기 게임 벤치(DigBench)에서 6.2 Astra와 6.3 Astra를 비교했다. 7개 과제 모두 둘 다 성공했지만 6개에서 6.3이 더 느렸고 토큰도 대개 더 썼다.

> 이 벤치는 한 사람이 돌린 게임 과제 몇 개다. "API 서빙 25% 빨라짐"은 토큰 생성 속도이고, 과제 완료 시간과는 다른 척도다. 둘을 곧바로 모순으로 볼 수는 없다.

## 기존 위키와의 연결
- 강화: [[concepts/computer-use|컴퓨터 유즈]] — 2026-09 실측에서 정밀 조작이 좋았던 Astra 계열이 이번엔 오디오·영상 입력까지 넓혔다
- 강화: [[entities/codex|Codex]] — Codex가 지속 모드의 첫 무대
- 모순: [[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]]는 같은 GPT-6.3 Astra를 AA 지수 61(v5.1), FrontierCode 2.0 Main 44.1%로 적었다. 이 표는 64.0, FrontierCode-AA 2.0 48.4%다. Gemini 4 Neon의 Terminal-Bench 4.1도 61.2% 대 65.2%로 다르다
- 모순: [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]의 Opus 5.5 Terminal-Bench-Science는 58.7%, 이 표는 63.3%다. Fable 5.2는 두 표 모두 74.6%로 같다
- 신규: [[entities/gpt-astra|GPT Astra]], [[analysis/gpt-6-3-astra-vs-claude-5-6|GPT-6.3 Astra와 Claude 5.6 비교]]

## 출처 정보
- raw: raw/openai-community-gpt-6-3-astra.md
- URL: https://community.openai.com/t/introducing-gpt-6-3-astra-with-stronger-coding-native-audio-and-video-understanding-and-persistent-mode/1429732
- 원 공식 글: https://openai.com/index/introducing-gpt-6-3-astra/ (직접 수집하지 않음)
- 작성: OpenAI 운영진 계정(@sps) 공지 + 커뮤니티 사용자 댓글
- 게시일: 2026-12-11
- 수집일: 2026-12-23 — 스레드 1쪽(약 20개 글)만 수집
