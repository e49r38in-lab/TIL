# TIL — Today I Learned

매일 하나씩, 배운 것을 기록하는 저장소입니다.
정보처리기사 필기 · Java/Spring Boot · CS(네트워크/DB) · AI/LLM · DevOps/Kubernetes · TOEIC 여섯 갈래를 오가며
**하루 1커밋**을 목표로 합니다. 거창한 정리보다 "오늘 이해한 것 한 가지"를 남기는 데 목적이 있습니다.

- 저장소 시작일: 2026-12-17
- 과거 기록 복원: 2026-05-27 ~ 2026-11-10 — Notion · Google Drive · 티스토리에 남아 있던 실제 학습 기록을 **원래 날짜(KST) 커밋**으로 되살렸습니다. → [전체 기록 색인](INDEX.md)
- 목표: 정보처리기사 필기 합격(2027-02-12 응시 목표) + 백엔드(Java·Spring Boot) 실습 기록 축적
- 규칙: 하루 1개 파일, 1커밋. 못 쓴 날은 다음 날 한 줄이라도 회수한다.

---

## 학습 목표

| 구분 | 목표 | 지금 하는 것 |
|---|---|---|
| 정보처리기사 | 2027년 제1회 필기 합격 (평균 60점·과목 40점 이상, 목표 평균 75) | 소프트웨어 설계부터 — 모듈/결합도/응집도 |
| Java · Spring Boot | AI 없이 게시판·API 하나는 직접 구현 | 문법 → JPA/MySQL → REST API 순서 |
| CS (네트워크 · DB) | 면접에서 "왜"를 설명할 수 있는 수준 — "컴퓨터공학 또는 이에 준하는 지식" 요건 대응 | HTTP 흐름, 인덱스·실행계획, [4과목 로드맵](03-CS-Network-DB/README.md) |
| TOEIC | Part 5 문법·어휘 감각 유지 | 하루 10문제 |

## 디렉터리 구조

```
TIL/
├── 01-정보처리기사/      # 필기 5과목(소프트웨어 설계·소프트웨어 개발·데이터베이스 구축·프로그래밍 언어 활용·정보시스템 구축관리)
├── 02-Java-SpringBoot/   # Java 문법, Spring/Spring Boot, JPA, 테스트 (+ HTML/CSS/JS·Servlet/JSP 실습)
├── 03-CS-Network-DB/     # 네트워크·DB·OS·자료구조 (4과목 로드맵 → README.md)
├── 04-TOEIC/             # Part 5 문법·어휘, 오답 정리
├── 05-AI-LLM/            # LLM API 연동·비용 최적화·프롬프트 설계
├── 06-DevOps-Kubernetes/ # 쿠버네티스·오토스케일링·클라우드 인프라
├── _templates/           # TIL 작성 템플릿
└── INDEX.md              # 전체 기록 색인 (월별)
```

## CS 4과목 보완 로드맵

`03-CS-Network-DB/README.md`에 정리했습니다. 공고의 "컴퓨터공학 또는 이에 준하는 지식·경험" 요건에
어떤 근거로 답할지(정처기 5과목 ↔ CS 4과목, 노트→재현→적용 3단 증거)와 12주 진행표가 들어 있습니다.

## 파일 이름 규칙

```
{폴더}/YYYY-MM-DD-주제-키워드.md
예) 01-정보처리기사/2026-12-17-모듈-결합도-응집도-fan-in-out.md
    03-CS-Network-DB/2026-12-17-http-status-vs-network-error.md
```

한 파일에 **① 한 줄 정의 → ② 비교/표 → ③ 내 말로 설명 → ④ 암기 포인트 → ⑤ 자문자답** 순서로 적습니다.
템플릿: [`_templates/til-template.md`](_templates/til-template.md)

## 매일 1커밋 루틴 (15~20분)

1. **5분 — 오늘 배운 것 하나 고르기**  
   교재 페이지, 강의 한 대목, 에러 하나면 충분합니다. 여러 개면 가장 설명하기 어려웠던 것.
2. **10분 — 템플릿 채우기**  
   정의는 외운 문장이 아니라 **내 말로** 한 줄. 표는 3~6행까지만. 모르는 건 `❓ 아직 모름`으로 남깁니다.
3. **2분 — 자문자답 2문제 쓰기**  
   스스로 답을 적고, 틀리면 다음 날 다시 봅니다.
4. **1분 — 커밋 & push**

```bash
git add .
git commit -m "docs(정처기): 2026-12-17 모듈·결합도·응집도/Fan-In·Fan-Out"
git push
```

커밋 메시지 규칙: `docs(분야): 날짜 주제` — 분야는 `정처기`, `java`, `spring`, `db`, `ai`, `devops`, `cs`, `toeic`, `fix` 중 하나.

## 진행 상황 (최신 15개)

| 날짜 | 분야 | 기록 |
|---|---|---|
| 2026-10-27 | Java · Spring | [ORM과 JPA — 1차 캐시·쓰기 지연·변경 감지, MockMvc 테스트](02-Java-SpringBoot/2026-10-27-orm-jpa-first-cache-dirty-check-mockmvc.md) |
| 2026-10-28 | Java · Spring | [FOCUS FLOW — 파이널 프로젝트 핵심 기능 5가지](02-Java-SpringBoot/2026-10-28-focus-flow-five-core-features.md) |
| 2026-10-29 | Java · Spring | [팀 프로젝트 시작 기록 — JDK·JAVA_HOME·역할 분담](02-Java-SpringBoot/2026-10-29-team-project-record-jdk-java-home-branch.md) |
| 2026-10-31 | CS · DB | [Token의 여러 의미와 Notation vs Annotation](03-CS-Network-DB/2026-10-31-token-meanings-notation-vs-annotation.md) |
| 2026-11-03 | Java · Spring | [Git add·commit·push 흐름과 Expansion 개념 검색 기능](02-Java-SpringBoot/2026-11-03-git-add-commit-push-and-expansion-search.md) |
| 2026-11-05 | Java · Spring | [Spring Boot DataSource 오류 — 'url' attribute is not specified](02-Java-SpringBoot/2026-11-05-spring-boot-datasource-failed-url-driver.md) |
| 2026-11-08 | Java · Spring | [ERROR VAULT 프로젝트 기획 — 오류 해결 경험을 자산으로](02-Java-SpringBoot/2026-11-08-error-vault-project-planning.md) |
| 2026-11-10 | Java · Spring | [CRUD와 HTTP 메서드, Repository의 네 가지 뜻, AI 프롬프트 작업 단위](02-Java-SpringBoot/2026-11-10-crud-http-methods-repository-git-github-ai-prompt.md) |
| 2026-12-17 | 정보처리기사 | [모듈 · 결합도 · 응집도 · Fan-In/Fan-Out](01-정보처리기사/2026-12-17-모듈-결합도-응집도-fan-in-out.md) |
| 2026-12-17 | CS · DB | [인덱스·실행계획·조인 — 조회가 느려지는 이유를 설명하기](03-CS-Network-DB/2026-12-17-db-index-explain-join.md) |
| 2026-12-17 | CS · DB | [HTTP 상태코드 vs 브라우저 네트워크 에러코드(-105)](03-CS-Network-DB/2026-12-17-http-status-vs-network-error.md) |
| 2026-12-18 | CS · DB | [EXPLAIN 읽는 순서와 '인덱스가 안 타는' 3함정 — 내 손으로 재현해 보기](03-CS-Network-DB/2026-12-18-explain-reading-order-index-traps.md) |
| 2026-12-19 | CS · DB | [N+1 쿼리 — 로그로 찾고, fetch join · @EntityGraph · 배치 페이징으로 고치기](03-CS-Network-DB/2026-12-19-n-plus-one-query-diagnosis-fix.md) |
| 2026-12-20 | AI · LLM | [LLM API 비용 절감 — 토큰 계측부터 프롬프트 캐싱 · 모델 라우팅 · 배치 API까지](05-AI-LLM/2026-12-20-llm-api-cost-caching-model-routing-batch.md) |
| 2026-12-21 | DevOps · Kubernetes | [오토스케일링이 안 늘어난다 — HPA가 0%를 보는 이유와 requests · Metrics Server 설정](06-DevOps-Kubernetes/2026-12-21-hpa-0-percent-requests-metrics-server.md) |

> 전체 기록은 [INDEX.md](INDEX.md)에 월별로 정리했습니다.
> 복원한 과거 기록은 각 파일 맨 아래 `출처 · 근거`에 원본(Notion 페이지 · Google Drive 파일 · 티스토리 글)을 적어 두었습니다.

## 복원한 과거 기록 (2026-05 ~ 11)

| 달 | 기록 수 |
|---|---|
| 2026년 5월 | 2 |
| 2026년 6월 | 4 |
| 2026년 7월 | 6 |
| 2026년 8월 | 6 |
| 2026년 9월 | 11 |
| 2026년 10월 | 9 |
| 2026년 11월 | 4 |
| 합계 | 42 |
