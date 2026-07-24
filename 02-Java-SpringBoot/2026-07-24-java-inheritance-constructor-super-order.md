# 상속에서 생성자 호출 순서 — super(name)

> 날짜: 2026-07-24 · 분야: Java
> 한 줄: **자식 생성자에서 `super(name);`을 부르면 부모 생성자가 먼저 실행되어 부모의 필드가 초기화된 뒤 자식 객체가 완성된다.**

## 1. 한 줄 정의

- **super**: 부모(슈퍼) 클래스의 생성자·멤버를 가리키는 키워드. `super(name);`은 부모 생성자 호출.

## 2. 코드

```java
class Unit {
    String name;
    int hp;
    public Unit(String name) { this.name = name; }
}

public class Marin extends Unit {
    public Marin(String name) {
        super(name);   // 부모 Unit 생성자 호출
    }
}
```

- `new Marin("Marine")` → `Marin` 생성자 → `super(name)` → `Unit` 생성자 순서.
- `class Marin extends Unit` = "Marin은 Unit의 자식 클래스" — `name`, `hp`를 물려받는다.

## 3. 내 말로 다시 정리

> 자식이 만들어지기 전에 부모가 먼저 만들어져야 한다. `super(name)`이 그 순서를 보장한다.

## 4. 자문자답

1. **Q.** `Marin(String name)`에서 `super(name);`이 하는 일은?
   **A.** 부모 `Unit`의 생성자 `Unit(String name)`을 호출해 `name`을 초기화한다.
2. **Q.** `extends`는 무슨 뜻인가?
   **A.** extends 뒤의 클래스를 상속한다 — 이 클래스가 그 클래스의 자식이라는 표시.

## 출처 · 근거

- Notion (2026-07-24): 「17 Inheritance Relationship - Constructor Call and Execution Order」, 「Marin」, 「16Inheritance and Access Modifiers」, 「7/24(Fri)」
