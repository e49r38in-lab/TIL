# Spring Web 의존성·포트 확인·SBB layout.html 공통 틀

> 날짜: 2026-10-16 · 분야: Spring Boot
> 한 줄: **`build.gradle`에 `spring-boot-starter-web`(과 thymeleaf)을 넣어야 웹을 만들 수 있고, layout.html은 여러 페이지가 함께 쓰는 부모 틀, 각 페이지는 그 안에 들어가는 자식이다.**

## 1. Spring Web 의존성

```gradle
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter'
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-thymeleaf'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
}
```

- `build.gradle` = Spring Boot 프로젝트에 필요한 재료와 도구를 관리하는 설정 파일.

## 2. 사용 중이지 않은 포트 찾기

```bash
netstat -ano | findstr LISTENING    # 지금 듣고 있는 포트 목록
netstat -ano | findstr :8090        # 8090 포트만 확인
```

## 3. SBB layout.html — 부모와 자식

- **layout.html**: 모든 페이지가 공통으로 쓰는 틀(SBB 로고·상단 메뉴·자식 페이지가 들어갈 자리).
- **question_list.html**: 그 틀 안에 들어가는 실제 내용.
- 내비게이션 바는 **Bootstrap**을 이용해 만들었다.

## 4. 패키지 구조

- `com.example.sbb` 메인 클래스의 패키지 밖에 엔티티·컨트롤러를 두면 **Spring Boot 자동 탐색 범위에서 벗어난다** (메인 클래스의 하위 패키지에 두자).

## 5. 자문자답

1. **Q.** 포트가 비어 있는지 확인하는 명령은?
   **A.** `netstat -ano | findstr :8090` — 결과가 없으면 비어 있다.
2. **Q.** layout.html과 question_list.html의 관계는?
   **A.** layout.html이 공통 틀(부모), question_list.html이 그 안에 들어가는 내용(자식).

## 출처 · 근거

- Notion (2026-10-16): 「Spring Web 의존성」, 「사용 중이지 않은 포트 찾기」, 「부모와 자식 관계 이해하기」, 「내비게이션 바(Navigation Bar) 코드」, 「패키지 구조」, 「실제 개발 순서」, 「10/16(Fri)」
