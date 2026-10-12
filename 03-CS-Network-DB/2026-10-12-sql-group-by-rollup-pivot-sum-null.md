# SQL 집계 — GROUP BY · ROLLUP · PIVOT · SUM과 NULL

> 날짜: 2026-10-12 · 분야: DB · SQL
> 한 줄: **GROUP BY는 같은 값끼리 묶어 집계하고, ROLLUP은 소계·총계를, PIVOT은 행을 열로 바꿔 보여 준다.**

## 1. GROUP BY

```sql
SELECT BRANCH, SUM(AMOUNT) AS TOTAL
FROM SALES_LIST
GROUP BY BRANCH;
```

- SELECT에는 GROUP BY에 쓴 컬럼과 집계 함수만 둔다.
- **WHERE**는 그룹으로 묶기 전에 행을 거르고, **HAVING**은 그룹 자체를 거른다.
- 정렬은 ORDER BY — GROUP BY는 순서를 보장하지 않는다.

## 2. ROLLUP — 소계와 총계

```sql
GROUP BY ROLLUP(REGION, PRODUCT)
```

| REGION | PRODUCT | 합계 |
|---|---|---|
| 서울 | 노트북 · 태블릿 | 서울 소계 1,500 |
| 부산 | 노트북 | 부산 소계 700 |
| (총계) | | 2,200 |

UNION ALL로 직접 소계를 붙이지 않아도 계층별 중간 합계·총합이 추가된다.

## 3. PIVOT — 행을 열로

```sql
SELECT * FROM (
    SELECT BRANCH, YYYYMM, AMOUNT FROM SALES_LIST
) PIVOT (
    SUM(AMOUNT) FOR YYYYMM IN ('202301' AS "1월", '202302' AS "2월")
);
```

→ 지점별로 1월·2월 매출이 가로(열)로 펼쳐진다.

## 4. SUM과 NULL

- `SUM(SALES_AMOUNT)`은 "SALES_AMOUNT 컬럼의 합계". **NULL은 0이 아니라 빠진다** — 전부 NULL이면 결과도 NULL.
- NULL을 0으로 계산하려면 `COALESCE(SALES_AMOUNT, 0)`.
- 조건별 합계는 `SUM(CASE WHEN BRANCH = 'A' THEN AMOUNT ELSE 0 END)`.

## 5. 그날의 공부 메모

- SQLD 2과목(활용)을 빠르게 나가야 하고, 기본 부분과 겸용해서 보고 관리구문은 심심할 때 같이 본다.

## 6. 자문자답

1. **Q.** WHERE와 HAVING의 차이는?
   **A.** WHERE는 그룹으로 묶기 전 행 조건, HAVING은 그룹을 묶은 뒤의 그룹 조건.
2. **Q.** SUM에서 NULL은 어떻게 처리되나?
   **A.** 무시된다. 0으로 더하고 싶으면 `COALESCE(컬럼, 0)`을 쓴다.

## 출처 · 근거

- 티스토리 「[SQL] GROUP BY 절 개념과 사용법」(/9, 2026-10-12), 「GROUP BY ROLLUP」(/8), 「[SQL] SUM(SALES_AMOUNT) 읽는 법과 NULL 처리」(/7), 「[SQLD/SQLP] Oracle PIVOT 절 정리」(/5)
- Notion (2026-10-12): 「SQLD」
