---
title: "Claude Opus 5.6 실사용 리뷰 — MindStudio 블로그"
label: "#75 MindStudio Opus 5.6 실사용"
type: source
credibility: medium
volatility: cold
created: 2026-12-23
updated: 2026-12-23
sources: []
tags: [클로드, 오퍼스, AI모델, 실사용후기]
---

## 한 줄 요약
두 명의 테스터가 [[entities/claude-opus|Claude Opus]] 5.6으로 코딩·3D·게임을 만들어 본 결과를 MindStudio가 정리한 글로, "써 본 모델 중 가장 유능하면서 가장 답답한 모델"이라는 엇갈린 평을 전한다.

## 핵심 내용
- 짧은 프롬프트 몇 번으로 **완성형 게임**이 나왔다. 3D 멀티플레이 농구 게임, 셀 셰이딩 3대3 전략 게임이 브라우저에서 60fps로 돌았다.
- **허락을 지나치게 구한다.** "그냥 해"라고 해도 다시 확인을 받는다. 한 프로젝트에서 GitHub 승인을 "수십 번" 물었다고 한다.
- **환각 뒤 정정 반복.** 확신 있게 말한 뒤 한두 프롬프트 뒤에 스스로 뒤집는 일이 잦았다.
- **범위 이탈.** 작업 중 관련 없는 버그를 자꾸 꺼내, 받아 주다 보면 원래 목표를 잃었다.
- **느리다.** 중간·낮은 강도에서도 간단한 요청이 10~15분 걸렸다. 최고 강도(max)는 한도만 태우고 결과를 못 냈다는 평이다.
- 평소 GPT-6.3 Astra와 Gemini 4 Neon을 주력으로 쓰는 테스터들은 **일상 주력은 Astra**가 낫다고 봤다. 소통이 더 깔끔하다는 이유다. 복잡한 3D·게임은 Opus 5.6이 더 강하다고 봤다.

## 주요 주장 / 데이터
- Anthropic 발표 수치 인용(5.5 → 5.6): FrontierCode 47.3 → 57.6, 지능 지수 55 → 65, BenchCAD 65 → 91.
- Claude Code로 "나를 감탄시킬 웹사이트"를 시키자 Sonnet 5.6은 약 7분, Opus 5.6은 약 9.5분 걸렸다. Blender 롤러코스터 3D 장면은 약 45분 걸렸다.
- 게임 클론 하나는 메타 진행 요소가 빠졌다가, 더 높은 강도로 다시 돌리자 추가됐다. 시간은 8.5분에서 25분으로 늘었다.
- 사람 얼굴 SVG 그리기 비교에서는 Sonnet 5.6이 Opus 5.6보다 훨씬 높게 나왔다. 테스터 눈과 자동 채점이 자주 엇갈렸다고 한다.
- "오후 5시까지 끝내라"처럼 마감을 주면 무제한으로 둘 때보다 잘 됐다. 밤샘 작업 중 노트북 전원이 빠진 것을 먼저 알려 준 일도 있었다.
- 가격은 Opus 4달러·20달러, Sonnet 2달러·10달러, 100만 토큰 컨텍스트다. 고속 모드는 가격 두 배에 약 2.5배 빠르다(2026-12 기준).

> 두 테스터의 이름이 본문에 없다. 글 사이에 회사 제품 광고 블록이 섞여 있다. 일화 부분은 검증되지 않은 사용 후기로 읽어야 한다.

## 기존 위키와의 연결
- 강화: [[sources/projetcelsius-opus-5-6-reviews|#76 Opus 5.6 첫 사용자 반응]] — 느림·요청하지 않은 작업이라는 불만이 겹친다
- 강화: [[concepts/context-decay|컨텍스트 부패]] — 곁가지 버그에 끌려 원래 목표를 잃는 범위 이탈 사례
- 모순: Opus 5.5의 지수·FrontierCode 값이 다른 자료와 어긋난다. 지능 지수 55는 [[sources/openai-community-gpt-6-3-astra|#73 GPT-6.3 Astra 공식 발표]]의 59.1과 다르다. FrontierCode 47.3은 [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]의 45.5%와 다르다. 지수·벤치마크 버전 차이로 추정
- 모순: 3D 평가가 갈린다. 이 글은 Opus 5.6을 복잡한 3D의 강자로, [[sources/projetcelsius-opus-5-6-reviews|#76 Opus 5.6 첫 사용자 반응]]의 비교 사이트 운영자는 GPT-6.3 Astra·Fable 5.2·Gemini Helium 뒤로 놓는다
- 신규: 없음

## 출처 정보
- raw: raw/mindstudio-claude-opus-5-6-review.md
- URL: https://www.mindstudio.ai/blog/claude-opus-5-6-hands-on-review
- 작성: MindStudio 블로그 (개인 저자 표기 없음, 테스터 2명 실명 미기재)
- 게시일: 수집본에 표기 없음 (2026-12-21 출시 이후)
- 수집일: 2026-12-23
