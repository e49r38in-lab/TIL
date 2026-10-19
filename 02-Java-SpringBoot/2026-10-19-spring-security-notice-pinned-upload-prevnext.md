# Spring Security와 공지사항 — 상단 고정·파일 업로드·이전/다음글

> 날짜: 2026-10-19 · 분야: Spring · JSP 프로젝트
> 한 줄: **Spring Security는 인증·권한을 담당하는 스프링의 하위 프레임워크이고, 공지사항에서는 세션의 id가 admin일 때만 글쓰기·수정·삭제 버튼을 보여 준다.**

## 1. Spring Security

- 의존성: `implementation 'org.springframework.boot:spring-boot-starter-security'`
- **HttpSecurity**: 보안 규칙을 하나씩 적어 놓는 클래스
- **SecurityFilterChain**: 필터들의 묶음
- **PasswordEncoder**: 비밀번호를 암호문으로 바꾸는 메서드를 가진 인터페이스 → **BCryptPasswordEncoder**로 구현

## 2. 공지사항 — 누구에게 무엇을 보여 주나

| 대상 | 화면·기능 |
|---|---|
| 관리자(`sessionScope.id == 'admin'`) | 글쓰기 버튼, 상세 보기에서 수정·삭제 버튼 |
| 일반 회원 | 로그인 ID 표시, 글 보기 |
| 비회원 | ID 없음, 글 보기만 |

```jsp
<c:if test="${sessionScope.id == 'admin'}">
  <button class="notice-list-write-btn" onclick="location.href='${pageContext.request.contextPath}/notice/NoticeWrite.do'">글쓰기</button>
</c:if>
```

## 3. 공지사항 상단 고정 · 파일

- **상단 고정**: 목록 조회 시 `is_pinned = 1`인 글을 일반 글과 분리해 먼저 조회하고, 빨간 테두리·배경색으로 강조. 작성·수정 화면에서 고정 여부를 체크박스로 선택.
- **COS 라이브러리**로 파일 업로드, 파일 미리보기, 다운로드 기능.
- 상세보기 + 이전글/다음글 탐색.

## 4. 매점 기능 흐름

상품 목록(카테고리 필터·정렬) → 상품 상세 → 장바구니 담기(`sessionScope.cart`) → 결제 → 주문 완료 → 주문 결과.

## 5. 자문자답

1. **Q.** 글쓰기 버튼을 관리자에게만 보이게 하는 조건은?
   **A.** 세션에 저장된 id가 `'admin'`일 때 — `<c:if test="${sessionScope.id == 'admin'}">`.
2. **Q.** 공지사항 상단 고정은 어떻게 구분하나?
   **A.** `is_pinned = 1` 여부로 판별해 일반 글과 분리해 조회하고 목록 상단에 강조 표시한다.

## 출처 · 근거

- Notion (2026-10-19): 「해킹 방지 프로그램_스프링 시큐리티」, 「공지사항 상단 고정, COS 라이브러리 파일 업로드, 파일 미리보기, 다운로드 기능」, 「공지사항 상세보기와 이전글/다음글 탐색 기능」, 「관리자, 일반 회원, 비회원에게 공지사항 화면과 기능」, 「매점」
- Google Drive (2026-10-19 수정): 「MovieBox 프로젝트 발표자료 - 공지사항 & 매점 기능」
