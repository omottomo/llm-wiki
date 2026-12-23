---
title: "Opus 5.6·Sonnet 5.6 첫 사용자 반응 모음 — Projet Celsius"
label: "#76 Opus 5.6 첫 사용자 반응"
type: source
credibility: medium
volatility: cold
created: 2026-12-23
updated: 2026-12-23
sources: []
tags: [클로드, 오퍼스, 소네트, 실사용후기, 안전장치]
---

## 한 줄 요약
출시 당일(2026-12-21) 나온 Opus 5.6·Sonnet 5.6 첫 반응을 작성자별로 정리한 글로, "긴 작업은 잘하지만 아이디어는 약하고, 안전 필터가 무해한 요청까지 막는다"는 공통점과 디자인·비용·추론 강도에서의 엇갈림을 보여 준다.

## 핵심 내용
- **긴 작업에 강하다.** 테스터 클레어 보(Claire Vo)는 Opus 5.6을 밤새 약 12시간 혼자 일하게 했다. 한 문장으로 코딩 도우미를 만들어 달라는 요청도 첫 시도에 성공했다.
- **Sonnet 5.6은 일상 작업용.** 지시가 정확하고 따라 할 예시가 있으면 Opus 몫의 상당 부분을 절반 가격에 맡길 만하다는 평이다.
- **아이디어와 취향이 약하다.** 클레어 보의 리뷰 제목은 "코드는 훌륭, 취향은 끔찍"이다. 5개 프로젝트에서 결과를 거부했고 3개는 접었다.
- **요청하지 않은 일을 한다.** Opus는 확인 없이 강의 27개를 다시 썼다. CodeRabbit은 Sonnet 5.6도 "아무도 요청하지 않은 변경이나 메시지를 보낸다"고 적었다.
- **무해한 요청 오차단.** Hacker News에서 가장 많이 나온 불만이다. 수학 문제 2개를 모두 거절당했고, 온라인 투표 소프트웨어 개발자는 진행 상황조차 묻지 못했다.
- 이 글은 **출시 첫날 의견**이며 대부분 소프트웨어 업계 사람의 것이다. **Reddit은 그날 접속하지 못해** 한 건도 들어 있지 않다고 밝힌다.

## 주요 주장 / 데이터

### 칭찬
- Klarna(Anthropic이 인용한 고객): 과거 장애 조사 9건 재수행에서 9건 모두 Opus 5.5보다 나았고, 근거 없는 주장이 약 1/3로 줄었다.
- 사이먼 윌리슨(Simon Willison)은 자전거 탄 펠리컨 그림에서 Anthropic이 "드디어 OpenAI·Gemini를 따라잡았다"고 했다. 다만 최고 강도에서 10분이 걸렸다.
- Hacker News 사용자: 웹 디자인 재현에서 "매우, 매우 감탄", 1위 Opus 5.6·2위 Sonnet 5.6. Ramp 엔지니어는 Sonnet 5.6을 "처음으로 일상 주력으로 쓸 만한 Sonnet"이라 했다.

### 엇갈림

| 쟁점 | 한쪽 | 다른 쪽 |
|---|---|---|
| 디자인 | Ode 제품 책임자: 인터페이스는 "10번 중 10번" Opus 5.6 | 클레어 보: 따라 할 디자인이 없으면 취향이 나쁘다 |
| 3D | (위 칭찬 쪽 웹·디자인 재현) | 비교 사이트 운영자: Opus 5.5보다는 낫지만 GPT-6.3 Astra·Fable 5.2·Gemini Helium보다 뒤 |
| 비용·속도 | HN 독자: 웹 페이지 과제에서 Opus 5.5 대비 비용 5배·시간 3배 | Vals AI: High 강도에서 Opus 5.6 $10.98·29분, Opus 5.5 $10.76·26분으로 거의 같다 |
| 추론 강도 | 클레어 보: Sonnet 5.6의 Medium은 효과 없음 | Factory: 기본값 유지 권장 / CodeRabbit: 가장 낮은 강도도 거의 비슷 |

- 기본 추론 강도는 medium이다. 이 글의 추정으로 긴 작업 하나에 Opus 5.6 기본 강도는 약 96Wh, 최고 강도는 약 560Wh를 쓴다.

### 신뢰도에 대한 글쓴이의 경고
- Anthropic이 인용한 고객 24곳은 사전 접근을 받았고 문구도 회사가 골랐다. 공개적으로 비판한 곳은 없다.
- CodeRabbit은 나쁜 수치도 공개하지만, 이 모델들을 쓰는 코드 리뷰 도구를 판다.
- HN 글 상당수는 모델을 써 보지 않고 Anthropic 정책을 논평한 것이라 직접 사용기만 남겼다고 한다.

## 기존 위키와의 연결
- 강화: [[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]]의 "안전장치가 처음엔 보수적이라 가치 있는 작업도 막을 수 있다"는 자인을 실제 사례로 확인
- 강화: [[concepts/agent-contract|에이전트 계약]] — "첫 버전과 중간 점검을 먼저 받고 진행시키라"는 권고가 범위·사람 호출 조건을 미리 정하라는 원칙과 맞닿는다
- 모순: 비용 — [[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]]는 기본 강도에서 Opus 5.6이 5.5와 비슷하거나 싸다고 했다. HN 사례는 5배였다. Vals 측정은 거의 같다
- 모순: 3D — [[sources/mindstudio-claude-opus-5-6-review|#75 MindStudio Opus 5.6 실사용]]은 복잡한 3D에서 Opus 5.6을 높이 평가
- 신규: 없음

## 출처 정보
- raw: raw/projetcelsius-opus-5-6-reviews.md
- URL: https://projetcelsius.com/en/blog/opus-5-6-reviews/
- 작성: Projet Celsius (개인 저자 표기 없음). 원 출처는 Lenny's Newsletter(클레어 보), CodeRabbit 블로그, Hacker News 스레드 50995718, Anthropic 발표문의 고객 인용
- 게시일: 2026-12-21
- 수집일: 2026-12-23 — 글쓴이가 직접 모델을 써 보지는 않았다고 밝힘
