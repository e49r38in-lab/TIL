# 회원가입 폼 검증 — keyup 이벤트로 입력값 검사하기

> 날짜: 2026-07-01 · 분야: JavaScript
> 한 줄: **입력칸마다 `keyup` 이벤트에 검사 함수를 연결해 두고, 검사 함수가 문제가 있으면 오류문구를 보여주고 `false`를 반환한다.**

## 1. 한 줄 정의

- **Validation(입력값 검사)**: 사용자가 입력한 값이 규칙에 맞는지 검사하는 것.

## 2. Register_v3.html의 구조

| 부분 | 하는 일 |
|---|---|
| 화면 | Video Upload 폼 — Title, Game Name(ID), Password, Password Confirm, Category, Gender, Hobby, Motivation |
| `setEventListeners()` | `DOMContentLoaded` 뒤 실행. `getElementById("uName")` 등에 `addEventListener("keyup", validateName)`처럼 검사 함수 연결 |
| 검사 함수 | 입력값을 확인해 문제가 있으면 화면에 오류문구를 보여주고 `false` 반환 |
| 모두 통과 | 최종적으로 `true`면 가입 처리 진행(여기서는 `alert`) |

## 3. 내 말로 다시 정리

> 입력할 때마다(keyup) 검사 함수가 실행되니, 제출 버튼을 누르기 전에 오류를 바로 볼 수 있다.
> "요소 찾기 → 이벤트 연결 → 검사 함수 → 통과하면 처리" 네 단계가 이 파일의 뼈대다.

## 4. 자문자답

1. **Q.** `keyup` 이벤트는 언제 발생하나?
   **A.** 키보드 키를 눌렀다 뗄 때 — 그래서 글자를 입력할 때마다 검사가 실행된다.
2. **Q.** 검사 함수가 `false`를 반환하는 것은 무슨 뜻인가?
   **A.** 그 입력칸에 문제가 있다는 뜻 — 오류문구를 보여주고 가입 처리를 막는다.

## 출처 · 근거

- Google Drive (2026-07-01 수정): `Register_v3.html`
