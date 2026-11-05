# Spring Boot DataSource 오류 — 'url' attribute is not specified

> 날짜: 2026-11-05 · 분야: Spring Boot · MySQL
> 한 줄: **`Failed to configure a DataSource: 'url' attribute is not specified...`는 MySQL 드라이버는 있지만 `application.properties`에 접속 정보가 없어서 나는 오류다.**

## 1. 오류 문구

```txt
Failed to configure a DataSource:
'url' attribute is not specified and no embedded datasource could be configured.

Reason: Failed to determine a suitable driver class
```

→ 프로젝트에는 MySQL 드라이버(`mysql-connector-j`)가 있지만 **DB 접속 정보가 설정되지 않은 것**.

## 2. 해결 — application.properties

경로: `src/main/resources/application.properties`

```properties
spring.application.name=project-flow

# MySQL 연결 설정
spring.datasource.url=jdbc:mysql://localhost:3306/focus_flow?serverTimezone=Asia/Seoul&characterEncoding=UTF-8
spring.datasource.username=root
spring.datasource.password=본인의_MySQL_비밀번호

# MySQL 드라이버
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# JPA 설정
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

## 3. MySQL 서버 확인

```bash
mysql -u root -p

CREATE DATABASE focus_flow
DEFAULT CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
```

## 4. 자문자답

1. **Q.** 이 오류가 나는 가장 흔한 이유는?
   **A.** `application.properties`에 `spring.datasource.url` 같은 접속 정보가 없기 때문.
2. **Q.** MySQL 접속 주소에서 `serverTimezone=Asia/Seoul`은 무엇을 정하나?
   **A.** DB 연결 시 사용할 시간대를 서울로 지정한다.

## 출처 · 근거

- Notion (2026-11-05 KST 기록): 「Spring Boot 애플리케이션이 MySQL 데이터베이스 연결 설정을 찾지 못해서 실행에 실패한 상황」, 「Log」
