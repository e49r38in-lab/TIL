# Servlet GET 요청과 PreparedStatement

> 날짜: 2026-08-19 · 분야: Java · Servlet · JDBC
> 한 줄: **HTML form의 `method="get"`은 Servlet의 doGet으로 가고, SQL은 `Statement` 대신 미리 컴파일되는 `PreparedStatement`에 `?` 자리표시자를 넣어 쓴다.**

## 1. 한 줄 정의

- **PreparedStatement**: SQL을 미리 컴파일해 두고 `?` 자리에 값만 바꿔 넣어 실행하는 JDBC 인터페이스.

## 2. Statement vs PreparedStatement

| | Statement | PreparedStatement |
|---|---|---|
| SQL 처리 | 문자열 그대로, 실행할 때마다 새로 컴파일 | 미리 컴파일된 SQL을 DBMS에 전달 → 성능 ↑ |
| 값 넣기 | 문자열 안에 직접 작성 | `?` 플레이스홀더에 값만 바꿔 넣음 |
| 상속 | — | Statement를 상속하므로 기존 메서드 그대로 사용 가능 |

```html
<form action="Login" method="get">
```
→ GET 요청이므로 Servlet의 `doGet`이 받는다.

## 3. 내 말로 다시 정리

> Statement는 부를 때마다 SQL을 처음부터 읽어 컴파일하고, PreparedStatement는 한 번 컴파일한 틀을 두고 값만 갈아 끼운다.

## 4. 자문자답

1. **Q.** PreparedStatement가 Statement보다 나은 점 두 가지는?
   **A.** 미리 컴파일된 SQL을 써서 성능이 좋고, `?`에 값만 넣으면 되니 SQL을 쓰기 쉽다.
2. **Q.** `<form method="get">`으로 보낸 요청은 Servlet의 어느 메서드가 받나?
   **A.** `doGet`.

## 출처 · 근거

- Notion (2026-08-19): 「7.2 Querying member info using PreparedStatement instead of Statement」, 「8/19(Wed)」
