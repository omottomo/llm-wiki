---
title: "클라우드 컴퓨팅에서의 가상화와 그 유형 (GeeksforGeeks)"
label: "#38 GfG 가상화 유형"
type: source
credibility: low
volatility: warm
created: 2026-09-22
updated: 2026-09-22
sources: [geeksforgeeks-virtualization-types]
tags: [가상화, 하이퍼바이저, 클라우드, 기초개념]
---

# 클라우드 컴퓨팅에서의 가상화와 그 유형 (GeeksforGeeks)

## 한 줄 요약

클라우드 입문자를 겨냥한 튜토리얼 문서다. [[concepts/virtualization|가상화]]를 클라우드의 토대로 놓고 하이퍼바이저 두 타입과 가상화 여섯 유형을 예시 중심으로 나열하지만, 역사 서술에 사실 오류가 있어 신뢰도를 낮게 매겼다.

## 핵심 내용

- **가상화를 클라우드의 토대로 규정한다.** 물리 하드웨어 한 대에서 여러 모의 환경(VM)을 만드는 기술이라는 정의에서 출발한다.
- **하이퍼바이저 두 타입을 쓰임새로 가른다.** 타입 1은 기업 데이터센터와 클라우드 사업자, 타입 2는 개인용·테스트 랩이라는 식이다.
- **가상화 여섯 유형** — 애플리케이션·네트워크·데스크톱·스토리지·서버·데이터. 각 유형마다 제품 예시를 붙인다.
- **유형마다 구체적 제품을 붙이는 것이 이 문서의 특징이다.** Citrix Virtual Apps로 아이패드에서 엑셀을 돌리는 예, AWS VPC로 가상 네트워크를 만드는 예, Amazon WorkSpaces로 크롬북에서 윈도우 데스크톱을 쓰는 예를 든다.
- **가상화와 클라우드를 4축으로 구분한다** — 정의, 관계(도구 대 서비스), 소유(내 하드웨어 대 임대), 초점(하드웨어 효율 대 사용자 민첩성).

## 주요 주장 / 데이터

- **사실 오류.** "가상화 이전에는 물리 서버 한 대가 운영체제 하나만, 그것도 흔히 작업 하나만 돌릴 수 있었다"고 적는다. [[sources/wikipedia-virtualization-foundations|#40 위키백과 가상화 기초]]에 따르면 CP-40은 1967년에 이미 여러 OS를 각자의 가상 머신에서 함께 돌렸으므로 오류로 판정했다. 신뢰도를 low로 매긴 이유도 이것이다.
- **자원 낭비 예시.** 앱이 CPU의 10%만 쓰면 나머지 90%가 놀았다는 서술로 서버 통합의 동기를 설명한다. 수치의 근거는 제시하지 않는다.
- **타입 1 예시에 AWS EC2를 넣는다.** VMware ESXi·Microsoft Hyper-V와 나란히 놓았는데, EC2는 하이퍼바이저가 아니라 그 위에서 파는 서비스라 범주가 어긋난다.
- **스토리지 가상화 예시로 Amazon S3를 든다.** 오브젝트 스토리지 서비스를 물리 장치 풀링의 예로 쓴 것이라 엄밀한 예시로 보기는 어렵다.

## 기존 위키와의 연결

- 강화: [[concepts/virtualization|가상화]]의 유형 분류. [[sources/aws-what-is-virtualization|#35 AWS 가상화 개요]]·[[sources/ibm-what-is-virtualization|#39 IBM 가상화 개요]]와 대체로 겹치는 부분만 위키에 실었다.
- 모순: [[concepts/virtualization|가상화]]의 탄생 배경. 이 문서의 "가상화 이전에는 OS 하나만 돌렸다"는 서술은 [[sources/wikipedia-virtualization-foundations|#40 위키백과 가상화 기초]]가 기록한 1967년 CP-40·CP-67과 정면으로 어긋난다. 1960년대 메인프레임은 이미 여러 OS를 동시에 돌렸다. x86 서버 한 대에 OS 하나였던 것은 1990년대 말 x86 환경의 사정이지 가상화 이전 컴퓨팅 전체의 사정이 아니다.
- 신규: 없음. 이 자료만이 주장하는 사실은 위키에 싣지 않았다.

## 출처 정보

- raw: raw/geeksforgeeks-virtualization-types.md
- URL: https://www.geeksforgeeks.org/cloud-computing/virtualization-cloud-computing-types/
- 저자/발행처: GeeksforGeeks (개별 저자 미표기 — 커뮤니티 편집 문서)
- 최종 수정: 2026-06-09 (문서 내 표기)
- 수집일: 2026-09-22
- 범위: 본문 전체. 사이트 목차·강의 광고는 제외했다.
