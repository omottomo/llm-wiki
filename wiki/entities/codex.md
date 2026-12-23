---
title: Codex (OpenAI)
type: entity
created: 2026-06-23
updated: 2026-12-23
sources: [youtube-f0hcByvsyjU, youtube-O_hDTzkByG0, openai-community-gpt-6-3-astra, toloka-gpt-models-2026, somethingbig-gpt-6-3-review]
tags: [도구, 코딩에이전트, OpenAI]
---
# Codex (OpenAI)

## 한눈에 요약

- OpenAI가 만든 **코딩 에이전트**다. Claude Code와 같은 자리를 놓고 겨루는 도구다.
- 다만 이 위키에서는 경쟁 상대보다 **함께 쓰는 짝**으로 더 자주 등장한다.
- 서로 다른 회사 모델은 서로 다른 곳에서 실수한다. 그래서 한쪽이 짠 코드를 다른 쪽에게 검토시키는 방식이 권장된다.

## 어떤 도구인가

[[entities/openai|OpenAI]]의 코딩 에이전트다. 이 위키에서는 [[entities/claude-code|Claude Code]]와 함께 쓰는 멀티 모델 협업의 짝으로 등장한다.

GPT-6 세대에서 Codex는 별도 코딩 모델 대신 일반 GPT 모델을 직접 돌린다. 2026-12에는 [[entities/gpt-astra|GPT Astra]] 6.3이 들어왔다 (→ [[sources/toloka-gpt-models-2026|#77 Toloka GPT 라인업]]). 같은 때 **지속 모드(persistent mode)** 가 생겼다. 어려운 문제를 혼자 붙들고 때로는 하루 넘게 일하는 모드다 (→ [[sources/openai-community-gpt-6-3-astra|#73 GPT-6.3 Astra 공식 발표]]). 한 실사용자는 일할 시간만 정해 주면 에이전트 무리가 일을 나눠 목표까지 간다고 전한다 (→ [[sources/somethingbig-gpt-6-3-review|#74 맷 슈머 GPT-6.3 리뷰]]).

## 이 위키에서의 등장
- "Claude Code만 쓰면 망한다"는 주장과 함께, Codex를 병행해 서로의 약점을 보완하는 [[concepts/multi-model-workflow|멀티 모델 워크플로우]]가 제시된다 (→ [[sources/youtube-f0hcByvsyjU|#20 코덱스 멀티 모델]]).
- 이는 [[entities/boris-cherny|보리스 체르니]]의 "거의 바닐라 세팅" 입장과 대비되는 긴장점을 만든다 (긴장③, → [[sources/youtube-f0hcByvsyjU|#20 코덱스 멀티 모델]]).
- 역할 배치에 따라 결과가 갈린다는 일화도 있다. Claude가 지휘하고 Codex가 구현하게 했더니 검증이 빠졌고, 그 뒤로 화자는 Claude에게 구현을, Codex에게 검수를 맡긴다 (→ [[sources/youtube-O_hDTzkByG0|#60 멀티에이전트 쓸모]]).

## 함께 읽기

- [[concepts/multi-model-workflow|멀티 모델 워크플로우]] — Codex를 병행하는 기법
- [[entities/claude-code|Claude Code]] — 짝이 되는 도구
- [[entities/openai|OpenAI]] — 만든 회사
- [[entities/gpt-astra|GPT Astra]] — 2026-12 Codex의 최상위 모델
