# 홍수정 (SuJeong Hong)

개발할 때 AI가 낸 결과를 정답과 대조하고 같은 조건에서 다시 확인할 수 있게 만듭니다.

- **관심 직무**: AI 응용 개발, SW 개발·테스트, 업무 자동화
- **학력**: 숙명여자대학교 컴퓨터과학전공, 빅데이터전공(복수), 2025년 8월 졸업
- **교육**: SKALA(SK AI Leader Academy) 4기 AI 개발자 양성 과정 수료, 2026.07 ~ 2026.12
- **블로그**: [sujeonghong.github.io](https://sujeonghong.github.io)

## 대표 프로젝트

### 기업 경영실적 분석 보고서 Agent
SKALA 최종 프로젝트 · 6인 팀 · 2026.11 ~ 2026.12

보고서에 쓸 근거를 찾고 고르는 RAG 검색(리트리버·근거 빌더)을 맡았습니다. 공시 문서에서 추출한 숫자가 맞는지 확인하려고 OpenDART 값과 대조하는 평가 도구도 만들었습니다. 문서 57개, 522칸에서 값과 단위가 모두 일치했습니다(매출액·영업이익·유형자산 취득 3개 지표 기준).

`Python` `LangGraph` `FastAPI` `PostgreSQL` `pgvector` · 팀 저장소 비공개

### 위치 기반 추천 RAG 챗봇
WISET 공학연구팀제 · 5인 연구팀 · 2024.04 ~ 2024.10

제가 맡은 부분은 위치 처리와 웹 채팅 화면, AWS EC2 배포입니다. 같은 좌표로 30개 질의를 비교한 평가에서 ChatGPT-4o mini의 평균 정확도는 8.33%, 팀이 만든 챗봇은 75%였습니다. KDBC 2024 논문에는 공동저자로 참여했습니다.

`Python` `Flask` `LangChain` `MongoDB` `AWS EC2`

### IRP 고객 이탈 방지 전략
제3회 신한금융그룹 빅데이터 해커톤 · 3인 팀 · 2024.10 ~ 2024.11

고객을 투자 성향과 자산 규모로 나눠 핵심 타깃 2개와 맞춤 포트폴리오를 제안했고 신한투자증권 부문 우수상을 받았습니다. 저는 분석 방향 설정과 시각화, 발표를 맡았습니다.

`Python` `Pandas` `scikit-learn`

### Spring AI 상담 챗봇
SKALA Spring AI 종합실습 · 2026.08

사내 규정 검색, 주문 조회, 교환·환불 승인을 한 흐름으로 묶은 상담 서버입니다. 답변은 질문 20건의 골든 셋으로, 차단 동작은 공격 입력 10종으로 테스트했습니다. 외부 AI 키 없이도 테스트가 돌아갑니다.

`Java` `Spring Boot` `Spring AI` `H2` · 종합실습: [skala-project-helpdesk](https://github.com/SuJeongHong/skala-project-helpdesk) · 단계별 실습: [skala-spring-ai-labs](https://github.com/SuJeongHong/skala-spring-ai-labs)

## 기술

- **언어**: Python, Java, SQL
- **AI**: LangChain, LangGraph, Spring AI, RAG
- **서버·데이터**: FastAPI, Flask, Spring Boot, PostgreSQL(pgvector), MongoDB
- **배포**: AWS EC2, Nginx, Docker
