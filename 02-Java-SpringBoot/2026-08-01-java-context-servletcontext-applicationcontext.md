# context(문맥)란 — ServletContext와 ApplicationContext

> 날짜: 2026-08-01 · 분야: Java · Spring
> 한 줄: **context는 "이 코드가 어떤 상황·환경에서 실행되는가"이고, ServletContext는 웹 앱 전체가 공유하는 정보 공간, ApplicationContext는 Spring이 객체(빈)를 관리하는 공간이다.**

## 1. 한 줄 정의

- **context(맥락·문맥)**: 코드가 어떤 상황·배경에서 실행되는지.

## 2. 예시로 보기

```java
int age = 20;
System.out.println(age);          // 그냥 숫자 20

if (age >= 19) {
    System.out.println("성인");   // 문맥이 붙으면 20은 "나이"
}
```

## 3. 웹·Spring에서의 context

| 이름 | 무엇을 담나 |
|---|---|
| **ServletContext** | 웹 애플리케이션 전체가 공유하는 정보 공간 — 사이트 이름, 공통 설정, 전체 사용자가 공유하는 데이터 |
| **ApplicationContext** | Spring이 객체(빈)를 관리하는 공간 — `new MemberService()` 대신 Spring이 만들어 주고 꺼내 쓴다 |

## 4. 내 말로 다시 정리

> 같은 숫자 20도 `if (age >= 19)`라는 문맥 안에서는 "성인인지 아닌지의 나이"가 된다.
> ServletContext는 웹 앱 전체의 공용 게시판, ApplicationContext는 Spring의 빈 보관함이다.

## 5. 자문자답

1. **Q.** ServletContext는 무엇인가?
   **A.** 웹 애플리케이션 전체가 공유하는 정보 공간.
2. **Q.** ApplicationContext가 하는 일은?
   **A.** Spring이 객체(빈)를 만들고 관리하는 공간 — 직접 `new` 하지 않아도 꺼내 쓸 수 있게 한다.

## 출처 · 근거

- Notion (2026-08-01): 「context」
