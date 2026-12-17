# EXPLAIN 읽는 순서와 '인덱스가 안 타는' 3함정 — 내 손으로 재현해 보기

> 날짜: 2026-12-18 · 분야: CS · 데이터베이스(MySQL/InnoDB)
> 한 줄: **인덱스가 있는데 안 타는 건 대부분 "컬럼을 가공했거나, 타입이 달랐거나, 복합 인덱스의 왼쪽 컬럼을 건너뛰었기" 때문이고, 이 셋은 EXPLAIN의 `key`·`type`·`Extra`로 구분된다.**

## 0. 오늘 한 일

- 읽은 글: 「MySQL 인덱스가 안 타는 이유 — EXPLAIN 실행 계획 읽는 순서와 함정」(퇴근후개발자, 2026-12-16)
  <https://autotack.tistory.com/entry/mysql-explain-index-not-used-guide>
- 직접 해 본 것: 20만 건짜리 `orders` 테이블을 만들어 인덱스 유무·조건 형태별로 **실행 계획과 응답 시간을 비교**했다.
  - 이 작업 환경에는 MySQL이 없어 **SQLite(`EXPLAIN QUERY PLAN`)로 같은 원리를 재현**했다. MySQL 고유 컬럼(`type`/`key`/`rows`/`Extra`)의 의미는 글에서 정리했고, 실제 수치 비교는 SQLite 기준이다. → 6장에 차이를 적었다.

## 1. 한 줄 정의

- **`EXPLAIN`**: DB가 그 쿼리를 **어떤 접근 방식으로(type), 어떤 인덱스로(key), 몇 행이나 읽을 것 같은지(rows)** 미리 보여주는 계획표. "느린 이유"를 감이 아니라 표로 확인하는 도구다.
- **슬로우 로그**: `long_query_time`을 넘긴 쿼리를 자동으로 남기는 기록. **느린 쿼리를 찾는 1단계**는 감으로 잡는 게 아니라 이걸 켜는 것이다.
- **`EXPLAIN ANALYZE`**: 예상이 아니라 **실제 실행 시간·실제 행 수**를 보여준다. `rows`는 추정치라서 틀릴 수 있다.

## 2. EXPLAIN 읽는 순서 (MySQL 8.0)

| 컬럼 | 보는 법 |
|---|---|
| `type` | 접근 방식. `ALL`이면 풀스캔, `ref`/`range`/`eq_ref`면 인덱스 사용 |
| `key` | 실제로 선택된 인덱스. **`NULL`이면 인덱스를 못 쓴다** |
| `rows` | 읽을 것으로 예상하는 행 수 (적을수록 좋음) |
| `filtered` | 그중 조건에 맞는 비율(%) |
| `Extra` | `Using filesort`·`Using temporary` = 정렬·임시테이블 비용, `Using index` = 커버링 |

`type` 좋고 나쁨 순서: `system > const > eq_ref > ref > range > index > ALL`
→ 여기서 **`index`는 '인덱스 풀스캔'** 이라 이름만 인덱스다. 인덱스 전체를 읽으므로 `ALL`과 크게 다르지 않다.

## 3. 재현 실험 — 20만 건에 인덱스 하나만 바꿔 보기

환경: SQLite 3 (Python `sqlite3`), `orders` 200,000행 (`user_id` 5,000종·`status` 2종·`created_at` 12개월)

| # | 쿼리 조건 | 실행 계획 | 시간 |
|---|---|---|---|
| A | 인덱스 **없음**: `user_id='42' AND status='PAID' ORDER BY created_at DESC` | `SCAN orders` + `USE TEMP B-TREE FOR ORDER BY` | 9.71 ms |
| B | **`(user_id, status, created_at)` 인덱스 생성** 후 같은 쿼리 | `SEARCH ... USING INDEX idx_user_status_created (user_id=? AND status=?)` | **0.11 ms** |
| C | 복합 인덱스의 **선행 컬럼을 건너뜀**: `status='PAID' AND created_at>='2026-12-01'` | `SCAN orders` + `USE TEMP B-TREE FOR ORDER BY` | 13.20 ms |
| D | **컬럼 가공**: `WHERE date(created_at)='2026-12-16'` | `SCAN orders` | 0.38 ms |
| E | 범위 조건으로 바꿈: `created_at>='2026-12-16 00:00:00' AND created_at<'2026-12-17'` | `SCAN orders` (인덱스가 `created_at` 단독으로는 없어서) | 0.09 ms |

읽은 것:
- **B가 A의 약 90배 빠르다.** 같은 쿼리, 인덱스 하나 차이다.
- **C**: 인덱스가 있는데도 `status`만으로 시작하니 못 쓴다. 왼쪽 접두 규칙이 말이 아니라 실제 동작이다.
- **D**: `date(created_at)`처럼 컬럼을 함수로 감싸면 인덱스 정렬이 무의미해져 풀스캔이 된다. 반드시 **범위 비교**로 바꾼다.
- **E는 왜 아직 SCAN인가**: `created_at`이 복합 인덱스의 **세 번째** 컬럼이라 단독 조건으로는 못 쓴다. 이 조건을 자주 쓴다면 `(created_at)` 또는 `(status, created_at)` 인덱스가 따로 필요하다 → **쿼리 패턴을 보고 인덱스 순서를 정한다**는 결론.
- ⚠️ 시간 값은 캐시 상태 때문에 절대 성능이 아니라 **같은 조건 안에서의 상대 비교**로만 봐야 한다. 판단 근거는 시간보다 **실행 계획(SCAN vs SEARCH)** 이다.

## 4. 내 말로 다시 정리

인덱스는 **사전**이다. 사전은 낱말이 가나다순으로 정렬돼 있어서 'ㅅ'을 펴면 바로 찾지만, "이 낱말의 세 번째 글자가 ㅇ인 것" 같은 조건으로 찾으라고 하면 결국 처음부터 다 넘겨야 한다.
함수로 컬럼을 감싸는 게 딱 그 경우다 — `date(created_at)`은 **행마다 새로 계산한 값**이라 사전의 정렬과 아무 관계가 없어진다.
복합 인덱스의 왼쪽 컬럼을 건너뛰는 것도 같다. `(성, 이름)` 순으로 꽂힌 사전에서 **이름만으로** 찾는 셈이다.
결국 인덱스는 **"조회하는 모양 그대로" 만들었을 때만** 값을 한다.

## 5. 암기 포인트

- 느린 쿼리 잡는 순서: **슬로우 로그 → EXPLAIN(`type`·`key`) → 3함정 점검**
- 3함정: **컬럼 가공 / 타입 형변환 / 선행 컬럼 누락**
- `key`가 `NULL` → 후보에도 못 든 것. `key`는 있는데 `type: ALL` → 비용이 커서 옵티마이저가 포기한 것
- `type` 순서: `system > const > eq_ref > ref > range > index > ALL`
- 가공 → 범위로: `DATE(created_at) = '2026-12-16'` ❌ → `created_at >= '2026-12-16 00:00' AND < '2026-12-17 00:00'` ✅

## 6. SQLite로 재현하면서 확인한 차이 (MySQL과 다른 점)

| 항목 | MySQL | SQLite (오늘 실험) |
|---|---|---|
| 계획 출력 | `type`·`key`·`rows`·`filtered`·`Extra` | `SCAN`/`SEARCH ... USING INDEX`/`USE TEMP B-TREE` 만 |
| 커버링 표시 | `Extra: Using index` | `USING COVERING INDEX` (일반 인덱스와 구분해서 표시) |
| 타입 불일치 (`user_id=42`, 컬럼은 TEXT) | **형변환으로 인덱스 무효** (3함정 중 하나) | `user_id`가 TEXT라도 `42`를 TEXT로 맞춰 비교해서 **인덱스를 그대로 사용** (0.02 ms, COVERING INDEX) |
| `SELECT *` | 커버링 불가 | 인덱스만으로 20건을 추리면 인덱스 사용 가능 |

→ **타입 형변환 함정은 오늘 실험으로 재현하지 못했다.** SQLite는 컬럼 타입에 맞춰 값을 바꿔 비교하기 때문이다. 이건 MySQL에서 직접 확인해야 한다(7장 TODO).

## 7. 자문자답

1. **Q.** 인덱스를 걸었는데 `type: ALL`이고 `key`도 `NULL`이다. 무엇부터 보나?
   **A.** 컬럼 가공(함수·연산) → 타입 형변환 → 복합 인덱스 선행 컬럼 누락 순서로 본다. 셋 다 `key`가 `NULL`로 나오는 대표 원인이다.

2. **Q.** 오늘 실험 E에서 범위 조건으로 바꿨는데도 SCAN이 나온 이유는?
   **A.** `created_at`이 복합 인덱스의 세 번째 컬럼이라 단독으로는 정렬을 못 쓰기 때문이다. 범위 조건으로 바꾸는 것과 그 컬럼으로 시작하는 인덱스를 갖는 것은 별개 문제다.

3. **Q.** `EXPLAIN`의 `rows`가 실제와 다를 수 있는 이유는?
   **A.** `rows`는 통계 정보를 바탕으로 한 **추정치**라서, 통계가 오래되면 틀어진다. `ANALYZE TABLE`로 갱신하고, 정확한 값은 `EXPLAIN ANALYZE`(실제 실행)로 본다.

## 8. 아직 모름 / 다음에 볼 것

- ❓ **MySQL에서 직접** 세 함정 재현하기 (특히 `user_id` VARCHAR에 숫자 `42`를 넣는 형변환 함정) — 노트북에 MySQL 설치 또는 Docker
- ❓ 커버링 인덱스가 `Extra: Using index`로 바뀌는지 **내 프로젝트(atlas-shop·mymatzip)에서** 확인
- ❓ `ANALYZE TABLE` 후 `rows`가 어떻게 바뀌는지 (통계 추정 방식)
- ❓ 블로그 62번 글의 `wishlist` 쿼리에 `(member_id, product_id)` 인덱스를 걸었을 때 `EXPLAIN` 전후 비교 — 다음 커밋에 적용 1건으로

---

### 참고
- 「MySQL 인덱스가 안 타는 이유 — EXPLAIN 실행 계획 읽는 순서와 함정」, 퇴근후개발자 (2026-12-16) — <https://autotack.tistory.com/entry/mysql-explain-index-not-used-guide>
- MySQL 8.0 Reference Manual — Optimization, `EXPLAIN` Output
- 이전 노트: [인덱스·실행계획·조인](2026-12-17-db-index-explain-join.md) · [로드맵](README.md)
