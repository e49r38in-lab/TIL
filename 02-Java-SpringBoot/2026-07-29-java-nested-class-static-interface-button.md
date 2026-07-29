# 중첩 클래스와 정적 중첩 인터페이스 — Button·ClickListener

> 날짜: 2026-07-29 · 분야: Java
> 한 줄: **중첩 클래스는 클래스 안에 정의한 클래스이고, `public static interface ClickListener`는 Button 객체 없이도 쓰는 규칙으로 버튼의 클릭 동작을 외부에서 꽂아 준다.**

## 1. 한 줄 정의

- **중첩 클래스(Nested Class)**: 클래스 안에 또 다른 클래스를 정의하는 것. 관련 있는 클래스를 묶거나 외부에서 숨기려고 쓴다.

## 2. 왜 클래스 안에 클래스를 넣나

- **관련 있는 것 묶기**: `Board` 안에 `Comment` — 댓글은 게시글에 붙어 있는 개념.
- **숨기기**: `Computer` 안의 `private class CPU` — 밖에서 `new CPU()` 할 필요 없음.

## 3. Button + ClickListener

```java
public static interface ClickListener {
    void onClick();   // 클릭 동작을 등록시키는 메서드
}

private ClickListener clickListener;                 // 규칙을 따르는 객체를 저장할 공간
public void setOnClickListener(ClickListener c) { this.clickListener = c; }
public void click() { this.clickListener.onClick(); }
```

- 만드는 이유: 바깥 클래스에서 접근을 막고(`private` 필드), `public`이면서 Button 객체 없이 쓸 수 있게 하려고.
- 만들 수 있는 중첩 클래스: 인스턴스 멤버 클래스, 정적 멤버 클래스, 지역 클래스, 익명 클래스.

## 4. 자문자답

1. **Q.** `static`이 붙은 중첩 인터페이스의 장점은?
   **A.** 바깥 클래스의 객체를 만들지 않아도 `Button.ClickListener`처럼 이름을 쓸 수 있다.
2. **Q.** 버튼을 클릭하면 어떤 순서로 실행되나?
   **A.** `click()` → `this.clickListener.onClick()` — 꽂아 둔 클릭 처리 코드가 실행된다.

## 출처 · 근거

- Notion (2026-07-29): 「중첩 클래스(Nested Class)」, 「Button 클래스 click() 메서드」, 「정적 중첩 인터페이스」, 「7/29(Wed)」
