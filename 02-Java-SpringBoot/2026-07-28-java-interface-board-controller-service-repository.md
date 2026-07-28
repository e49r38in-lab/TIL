# 인터페이스와 게시판 3단계 구조 — Controller → Service → Repository

> 날짜: 2026-07-28 · 분야: Java
> 한 줄: **Controller(요청 받아 결정)·Service(업무 규칙)·Repository(저장/조회)로 나누고, Service가 구현체가 아닌 인터페이스 타입으로 Repository를 들면 저장 방식을 바꿔도 Service/Controller를 고치지 않는다.**

## 1. 한 줄 정의

- **인터페이스**: 구현 없이 "무엇을 할 수 있는지"만 정해 둔 규칙. 클래스가 `implements`로 구현한다.
- **3단계 구조**: `Controller → Service → Repository` 호출 순서.

## 2. 게시판 예제의 세 역할

| 역할 | 하는 일 | 학습 예제에서 |
|---|---|---|
| Controller | 요청을 받아 어떤 기능을 실행할지 결정 | `main`에서 직접 호출 |
| Service | 업무 규칙(Business Logic) 처리 | 제목이 비었는지 검사, 결과 메시지 결정 |
| Repository | 실제로 데이터 저장·조회 | DB 대신 배열에 저장 |

- `Board` 클래스: 생성자로 `title`, `content`, `author`, `date`를 받아 `this.title = title;`처럼 저장. `this` = "현재 만들어지고 있는 객체 자신".
- `Service`가 `private BoardRepository repository;`처럼 **인터페이스 타입**으로 저장소를 들고 있으면, 배열 저장 → DB 저장으로 바뀌어도 새 구현 클래스만 갈아 끼우면 된다.

## 3. 추상 클래스 예제 (Employee Salary System)

- `abstract class Employee` — 이름, 사번, 부서, 급여 계산 규칙
- `FullTimeEmployee`(기본급+성과급) / `ContractEmployee`(시급×근무시간)이 `extends Employee`
- `calculateSalary()`를 각자 오버라이딩, `Employee[] employees`로 함께 관리(다형성)

## 4. 자문자답

1. **Q.** Repository를 구현체(`MemoryBoardRepository`)가 아니라 인터페이스 타입으로 들면 무엇이 좋은가?
   **A.** 저장 방식이 바뀌어도 새 구현 클래스만 바꿔 끼우면 되고 Service·Controller 코드는 고치지 않는다.
2. **Q.** 추상 클래스·상속·오버라이딩·다형성은 급여 예제에서 각각 어디에 있나?
   **A.** `abstract class Employee` / `extends Employee` / `calculateSalary()` 오버라이딩 / `Employee[] employees` 배열.

## 출처 · 근거

- Notion (2026-07-28): 「기초 객체지향 프로그래밍(OOP) _ Board 클래스」, 「Interface」, 「Employee Salary System」, 「🛠️ Java 게시판 구현 학습 내용」, 「인터페이스 학습 예제 목록(예제 1~8)」
