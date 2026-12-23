# 흡수 백로그 (ingest backlog)

> 아직 위키에 넣지 않은 **흡수 후보**·미해결 질문·관찰 대상을 모아두는 대기열이다.
> `log.md`·`CLAUDE.md`와 마찬가지로 **발행되지 않는다**(사이트 콘텐츠 루트는 `wiki/` 뿐).
>
> **이 파일은 사실 근거가 아니다.** 여기 적힌 항목은 "언젠가 확인/흡수할 것"이라는 메모일 뿐,
> 위키 페이지의 주장을 뒷받침하는 출처로 인용해서는 안 된다. 사실은 흡수를 거쳐 `raw/` →
> `wiki/sources/`로 들어온 뒤에야 근거가 된다.
>
> 흡수를 마친 항목은 이 표에서 지우고(또는 상태를 `흡수완료`로 바꾸고) `log.md`에 ingest 줄을 남긴다.

| 후보 | 유형 | 상태 | 메모 |
|---|---|---|---|
| (예: https://example.com/article) | 아티클 | 대기 | 왜 넣고 싶은지 / 어느 개념과 연결되는지 |
| https://www.usenix.org/legacy/publications/library/proceedings/sec2000/robin.html (Robin & Irvine, USENIX Security 2000) | 논문 | 대기 | x86 의 "민감하지만 비특권" 명령 개수(17/18)의 원출처. 흡수하면 `concepts/virtualization-internals` 의 단서 문장을 2차 인용(#40)에서 1차 근거로 승격할 수 있다 |
| VMware, "A Comparison of Software and Hardware Techniques for x86 Virtualization" (Adams & Agesen, ASPLOS 2006) | 논문 | 대기 | 바이너리 변환 대 하드웨어 보조 비교의 1차 자료. 2026-09-22 기준 vmware.com·USENIX 미러 모두 404 — 다른 사본을 찾아야 한다 |
| docs.typesafe.ai 쿡북·SDK 페이지 (약 60쪽) | 공식 문서 | 대기 | 이번엔 코어 17쪽만 흡수했다. `confidence` 계산·일관성·RAG 패시지 분류 쿡북은 `concepts/jev-primitives` 를 실전 수준으로 늘릴 재료 |
| git-push 매뉴얼 | 공식 문서 | 대기 | #49 묶음에 빠져서 push 거절의 공식 용어(non-fast-forward)를 쓰지 못했다 |
| https://deploymentsafety.openai.com/gpt-6-3-astra (GPT-6.3 Astra 시스템 카드) | 공식 문서 | 대기 | SEC-Bench Pro 22.7→29.5%, 오정렬 평가 등 1차 수치. `entities/gpt-astra` 의 '경고를 넘어 계속' 서술을 2차 인용(#77)에서 1차 근거로 올릴 재료 |
| https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card (Opus·Sonnet 5.6 시스템 카드) | 공식 문서 | 대기 | CB-2 판단 근거, 외부 평가(UK AISI·METR) 요약, RoboDojo 방법론. Opus 5.5 FrontierCode 값(45.5/46.9/47.3) 모순 해소 단서 |
| https://artificialanalysis.ai/models/gpt-6-3-astra | 리더보드 | 대기 | AA 지수 v5.1 기준 GPT-6.3 Astra·Opus 5.6 원값 확인 — 양사 발표표의 지수 버전 모순(64.0 vs 61) 판정용 |
| CNBC 2026-12-11 GPT-6.3 Astra 기사, MacRumors 2026-12-21 Opus 5.6 기사, Bloomberg 2026-12-21 | 기사 | 대기 | 2026-12-23 리서치 때 본문만 읽고 raw 로 수집하지 않음. 출시 배경(6.2 혹평·올트먼 사과)과 Opus 5.6 공개 지연 보도 |
| DataCamp·Aiwiz·Bito·MindStudio(Astra편)의 GPT-6.3 Astra 리뷰 | 아티클 | 대기 | Vals Index 66.91→71.74, LVBench 89.5→90.6%, Bito 장기 코딩 78.7% 등 3자 수치. AA 지수 6.2→6.3 값이 자료마다 다름(62→64 vs 57) |
| Lenny's Newsletter 클레어 보 Opus 5.6 리뷰, CodeRabbit Opus·Sonnet 5.6 코드 리뷰 테스트, HN 스레드 50995718 | 아티클 | 대기 | #76 이 2차로 정리한 1차 사용기. 오차단·요청하지 않은 변경·비용 논쟁 원문. Reddit 반응도 아직 없음 |

## 미해결 질문

- ~~**색인이 임계치를 넘었다.**~~ → 2026-09-22 phase-20 에서 처리. 카테고리 페이지 5개(`wiki/categories/`)를 만들고 `index.md` 를 관문으로 바꿨다. 흡수 때 카테고리 페이지를 갱신하는 절차는 `wiki-ingest` §4-5 에 들어갔고, lint 가 카테고리 경유 등재를 인정한다. 원래 적어 둔 메모는 아래에 남긴다.
  - 원래 메모: **색인이 임계치를 넘었다.** `docs/rules/wiki-content.md` §2 의 확장 기준은 한 카테고리가 약 30개를 넘으면 MOC(Map of Content) 허브 페이지를 도입하라고 적는다. 2026-09-22 기준 Sources 56·Concepts 34·Entities 36 으로 세 카테고리가 모두 넘었다. 주제가 AI 코딩·IaC·가상화·Git·Jev 로 갈라졌으니 주제별 MOC 가 자연스러운 분할선이다 — 사람 결정 대기.
