---
title: 컴퓨터 유즈 (Computer Use)
type: concept
created: 2026-12-07
updated: 2026-12-23
sources: [youtube-rCl_DAxP2cI, anthropic-fable-mythos-5-2, anthropic-claude-opus-sonnet-5-6, openai-community-gpt-6-3-astra, mindstudio-claude-opus-5-6-review]
aliases: [computer use, Computer Use, 컴퓨터 사용]
tags: [컴퓨터유즈, AI모델, 벤치마크, 에이전트]
---
# 컴퓨터 유즈 (Computer Use)

## 한눈에 요약

- 컴퓨터 유즈는 AI 모델이 화면을 스크린샷으로 보고 마우스 클릭과 키보드 입력으로 사람처럼 프로그램을 직접 조작하는 기능이다.
- API나 플러그인이 없는 앱도 다룰 수 있다는 점이 핵심이다. 대신 화면을 보고 좌표를 고르는 만큼 느리고 오클릭이 생긴다.
- 실력은 주로 OSWorld 같은 벤치마크로 잰다. 다만 벤치마크 버전과 측정 주체에 따라 순위가 바뀐다.
- 이 위키에 쌓인 실사용 비교는 한 사람이 과제마다 한 번씩 돌려 본 것이다. 결론보다 관찰로 읽어야 한다.

## 어떻게 동작하나

보통 AI 에이전트는 파일 읽기·명령 실행 같은 도구를 API로 부른다. 그런데 세상의 많은 프로그램은 그런 연결 통로가 없다. 그래서 사람이 쓰는 화면을 그대로 쓰게 하자는 발상이 나왔다.

흐름은 단순하다. 화면을 캡처해 어디에 무엇이 있는지 확인하고 그걸 바탕으로 클릭하거나 입력한다. 그리고 다시 화면을 본다 (→ [[sources/youtube-rCl_DAxP2cI|#63 Astra vs Fable 컴퓨터 유즈]]). 쉽게 말하면 **눈(스크린샷)과 손(클릭·타이핑)을 번갈아 쓰는 반복**이다.

그래서 과제 성격에 따라 난이도 차이가 크다. 버튼과 메뉴처럼 위치가 반듯한 인터페이스는 비교적 쉽다. 반면 그림 그리기는 붓 굵기·움직임·XY 좌표를 매번 판단해야 해서 훨씬 섬세한 조작이 필요하다 (→ [[sources/youtube-rCl_DAxP2cI|#63 Astra vs Fable 컴퓨터 유즈]]).

> 한 실사용자는 웹 앱 Canva를 쓰려다 네이티브 앱으로 바꿨다. "Chrome 안의 작업에는 컴퓨터 유즈가 온전히 붙지 못한다"는 답을 받았다고 한다(2026-09 기준, 화자 보고·미검증) (→ [[sources/youtube-rCl_DAxP2cI|#63 Astra vs Fable 컴퓨터 유즈]]). 환경에 따라 조작 가능한 범위가 다를 수 있다는 정도로 읽으면 된다.

## 벤치마크로 본 실력

대표 벤치마크는 **OSWorld**다. 실제 운영체제 환경에서 앱을 조작하는 과제를 얼마나 해내는지 잰다. 2026-11 Anthropic 발표표의 OSWorld 2.1 점수는 아래와 같다 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]).

| 모델 | OSWorld 2.1 (2026-11 기준) |
|---|---|
| Claude Fable 5.2 | 89.3% |
| Claude Opus 5.5 | 87.2% |
| Claude Fable 5.1 | 83.5% |
| Gemini 4 Carbon | 81.5% |
| GPT-6 Astra | 79.5% |

이 표는 Anthropic 자체 측정이다. 같은 GPT-6 Astra를 OpenAI는 출시 때 OSWorld **2.0**으로 재서 72.6%라고 발표했다(제작사 수치) (→ [[sources/youtube-rCl_DAxP2cI|#63 Astra vs Fable 컴퓨터 유즈]]). 버전이 다른 벤치마크 숫자는 나란히 놓으면 안 된다. 자세한 읽기 요령은 [[concepts/ai-model-benchmarks|AI 모델 벤치마크 읽는 법]]에 있다.

## 실사용 비교 — GPT-6 Astra 대 Claude Fable (2026-09, 1회 실측)

GPT-6 Astra가 공개된 직후, 한 유튜버가 [[entities/openai|OpenAI]]의 Astra와 [[entities/claude-fable|Claude Fable]]에 같은 macOS 네이티브 앱 과제 셋을 한 번씩 시켰다. 영상은 Fable 버전을 말하지 않는다. 시점상 Fable 5.1로 추정된다 (→ [[sources/youtube-rCl_DAxP2cI|#63 Astra vs Fable 컴퓨터 유즈]]).

| 과제 | Astra | Fable | 관찰 |
|---|---|---|---|
| Krita 사진 따라 그리기 | 49분 | 약 16분 | 둘 다 목표 유사도 90% 미달. Astra가 훨씬 세밀 |
| Numbers CSV → 수식·차트 | 13분 50초 | 21분 27초 | 결과 숫자는 동일 |
| Keynote 슬라이드 7장 | 16분 3초 | 29분 49초 | 둘 다 요구대로 완성 |

수치와 관찰은 모두 영상 자체 실험이다 (→ [[sources/youtube-rCl_DAxP2cI|#63 Astra vs Fable 컴퓨터 유즈]]).

### 관찰된 차이
- **정밀 조작** — Astra는 붓을 바꾸고 색을 찍어 덧칠하고 확대해 눈을 보정했다. Fable은 큰 붓으로 거칠게 칠했고 추론 강도를 올려도 조금 나아지는 데 그쳤다 (→ [[sources/youtube-rCl_DAxP2cI|#63 Astra vs Fable 컴퓨터 유즈]]).
- **시스템 대화상자** — Fable은 파일 열기 창에서 자주 막혔다. Numbers에서는 파일을 여는 데만 2분 넘게 걸렸다. Astra는 오클릭이 거의 없었다 (→ [[sources/youtube-rCl_DAxP2cI|#63 Astra vs Fable 컴퓨터 유즈]]).
- **실전 팁** — Fable에 맡길 때는 파일 열기·저장처럼 시스템 창이 뜨는 단계를 사람이 먼저 해 두라고 권한다 (→ [[sources/youtube-rCl_DAxP2cI|#63 Astra vs Fable 컴퓨터 유즈]]).

> **시간 비교는 같은 조건이 아니다.** 화자는 Astra를 늘 고속 모드(약 2배 빠름)로 썼다. 고속 모드를 빼고 시간을 두 배로 잡으면 Numbers·Keynote에서는 오히려 Astra가 느려진다. 화자 스스로 이 점을 짚었다 (→ [[sources/youtube-rCl_DAxP2cI|#63 Astra vs Fable 컴퓨터 유즈]]). 남는 차이는 속도보다 **오클릭과 정밀도** 쪽이다.

### 벤치마크와 실측이 엇갈린다

> 여기서 헷갈리기 쉬운데, 두 자료는 반대 방향을 가리킨다. Anthropic의 OSWorld 2.1 표에서는 Fable 5.1(83.5%)이 Astra(79.5%)보다 높다 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]). 반면 2026-09 실측에서는 Astra가 더 정확하고 세밀했다 (→ [[sources/youtube-rCl_DAxP2cI|#63 Astra vs Fable 컴퓨터 유즈]]).

어느 쪽도 지우지 않는다. 벤치마크는 측정 주체가 한쪽 제작사다. 실측은 과제당 한 번뿐이며 그림 그리기라는 특수한 정밀 과제가 결과를 크게 좌우했다. 한마디로 **자기 작업으로 직접 시험해 보라**는 화자의 결론이 가장 안전하다.

## 2026-12 신모델 — 비전·공간 감각이 조작으로 이어진다

Anthropic은 Opus 5.6의 비전·공간 감각 향상이 컴퓨터 조작에도 그대로 적용된다고 본다. 코드가 아니라 마우스·키보드만 쓰는 시연 둘을 냈다 (→ [[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]]).

| 과제 (Anthropic 자체 시험) | Opus 5.5 | Opus 5.6 |
|---|---|---|
| 완성 그림 없이 직소 퍼즐 맞추기 (5회) | 0회 완료 | 5회 모두 13~17분 |
| Blender에서 금문교 새벽~밤 장면 만들기 | 비교 영상만 공개 | 비교 영상만 공개 |

(→ [[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]])

Sonnet 5.6은 화면에 빨간 펜으로 표시된 슬라이드 수정 1,048건을 모두 반영했다. Sonnet 5.5는 44건을 놓쳤다 (→ [[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]]). OpenAI 쪽 GPT-6.3 Astra는 이번에 오디오·영상을 직접 인식하게 됐다 (→ [[sources/openai-community-gpt-6-3-astra|#73 GPT-6.3 Astra 공식 발표]]). 화면의 움직임과 소리를 함께 읽는 방향이다.

> 실사용에서는 속도가 걸린다. 한 사용자의 Blender 과제에서 Opus 5.6은 3D 롤러코스터 장면에 약 45분을 썼다. 화면 조작으로 했는지 코드로 했는지는 밝히지 않았다 (→ [[sources/mindstudio-claude-opus-5-6-review|#75 MindStudio Opus 5.6 실사용]]). 이번 자료들에는 OSWorld 같은 컴퓨터 조작 벤치마크 점수가 없다.

## 함께 읽기

- [[entities/claude-fable|Claude Fable]] — 실측 비교의 한쪽, 2026-11 최신판은 5.2
- [[entities/openai|OpenAI]] — GPT-6 Astra 제작사
- [[entities/gpt-astra|GPT Astra]] — Astra 계보와 6.3의 오디오·영상 인식
- [[entities/claude-opus|Claude Opus]] — 2026-12 화면 조작 시연의 주인공
- [[concepts/ai-model-benchmarks|AI 모델 벤치마크 읽는 법]] — 측정 주체·버전·설정이 점수를 흔드는 방식
- [[analysis/fable-5-2-vs-frontier-models|Fable 5.2와 경쟁 모델 비교]] — OSWorld를 포함한 2026-11 프런티어 모델 표
- [[entities/pickle-ai|피클]] — 사람 대신 서비스를 다루는 소비자용 에이전트와 플랫폼 차단 사례
