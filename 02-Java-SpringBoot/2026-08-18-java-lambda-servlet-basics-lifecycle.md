# 람다식·DTO 정렬과 Servlet 기초(init·doGet·doPost·destroy)

> 날짜: 2026-08-18 · 분야: Java · Servlet
> 한 줄: **Servlet은 브라우저 요청을 받아 처리하고 응답하는 Java 클래스로, `HttpServlet`을 상속해 `doGet`/`doPost`를 오버라이드한다.**

## 1. 한 줄 정의

- **Servlet**: 웹 서버에서 클라이언트의 요청을 받아 처리하고 응답을 돌려주는 Java 클래스.
- **3가지 기본 기능**: ① 클라이언트 요청 받기 ② DB 연동 등 업무 로직 처리 ③ 처리 결과 응답.

## 2. Servlet의 메서드 생명주기

```java
public class FirstServlet extends HttpServlet {
    @Override public void init() throws ServletException { ... }
    @Override protected void doGet(HttpServletRequest request, HttpServletResponse response) { ... }
    @Override protected void doPost(HttpServletRequest request, HttpServletResponse response) { ... }
    @Override public void destroy() { ... }
}
```

| 요청 API | 응답 API |
|---|---|
| `javax.servlet.http.HttpServletRequest` | `javax.servlet.http.HttpServletResponse` |

## 3. 람다·DTO 메모

- `.collect(Collectors.toList())`, `sorted()` — 람다식으로 목록 정렬·수집
- **DTO(Data Transfer Object)**: 데이터를 옮기기 위한 객체
- 주문 상태 이름: `pending` → `confirmed` → `processing` → `shipped` → `delivering` → `delivered`

## 4. 자문자답

1. **Q.** `doGet`과 `doPost`는 언제 호출되나?
   **A.** 각각 GET 요청과 POST 요청이 들어왔을 때 서블릿 컨테이너가 호출한다.
2. **Q.** Servlet의 세 가지 기본 기능은?
   **A.** 요청 받기, 업무 로직(DB 연동 등) 처리, 결과 응답.

## 출처 · 근거

- Notion (2026-08-18): 「28 lambda expression」, 「Servlet(teacher's made)」, 「6. basic Servlet」, 「8/18(Tue)」
