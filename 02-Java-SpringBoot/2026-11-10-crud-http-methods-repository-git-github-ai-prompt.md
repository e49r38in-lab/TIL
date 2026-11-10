# CRUD와 HTTP 메서드, Repository의 네 가지 뜻, AI 프롬프트 작업 단위

> 날짜: 2026-11-10 · 분야: Web · Git · 개발 습관
> 한 줄: **CRUD는 POST·GET·PUT/PATCH·DELETE로 HTTP 메서드와 1:1 대응하고, Repository는 버전 관리 저장소·Repository Pattern·패키지 저장소·컨테이너 저장소를 모두 가리키는 말이다.**

## 1. CRUD ↔ HTTP ↔ Spring

| CRUD | HTTP | Controller 예시 |
|---|---|---|
| Create | POST | `@PostMapping` |
| Read | GET | `@GetMapping` |
| Update | PUT / PATCH | `@PutMapping` / `@PatchMapping` |
| Delete | DELETE | `@DeleteMapping` |

- SQL: `INSERT` / `SELECT` / `UPDATE` / `DELETE` · 계층: Controller → Service → Repository.

## 2. Repository의 네 가지 얼굴

| 갈래 | 예 |
|---|---|
| Version Control | Local / Remote Repository, Bare Repository, Working Tree, Staging Area |
| Software Architecture | Repository Pattern, DAO, CRUD, Entity, Data Mapper |
| Package Repository | Maven Repository, npm Registry, PyPI |
| Container & Image Repository | Docker Hub, Container Registry |

- Git = 분산 버전 관리 시스템, GitHub = Git 저장소를 호스팅하는 협업 플랫폼 — Commit, Branch, Merge, Clone, Push/Pull, Remote, Pull Request, Fork.

## 3. Claude 토큰 아끼기 — "기획은 한 번에, 구현은 기능 단위로"

| 방식 | 장점 | 단점 |
|---|---|---|
| 기능별 하나씩 | 오류 확인·수정이 쉬움 | 프롬프트와 코드 분석 반복 |
| 관련 기능 묶어서 | 같은 파일을 여러 번 분석하지 않음 | 요구사항이 많으면 누락 가능 |
| 전체 기능 한 번에 | 작업 횟수 감소 | 수정 범위가 커지고 오류 추적 어려움 |

- 예: 우측 상단 알림(Bell)·계정(Account) 아이콘 UI 작업 묶음, 이후 알림 기능·계정 기능은 별도 작업으로.
- 새 요청 메모: Bell 아이콘 클릭 → 공지 목록 팝업, 새 공지 빨간 점, 계정 메뉴(My Profile / Account Settings / Team·Organization / Sign Out), 당장은 DB·알림 시스템까지 만들지 않기.

## 4. 자문자답

1. **Q.** CRUD의 Update는 HTTP에서 어떤 메서드와 짝인가?
   **A.** PUT(전체 수정) / PATCH(일부 수정).
2. **Q.** Claude에게 한 번에 요청할 때의 원칙은?
   **A.** 기획은 한 번에, 구현은 기능 단위로 — 관련 파일은 재사용하고 프로젝트 전체를 매번 분석시키지 않는다.

## 출처 · 근거

- Notion (2026-11-10): 「CRUD」, 「Repository」, 「Git/ GitHub」, 「Claude 토큰 낭비 줄이기」, 「ChatGPT 프롬포트 예시」, 「Bell/Account 수정사항(프롬포트)」, 「[Map]」, 「Learning Log」, 「11/10(Tue)」
