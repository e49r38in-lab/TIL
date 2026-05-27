# HTML 기초 — 제목·문단·링크·이미지·목록·표 태그

> 날짜: 2026-05-27 · 분야: HTML (KH 웹 기초 실습)
> 한 줄: **HTML 문서는 "여는 태그 + 내용 + 닫는 태그"의 짝으로 이루어지고, `href`·`src`·`alt` 같은 속성이 태그의 동작을 정한다.**

## 1. 한 줄 정의

- **HTML (HyperText Markup Language)**: 웹 페이지를 만들기 위한 언어. 웹 페이지는 태그들로 구성된다.
- **태그 작성 문법**: `<태그명 속성="값"> 내용 </태그명>` · 주석은 `<!-- -->`.

## 2. 오늘 실습한 태그

| 태그 | 하는 일 | 오늘 파일 |
|---|---|---|
| `h1`~`h6` | 제목. 숫자가 커질수록 작아지고 중요도가 낮아짐 | `heading.html` (실습5) |
| `p` | 문단 하나 | `paragraph.html` (실습7) |
| `hr` / `br` | 가로 구분선 / 줄바꿈 | `paragraph.html`, `ch1-b1` |
| `a href="..."` | 다른 페이지로 이동하는 링크 | `links.html` (실습9), `ch3-b1` |
| `img` | 이미지 표시 — `src`, `alt`, `width` | `images.html` (실습11) |
| `ul` + `li` | 순서 없는 목록 | `menu.html` (실습13) |
| `ol` + `li` | 순서 있는 목록. `list-style-type`으로 번호 모양 변경 | `ranking.html` (실습15) |
| `table` / `tr` / `th` / `td` | 표 (행·제목칸·내용칸) | `timetable.html` (실습17) |

## 3. 속성 표

| 속성 | 붙는 태그 | 뜻 |
|---|---|---|
| `href` | `a` | 클릭하면 이동할 페이지 경로. **없으면 a 태그는 링크로 동작하지 않는다** |
| `src` | `img` | 이미지 파일이 있는 위치 |
| `alt` | `img` | 이미지를 설명하는 대체 텍스트 |
| `width` | `img` | 너비(픽셀) |
| `list-style-type` | `ol` | 순서 종류(1, 2, 3 …) |

## 4. 내 말로 다시 정리

> 태그는 "이 부분은 제목이야", "이 부분은 목록이야"라고 브라우저에 알려 주는 표지판이다.
> `a`는 `href`라는 목적지가 있어야 링크가 되고, `img`는 `src`(어떤 그림인지)와 `alt`(무엇을 설명하는 그림인지)를 함께 적는다.

## 5. 자문자답

1. **Q.** `<a>` 태그에 `href`가 없으면?
   **A.** 링크 기능을 하지 않는다. `href`가 이동할 목적지(URL·경로)를 지정하는 필수 속성이다.
2. **Q.** `ul`과 `ol`의 차이는?
   **A.** `ul`은 순서가 중요하지 않은 목록, `ol`은 순서가 있는 목록(번호가 붙음)이다.

## 출처 · 근거

- Google Drive (2026-05-27 수정): `index.html`, `heading.html`, `rules.html`, `paragraph.html`, `links.html`, `images.html`, `menu.html`, `ranking.html`, `timetable.html`, `ch1-b1-ai-paractice.html`, `ch3-b1-ai-practice.html`, `portfolio.html`
