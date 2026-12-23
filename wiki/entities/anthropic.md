---
title: Anthropic
type: entity
created: 2026-06-23
updated: 2026-12-23
sources: [youtube-dYXHJKnIT_I, youtube-hXlB1QstQ-Y, youtube-DrekqeDlO1w, anthropic-fable-mythos-5-2, aitimes-217196, youtube-iI1k9-VzQMY, youtube-O_hDTzkByG0, anthropic-claude-opus-sonnet-5-6, projetcelsius-opus-5-6-reviews]
tags: [조직, AI기업, Claude]
---
# Anthropic

## 한눈에 요약

- Claude 계열 대규모 언어 모델과, 그 모델로 코드를 다루는 도구 **Claude Code를 만든 AI 기업**이다.
- 에이전트 활용법 자료들이 이 회사 도구를 예시로 삼거나 이 회사 기술 블로그를 근거로 인용하는 일이 잦다.
- 회사 자체를 깊이 파는 페이지는 아니다. 다른 문서가 "이건 누가 만들었나"를 가리킬 때 들르는 자리에 가깝다.

## 어떤 회사인가

Claude 계열 LLM과 [[entities/claude-code|Claude Code]]를 개발한 AI 기업이다.

### 모델 라인업 (2026-12 기준)

| 단계 | 모델 | 성격 |
|---|---|---|
| 최상위 | [[entities/claude-fable\|Claude Fable]] 5.2 / [[entities/claude-mythos\|Claude Mythos]] 5.2 | 같은 모델. Fable은 대중용, Mythos는 검증 기관 전용 |
| 기본 권장 | [[entities/claude-opus\|Claude Opus]] 5.6 | 대부분의 코딩·지식 업무 출발점 (2026-11에는 5.5) |
| 중간 | [[entities/claude-sonnet\|Claude Sonnet]] 5.6 | 일상 반복 작업, 무료 플랜 기본 |
| 경량 | Haiku 5.5 | 대량·저가 작업용 |

(→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]·[[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]])

Opus 5.5·Sonnet 5.5는 기존 분류기 그대로 계속 제공된다. 5.6에서 막힌 질문을 받아 주는 대체 응답 모델 역할도 한다 (→ [[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]]).

Anthropic은 자사 핵심 코드베이스에 병합되는 변경의 90% 이상을 Claude가 쓴다고 밝혔다. 외부에서 검증된 수치는 아니다 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]).

## 이 위키에서의 등장
- [[entities/claude-code|Claude Code]]의 제작사다 (→ [[sources/youtube-dYXHJKnIT_I|#2 Claudebot 실전 워크플로우]]).
- [[entities/boris-cherny|보리스 체르니]](Claude Code 창시자)가 소속된 회사다 (→ [[sources/youtube-hXlB1QstQ-Y|#17 800시간 9가지 팁]]).
- Anthropic의 공식 하네스 문서가 학습 자료로 반복 참조된다. "공식 하네스 문서를 100번 읽어라"는 말까지 나온다 (→ [[sources/youtube-DrekqeDlO1w|#14 하네스 문서 100번]]).
- 2026-11-09 Fable 5.2·Mythos 5.2를 공개하며 독립 지능 지수 1위에 올랐다 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]·[[sources/aitimes-217196|#58 AI타임스 Fable 5.2]]). 경쟁 모델과의 비교는 [[analysis/fable-5-2-vs-frontier-models|Fable 5.2와 경쟁 모델 비교]]에 있다.
- 검색 쪽 실험도 공개했다. 문서 조각마다 원래 문서의 맥락을 붙이는 기법이 contextual retrieval이다. 여기에 키워드 검색(BM25)과 리랭킹을 더해 상위 20개 검색 실패율을 5.7%에서 1.9%로 줄였다고 밝혔다 (→ [[sources/youtube-iI1k9-VzQMY|#67 임베딩과 RAG]]). [[concepts/rag|RAG]] 참조.
- 2026-12-21 Opus 5.6·Sonnet 5.6을 같은 가격에 내면서 **가장 강한 안전장치**를 걸었다. 생물학·암호·고급 수학·LLM 사전학습 연구는 이전 모델로 넘긴다. "처음엔 너무 엄격하게 시작해 오차단을 줄여 가겠다"고 밝혔다 (→ [[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]]). 출시 당일부터 무해한 요청이 막혔다는 불만이 가장 많이 나왔다 (→ [[sources/projetcelsius-opus-5-6-reviews|#76 Opus 5.6 첫 사용자 반응]]). 경쟁 모델 비교는 [[analysis/gpt-6-3-astra-vs-claude-5-6|GPT-6.3 Astra와 Claude 5.6 비교]].
- 멀티에이전트에는 점점 신중해졌다. 2025-06에는 리서치용 멀티에이전트 시스템의 성과를 공개했다. 그러나 2026-01에는 "대부분은 에이전트 하나로 충분"하다는 지침을 냈다. 2026-10에는 서브에이전트를 메인 루프로 되접는 사례도 소개했다 (→ [[sources/youtube-O_hDTzkByG0|#60 멀티에이전트 쓸모]]). [[concepts/subagents-agent-teams|서브에이전트 & 에이전트 팀]] 참조.

## 함께 읽기

- [[entities/claude-code|Claude Code]] — 이 회사의 코딩 에이전트
- [[entities/claude-fable|Claude Fable]] — 이 회사의 최상위 모델
- [[entities/boris-cherny|보리스 체르니]] — Claude Code 창시자
- [[concepts/harness-engineering|하네스 엔지니어링]] — 이 회사 실험이 근거로 자주 쓰이는 개념
