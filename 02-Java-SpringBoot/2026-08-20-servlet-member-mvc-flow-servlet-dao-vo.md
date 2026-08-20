# Servlet → DAO → VO — 요청에서 데이터까지의 흐름

> 날짜: 2026-08-20 · 분야: Java · Servlet
> 한 줄: **`/pro07/member` 요청은 MemberServlet이 받고, MemberDAO가 DB에서 데이터를 꺼내 MemberVO에 담아 돌려주는 순서로 흐른다.**

## 1. 한 줄 정의

- **Servlet**: 요청을 받는 곳(비유하면 사장).
- **DAO (Data Access Object)**: DB에 접근해 데이터를 꺼내고 넣는 곳(직원).
- **VO (Value Object)**: 데이터 한 묶음을 담는 객체(새로 뽑은 직원).

## 2. 흐름

```txt
Client(방문자)
  → http://IP:PORT/pro07/member (request)
  → MemberServlet (Boss)
  → MemberDAO (employee)
  → MemberVO (new employee)
```

- 다음 단계: 요청한 데이터 가져오기, Java 앱에서 `MemberDAO.java`를 어떻게 연결하는지.

## 3. 내 말로 다시 정리

> 주소창의 `/pro07/member`는 Servlet이 받아서, 필요한 데이터는 DAO에게 시키고, DAO가 가져온 한 줄 데이터는 VO에 담겨 온다.

## 4. 자문자답

1. **Q.** Servlet·DAO·VO는 각각 무슨 역할인가?
   **A.** Servlet=요청 받기, DAO=DB 접근, VO=데이터 한 묶음을 담는 객체.
2. **Q.** 클라이언트가 `/pro07/member`를 요청하면 가장 먼저 무엇이 받나?
   **A.** `MemberServlet`.

## 출처 · 근거

- Notion (2026-08-20): 「8/20(Thu)」
