# HTML 폼·그룹핑·id/class·시맨틱 태그

> 날짜: 2026-05-28 · 분야: HTML (KH 웹 기초 실습)
> 한 줄: **폼은 `form` 안에 `label`+`input`을 쌍으로 두고, `id`는 페이지에서 하나뿐인 이름표, `class`는 여러 요소에 붙이는 이름표다.**

## 1. 한 줄 정의

- **form**: 사용자가 입력하는 영역 전체를 묶는 태그.
- **label**: 입력칸 앞의 이름표. `for` 값과 `input`의 `id` 값을 같게 하면 서로 연결된다.

## 2. 주요 태그·속성

| 구분 | 내용 | 예 |
|---|---|---|
| 입력 타입 | `text`, `password`, `email`, `number` | `<input type="password" id="user-pw">` |
| 버튼 | `button type="submit"` / `type="reset"`, `input type="submit"·"reset"` | `buttons.html` (실습25) |
| 그룹핑 | 블록 `div`, 인라인 `span` | `grouping.html` |
| 구분자 | `id` = 한 페이지에 하나뿐인 고유 이름표 / `class` = 여러 요소가 같이 쓰는 이름 | `id-test.html` (실습33) |
| 시맨틱 태그 | `header`(윗부분) · `nav`(메뉴) · `main`(핵심 내용) · `footer`(아랫부분) | `blog.html` (실습31) |

## 3. 내 말로 다시 정리

> `id`는 출석부의 학번(한 명만), `class`는 같은 반 이름표(여러 명에게 붙음)다.
> `div`는 한 줄을 통째로 차지하는 상자, `span`은 문장 안에 끼워 넣는 작은 상자다.

## 4. 자문자답

1. **Q.** `label for="user-id"`와 `input id="user-id"`를 같게 쓰는 이유는?
   **A.** 이름표(label)를 누르면 연결된 입력칸으로 포커스가 가게 하려고.
2. **Q.** 시맨틱 태그를 쓰면 무엇이 좋은가?
   **A.** `header`/`nav`/`main`/`footer`처럼 이름만 봐도 그 부분의 역할을 알 수 있어 구조가 읽힌다.

## 출처 · 근거

- Google Drive (2026-05-28 수정): `buttons.html`, `signup.html`, `login.html`, `blog.html`, `id-test.html`, `grouping.html`, `ch6-b2-ai-practice.html`, `ch7-b2-ai-practice.html`, `ch8-b1-ai-practice.html`, `portfolio.html`
