---
title: 멀티 모델 워크플로우 (Codex 협업)
type: concept
created: 2026-06-23
updated: 2026-12-23
sources: [youtube-f0hcByvsyjU, youtube-hXlB1QstQ-Y, youtube-6MYZ7fMhKPY, anthropic-fable-mythos-5-2, aitimes-217196, youtube-O_hDTzkByG0, somethingbig-gpt-6-3-review]
tags: [멀티모델, 코덱스, 모델조합, 비용절감, 적대적리뷰]
---

# 멀티 모델 워크플로우 (Codex 협업)

## 한눈에 요약

- 한 회사의 AI만 쓰지 않고 **서로 다른 회사의 모델을 함께 띄워 서로의 실수를 잡게 하는** 작업 방식이다.
- 근거는 단순하다. 같은 모델은 늘 비슷한 곳에서 틀린다. 계보가 다른 모델이 보면 스스로는 못 보던 문제가 드러난다.
- 가장 효과가 큰 지점은 **코드가 아니라 플랜 단계 검토**다. 짜기 전에 잡으면 수정 비용이 거의 없다.
- 도구가 늘어나는 만큼 비용과 품이 든다. 자기 글의 오탈자는 남이 봐야 잡히는 것과 같은 이유로 중요한 코드에서는 값을 한다.

## 어떤 방식인가

**멀티 모델 워크플로우**는 [[entities/claude-code|Claude Code]] 단독이 아니라 [[entities/codex|Codex(OpenAI)]] 등 다른 회사의 모델을 함께 띄워 서로의 실수를 잡아내는 작업 방식이다. 확산 배경은 두 가지다. Claude Code의 불확실성·가이드 미준수 문제, 그리고 2026년 2~3월의 일시적 성능 저하다. 엔트로픽이 사후 보고서로 출력 누락·메모리 초기화 등 버그 3건을 인정했다. "한 모델만 믿는 건 위험하다"는 감각이 퍼졌다 (→ [[sources/youtube-f0hcByvsyjU|#20 코덱스 멀티 모델]]).

## 왜 다른 모델을 병행하나

핵심 논리는 **"서로 다른 회사가 만든 모델은 서로 다른 곳에서 실수한다"**는 것이다. 같은 강사에게 배운 학생은 비슷한 문제를 틀린다. 다른 강사에게 배운 학생을 데려오면 서로 놓친 부분을 잡아 준다는 비유로 설명된다 (→ [[sources/youtube-f0hcByvsyjU|#20 코덱스 멀티 모델]]).

Claude는 자기가 짠 코드를 자기 시각으로 검토한다. Codex는 처음 보는 코드를 다른 시각으로 보기 때문에 보이지 않던 문제를 찾는다. 쉽게 말하면 자기 글은 오탈자를 못 잡고 남이 봐줘야 잡히는 것과 같다 (→ [[sources/youtube-f0hcByvsyjU|#20 코덱스 멀티 모델]]). [[concepts/verification-automation|검증 자동화]]의 "생성·검증 분리" 원리와 같은 맥락이다.

## Codex 플러그인과 주요 기능

2026년 3월 말 OpenAI가 공식 플러그인 **코덱스 플러그인 CC**를 공개했다. Claude Code 안에서 슬래시 커맨드 하나로, 같은 프로젝트·같은 컨텍스트에서 Codex를 부를 수 있다 (→ [[sources/youtube-f0hcByvsyjU|#20 코덱스 멀티 모델]]). 설치 후 6개의 슬래시 커맨드가 생기며(커맨드 수·사양은 2026-03 기준), 가장 많이 쓰는 두 가지는 다음과 같다 (→ [[sources/youtube-f0hcByvsyjU|#20 코덱스 멀티 모델]]):

- **코덱스 리뷰(Codex Review)**: 결과물을 Codex에게 한 번 더 검토시키는 것. Claude로 만든 MCP 브릿지 코드를 리뷰시킨 사례가 있다. 종료 코드 처리 구멍, ANSI 이스케이프 문자 필터 누락(인젝션 위험), 경로 이중 적용 버그 3건이 추가로 잡혔다.
- **코덱스 레스큐(Codex Rescue)**: 막힌 자리에서 슬래시 커맨드로 Codex가 백그라운드에서 따로 파보게 하는 기능. 사이드바 리팩터링 사례에서는 6분 35초 만에 엣지케이스 버그 4건을 찾았다. 미설정 시 제출 버튼 무음 실패, 검증 건너뛰기, 뒤로 가기로 끊으면 복구 불가, 동시 요청 상태 덮어쓰기다.

> **주의:** 코덱스 레스큐에는 같은 파일만 반복해 읽고 결과를 내지 않는 무한 루프 버그가 있다. 5분 넘게 응답이 없으면 코덱스 캔슬로 끊고 다시 시도하라고 안내한다. 아직 완성 단계가 아니다(2026-03 기준) (→ [[sources/youtube-f0hcByvsyjU|#20 코덱스 멀티 모델]]).

## Opus + Sonnet 모델 조합과 비용 절감

Claude Code에는 `오퍼스 플랜(Opus Plan)` 모드가 있어 **플래닝은 Opus가, 실제 코드 구현은 Sonnet이** 자동으로 역할을 나눠 맡는다 (→ [[sources/youtube-f0hcByvsyjU|#20 코덱스 멀티 모델]]). 근거는 비용 구조다:

- Opus는 똑똑하지만 비싸고, Sonnet은 적당히 똑똑하면서 훨씬 싸다 (→ [[sources/youtube-f0hcByvsyjU|#20 코덱스 멀티 모델]]).
- 진짜 머리를 써야 하는 **설계 단계**는 전체 토큰의 약 **10~20%**에 불과하다. 나머지 **80%**는 함수 작성·테스트·임포트 정리 같은 타이핑이라 Sonnet으로 충분하다 (→ [[sources/youtube-f0hcByvsyjU|#20 코덱스 멀티 모델]]).
- 비용 비교 — 전부 Opus로 돌리면 자막상 토큰당 약 1.5달러다. 플랜만 Opus, 구현은 Sonnet으로 가면 약 0.48달러로 **거의 1/3 토막**이 난다. 수치는 2026-03 자막상 표기이며 모델 단가는 수시로 바뀐다 (→ [[sources/youtube-f0hcByvsyjU|#20 코덱스 멀티 모델]]). "설계도만 베테랑에게 맡기고 시공은 일반 작업장에 맡기는 것"에 비유된다.

### 모델 사다리 — Anthropic의 공식 라우팅 (2026-11)

같은 분업 논리를 Anthropic이 공식 권고로 냈다. 대부분의 코딩·지식 업무는 [[entities/claude-opus|Claude Opus]] 5.5로 시작한다. 어려우면 [[entities/claude-fable|Claude Fable]] 5.2로 올리고, 가벼우면 Sonnet 5.5·Haiku 5.5로 내린다 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]). Opus 5.5의 토큰 단가는 Fable 5.2의 절반이다(2026-11 기준) (→ [[sources/aitimes-217196|#58 AI타임스 Fable 5.2]]).

Fable 5.2는 조언자(Advisor)나 지휘자(Orchestrator)로 붙일 수도 있다 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]). 위의 Opus 플랜·Sonnet 구현 구도를 한 단계 위로 올린 셈이다. 사전 테스터 Datadog도 여러 모델에 작업을 나눠 맡기는 Fable 5.2의 능력을 높이 샀다 (→ [[sources/aitimes-217196|#58 AI타임스 Fable 5.2]]).

> 다만 "비싼 모델 = 비싼 작업"은 아니다. FrontierCode 2.0에서 Fable 5.2 High는 Opus 5.5 Max와 같은 점수를 과제당 절반 비용에 냈다 (→ [[sources/aitimes-217196|#58 AI타임스 Fable 5.2]]). 단가보다 과제당 비용을 보라는 점은 [[concepts/ai-model-benchmarks|AI 모델 벤치마크 읽는 법]]에 정리했다.

## Codex 적대적 리뷰(Adversarial Review)

가장 강조된 패턴은 **플랜 단계에서의 Codex 적대적 리뷰**다 (→ [[sources/youtube-f0hcByvsyjU|#20 코덱스 멀티 모델]]):

1. Opus에게 플랜을 시켜 마크다운 파일 하나로 정리한다(단일 기준점).
2. 바로 구현으로 넘어가지 않고, Codex에게 **그 플랜을 비판적으로** 검토시킨다 — 문법이 아니라 설계 자체를 의심(구조가 맞나, 캐싱 로직, 동시성, 데이터 유실 위험 등).
3. 지적 사항을 플랜에 반영한 뒤 구현하고, 끝나면 코덱스 리뷰로 한 번 더 돌린다.

한 사례에서 3라운드를 돌리자 인증 모델 누락, 셸 스크립트 처리 버그 등 14개 문제가 **플랜 단계에서** 잡혔다. 코드 짜기 전에 잡으면 수정 비용이 거의 없으므로 이 순서가 중요하다 (→ [[sources/youtube-f0hcByvsyjU|#20 코덱스 멀티 모델]]). [[concepts/harness-engineering|하네스 엔지니어링]] 영상에서도 "Claude Code와 Codex를 같이 쓰면 검증 작업의 성능이 크게 올라간다"고 보강된다 (→ [[sources/youtube-6MYZ7fMhKPY|#21 바이브에서 에이전틱으로]]).

### 역할 배치 일화 — Codex는 구현보다 검수 쪽

어느 모델에 어떤 칸을 맡기느냐도 결과를 가른다. 한 유튜버는 남는 Codex 사용량을 쓰려고 Claude를 지휘(오케스트레이터), Codex를 구현 담당으로 나눴다. Codex가 검색 기능을 구현했다고 보고하자 Claude는 검증 없이 넘어갔고, 직접 테스트하니 기능이 동작하지 않았다. 작업도 더 느렸다 (→ [[sources/youtube-O_hDTzkByG0|#60 멀티에이전트 쓸모]]).

그 뒤로 그는 Claude가 직접 구현하고 Codex에는 검수를 맡긴다. 위의 "Claude가 만들고 Codex가 리뷰한다" 배치와 같은 결론이다. 다만 한 사람의 단일 사례(화자 일화)라 일반화는 이르다. 지휘와 구현을 나누는 것 자체의 위험은 [[concepts/subagents-agent-teams|서브에이전트 & 에이전트 팀]]의 의존성 기준에서 다룬다.

### 반대 사례 — Opus 지휘, GPT-6.3 실행 (2026-12)

같은 "Claude 지휘·OpenAI 모델 실행" 배치가 다른 사람에게는 최선이었다. 맷 슈머는 Opus 에이전트가 [[entities/gpt-astra|GPT Astra]] 6.3 에이전트들에게 작업 지시서를 쓰게 했다. 결과가 오면 Opus가 원래 요청을 다시 읽고, 만든 것을 직접 써 보고, 재작업을 돌려보냈다 (→ [[sources/somethingbig-gpt-6-3-review|#74 맷 슈머 GPT-6.3 리뷰]]).

그가 꼽은 이유는 역할 분담이다. 6.3은 개별 과제에 더 똑똑하지만 목표에서 자주 벗어난다. Opus는 전체를 괤도에 붙잡아 둬다. 6.3 단독 지속 모드도 꽤 통했지만 Opus→6.3 구성이 "훨씬 낫다"고 한다 (→ [[sources/somethingbig-gpt-6-3-review|#74 맷 슈머 GPT-6.3 리뷰]]).

> **모순 플래그.** 위 일화에서는 Claude 지휘 구성이 검증을 빠뜨렸고, 이 사례에서는 지휘자가 결과물을 직접 써 보며 검증했다. 갈린 지점은 모델 조합보다 **지휘자에게 검증을 시켰는가**로 보인다. 다만 둘 다 한 사람의 사례이고 모델 세대도 다르다. 두 입장을 모두 남긴다.

## 긴장③: Codex 병행 vs 보리스의 "바닐라 세팅"

이 주제에는 위키에 기록된 핵심 긴장 중 하나가 걸려 있다.

- **Codex 병행을 권장**하는 입장 — "Claude Code 단독으로 쓰면 망한다(doomed)"고 본다. Codex를 보조로 함께 띄우거나, 결과물을 Codex로 검토시키는 쪽으로 옮겨가야 한다는 것이다 (→ [[sources/youtube-f0hcByvsyjU|#20 코덱스 멀티 모델]]).
- **바닐라 세팅을 강조**하는 입장: [[entities/boris-cherny|보리스 체르니(Boris Cherny)]]는 X에서 "내 세팅은 놀랍게도 바닐라"라고 밝혔다. 자기가 만든 툴인데도 거의 커스텀하지 않고 있는 그대로 쓰며, "그 위에 뭘 더 쌓기 전에 기본을 먼저 파악하는 게 맞다"는 것이다 (→ [[sources/youtube-hXlB1QstQ-Y|#17 800시간 9가지 팁]]).

두 입장은 정면 대립처럼 보이지만 스코프가 다르다. 보리스의 "바닐라"는 **불필요한 스킬·하네스를 처음부터 잔뜩 깔지 말라**는 맥락이다. Codex 병행은 **단일 모델의 사각지대를 보완**하려는 검증 장치 추가다. 둘 다 "필요에 따라 자라나는 세팅이 가장 좋다"는 원칙과는 충돌하지 않는다. (자세한 화해 관점은 [[entities/boris-cherny|보리스 체르니]] 및 [[concepts/harness-engineering|하네스 엔지니어링]] 참고)

## 함께 읽기
- [[concepts/verification-automation|검증 자동화]] — 생성·검증 분리와 적대적 리뷰의 상위 개념
- [[entities/codex|Codex]] — 협업 대상 모델
- [[analysis/gpt-6-3-astra-vs-claude-5-6|GPT-6.3 Astra와 Claude 5.6 비교]] — 2026-12 모델별 강점과 조합 제안
- [[entities/boris-cherny|보리스 체르니]] — "바닐라 세팅" 발언의 주인공
- [[concepts/harness-engineering|하네스 엔지니어링]] — 인간 개입 최소화라는 같은 목표
