# SQL 집합 연산자 — UNION · UNION ALL · INTERSECT · MINUS

> 날짜: 2026-09-27 · 분야: DB · SQL
> 한 줄: **집합 연산자는 두 개 이상의 SELECT 결과를 하나로 합치거나 비교하는 연산자다.**

## 1. 한 줄 정의

- **set operator(집합 연산자)**: `SELECT` 결과(집합)끼리 합치거나 비교하는 연산자. — "SELECT result A + SELECT result B → one combined result"

## 2. 네 가지 연산자

| SQL | 뜻 | 쉬운 비유 |
|---|---|---|
| `UNION` | 합치고 중복 제거 | A ∪ B |
| `UNION ALL` | 합치고 중복도 유지 | A + B (중복 포함) |
| `INTERSECT` | 양쪽에 모두 있는 것만 | A ∩ B |
| `MINUS` | A에는 있고 B에는 없는 것 | A − B |

```sql
SELECT EMP_NAME FROM EMPLOYEE_KOREA
UNION
SELECT EMP_NAME FROM EMPLOYEE_USA;
```

→ "한국 직원과 미국 직원의 이름을 하나의 결과로 보여 줘."

## 3. 자문자답

1. **Q.** `UNION`과 `UNION ALL`의 차이는?
   **A.** `UNION`은 중복을 제거하고, `UNION ALL`은 중복을 그대로 둔다.
2. **Q.** A에는 있고 B에는 없는 결과는?
   **A.** `MINUS` (A − B).

## 출처 · 근거

- Notion (2026-09-27): 「Set Operator」
