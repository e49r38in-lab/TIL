# 답변 수정 뒤 앵커로 돌아가기 — `#answer_id`, CommonMark, LIKE 검색

> 날짜: 2026-10-21 · 분야: Spring MVC · JSP
> 한 줄: **답변 등록·수정·추천 뒤 `redirect:/question/detail/{id}#answer_{answerId}`로 리다이렉트하면 브라우저가 그 앵커 위치까지 스크롤한다.**

## 1. 앵커 태그

- **앵커 기능 = `<a>` 태그** — URL 호출 시 원하는 위치로 이동해 주는 태그.
- 답변 하나마다 `<a id="answer_${answer.id}"></a>`처럼 id를 붙인다.
- HTML에서 `#`은 id를 가리킨다 → 주소 끝에 `#answer_42`를 붙이면 그 id 위치로 스크롤.

## 2. 답변 등록·수정·추천 3곳

```java
// 수정한 답변 정보를 DB에 UPDATE 후 detail 화면으로 재요청
return String.format("redirect:/question/detail/%s", answer.getQuestion().getId());
```

- 수정 후: `redirect:/question/detail/%s#answer_%s` — 첫 번째 `%s`=질문 id, 두 번째 `%s`=답변 id.
- 추천: `this.answerService.vote(answer, siteUser);`로 추천인을 DB에 INSERT한 뒤 같은 앵커로 이동.

## 3. CommonMark와 검색

- `commonmark:commonmark:0.21.0` jar — 마크다운을 HTML로 바꾸는 외부 라이브러리.
- `@Component`가 붙은 `CommonUtil`은 스프링 컨테이너가 객체(빈)를 자동으로 만들어 공유.
- 검색: `cb.like(a.get("content"), "%" + kw + "%")` — 답변 내용 LIKE 검색, or 조건으로 질문 목록 조회.

## 4. 자문자답

1. **Q.** 앵커로 답변 위치까지 이동하려면?
   **A.** 답변에 `id`를 붙이고(`answer_${answer.id}`), 리다이렉트 주소 끝에 `#` + 그 id를 붙인다.
2. **Q.** `cb.like(a.get("content"), "%" + kw + "%")`는 무슨 검색인가?
   **A.** 답변 내용에 검색어 `kw`가 들어간 것을 찾는 LIKE 검색.

## 출처 · 근거

- Notion (2026-10-21): 「1.」, 「2.」, 「10/21Wed」
