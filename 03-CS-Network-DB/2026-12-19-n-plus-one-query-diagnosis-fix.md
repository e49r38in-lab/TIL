# N+1 쿼리 — 로그로 찾고, fetch join · @EntityGraph · 배치 페이징으로 고치기

> 날짜: 2026-12-19 · 분야: CS · 데이터베이스 / Spring Data JPA
> 한 줄: **N+1은 느린 쿼리 하나가 아니라 빠른 쿼리 수백 개가 왕복하는 문제이고, SQL 로그에서 같은 모양의 `SELECT`가 반복되는지로 찾고, 연관관계 모양에 맞춰 fetch join·배치 페이징·DTO 프로젝션으로 고친다.**

## 0. 오늘 한 일

- 읽은 글: 「API 하나에 쿼리 300번 — N+1 문제를 로그로 찾고 고치는 법」(퇴근후개발자, 2026-12-18)
  <https://autotack.tistory.com/entry/n-plus-one-query-log-fetch-join>
- 내 프로젝트 `atlas-shop`의 JPA 엔티티와 설정을 직접 확인했다 → 5장.
- ⚠️ 오늘 숫자(312번, 1.8초 → 0.15초 등)는 **글에서 읽은 것**이다. 내가 직접 재현한 수치가 아니고, `atlas-shop`의 쿼리 수도 아직 재지 않았다(10장 TODO).

## 1. 한 줄 정의

- **N+1 문제**: 부모 목록을 쿼리 1번으로 가져온 뒤, 각 부모의 연관 엔티티를 꺼낼 때마다 쿼리가 하나씩 더 나가 **총 1+N번**이 되는 것. 코드에서는 평범한 `for` 문인데, DB 호출은 그 안에서 일어난다.
- **지연 로딩(lazy loading)**: `@ManyToOne(fetch = FetchType.LAZY)`처럼 연관 엔티티를 **실제로 쓰는 순간** 별도 `SELECT`로 가져오는 방식. 그 자체는 정상이고, **반복문 안에서 쓰일 때** N+1이 된다.
- **페치 조인(fetch join)**: JPQL `join fetch`로 부모와 연관 엔티티를 **한 쿼리**로 같이 읽는 것.
- **배치 페이징(batch fetch)**: 지연 로딩이 필요한 엔티티를 모아 `WHERE id IN (...)`으로 **묶음 단위**로 읽는 설정. `hibernate.default_batch_fetch_size`(또는 `@BatchSize`).

## 2. 오늘 읽은 사례 — 120건짜리 목록이 1.8초

| 항목 | 값 |
|---|---|
| 화면 | 주문 목록 120건 |
| 응답 시간 | 1.8초 |
| 슬로우 로그 | 가장 느린 쿼리도 3 ms 미만 |
| 실제로 나간 쿼리 | **312번** — 3 ms × 312 ≈ 0.94초 + 왕복마다 네트워크 시간 |

→ **느린 쿼리는 없었다. 문제는 너무 많은, 빠른 쿼리였다.** "슬로우 로그에 아무것도 없다"는 "쿼리 문제가 없다"가 아니다.

## 3. 찾는 법 — 감이 아니라 로그와 횟수로

1. **SQL 로그를 켠다**
   - Spring/JPA: `spring.jpa.show-sql: true` + `hibernate.format_sql: true`
   - SQLAlchemy: `echo=True`
   - Django: `django.db.backends` 로거를 `DEBUG`
   - 요청을 한 번 보내고 **같은 모양의 `SELECT`가 수십 번 반복되는지** 본다. 그게 N+1이다.
2. **테스트에서 요청당 쿼리 수를 센다**
   - 커서 실행 후크(또는 Hibernate 통계)로 카운터를 달고, `/api/orders?size=120`에 `query_count < 10` 같은 단언을 건다.
   - 글은 성능 테스트보다 **이 테스트를 먼저** 쓰라고 한다. 나중에 누가 다시 지연 로딩으로 되돌려도 테스트가 잡아 주기 때문이다.
3. **APM** (Datadog·Sentry·New Relic)을 쓴다면 "같은 쿼리 120회"가 한 화면에 보인다.

## 4. 고치는 법 — 연관관계 모양에 맞춰 고른다

| 상황 | 해결 | 쿼리 수 (120건 기준) |
|---|---|---|
| 단일 연관 (Order → Member) | JPQL `join fetch` 또는 `@EntityGraph` | 1 |
| **페이징해야 하는 컬렉션** | `default_batch_fetch_size: 100` (`@BatchSize`), SQLAlchemy는 `selectinload` | 120 → 2 |
| 목록 화면에 몇 컬럼만 필요 | 조인 + `group by` DTO 프로젝션 | 1 |
| GraphQL 리졸버 | DataLoader(`batch_load_fn`)로 요청 단위 배치 | 배치당 1 |

- **`@EntityGraph(attributePaths = "member")`**: JPQL을 직접 쓰지 않고 리포지토리 메서드에 붙여 그 연관만 페치 조인으로 가져온다. 하지만 **본질은 join fetch**라서, 컬렉션에 걸면 6장의 행 뻥튀기 문제가 똑같이 생긴다.
- **`default_batch_fetch_size: 100`**: 코드는 안 바꾸고 설정만 바꾼다. Hibernate가 지연 로딩 목록을 모아 `WHERE id IN (...)`을 100개씩 보낸다. 부모 120개면 120번이 아니라 **2번**.

## 5. 내 프로젝트 `atlas-shop`에서 확인한 것

글을 읽다가 말고, 내 `atlas-shop`의 JPA 엔티티를 직접 열어 봤다.

| 엔티티 | 지연 로딩 필드 | 대상 |
|---|---|---|
| `Order` | `member` | Member |
| `OrderItem` | `order`, `product` | Order, Product |
| `OrderStatusHistory` | `order` | Order |
| `CartItem` | `member`, `product` | Member, Product |
| `ProductReview` | `product`, `member` | Product, Member |
| `Payment` | `order` | Order |

- `@ManyToOne(fetch = FetchType.LAZY, optional = false)` 필드가 **모두 9개**다. (컬렉션 `@OneToMany`는 아직 없다.)
- `application.properties`에 `spring.jpa.open-in-view=false`, `spring.jpa.show-sql=false`가 **이미 설정되어 있다**. → 지연 로딩은 트랜잭션 안에서만 동작하고, SQL 로그는 아직 꺼져 있다.
- **아직 쿼리 수는 재지 않았다.** "9개가 LAZY니까 위험하다"는 추측일 뿐이고, 실제로 몇 번 나가는지는 다음에 측정한다(10장).

## 6. 함정 — 왜 슬로우 로그에는 안 잡히나, 페이징이 조용히 깨지는 이유

- **슬로우 로그에 절대 안 보인다**: 쿼리 하나하나는 3 ms로 빠르다. 비용은 쿼리 한 개의 시간이 아니라 **왕복 횟수**에 있다.
- **페이징 + 컬렉션 fetch join은 조용히 깨진다**: 컬렉션을 조인하면 행이 뻥튀기된다. 주문 1건에 상품 5개면 5행. `LIMIT 120`은 **주문 120건**이 아니라 **행 120개**를 자르게 되어 24건만 돌아왔다(글의 사례).
  - Hibernate는 `firstResult`/`maxResults`와 컬렉션 fetch join이 함께 있으면 경고를 남기고 **메모리에서 페이징**한다.
  - 우회: `LIMIT`으로 **id를 먼저** 가져온 뒤 `selectinload`/`IN (...)`으로 엔티티를 읽는다. JPA에서는 컬렉션 fetch join을 빼고 `@BatchSize`/`default_batch_fetch_size`를 쓴다 → 페이징이 DB에서 이뤄진다.
- **`open-in-view=false`인 내 프로젝트**: 지연 로딩은 트랜잭션 안에서만 된다. N+1 해결도 **서비스 경계 안에서** 연관을 다 읽도록 만들어야 한다(컨트롤러에서 꺼내 쓰면 `LazyInitializationException`).
- **검증 방법**: 고치기 전후로 응답 JSON을 비교한다(`assert before_hash == after_hash`). `join`을 `left join`/`outerjoin`으로 바꾸면 상품이 없는 주문이 사라질 수 있다. 캐시된 두 번째 요청이 아니라 **첫 요청**을 잰다. 벽시계 시간이 아니라 **쿼리 수**로 판단한다 — 로컬에서는 312번도 0.2초에 끝날 수 있다.

## 7. 내 말로 다시 정리

식당에서 주문 120건을 한 번에 받아 놓고(쿼리 1번), 주문서를 한 장씩 넘기면서 "이 손님 이름이 뭐지?" "이 주문 상품이 뭐지?"를 매번 창고에 전화해 묻는 것(2 × 120번)이 N+1이다. 전화 한 통은 짧지만 240통이면 점심시간이 다 간다.
고치는 방법도 같은 모양이다. 이름처럼 **한 명당 하나인 관계**는 주문서에 처음부터 같이 적어 받고(fetch join·`@EntityGraph`), 상품처럼 **여러 개일 수 있는 목록**은 번호를 모아 "이 번호들 상품 뭐야?"로 한 번에 묻는다(배치 페이징, `IN`). 목록 화면에 필요한 게 이름 두 칸뿐이라면 아예 그 두 칸만 받아 온다(DTO 프로젝션).
결국 N+1은 DB가 느린 게 아니라 **내가 같은 말을 120번 다시 물은 것**이다.

## 8. 암기 포인트

- N+1 = 1번(부모 목록) + N번(부모마다 자식). 원인은 **`for` 문 안의 지연 로딩**
- 찾기 순서: **SQL 로그 → 요청당 쿼리 수 테스트 → APM**
- 고르기: **단일 연관 → fetch join/`@EntityGraph` · 컬렉션 → 배치 페이징/`IN` · 화면용 → DTO 프로젝션 · GraphQL → DataLoader**
- **컬렉션 fetch join + `Pageable`은 금지** (행 뻥튀기 → `LIMIT`이 엉뚱한 단위로 잘림)
- 판단 기준은 **쿼리 수**, 검증은 **첫 요청**의 응답 JSON 비교
- `default_batch_fetch_size: 100` → 부모 120건이 120쿼리에서 **2쿼리**로

## 9. 자문자답

1. **Q.** 슬로우 로그를 봤는데 느린 쿼리가 하나도 없다. 성능 문제가 없는 건가?
   **A.** 아니다. N+1은 쿼리 하나하나는 빨라서 슬로우 로그에 안 잡힌다. **요청당 쿼리 수**를 세어 같은 모양의 `SELECT`가 반복되는지 봐야 한다.

2. **Q.** 주문 목록을 `Pageable`로 페이징하는데 `join fetch`로 상품(컬렉션)까지 가져오면 왜 안 되나?
   **A.** 컬렉션 조인은 주문 1건을 상품 수만큼 행으로 늘린다. `LIMIT 120`이 주문이 아니라 행을 자르게 되어 반환 건수가 줄고, Hibernate는 메모리 페이징으로 떨어진다. 이때는 id를 먼저 페이징하고 배치 페이징/`IN`으로 상품을 읽는다.

3. **Q.** `@EntityGraph(attributePaths = "member")`는 JPQL을 안 써도 되는 마법인가?
   **A.** 아니다. 그 연관을 fetch join으로 가져오게 해 주는 편의 문법이다. 단일 연관에는 통하지만, 컬렉션에 걸면 join fetch와 같은 행 뻥튀기 문제가 생긴다.

## 10. 아직 모름 / 다음에 볼 것

- ❓ `atlas-shop` 주문 목록의 실제 쿼리 수: 한 페이지에 주문이 몇 건이고, 쿼리가 몇 번 나가는가? (`hibernate.generate_statistics=true`, `spring.jpa.show-sql=true`로 **첫 요청** 측정)
- ❓ `open-in-view=false` 상태에서 주문 목록 쿼리 수 테스트(`/api/orders?size=120`에 `query_count < 10` 같은 단언) 추가
- ❓ `Order.member`에 `@EntityGraph(attributePaths = {"member"})` vs `OrderItem.product`에 `default_batch_fetch_size`를 실제 수치로 비교
- ❓ 페이징 함정 재현: 컬렉션 fetch join + `Pageable` vs `@BatchSize` — 반환 주문 수와 행 수 확인
- ❓ 글의 수치(312쿼리, 1.8초 → 0.15초)는 내 프로젝트 측정값이 아니다. 내 수치를 내서 다시 쓰기

---

### 참고
- 「API 하나에 쿼리 300번 — N+1 문제를 로그로 찾고 고치는 법」, 퇴근후개발자 (2026-12-18) — <https://autotack.tistory.com/entry/n-plus-one-query-log-fetch-join>
- 확인한 내 코드: `atlas-shop/src/main/java/com/atlas/shop/{order,cart,review,payment}/*.java`, `atlas-shop/src/main/resources/application.properties`
- 이전 노트: [인덱스·실행계획·조인](2026-12-17-db-index-explain-join.md) · [EXPLAIN 읽는 순서와 3함정](2026-12-18-explain-reading-order-index-traps.md) · [로드맵](README.md)
