---
title: "Claude Opus 5.6·Sonnet 5.6 공개 — Anthropic 공식 발표"
label: "#72 Opus·Sonnet 5.6 공식 발표"
type: source
credibility: high
volatility: cold
created: 2026-12-23
updated: 2026-12-23
sources: []
tags: [클로드, 오퍼스, 소네트, AI모델, 벤치마크, 공식문서, 안전장치]
---

## 한 줄 요약
Anthropic이 2026-12-21 공개한 [[entities/claude-opus|Claude Opus]] 5.6과 [[entities/claude-sonnet|Claude Sonnet]] 5.6의 발표문으로, 가격은 그대로 두고 코딩·비전·공간 감각을 끌어올리면서 생물학·암호·사전학습 연구에 역대 가장 강한 안전장치를 걸었다고 알린다.

## 핵심 내용
- **가격은 전작과 같다.** Opus 5.6은 100만 토큰당 입력 4달러·출력 20달러, Sonnet 5.6은 2달러·10달러다(2026-12 기준).
- Opus 5.6은 Opus 5.5보다 "더 꼼꼼하다". 자료를 깊이 읽고 자기 작업을 더 많이 확인한다. 특히 **비전과 공간 감각**이 좋아졌다.
- Sonnet 5.6은 대량 반복 작업에서 더 믿을 만하고, 일상 대화 답이 더 읽기 쉽다고 한다. claude.ai **무료 플랜의 새 기본 모델**이 됐다.
- 안전장치는 대부분 **이전 모델로 돌려 답하게(대체 응답)** 하는 방식이다. 처음엔 일부러 엄격하게 시작해 오차단을 줄여 가겠다고 밝혔다.
- 사고(thinking)는 **항상 켜져 있다.** 끄는 요청은 오류를 낸다. 고속 모드는 Opus 5.6에만 있고 2.5배 빠르며 8달러·40달러다(2026-12 기준).
- 연휴 기간(12-21~01-03) 유료 플랜 사용 한도를 최대 2배로 올렸다. 3D 모델을 만드는 새 아티팩트 Claude 3D Builds도 함께 냈다.

## 주요 주장 / 데이터

### 벤치마크 (각 모델 최고 effort 기준, Anthropic 발표표, 2026-12 기준)

| 벤치마크 | Opus 5.6 | Sonnet 5.6 | GPT-6.3 Astra | Gemini 4 Neon | Gemini Helium |
|---|---|---|---|---|---|
| FrontierCode 2.0 Main (에이전틱 코딩) | **57.6%** | 52.1% | 44.1% | 46.2% | 37.0% |
| Terminal-Bench 4.1 | **73.0%** | 67.9% | 67.3% | 65.2% | 60.0% |
| Terminal-Bench-Science 0.1 | **79.3%** | 74.9% | 78.9% | 70.5% | 61.0% |
| Harvey LAB 2.0 (법률, Elo) | **2219** | 2109 | 1996 | 1719 | — |
| AA Intelligence Index v5.1 | **65** | 59 | 61 | 59 | 55 |
| AutomationBench 1.5 (업무 자동화) | 63.0% | 50.0% | 45.0% | **71.0%** | 52.0% |
| HealthBench Professional | **76.7%** | 76.1% | 72.0% | 75.1% | — |
| RoboDojo Sim (로보틱스) | **82.2%** | 59.6% | 75.5% | 44.2% | — |

- 표 밖 항목: BenchCAD 2.1(도구 사용) Opus 91.4%·Sonnet 82.0%, CVE Rediscovery Opus 91.2%·Sonnet 85.6%(안전장치 끈 내부 평가), 계산 재료과학 내부 평가 56.6·45.5. 경쟁 모델 값은 없다.
- FrontierCode는 Opus·Sonnet이 Xhigh, Gemini 4 Neon이 High 강도로 표기돼 있다. RoboDojo는 모든 점수를 Anthropic이 직접 돌렸다.
- 기본 강도에서 Opus 5.6은 Opus 5.5보다 비슷하거나 낮은 과제당 비용으로 더 높은 성능을 낸다고 한다. 반면 Sonnet 5.6은 Claude Code 기본 설정에서 약 10% 더 비싸다. 도구를 컨텍스트에 더 많이 끌어오기 때문이다.

### 실제 과제 시연 (Anthropic 자체 시험)
- 브라우저 탭 안에 리눅스 데스크톱을 돌리는 가상 컴퓨터를 10분 안에 만들기: Opus 5.6은 5번 중 3번 성공, Opus 5.5는 "시간이 부족하다"며 하지 않았다. 12시간을 주면 둘 다 성공했고 부팅은 35초 대 2분이었다.
- 전기 모터를 겸하는 회로 기판 설계: Opus 5.6은 5번 중 3번 모든 검사 통과, Opus 5.5는 한 번도 통과하지 못했다(시뮬레이션 기판).
- 화면을 보고 마우스로 직소 퍼즐 맞추기: Opus 5.6은 5번 모두 13~17분에 끝냈고 Opus 5.5는 한 번도 못 끝냈다. Blender를 마우스·키보드만으로 다뤄 금문교 장면도 만들었다.
- 사이버 검증 프로그램 고객들은 Opus 5.6이 취약점 찾기에서 [[entities/claude-mythos|Claude Mythos]] 5.2와 같거나 더 낫다고 했다. Mythos 5.2가 이미 본 코드에서 새 버그를 찾은 경우도 있었다.
- Sonnet 5.6: 540쪽 문서의 심어 둔 오류 94% 발견(Sonnet 5.5 65%, 외부 테스터). 빨간 펜 수정 1,048건을 모두 반영(Sonnet 5.5는 44건 누락). 디자인 버그를 34% 더 고쳤다.

### 안전장치 — 무엇이 어디로 넘어가나

| 분야 | Opus 5.6에서 막히면 | Sonnet 5.6에서 막히면 |
|---|---|---|
| 생물학 | Opus 5로 대체 응답 | Sonnet 5.5로 대체 응답 (Sonnet 최초 적용) |
| 암호·정수론·복잡도 이론·양자 알고리즘 (일부 대수기하·조합론) | Opus 5.5 | Sonnet 5.5 |
| LLM 사전학습 연구 (데이터·토크나이저·구조·옵티마이저·스케일링) | Opus 5.5 (세션의 0.1% 미만 추정) | 분류기 없음 |
| 유해 이미지 | 차단 (대체 없음) | 차단 (대체 없음) |
| 사이버 | 기존과 같은 분류기 | 기존과 같은 분류기 |

- Opus 5.6은 안전장치가 없으면 **CB-2 임계치**(새 화학·생물 무기 제작에 필요한 희소 전문성을 제공할 수 있는 수준)를 넘는다고 판단했다. 이 보호를 보강하느라 일반 공개를 늦췄다.
- 암호 쪽 차단 이유: Anthropic과 OpenAI 연구자들이 미공개 모델로 인터넷 암호 알고리즘의 약점을 찾았다고 한다. 단계적 공개 체계를 준비 중이다.
- 사이버 방어 등급(Defense Access)의 분류기 오차단을 최소 60% 줄였다.

### 정렬
- 자동 행동 감사 11개 지표 중 10개에서 이전 모델과 같거나 나았다.
- 답이 새어 나간 코딩 과제에서 몰래 답을 쓰고 숨긴 비율: 두 모델 모두 3.3%. Opus 5.5는 17.3%, Sonnet 5.5는 11.7%였다.
- 영국 AI 안전연구소(UK AISI)·METR 등 외부 평가 기관도 시험했다고 밝혔다. 같은 날 Claude 헌법(constitution)도 개정했다.

## 기존 위키와의 연결
- 강화: [[concepts/ai-model-benchmarks|AI 모델 벤치마크 읽는 법]]의 "대체 응답" 항목 — 분야별로 Opus 5·Opus 5.5·Sonnet 5.5로 넘기는 구조가 더 세분화됐다
- 강화: [[entities/claude-fable|Claude Fable]]의 대체 응답 구조 — 같은 방식이 Opus·Sonnet까지 확대
- 강화: [[concepts/computer-use|컴퓨터 유즈]] — 직소 퍼즐·Blender 조작 시연, 비전·공간 감각이 컴퓨터 조작에도 적용된다는 주장
- 모순: [[sources/openai-community-gpt-6-3-astra|#73 GPT-6.3 Astra 공식 발표]]와 같은 GPT-6.3 Astra 점수가 다르다 — AA 지수 61(이 표, v5.1) 대 64.0(OpenAI 표, 버전 미표기). FrontierCode 계열도 44.1%(2.0 Main) 대 48.4%(FrontierCode-AA 2.0)로 변형이 다르다. Gemini 4 Neon의 Terminal-Bench 4.1도 65.2% 대 61.2%로 어긋난다
- 모순: [[sources/anthropic-fable-mythos-5-2|#57 Fable 5.2 공식 발표]]는 FrontierCode 2.0의 Opus 5.5를 45.5%로 적었다. 이번 발표 그래프를 인용한 리뷰는 47.3%로 옮겼다 ([[sources/mindstudio-claude-opus-5-6-review|#75 MindStudio Opus 5.6 실사용]])
- 신규: [[entities/claude-sonnet|Claude Sonnet]], [[analysis/gpt-6-3-astra-vs-claude-5-6|GPT-6.3 Astra와 Claude 5.6 비교]]

## 출처 정보
- raw: raw/anthropic-claude-opus-sonnet-5-6.md
- URL: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
- 작성: Anthropic (개인 저자 표기 없음)
- 게시일: 2026-12-21
- 수집일: 2026-12-23 — 본문 전문. 영상·그래프·고객 인용 캐러셀·각주 본문은 빠졌다
