---
title: Claude Code
type: entity
created: 2026-06-23
updated: 2026-12-07
sources: [youtube-dYXHJKnIT_I, youtube-Gb2VMWrUmZ0, youtube-BssPGKsP60s, youtube-hXlB1QstQ-Y, youtube-gol5jv4wcfs, youtube-f0hcByvsyjU, youtube-UClLUoGaCxU, youtube-6cr4PeilKJk, youtube-sQzjAfr-Hmk, youtube-q60uZq14aoo]
tags: [도구, CLI, 에이전틱코딩, Anthropic]
---
# Claude Code

## 한눈에 요약

- Anthropic이 만든 **터미널용 코딩 에이전트**다.
- 편집기 옆에서 자동완성을 거드는 도구가 아니다. 코드베이스를 직접 읽고 고치고 명령까지 실행하며 작업을 스스로 계획한다.
- 컨텍스트 파일·스킬·훅 같은 확장 장치가 모두 이 도구 위에서 돈다. 관련 개념 문서를 읽기 전 배경이 되는 페이지다.

## 어떤 도구인가

[[entities/anthropic|Anthropic]]가 만든 에이전틱 코딩 CLI 도구다. 터미널에서 동작하며 코드베이스를 읽고 수정하고 명령을 실행한다. 단순 자동완성을 넘어 작업을 스스로 계획하고 수행한다.

## 이 위키에서의 등장
- 실전 워크플로우의 핵심 도구로 반복 소개된다 (→ [[sources/youtube-dYXHJKnIT_I|#2 Claudebot 실전 워크플로우]]).
- [[concepts/subagents-agent-teams|서브에이전트 & 에이전트 팀]](에이전트 팀)을 통해 "10배 똑똑하게" 쓰는 법이 다뤄진다 (→ [[sources/youtube-Gb2VMWrUmZ0|#3 Claude Code Teams]]).
- [[concepts/claude-md|CLAUDE.md]] 컨텍스트 파일, [[concepts/skills|스킬]], [[concepts/hooks|훅]], [[concepts/mcp|MCP]] 등 핵심 확장 기능의 호스트 환경이다 (→ [[sources/youtube-DCsv0rKKrN4|#7 메타 엔지니어 실전편]]).
- [[concepts/harness-engineering|하네스 엔지니어링]]의 주 무대다. 같은 도구라도 하네스 설계에 따라 비용과 성능이 크게 갈린다 ("`$9` vs `$200`" → [[sources/youtube-6cr4PeilKJk|#13 하네스의 비밀]]).
- Claude Code 창시자 [[entities/boris-cherny|보리스 체르니]]는 "거의 바닐라 세팅"으로 쓴다고 밝혔다. 과도한 하네스 축적에 대한 긴장점을 만드는 발언이다 (→ [[sources/youtube-hXlB1QstQ-Y|#17 800시간 9가지 팁]]).
- "Claude Code 단독이면 망한다"며 [[entities/codex|Codex]] 병행을 권하는 [[concepts/multi-model-workflow|멀티 모델 워크플로우]] 논의의 한 축이다 (→ [[sources/youtube-f0hcByvsyjU|#20 코덱스 멀티 모델]]).
- 800시간 사용 경험 기반의 필수 [[concepts/skills|스킬]] 소개에서도 핵심 대상이다 (→ [[sources/youtube-UClLUoGaCxU|#22 필수 스킬 6가지]]).
- 자료를 미리 색인해 두지 않는다. [[concepts/claude-md|CLAUDE.md]]는 처음부터 싣고, 나머지는 glob·grep으로 필요할 때 찾아 읽는 혼합 방식이라고 Anthropic이 설명했다 (→ [[sources/youtube-sQzjAfr-Hmk|#68 그래프 RAG와 온톨로지]]). [[concepts/rag|RAG]]와 대비되는 지점이다.
- 비개발자도 이 도구로 사내 도구를 만든다. 한 회사의 HR 담당자는 면접 일정 조율 도구를 만들어 하루 1시간 넘던 일을 5분 안쪽으로 줄였다 (→ [[sources/youtube-q60uZq14aoo|#69 AI 도입 조직의 문제]]). 조직 차원의 흐름은 [[concepts/ai-transformation|AX]]에 정리돼 있다.

## 함께 읽기

- [[concepts/claude-md|CLAUDE.md]] — 이 도구가 세션마다 읽는 규칙 파일
- [[concepts/skills|스킬]] · [[concepts/hooks|훅]] · [[concepts/mcp|MCP]] — 이 도구 위에서 도는 확장 장치들
- [[concepts/subagents-agent-teams|서브에이전트 & 에이전트 팀]] — 병렬 실행 기능
- [[entities/anthropic|Anthropic]] — 만든 회사
- [[entities/codex|Codex]] · [[entities/cursor|Cursor]] — 함께 쓰거나 비교되는 도구
