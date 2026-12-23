---
title: AI 원리와 모델 — 카테고리
type: overview
created: 2026-12-07
updated: 2026-12-07
sources: []
tags: [카테고리, LLM, RAG, 오픈모델]
---

# AI 원리와 모델

> AI가 안에서 어떻게 돌아가는지, 그리고 어떤 모델과 서비스를 골라 쓰는지를 모아 둔 카테고리다. LLM의 작동 원리, 모델이 모르는 문서를 찾아 붙이는 검색 기법(RAG·그래프 RAG), 내려받아 쓰는 오픈 모델, 일반 사용자용 AI 비서까지 다룬다.

## 처음이라면 이 순서로
1. [[concepts/llm-basics|LLM 기초]] — 다음 단어를 맞히는 함수라는 출발점부터
2. [[concepts/embedding|임베딩]] — 글을 숫자 좌표로 바꾸는 방법. 검색 기법이 전부 여기서 출발한다
3. [[concepts/rag|RAG]] — 모델이 모르는 문서를 찾아 붙이는 가장 흔한 방법

## 개념
- [[concepts/llm-basics|LLM 기초]] — 트랜스포머·어텐션, SFT→보상 모델→강화학습, 추론 모델, 모델과 에이전트의 구분
- [[concepts/embedding|임베딩]] — 글을 뜻의 좌표(벡터)로 바꾸는 기술. 코사인 유사도와, 반대말·숫자에 약한 한계
- [[concepts/rag|RAG]] — 질문에 맞는 문서 조각을 찾아 LLM에 붙이는 방식. 파이프라인 구조와 "품질의 절반은 검색"이라는 실패 사례
- [[concepts/graph-rag|그래프 RAG]] — 대상 사이 관계를 따라가 여러 문서를 건너는 검색 방식. 벡터 RAG·메모리 뱅크와 비교한 실험
- [[concepts/ontology|온톨로지]] — 그래프에 기록할 대상과 관계의 종류를 정하는 규칙표. 스키마와의 차이와 관계 추출의 함정
- [[concepts/open-weight-models|오픈 웨이트 모델]] — 가중치를 내려받아 직접 돌리는 모델. 점수보다 라이선스(지역·매출 조건)와 VRAM, 양자화가 실제 선택을 정한다
- [[concepts/ai-model-benchmarks|AI 모델 벤치마크 읽는 법]] — 측정 주체·추론 강도·과제당 비용, 순위표마다 1위가 다른 이유
- [[concepts/on-device-ai|온디바이스 AI]] — 휴대폰·개인 PC에서 모델을 돌리는 흐름
- [[concepts/computer-use|컴퓨터 유즈]] — AI가 화면을 보고 클릭·입력으로 앱을 조작하는 기능. 벤치마크와 실측이 엇갈리는 지점

## 엔티티
- [[entities/neo4j|Neo4j]] — 노드와 관계로 데이터를 저장하는 그래프 데이터베이스. Cypher 질의와 벡터 인덱스
- [[entities/pickle-ai|피클]] — 계정을 연결해 예매·쇼핑·전화를 대신 처리하는 소비자용 AI 비서. 플랫폼 차단과 개인정보·책임 논쟁의 사례

## 출처
- [[sources/youtube-INzmDe0wrGM|#61 AI 비서 피클]] — 2026-12-07 흡수, 크랩 KLAB. AI 비서 피클의 인기와 통신사·플랫폼 반발, 개인정보·책임 우려를 다룬 뉴스 리포트
- [[sources/youtube-fWb6j9N6Q6Q|#62 분야별 오픈모델 1위]] — 2026-12-07 흡수, Solostack. 2026-12-06 기준 9개 분야 오픈 모델 1위를 라이선스·VRAM과 함께. 순위 수치는 대부분 미검증
- [[sources/youtube-bjM4BaHZlk0|#66 AI 원리 4가지]] — 2026-12-07 흡수, 강병준. 트랜스포머, 사람 피드백 학습, 추론 모델, 에이전트라는 네 번의 전환 입문. 공개 시점·감원 수치에 불일치 2건
- [[sources/youtube-iI1k9-VzQMY|#67 임베딩과 RAG]] — 2026-12-07 흡수, 단테. 임베딩과 RAG를 코드와 실험으로 푼 입문 영상
- [[sources/youtube-sQzjAfr-Hmk|#68 그래프 RAG와 온톨로지]] — 2026-12-07 흡수, 단테. 방탈출 실험으로 벡터 RAG, 그래프 RAG, 메모리 뱅크를 비교

## 함께 보기
- [[categories/ai-coding-agents|AI 코딩 에이전트]] — 이 원리 위에서 에이전트에게 코딩을 맡기는 방법들
- [[categories/jev|Jev와 판단 전용 AI 모델]] — 글을 만들지 않고 판단만 하는 다른 계열의 모델
- [[concepts/graph-engineering|그래프 엔지니어링]] — 그래프 RAG와 이름만 비슷한 별개 개념(에이전트 작업 흐름 설계)
