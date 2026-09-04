# HTTP 프로토콜과 Dynamic Web Project — 요청/응답의 전체 흐름

> 날짜: 2026-09-04 · 분야: CS · 네트워크
> 한 줄: **프로토콜은 컴퓨터끼리 대화하는 규칙이고, HTTP는 "요청 → 서버 처리 → 응답"의 왕복이며 Dynamic Web Project는 그 요청을 처리할 동적 웹 앱의 프로젝트 단위다.**

## 1. 한 줄 정의

- **프로토콜(protocol)**: 컴퓨터가 서로 대화할 때 따르는 규칙. (예: "전화"를 "Jeon-Hwa"라고 말하는 식의 약속)
- **HTTP**: 웹에서 클라이언트의 요청과 서버의 응답이 오가는 규칙.

## 2. 오늘 정리한 물음

- HTTP의 전체 흐름
- Dynamic Web Project의 의미
- Synchronous / Asynchronous의 차이
- Servlet ↔ JSP: 요청과 응답을 누가 어디서 처리하는가
- context, `=` vs `+=`, object와 info의 차이

## 3. 내 말로 다시 정리

> 페이지가 통째로 새로 그려지는 것(Whole page new rendering)과 특정 부분만 바뀌는 것은 다르다 — 주소를 바꾸면 다시 요청, 스크립트면 일부만.

## 4. 자문자답

1. **Q.** 프로토콜이란?
   **A.** 컴퓨터끼리 대화하는 규칙.
2. **Q.** Dynamic Web Project는 무엇인가?
   **A.** 요청에 따라 동적으로 결과를 만들어 응답하는 웹 애플리케이션(JSP·Servlet)을 담는 웹 프로젝트.

## 출처 · 근거

- Notion (2026-09-04): 「9/4(Fri)」
