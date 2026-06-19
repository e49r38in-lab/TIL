# DOMContentLoaded·생성자 함수·버튼 클릭으로 숨은 영역 보여주기

> 날짜: 2026-06-19 · 분야: JavaScript
> 한 줄: **JS는 `DOMContentLoaded` 이후에 요소를 찾고, `addEventListener("click", ...)`으로 이벤트를 연결하며, 생성자 함수 `new Content(...)`로 데이터를 객체로 만든다.**

## 1. 한 줄 정의

- **DOMContentLoaded**: 브라우저가 HTML 태그를 다 읽은 뒤 실행되는 이벤트.
- **생성자 함수**: `function Content(title, platform, views) { this.title = title; ... }` — `new`로 부르면 그 모양의 객체가 하나 만들어진다.

## 2. 코드 흐름 (Content_Analytics)

1. HTML: `<button id="contentBtn">Content Analytics</button>`, `<div id="videoInfo" style="display:none;">`
2. JS: `DOMContentLoaded` → `getElementById("contentBtn")`, `getElementById("videoInfo")`
3. 버튼 클릭 → `page.style.display = "block"` → 숨은 영역이 보임
4. `video1.title`·`platform`·`views`·`isHit()` 값을 `innerText`로 화면에 씀

## 3. 생성자 함수에 붙인 기능

- `getTheme()`: 플랫폼이 `YouTube`면 `#ff0000`, `TikTok`이면 `#00f2ea`, 그 밖은 `#833ab4`
- `isHit()`: 조회수 10,000 이상이면 "🔥 대박 콘텐츠!", 아니면 "🌱 성장 중..."
- 배열 `myContents`에 `new Content(...)` 3개를 담고 `forEach`로 카드(`div.content-card`)를 만들어 `appendChild`

## 4. 내 말로 다시 정리

> 데이터를 객체로 만들어 배열에 담아 두면, 화면에 뿌리는 코드는 `forEach` 한 번으로 끝난다.
> 이벤트는 "언제 실행할지"를 정하고, 생성자 함수는 "데이터가 어떤 모양인지"를 정한다.

## 5. 자문자답

1. **Q.** `display: none`인 `div`를 보이게 하려면?
   **A.** `page.style.display = "block"`(또는 원래 쓰던 display 값)으로 바꾼다.
2. **Q.** `new Content(...)`로 만든 객체를 화면에 그릴 때 쓴 배열 메서드는?
   **A.** `forEach` — 배열의 각 요소마다 카드 요소를 만들어 붙였다.

## 출처 · 근거

- Google Drive (2026-06-19 수정): `Content_Analytics.html`, `Content_Analytics.js`, `Content_Analyics.css`, `index.html`, `script.js`
