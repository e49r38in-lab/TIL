# Spring Boot 프로젝트 생성 — Spring Initializr와 Gradle

> 날짜: 2026-08-02 · 분야: Spring Boot
> 한 줄: **Spring Initializr에서 설정만 고르면 기본 폴더·설정 파일이 담긴 Spring Boot 프로젝트가 만들어지고, `build.gradle`에 적은 dependencies를 Gradle이 내려받아 연결한다.**

## 1. 한 줄 정의

- **Spring Boot**: Java로 웹 사이트·서버 프로그램을 빠르게 만들게 해 주는 오픈소스 프레임워크. (Spring + Boot — "귀찮은 준비 과정을 한 번에 묶어 빠르게 시작")
- **Spring Initializr**: Spring Boot 프로젝트 뼈대를 만들어 주는 사이트.
- **Gradle**: 프로젝트에 필요한 라이브러리를 가져오고 빌드·실행까지 관리해 주는 도구.

## 2. Initializr에서 고른 것

| 항목 | 값 |
|---|---|
| Project | Gradle (Groovy) |
| Language | Java |
| Group / Artifact | `com.example` / `shoppingmall` |
| Dependencies | Spring Web, Spring Data JPA, MySQL Driver |

→ Generate → `demo.zip`을 Eclipse에서 **Import Gradle Project**로 가져옴.

## 3. build.gradle의 dependencies

```gradle
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
}
```

Gradle이 저장소에서 라이브러리를 찾아 내려받고 → 프로젝트에 연결 → 실행 준비까지 해 준다.

## 4. 내 말로 다시 정리

> 빈 폴더에 파일을 하나씩 만드는 대신, Initializr가 프로젝트의 기본 골격을 만들어 준다.
> `build.gradle`은 "이 프로젝트에 필요한 부품 목록"이고, Gradle은 그 목록을 보고 부품을 모아 온다.

## 5. 자문자답

1. **Q.** Spring Initializr에서 Dependencies에 고른 세 가지는?
   **A.** Spring Web, Spring Data JPA, MySQL Driver.
2. **Q.** Gradle은 무슨 일을 하나?
   **A.** `build.gradle`의 dependencies에 적힌 라이브러리를 내려받아 연결하고 프로젝트를 빌드·실행할 수 있게 관리한다.

## 출처 · 근거

- Notion (2026-08-02): 「Spring Boot 프로젝트 생성」, 「Spring Boot」, 「Spring Initializr」, 「Gardle」, 「ShoppingMall Backend」, 「준비할거」
