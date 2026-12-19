# 포트폴리오 페이지와 CSS 분리 — style.css를 따로 두기

> 날짜: 2026-06-16 · 분야: HTML · CSS
> 한 줄: **HTML은 구조, CSS는 꾸밈 — portfolio.html의 스타일을 별도 `style.css` 파일로 빼 두고, 다음 날 index.html에서 `<link rel="stylesheet" href="style.css">`로 불러왔다.**

## 1. 한 줄 정의

- **CSS 분리**: HTML 파일 안에 `<style>`로 넣지 않고, 별도 `.css` 파일에 스타일을 적어 HTML에서 `<link rel="stylesheet" href="style.css">`로 불러오는 방식.

## 2. portfolio.html에서 쓴 CSS

| 선택자 | 내용 |
|---|---|
| `header` | `position: sticky; top: 0; z-index: 10;` — 스크롤해도 위에 붙어 있음 |
| `header .inner` | `max-width: 900px; margin: 0 auto; display: flex; justify-content: space-between;` |
| `nav a` | 회색 글씨, `text-decoration: none`, hover 시 색 변경 |
| `.hero` | `display: grid; grid-template-columns: 120px 1fr; gap: 24px;` — 프로필 사진 + 소개 |
| `.hero img` | `width: 120px; height: 120px; object-fit: cover; border-radius: 50%;` — 원형 사진 |

## 3. 내 말로 다시 정리

- 6/16 `portfolio.html`에는 스타일이 `<style>` 안에 들어 있었고, 같은 날 `style.css`를 별도 파일로 저장했다. (이후 `index.html`이 `<link rel="stylesheet" href="style.css">`로 연결)

> 페이지의 뼈대(HTML)와 옷(CSS)을 다른 파일로 나눠 두면 옷만 갈아입힐 때 HTML을 건드리지 않는다.
> 프로필 사진은 `border-radius: 50%`로 동그랗게 자르고, `object-fit: cover`로 비율을 유지한 채 칸을 꽉 채운다.

## 4. 자문자답

1. **Q.** 스크롤해도 헤더가 위에 남아 있게 하는 CSS는?
   **A.** `position: sticky; top: 0;`
2. **Q.** CSS를 별도 파일로 빼는 이유는?
   **A.** 여러 HTML 페이지가 같은 스타일 파일을 함께 쓰고, HTML은 구조만 보이게 하려고.

## 출처 · 근거

- Google Drive (2026-06-16 수정): `portfolio.html`, `style.css`, `Pasted code(1) (2).html`, `클라우드 기술질문 예제 답변.pdf`
