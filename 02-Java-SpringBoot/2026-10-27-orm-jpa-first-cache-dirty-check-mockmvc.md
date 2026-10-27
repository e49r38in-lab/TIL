# ORM과 JPA — 1차 캐시·쓰기 지연·변경 감지, MockMvc 테스트

> 날짜: 2026-10-27 · 분야: Spring · JPA
> 한 줄: **JPA는 엔티티를 1차 캐시에서 관리하고, 트랜잭션 커밋 시점의 flush로 쓰기 지연 SQL을 DB에 보내며, 엔티티 값이 바뀌면 변경 감지(dirty checking)로 UPDATE를 만든다.**

## 1. ORM과 JPA

- **ORM**: 객체와 관계형 DB 테이블을 연결해 객체 중심으로 작성하게 해 주는 것. 내부 동작을 알아야 프로젝트가 복잡해질 때 난이도가 올라간다.
- JPA(유럽·요즘 추세) / MyBatis(중국계) — 은행 시스템에서는 두 개를 섞어 쓰기도 한다.
- **하이버네이트** → **스프링 데이터 JPA**로 이어진다.
- `persist`/`save()`, `find`/`findAll()`.

## 2. JPA의 1차 캐시와 flush

| 개념 | 뜻 |
|---|---|
| 1차 캐시 | 엔티티 재사용·관리 — 이미 쓴 정보를 가까이 두고 다시 활용 |
| 세션 | 사용자 상태 유지 — 누가 접속했고 어떤 상태인지 기억 |
| 쓰기 지연 | 트랜잭션을 커밋하기 전까지 SQL을 모아 두는 곳 |
| flush() | 메모리에서 관리하던 변경사항 → SQL로 만들어 DB에 전달·실행 |
| clear() | 1차 캐시 비우기 |

## 3. 변경 감지(Dirty Checking) 테스트

1. 회원 조회 → `changeName("BC")`로 이름 변경
2. 트랜잭션 커밋 → 변경 감지 → UPDATE
3. `entityManager.flush()` → `clear()` → 다시 `findById(2L)` → 이름이 "BC"인지 검증
4. `@DataJpaTest`에는 트랜잭션이 포함되어 있다

```java
public void changeName(String name) {
    this.name = name;   // this.name = 객체의 필드, name = 매개변수
}
```

## 4. 그 밖의 메모

- **MockMvc**로 컨트롤러 테스트
- `@Service`가 붙은 클래스는 스프링 컨테이너가 객체(빈)를 만들어 공유
- `@RestController` vs `@Controller`: Controller는 주로 HTML 화면을, RestController는 데이터(JSON)를 돌려준다
- IntelliJ 프로젝트를 열었을 때 파일 탐색기에서 삭제하면 안 되는 것: 프로젝트 전체 폴더, `src`, `build.gradle`/`pom.xml`, `.git`
- JPA 면접 단골: 1차 캐시란?, 쓰기 지연 공간은?, JPA 엔티티 상태 4가지(생명주기)

## 5. 자문자답

1. **Q.** `entityManager.flush()`는 무엇을 하나?
   **A.** 1차 캐시에 쌓인 변경사항을 SQL로 만들어 DB에 전달·실행한다.
2. **Q.** 변경 감지(dirty checking)란?
   **A.** 영속 상태의 엔티티 값이 바뀐 것을 JPA가 감지해 트랜잭션 커밋 때 UPDATE를 만드는 것.

## 출처 · 근거

- Notion (2026-10-27): 「ORM」, 「노션 정리(TestController)」, 「Member」, 「IntelliJ에서 프로젝트를 열었다면? 파일 탐색기에서 삭제하면 안 되는 것」, 「7교시」, 「10/27(TUE)」
