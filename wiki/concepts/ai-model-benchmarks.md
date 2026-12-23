---
title: AI 모델 벤치마크 읽는 법
type: concept
created: 2026-12-01
updated: 2026-12-23
sources: [anthropic-fable-mythos-5-2, aitimes-217196, artificialanalysis-fable-5-2-vs-gemini-4-carbon, youtube-fWb6j9N6Q6Q, youtube-bjM4BaHZlk0, youtube-rCl_DAxP2cI, openai-community-gpt-6-3-astra, anthropic-claude-opus-sonnet-5-6, toloka-gpt-models-2026]
aliases: [AI benchmark, LLM benchmark, reasoning effort]
tags: [벤치마크, AI모델, 비용절감]
---

# AI 모델 벤치마크 읽는 법

## 한눈에 요약

- AI 모델 벤치마크는 정해진 과제 묶음을 풀게 해 정답률이나 점수로 모델 성능을 비교하는 시험이다.
- 새 모델 발표의 "1위", "N%p 향상"은 거의 다 벤치마크 수치다. 그런데 같은 이름의 점수도 누가, 어떤 설정으로 쟀는지에 따라 크게 달라진다.
- 읽을 때 확인할 것은 네 가지다. 측정 주체, 추론 강도, 대체 응답 여부, 과제당 비용.
- 점수 1위 모델이 내 일에 가장 좋은 선택이라는 보장은 없다. 비용과 분야별 우열을 같이 봐야 한다.

## 왜 숫자를 그대로 믿으면 안 되나

모델 회사는 출시 때 자기에게 유리한 벤치마크를 골라 표로 낸다. 거짓이라는 뜻은 아니다. 다만 같은 표 안에서도 조건이 다를 수 있다. Fable 5.2 발표 표의 FrontierCode 2.0 점수는 Fable이 Xhigh 강도, Gemini 4 Carbon이 Medium 강도로 표기돼 있다 (→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]). 기사도 "추론 설정이 달라 완전한 동일 조건 비교가 아니다"라고 짚었다 (→ [[sources/aitimes-217196|#58 AI타임스 Fable 5.2]]).

한마디로, 표의 숫자는 "이 조건에서 이렇게 나왔다"는 기록이지 순위표가 아니다.

## 확인할 네 가지

| 확인 항목 | 뜻 | Fable 5.2에서의 예 |
|---|---|---|
| 측정 주체 | 회사 자체 측정인가, 제3자 측정인가 | 공식 표는 대부분 자체 측정, 외부 기관은 검토하지 않았다고 각주에 명시 |
| 추론 강도(effort) | 모델이 답하기 전에 얼마나 오래 생각하게 했나 | Low~Max 5단계, Max 65점·Medium 56점 |
| 대체 응답(fallback) | 안전장치에 걸린 질문을 다른 모델이 대신 답했나 | Artificial Analysis는 기본 대체 응답을 켠 채 측정. 2026-12 Opus 5.6은 분야별로 Opus 5·Opus 5.5로 넘긴다 |
| 과제당 비용 | 그 점수를 내는 데 실제로 든 돈 | Max $26.54, Medium $3.80 |

(→ [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]·[[sources/artificialanalysis-fable-5-2-vs-gemini-4-carbon|#59 AA Fable 대 Gemini 비교]]·[[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]])

**추론 강도**가 특히 중요하다. 같은 모델이라도 오래 생각하게 하면 점수가 오르고 토큰과 시간이 늘어난다. Fable 5.2는 Max에서 과제당 41.7분, Low에서 5.5분이 걸렸다 (→ [[sources/artificialanalysis-fable-5-2-vs-gemini-4-carbon|#59 AA Fable 대 Gemini 비교]]). 비유하자면 시험 시간을 무제한으로 준 학생과 10분만 준 학생의 점수를 나란히 놓는 셈이다.

**벤치마크 버전**도 맞춰 봐야 한다. 같은 GPT-6 Astra라도 OpenAI 발표는 OSWorld 2.0 기준 72.6%를, Anthropic 비교표는 OSWorld 2.1 기준 79.5%를 적었다 (→ [[sources/youtube-rCl_DAxP2cI|#63 Astra vs Fable 컴퓨터 유즈]]·[[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]). 버전이 다른 점수는 나란히 놓으면 안 된다.

### 두 회사 표에서 같은 모델이 다른 점수를 받는다 (2026-12)

2026-12에는 이 문제가 더 또렷해졌다. OpenAI와 Anthropic이 열흘 간격으로 낸 표에 GPT-6.3 Astra가 둘 다 실렸다. 그런데 값이 다르다.

| GPT-6.3 Astra | OpenAI 표 | Anthropic 표 |
|---|---|---|
| AA 지능 지수 | 64.0 (버전 미표기) | 61 (v5.1) |
| FrontierCode | 48.4% (FrontierCode-AA 2.0) | 44.1% (FrontierCode 2.0 Main) |
| Terminal-Bench 4.1 | 67.3% | 67.3% |

(→ [[sources/openai-community-gpt-6-3-astra|#73 GPT-6.3 Astra 공식 발표]]·[[sources/anthropic-claude-opus-sonnet-5-6|#72 Opus·Sonnet 5.6 공식 발표]])

이름이 비슷해도 지수 버전·벤치마크 변형이 다르면 다른 시험이다. 반면 같은 표기인데도 값이 어긋나는 경우도 있다. Gemini 4 Neon의 Terminal-Bench 4.1은 OpenAI 표 61.2%, Anthropic 표 65.2%다. 설정이 다르다고 추정할 수밖에 없다. 자세한 대조표는 [[analysis/gpt-6-3-astra-vs-claude-5-6|GPT-6.3 Astra와 Claude 5.6 비교]]에 있다.

> 두 표의 공통점도 봐 둘 만하다. OpenAI 표에서는 Astra가 8개 중 6개 1위, Anthropic 표에서는 Opus 5.6이 대부분 1위다. 각자 자기 모델이 이기는 시험을 골랐다고 보면 된다.

### 최고점과 신뢰도는 다른 척도다

제작사 표는 대개 한 번의 최고 점수다. Toloka Arena는 같은 과제를 5번 모두 풀어야 통과(pass^5)로 친다. 이 기준에서는 Fable 5.2 77%, Opus 5.5 75%, GPT-6.3 Astra 74%로 순서가 바뀐다 (→ [[sources/toloka-gpt-models-2026|#77 Toloka GPT 라인업]]). 쉽게 말하면 "한 번 잘하느냐"와 "매번 잘하느냐"는 다른 질문이다. 다만 Toloka도 자기 벤치마크를 소개하는 입장이다.

## 단가가 아니라 과제당 비용

토큰 단가는 토큰 한 개의 값일 뿐이다. 실제 비용은 단가 × 쓴 토큰 수다. Opus 5.5는 단가가 Fable 5.2의 절반이다. 그런데 FrontierCode 2.0에서 비슷한 점수(45%대)를 낼 때 과제당 비용은 Opus 5.5 Max가 12.82달러, Fable 5.2 High가 6.72달러였다 (→ [[sources/aitimes-217196|#58 AI타임스 Fable 5.2]]).

> 반대로, 최고점을 노리면 이야기가 달라진다. 지능 지수 과제당 비용은 Fable 5.2 Max가 26.54달러, Gemini 4 Carbon High가 7.76달러로 약 3.4배다 (→ [[sources/artificialanalysis-fable-5-2-vs-gemini-4-carbon|#59 AA Fable 대 Gemini 비교]]). "더 싸다"와 "더 비싸다"가 둘 다 참일 수 있다. 어느 강도끼리 비교했는지가 결론을 가른다.

## 종합 지수는 평균일 뿐

종합 1위가 모든 분야 1위는 아니다. Fable 5.2는 Artificial Analysis 지능 지수 1위지만, 업무 자동화·터미널 작업·문서 처리 평가에서는 Gemini 4 Carbon에 졌다 (→ [[sources/artificialanalysis-fable-5-2-vs-gemini-4-carbon|#59 AA Fable 대 Gemini 비교]]). 내 작업과 가장 닮은 개별 평가를 찾아 보는 편이 낫다.

## 순위표마다 1위가 다르다

같은 분야라도 어느 순위표를 보느냐에 따라 1위가 바뀐다. 측정 방식도, 순위에 오른 모델 목록도 서로 다르기 때문이다.

### 같은 분야, 다른 1위

2026-12 기준 오픈 모델 이미지 생성은 Artificial Analysis에서 Ming Image Design이, Arena에서 Qwen-Image 2.1이 1위였다 (→ [[sources/youtube-fWb6j9N6Q6Q|#62 분야별 오픈모델 1위]]). 그런데 Ming은 아직 Arena에 오르지 않아 두 모델을 같은 표에서 비교할 수 없다. 영어 받아쓰기도 Artificial Analysis 1위와 Hugging Face 순위표 1위가 엇갈렸다 (→ [[sources/youtube-fWb6j9N6Q6Q|#62 분야별 오픈모델 1위]]).

한마디로, "1위"라는 말을 들으면 **어느 표의 1위인지**부터 물어야 한다. 순위표에 없는 모델은 지는 것이 아니라 아예 비교되지 않은 것이다.

### 오차보다 작은 차이는 순위가 아니다

한국어 음성 합성 순위에서 1위와 2위의 오류율은 2.28%와 2.32%였다 (→ [[sources/youtube-fWb6j9N6Q6Q|#62 분야별 오픈모델 1위]]). 목소리 복제 순위에서는 두 모델의 점수 차가 오차보다 작아 사실상 동률이었다. 같은 영상은 이 순위가 사람 투표가 아닌 **자동 측정**이라는 점도 감안하라고 짚는다.

> 영상이나 기사로 옮겨진 점수는 원 순위표와 다를 수 있다. 한 영상은 Kimi K3.1 Pro의 지능 지수를 46.6점, 터미널 코딩을 68.2%로 소개했다 (→ [[sources/youtube-fWb6j9N6Q6Q|#62 분야별 오픈모델 1위]]). 독립 보도로는 지수 v5 기준 46점, Terminal-Bench 4.0 기준 67.2%였다. 지수 버전과 측정 시점을 같이 적어 둬야 하는 이유다.

### 사람 기준선이 있으면 숫자가 읽힌다

점수만으로는 얼마나 잘하는 건지 감이 오지 않는다. 사람 전문가 점수가 함께 있으면 다르다. 박사급 과학 문제 시험 GPQA에서 2023년 GPT-4는 39%, 해당 분야 전문가는 65%(명백한 실수를 빼면 74%)였다 (→ [[sources/youtube-bjM4BaHZlk0|#66 AI 원리 4가지]]). 이런 기준선이 있으면 "전문가를 넘었다"는 주장을 직접 따져 볼 수 있다.

## 함께 읽기

- [[analysis/fable-5-2-vs-frontier-models|Fable 5.2와 경쟁 모델 비교]] — 이 읽는 법을 실제로 적용한 비교
- [[entities/artificial-analysis|Artificial Analysis]] — 대표적인 독립 측정 기관
- [[concepts/multi-model-workflow|멀티 모델 워크플로우]] — 비용을 보고 모델을 나눠 쓰는 실전
- [[concepts/open-weight-models|오픈 웨이트 모델]] — 순위보다 라이선스·VRAM이 먼저 걸러 내는 오픈 모델 고르기
