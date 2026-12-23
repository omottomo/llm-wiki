---
title: "#63 Astra vs Fable 컴퓨터 유즈 맞대결"
label: "#63 Astra vs Fable 컴퓨터 유즈"
type: source
credibility: medium
volatility: cold
created: 2026-12-07
updated: 2026-12-07
sources: [youtube-rCl_DAxP2cI]
tags: [컴퓨터유즈, 페이블, OpenAI, AI모델, 벤치마크]
---
## 한 줄 요약
OpenAI의 GPT-6 Astra와 Anthropic의 [[entities/claude-fable|Claude Fable]](당시 5.1로 추정)에 같은 [[concepts/computer-use|컴퓨터 유즈]] 과제 셋을 한 번씩 시켜 본 실사용 비교로, 정확도·세밀함은 Astra가 앞섰지만 속도 비교는 Astra 쪽 고속 모드 때문에 단정하기 어렵다는 2026-09 영상.

## 핵심 내용
- 화자는 **컴퓨터 유즈**를 "화면을 캡처해 어디에 무엇이 있는지 보고, 그걸 바탕으로 클릭하는 것"으로 보고 클릭이 가장 많을 그림 그리기를 첫 과제로 골랐다.
- 과제는 셋이다. Krita로 사진 따라 그리기, Numbers에서 CSV를 열어 수식·차트 만들기, Keynote로 슬라이드 7장 만들기. 모두 macOS 네이티브 앱이다.
- 처음엔 웹 앱 Canva를 쓰려 했다. Claude가 Chrome 안의 작업에는 컴퓨터 유즈가 온전히 붙지 못한다고 해서 네이티브 앱으로 바꿨다고 한다(2026-09 기준, 화자 보고).
- 결과물은 Numbers·Keynote에서 둘 다 요구대로 나왔다. 그림 그리기는 둘 다 목표 유사도 90%에 못 미쳤지만 Astra가 훨씬 세밀했다.
- Fable은 파일 열기 같은 **시스템 대화상자에서 자주 막히고 오클릭이 많았다**. Astra는 오클릭이 거의 없었다.
- 화자는 Astra를 늘 **고속 모드**(OpenAI 안내상 약 2배 빠름)로 쓴다. 그래서 시간 비교는 같은 조건이 아니다. 화자 스스로 이 한계를 말한다.
- 결론: 둘 다 쓸 수 있다면 컴퓨터 유즈는 Astra 쪽이 빠른 결과를 준다. 고속 모드를 안 쓴다면 직접 둘 다 시험해 보라고 권한다.

## 주요 주장 / 데이터

### 과제별 결과 (영상 자체 실험, 각 1회)

| 과제 | GPT-6 Astra | Claude Fable | 관찰 |
|---|---|---|---|
| Krita 사진 따라 그리기 | 49분, 90% 미달 판단 후 스스로 중단 | 약 16분 25초에 종료 | Astra는 붓 굵기·색을 골라 덧칠, 확대해 눈을 보정. Fable은 큰 붓으로 거칠게 칠함 |
| Numbers CSV → 수식·차트 | 13분 50초 | 21분 27초 | 숫자·시트 계산은 둘 다 동일, 배치만 다름. Fable은 파일 여는 데만 2분 넘게 걸림 |
| Keynote 슬라이드 7장 | 16분 3초 | 29분 49초 | 둘 다 요구대로 완성. Fable은 오클릭이 많았고 창 배치를 스스로 바꿈 |

- 16분 25초 시점에서 Astra 화면을 비교하니 완성도 차이가 컸다. 화자는 Astra가 짧은 시간에 인터페이스를 더 빨리 파악하고 명령을 더 많이 넣었다고 해석한다.
- Fable은 영상이 '라이트'라 부른 낮은 추론 강도로 먼저 돌렸다. 결과가 너무 거칠어 강도를 올려 다시 돌리자 조금 더 세밀해졌지만 여전히 거칠었다.
- 화자 해석: 그림은 붓 굵기·움직임·XY 좌표를 다 판단해야 해서 네모난 버튼을 누르는 일보다 훨씬 섬세하다. Fable에는 그 정도의 정밀 조작 능력이 없어 보인다고 본다.

### 고속 모드 보정
- Astra 고속 모드가 정말 2배 빠르다면, 일반 모드 Astra의 Numbers·Keynote 시간은 Fable보다 길어진다. 화자도 "그러면 Astra가 더 느린 셈"이라고 말한다.
- 그림 그리기는 시간을 반으로 잡아도 Astra의 완성도가 훨씬 높았다는 것이 화자 판단이다.

### 실전 팁 (화자 의견)
- Fable에 컴퓨터 유즈를 맡길 때는 파일 열기·저장처럼 **시스템 창이 뜨는 단계를 사람이 먼저 해 두고** 시키는 편이 낫다.
- 컴퓨터가 할 수 없는 단계를 프롬프트에 넣으면 진행이 막히므로, 그런 지시는 빼고 다시 돌렸다고 한다.

## 기존 위키와의 연결
- 모순(긴장): [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]의 OSWorld 2.1 표에서는 Fable 5.1(83.5%)이 GPT-6 Astra(79.5%)보다 높다. 이 영상의 1회 실측은 반대 방향이다. 벤치마크 버전·과제 성격·표본 수가 달라 어느 쪽도 지우지 않고 [[concepts/computer-use|컴퓨터 유즈]]에 양쪽을 기록
- 강화: [[concepts/ai-model-benchmarks|AI 모델 벤치마크 읽는 법]]의 "조건이 다르면 같은 비교가 아니다" — 고속 모드·추론 강도 차이가 실측 시간을 흔드는 사례
- 신규: [[concepts/computer-use|컴퓨터 유즈]] 개념 페이지
- 보강: [[entities/claude-fable|Claude Fable]]·[[entities/openai|OpenAI]]에 2026-09 실측 한 줄

## 출처 정보
- raw: raw/youtube-rCl_DAxP2cI.md
- URL: https://www.youtube.com/watch?v=rCl_DAxP2cI
- 채널: 코드팩토리
- 게시일: 2026-09-07
- 재생목록: PLUGinkN1Rwv4KGXiVEmSBzglfAoTxyXd3 (순번 21)
- transcript_lang: ko (자동생성 자막 — 모델명 오인식 다수, 위 교정 참조)
