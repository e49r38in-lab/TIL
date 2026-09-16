# OAuth 로그인 vs 회원가입, Controller·Service·DAO, JSON 응답

> 날짜: 2026-09-16 · 분야: Servlet · Spring · DB
> 한 줄: **OAuth(카카오 로그인)는 회원가입을 대체하는 게 아니라 계정을 얻는 방법을 바꾸는 것이고, 요청은 Controller → Service → DAO 순서로 처리되며 응답은 `PrintWriter`로 JSON을 써서 보낸다.**

## 1. 한 줄 정의

- **OAuth 2.0**: 비밀번호를 직접 주지 않고 다른 서비스(카카오·구글·네이버 등)의 승인으로 로그인하는 방식.
- **Controller / Service / DAO**
  - Controller: "이 요청이 어디로 가야 하지?"
  - Service: "이 요청을 어떻게 처리하지?"
  - DAO: "DB에서 데이터를 어떻게 가져오고 저장하지?"

## 2. 회원가입 vs 카카오 로그인 흐름

| | 흐름 |
|---|---|
| 일반 회원가입 | 사용자 → 가입 폼 작성 → 내 서버 → 내 DB → 계정 생성 |
| 카카오 로그인 | 사용자 → "Login with Kakao" → 카카오 → 사용자 승인 → 내 서버가 카카오 정보 받음 → 로그인 |

- 첫 카카오 로그인: "이 카카오 사용자가 우리 DB에 있나?" 확인.

## 3. JSON 응답 코드

```java
PrintWriter out = response.getWriter();   // 응답에 글자를 쓰는 '붓'
JSONObject jsonResponse = new JSONObject();
jsonResponse.put("reply", reply);         // 키 값이 reply → 화면 JS에서 꺼내 쓰기 쉬움
out.write(jsonResponse.toJSONString());   // JSON 객체를 문자열로 바꿔 보냄
```

- 오류가 나면 `HTTP 500 error response`가 클라이언트로 간다.
- 같은 날 메모: MySQL **Workbench**, **query**, **schema**, **execute** 같은 단어가 낯설어서 확인 — MySQL Workbench는 MySQL을 다루는 화면 도구다.

## 4. 자문자답

1. **Q.** OAuth는 회원가입을 대신하나?
   **A.** 아니다. 회원가입 자체를 바꾸는 게 아니라 "계정을 얻고 로그인하는 방법"을 바꾼다.
2. **Q.** Controller·Service·DAO는 각각 무엇을 묻고 답하나?
   **A.** Controller="어디로?", Service="어떻게 처리?", DAO="DB에서 어떻게 가져오고 저장?".

## 출처 · 근거

- Notion (2026-09-16 KST 기록): 「9/16(Wed)」, 「9/14(Mon)」
