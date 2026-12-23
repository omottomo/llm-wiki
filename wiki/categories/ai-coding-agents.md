---
title: AI 코딩 에이전트 — 카테고리
type: overview
created: 2026-09-22
updated: 2026-12-23
sources: []
tags: [카테고리, 하네스엔지니어링, 에이전틱코딩, AI코딩]
---

# AI 코딩 에이전트

> AI에게 코드를 맡기는 방식이 프롬프트에서 하네스로, 다시 루프와 그래프로 옮겨 간 흐름을 모아 둔 카테고리다. 이 위키가 가장 먼저 쌓기 시작한 주제이고 지금도 가장 두껍다.

## 처음이라면 이 순서로
1. [[concepts/agentic-coding|에이전틱 코딩]] — 에이전틱 코딩이 무엇인지부터
2. [[concepts/harness-engineering|하네스 엔지니어링]] — 환경을 설계해 강제한다는 핵심 사상
3. [[analysis/ai-coding-evolution|AI 코딩 패러다임의 진화]] — 네 단계 진화를 한 장 비교표로

## 개념
- [[concepts/agentic-coding|에이전틱 코딩]] — 바이브 코딩과의 대비, 천장 vs 바닥
- [[concepts/harness-engineering|하네스 엔지니어링]] — 환경 설계 = 강제
- [[concepts/prompt-engineering|프롬프트 엔지니어링]] — 진화 1단계("뭘 물어볼까")
- [[concepts/context-engineering|컨텍스트 엔지니어링]] — 진화 2단계("뭘 보여줄까")
- [[concepts/loop-engineering|루프 엔지니어링]] — 진화 4단계(반복 자동화), 최신 트렌드
- [[concepts/graph-engineering|그래프 엔지니어링]] — 진화 5단계. 노드·엣지·스테이트·컨디션 설계, **모순③**(상위 호환 vs 반작용)
- [[concepts/dynamic-workflow|다이나믹 워크플로우]] — Deep Research/Ultra Code/Goal
- [[concepts/multi-model-workflow|멀티 모델 워크플로우]] — Codex 병행 교차검증, Opus+Sonnet 비용
- [[concepts/agent-contract|에이전트 계약]] — 범위·권한·금지·사람 호출 조건의 사전 명세
- [[concepts/claude-md|CLAUDE.md]] — 컨텍스트 파일. **핵심 모순(삭제 vs 3배)** 보존
- [[concepts/skills|스킬]] — 필요 시 로드되는 전문 지식 패키지
- [[concepts/subagents-agent-teams|서브에이전트 & 에이전트 팀]] — 병렬 오케스트레이션
- [[concepts/hooks|훅]] — 자동 검증·강제 메커니즘
- [[concepts/mcp|MCP]] — Model Context Protocol. 외부 도구 연결, 토큰 비용 주의
- [[concepts/verification-automation|검증 자동화]] — 생성/검증 분리, 적대적 리뷰
- [[concepts/context-decay|컨텍스트 부패]] — 길어지면 잊고 조기 종료하는 현상
- [[concepts/on-device-ai|온디바이스 AI]] — Gemma 4로 API 비용 0
- [[concepts/developer-role-change|개발자 역할의 변화]] — 선수→감독, 일자리 논쟁
- [[concepts/llm-basics|LLM 기초]] — 트랜스포머·어텐션·RLHF
- [[concepts/ai-model-benchmarks|AI 모델 벤치마크 읽는 법]] — 측정 주체·추론 강도·대체 응답·과제당 비용 네 가지 확인법
- [[concepts/computer-use|컴퓨터 유즈]] — AI가 화면을 보고 클릭·입력으로 앱을 조작하는 기능. OSWorld 점수와 Astra·Fable 1회 실측이 엇갈리는 지점까지
- [[concepts/design-document|설계 문서]] — 코드 전에 바꾸기 비싼 결정을 적는 문서. 언제 쓰나, 무엇을 적나, AI 시대의 프로토타입 대 문서 논쟁
- [[concepts/ai-transformation|AX]] — 조직이 AI를 받아들이는 과정: 동경하게 만들기, 내부 전문가(에이블러) 육성, 스킬로 만든 가드레일

## 엔티티
- [[entities/claude-code|Claude Code]] — Anthropic의 에이전틱 코딩 CLI
- [[entities/codex|Codex]] — OpenAI 코딩 에이전트, Claude와 교차검증 짝
- [[entities/cursor|Cursor]] — AI 코딩 에디터/에이전트
- [[entities/hermes|헤르메스]] — 팻 하네스(살찐 하네스)의 대표 사례
- [[entities/langgraph|LangGraph]] — 2024년 스테이트 머신형 워크플로우 프레임워크, 그래프 논쟁의 선례
- [[entities/skills-sh|skills.sh]] — AI 에이전트용 스킬 패키지 매니저
- [[entities/google-gemma|구글 Gemma]] — 구글 온디바이스 모델(Gemma 4)
- [[entities/anthropic|Anthropic]] — Claude/Claude Code 개발사
- [[entities/openai|OpenAI]] — Codex/GPT 개발사
- [[entities/claude-fable|Claude Fable]] — Anthropic 최상위 모델. 5.2에서 무엇이 좋아졌나
- [[entities/claude-mythos|Claude Mythos]] — Fable과 같은 모델의 검증 기관 전용판
- [[entities/claude-opus|Claude Opus]] — Anthropic이 기본값으로 권하는 모델, 단가는 Fable의 절반. 5.6에서 무엇이 좋아지고 무엇이 막히나
- [[entities/claude-sonnet|Claude Sonnet]] — Opus 절반 단가의 중간 모델. 5.6은 무료 플랜 기본이자 "일상 주력으로 쓸 만한 첫 Sonnet"
- [[entities/gpt-astra|GPT Astra]] — OpenAI 최상위 등급 모델. Astra·Sol·Terra·Luna 이름 체계와 6.3의 오디오·영상·지속 모드
- [[entities/google-gemini|Google Gemini]] — Gemini 4 Carbon, Fable 5.2의 직접 경쟁자. 2026-12 표의 Gemini 4 Neon·Helium도
- [[entities/artificial-analysis|Artificial Analysis]] — 모델을 같은 조건에서 재는 독립 벤치마크 기관
- [[entities/vercel|Vercel]] — skills.sh 출시 주체
- [[entities/andrej-karpathy|안드레이 카파시]] — Karpathy 가이드라인/65줄 CLAUDE.md 저자(자막상 "André Capaci" 오인식)
- [[entities/boris-cherny|보리스 체르니]] — Claude Code 창시자, "거의 바닐라 세팅" 발언
- [[entities/mitchell-hashimoto|미첼 하시모토]] — HashiCorp 공동창립자, 하네스 용어 제시자(추정)
- [[entities/peter-steinberger|피터 슈타인버거]] — "프롬프팅 그만하라" 발언자(자막 기준)
- [[entities/noam-brown|노암 브라운]] — 하네스 용어의 최초 사용자(부정적 뉘앙스), **모순②**의 한 축
- [[entities/andrew-ng|앤드류 응]] — 에이전틱 워크플로우(계획·도구·자기점검) 제시

## 분석
- [[analysis/ai-coding-evolution|AI 코딩 패러다임의 진화]] — 프롬프트→컨텍스트→하네스→루프 4단계 진화 비교표
- [[analysis/claude-md-decision-guide|CLAUDE.md 결정 가이드]] — 모순①(삭제 vs 3배)의 실천 가이드화
- [[analysis/workflow-selection-guide|워크플로우 선택 가이드]] — 채팅/스킬/서브에이전트/배치/다이나믹/Goal 비교
- [[analysis/fable-5-2-vs-frontier-models|Fable 5.2와 경쟁 모델 비교]] — 전작·Opus 5.5·GPT-6 Astra·Gemini 4 Carbon 대비 점수와 과제당 비용(2026-11)
- [[analysis/gpt-6-3-astra-vs-claude-5-6|GPT-6.3 Astra와 Claude 5.6 비교]] — 양사 발표표의 점수 어긋남, 전작 대비 변화, 출시 직후 사용기(2026-12)

## 출처
- [[sources/youtube-HnvitMTkXro|#1 LLM 설명]] — 트랜스포머·어텐션·RLHF 기초(요약 버전)
- [[sources/youtube-dYXHJKnIT_I|#2 Claudebot 실전 워크플로우]] — E2E 테스트·폴링·보안
- [[sources/youtube-Gb2VMWrUmZ0|#3 Claude Code Teams]] — 독립 인스턴스 병렬 협업
- [[sources/youtube-jae2bVCCokc|#4 skills.sh]] — AI 스킬 패키지 매니저
- [[sources/youtube-BssPGKsP60s|#5 조용히 설계한다]] — 하네스 엔지니어링 개론
- [[sources/youtube-c7_ANA1NiS0|#6 CLAUDE.md를 지워라]] — 컨텍스트 파일 무용론(모순①)
- [[sources/youtube-DCsv0rKKrN4|#7 메타 엔지니어 실전편]] — 컨텍스트 관리·워크플로우 총정리
- [[sources/youtube-cZ8_Dkk_Ce0|#8 CLAUDE.md 품질 3배]] — 메모리 파일 제대로 쓰는 법(모순①)
- [[sources/youtube-JzB_GI7SS6g|#9 에이전트 10가지 팁]] — 주니어 개발자 관점
- [[sources/youtube-FBv8hK_DtJ8|#10 대규모 컨텍스트 분리]] — .claude/rules 조건부 분할
- [[sources/youtube-6gvnDSAcZww|#11 프롬프트는 끝났다]] — 하네스의 시대
- [[sources/youtube-rEamRUk7-pg|#12 Gemma 4 온디바이스]] — 온디바이스 AI로 API 비용 제로
- [[sources/youtube-6cr4PeilKJk|#13 하네스의 비밀]] — 9달러 vs 200달러
- [[sources/youtube-DrekqeDlO1w|#14 하네스 문서 100번]] — 하네스 공식 문서 해설(마구 비유)
- [[sources/youtube-uk4a5oER0SQ|#15 개발을 떠나는 이유]] — 개발자 역할 변화
- [[sources/youtube-oIAUbqpQ0lY|#16 2026 최악의 코더]] — AI 과신 경고
- [[sources/youtube-hXlB1QstQ-Y|#17 800시간 9가지 팁]] — 신선한 컨텍스트 강조
- [[sources/youtube-jKjbXXBahiY|#18 주식 에이전트 팀]] — 말 한마디로 만드는 멀티 에이전트
- [[sources/youtube-gol5jv4wcfs|#19 65줄 CLAUDE.md]] — GitHub 10만 스타 카파시 원칙
- [[sources/youtube-f0hcByvsyjU|#20 코덱스 멀티 모델]] — Claude Code만 쓰면 망한다(feat. Codex)
- [[sources/youtube-6MYZ7fMhKPY|#21 바이브에서 에이전틱으로]] — 하네스 엔지니어링 전환 서사
- [[sources/youtube-UClLUoGaCxU|#22 필수 스킬 6가지]] — 800시간 사용자의 추천 스킬
- [[sources/youtube-9fx2_1aTzq8|#23 다이나믹 기능 비교]] — 다이나믹 워크플로우 완벽 가이드
- [[sources/youtube-fInMcawbKng|#24 하네스 다이어트]] — 낡은 하네스의 군살 빼기
- [[sources/youtube-z-3BRkxQ5GM|#25 루프 엔지니어링]] — 최신 트렌드
- [[sources/youtube-lokHQ8_b5Rk|#30 하네스·루프·그래프 순서대로]] — 2026-08-09 흡수, sudoremove 대담. 2023 Auto-GPT부터 그래프 엔지니어링까지의 계보와 용어 기원 반전(모순②)
- [[sources/youtube-SBLDc4R1d_E|#31 그래프 엔지니어링 실전]] — 2026-08-09 흡수, 코드팩토리. 노드·엣지·스테이트·컨디션과 패턴 4종, 상위 호환론(모순③)
- [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]] — 2026-12-01 흡수, Anthropic. Fable·Mythos 5.2 벤치마크·가격·안전
- [[sources/aitimes-217196|#58 AI타임스 Fable 5.2]] — 2026-12-01 흡수, 독립 지수 1위 탈환과 과제당 비용
- [[sources/artificialanalysis-fable-5-2-vs-gemini-4-carbon|#59 AA Fable 대 Gemini 비교]] — 2026-12-01 흡수, 추론 강도별 점수·비용·속도 독립 측정
- [[sources/youtube-O_hDTzkByG0|#60 멀티에이전트 쓸모]] — 2026-12-07 흡수, 허드의 AI딸깍. 멀티에이전트를 쓸지 말지를 의존성으로 가르는 세 가지 점검. Anthropic·Cognition·Google/MIT 근거
- [[sources/youtube-rCl_DAxP2cI|#63 Astra vs Fable 컴퓨터 유즈]] — 2026-12-07 흡수, 코드팩토리. GPT-6 Astra와 Claude Fable의 컴퓨터 유즈 1회 실측(Krita·Numbers·Keynote)
- [[sources/youtube-7W0ec_bzDy0|#64 설계 문서 논쟁]] — 2026-12-07 흡수, 코딩하는기술사. Michael Lynch의 설계 문서 글과 Hacker News 논쟁 소개
- [[sources/youtube-q60uZq14aoo|#69 AI 도입 조직의 문제]] — 2026-12-07 흡수, 하조은. 강남언니 CCO가 말하는 사내 AX 확산과 부작용(권한 요청 폭주), 보안·Productify 스킬
- [[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]] — 2026-12-23 흡수, Anthropic. 벤치마크·가격·분야별 대체 응답 안전장치·정렬 수치
- [[sources/openai-community-gpt-6-3-astra|#73 GPT-6.3 Astra 공식 발표]] — 2026-12-23 흡수, OpenAI 커뮤니티 공지. 벤치마크·오디오·영상·지속 모드·가격과 첫 댓글
- [[sources/somethingbig-gpt-6-3-review|#74 맷 슈머 GPT-6.3 리뷰]] — 2026-12-23 흡수, 맷 슈머. 3,000억 토큰 사용기, Opus 지휘·6.3 실행 구성
- [[sources/mindstudio-claude-opus-5-6-review|#75 MindStudio Opus 5.6 실사용]] — 2026-12-23 흡수, MindStudio. 게임·3D 제작과 느림·허락 요청·환각 불만
- [[sources/projetcelsius-opus-5-6-reviews|#76 Opus 5.6 첫 사용자 반응]] — 2026-12-23 흡수, Projet Celsius. 출시 첫날 후기 정리, 오차단·취향·비용 논쟁(Reddit 미확인)
- [[sources/toloka-gpt-models-2026|#77 Toloka GPT 라인업]] — 2026-12-23 흡수, Toloka. GPT 이름 체계·Astra 계보·가격과 Toloka Arena 도구 사용 점수

## 함께 보기
- [[categories/ai-foundations|AI 원리와 모델]] — LLM 작동 원리, RAG, 오픈 모델 등 이 주제의 바탕
- [[categories/jev|Jev]] — 에이전트 앞단에 붙이는 판단 전용 모델
- [[categories/git|Git]] — 에이전트가 커밋을 쌓는 바탕
