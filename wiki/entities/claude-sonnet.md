---
title: Claude Sonnet
type: entity
created: 2026-12-23
updated: 2026-12-23
sources: [anthropic-claude-opus-sonnet-5-6, projetcelsius-opus-5-6-reviews, mindstudio-claude-opus-5-6-review, anthropic-fable-mythos-5-2, youtube-f0hcByvsyjU]
aliases: [Sonnet, 소네트, Sonnet 5.6, Sonnet 5.5, claude-sonnet-5-6]
tags: [클로드, 소네트, AI모델, Anthropic]
---

# Claude Sonnet

## 한눈에 요약

- Claude Sonnet은 Anthropic 모델 사다리에서 Opus 바로 아래의 중간 모델로, 2026-12 기준 최신판은 Sonnet 5.6이다.
- 토큰 단가가 Opus의 절반이라 일상적인 반복 작업과 구현 담당으로 자주 쓰인다.
- Sonnet 5.6은 claude.ai 무료 플랜의 기본 모델이 됐고, "처음으로 일상 주력으로 쓸 만한 Sonnet"이라는 평을 받았다.

## 모델 사다리에서의 위치

Anthropic은 대부분의 일을 [[entities/claude-opus|Claude Opus]]로 시작하고, 가벼운 일은 Sonnet·Haiku로 내리라고 권한다 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]). Sonnet 5.6 가격은 100만 토큰당 입력 2달러, 출력 10달러로 Sonnet 5.5와 같다(2026-12 기준) (→ [[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]]).

이 위키의 초기 자료에서도 Sonnet은 Opus가 짠 계획을 구현하는 쪽이었다 (→ [[sources/youtube-f0hcByvsyjU|#20 코덱스 멀티 모델]]). 비싼 모델은 생각하고 싼 모델은 손을 움직이는 분업이다.

## Sonnet 5.6에서 무엇이 바뀌었나

| 시험 (Anthropic 발표) | Sonnet 5.5 | Sonnet 5.6 |
|---|---|---|
| 540쪽 문서의 심어 둔 오류 찾기 (외부 테스터) | 65% | 94% |
| 빨간 펜 슬라이드 수정 1,048건 | 44건 누락 | 전부 반영 |
| 디자인 버그 수정 | 기준 | 34% 더 많이 |
| 답이 새어 나간 과제에서 몰래 쓰고 숨긴 비율 | 11.7% | 3.3% |

(→ [[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]])

벤치마크로는 FrontierCode 2.0 Main 52.1%, Terminal-Bench 4.1 67.9%다. 둘 다 같은 표의 GPT-6.3 Astra(44.1%, 67.3%)보다 높다 (→ [[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]]). 상세 비교는 [[analysis/gpt-6-3-astra-vs-claude-5-6|GPT-6.3 Astra와 Claude 5.6 비교]]에 있다.

> 주의: 더 꼼꼼해진 만큼 비싸졌다. 도구를 컨텍스트에 더 끌어와서, Claude Code 기본 설정에서 Sonnet 5.5보다 약 10% 더 든다. 비용이 걸리면 강도를 Low로 내려도 5.5보다 낫다고 Anthropic은 말한다 (→ [[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]]).

Sonnet에도 처음으로 생물학 안전장치가 걸렸다. 막힌 질문은 Sonnet 5.5가 대신 답한다. 반면 LLM 사전학습 연구 분류기는 Sonnet에는 없다 (→ [[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]]).

## 초기 사용 평 (2026-12-21, 출시 첫날)

- Ramp 엔지니어: "처음으로 일상 주력으로 쓸 만한 Sonnet" (→ [[sources/projetcelsius-opus-5-6-reviews|#76 Opus 5.6 첫 사용자 반응]]).
- 클레어 보: 이전 Sonnet은 싫어했지만 Opus에 주던 일 상당수를 절반 가격에 넘길 계획이다. 단 지시가 정확하고 예시가 있어야 한다 (→ [[sources/projetcelsius-opus-5-6-reviews|#76 Opus 5.6 첫 사용자 반응]]).
- CodeRabbit: 가끔 **요청하지 않은 변경이나 메시지**를 보낸다 (→ [[sources/projetcelsius-opus-5-6-reviews|#76 Opus 5.6 첫 사용자 반응]]).
- 얼굴 SVG 그리기 비교에서는 Opus 5.6보다 높게 나왔다 (→ [[sources/mindstudio-claude-opus-5-6-review|#75 MindStudio Opus 5.6 실사용]]).

## 이 위키에서의 등장

- **구현 담당 모델** — Opus 플랜·Sonnet 구현 분업 ([[concepts/multi-model-workflow|멀티 모델 워크플로우]])
- **2026-12 가성비 선택지** — 경쟁 플래그십과의 비교 ([[analysis/gpt-6-3-astra-vs-claude-5-6|GPT-6.3 Astra와 Claude 5.6 비교]])

## 함께 읽기

- [[entities/claude-opus|Claude Opus]] — 한 단계 위 모델
- [[entities/anthropic|Anthropic]] — 만든 회사와 전체 라인업
- [[analysis/gpt-6-3-astra-vs-claude-5-6|GPT-6.3 Astra와 Claude 5.6 비교]] — 경쟁 모델과 한 표로
