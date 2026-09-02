# JSP 기본 구조 — request·EL·JSTL로 입력 받아 출력하기

> 날짜: 2026-09-02 · 분야: JSP
> 한 줄: **JSP는 "HTML form 입력 → `request`로 서버 전달 → Java/JSP 처리 → EL(`${}`)·JSTL로 결과 출력" 순서로 동작한다.**

## 1. 한 줄 정의

- **request**: 브라우저가 보낸 값을 서버(JSP)에서 받는 내장 객체 — `request.getParameter(...)`
- **EL (Expression Language)**: `${text}`처럼 JSP에서 값을 바로 출력하는 문법.
- **JSTL**: JSP에서 반복·조건·문자열 처리를 태그로 하는 태그 라이브러리 — `<c:forEach>`, `<c:if>`, `fn:replace`, `fn:split`, `fn:length`, `<c:set>`.

## 2. 문장 분석기 실습에서 쓴 것

| 하고 싶은 것 | JSP/JSTL |
|---|---|
| 입력한 문장 다시 보여 주기 (입력칸 유지) | `<input value="${text}">` — request에서 얻은 값을 value에 다시 설정 |
| 총 글자 수 | `${fn:length(text)}` |
| 공백을 밑줄로 바꾸기 | `${fn:replace(text, ' ', '_')}` |
| 단어로 나누기 + 반복 | `<c:forEach var="keyword" items="${fn:split(전체문자열, 구분자)}">` |
| 키워드 강조 | CSS `.highlight { color: red; font-weight: bold; }` |

## 3. 내 말로 다시 정리

> 사용자가 form에 쓴 문장은 request에 실려 서버로 오고, JSP는 그 값을 EL과 JSTL로 꺼내 화면에 다시 그린다.

## 4. 자문자답

1. **Q.** `request.getParameter()`는 왜 필요한가?
   **A.** HTML form에서 입력한 값을 서버(JSP) 안으로 가져오려고.
2. **Q.** `fn:split`과 `<c:forEach>`는 함께 어떻게 쓰나?
   **A.** `fn:split`으로 문자열을 조각 목록으로 나누고, `<c:forEach>`로 그 목록을 하나씩 돌며 출력한다.

## 출처 · 근거

- Notion (2026-09-02): 「9/2(Wed)」
