# 버튼 클릭 → 변수 차감 → 화면 갱신 (game.html / game.js)

> 날짜: 2026-06-26 · 분야: JavaScript
> 한 줄: **`onclick="attack()"`으로 JS 함수를 부르고, 함수 안에서 변수를 바꾼 뒤 `document.getElementById(...).innerText`로 화면에 다시 쓴다.**

## 1. 한 줄 정의

- **onclick**: 버튼을 클릭했을 때 실행할 함수 이름을 적는 HTML 속성.

## 2. 코드 두 조각

```html
<button onclick="attack()">공격</button>
<div id="hp">HP: 100</div>
<script src="game.js"></script>
```

```js
let hp = 100;

function attack(){
  let damage = math.evaluate("10 * 1.5");
  hp = hp - damage;
  document.getElementById("hp").innerText = "HP: " + hp;
}
```

## 3. 내 말로 다시 정리

> 버튼은 "공격"이라는 신호만 보내고, 실제로 hp를 줄이는 건 game.js의 `attack()` 함수다.
> 변수 값을 바꾼 뒤 `innerText`에 다시 넣어야 화면의 HP가 바뀐다.

## 4. 자문자답

1. **Q.** `attack()` 안에서 화면의 HP 글자를 바꾸는 줄은?
   **A.** `document.getElementById("hp").innerText = "HP: " + hp;`
2. **Q.** 이 코드를 그대로 실행하면 생길 문제는?
   **A.** `math.evaluate(...)`를 쓰지만 `math` 객체를 불러오거나 정의한 곳이 없어 `attack()`을 누르면 ReferenceError가 난다(다음에 고칠 것).

## 출처 · 근거

- Google Drive (2026-06-26 수정): `game.HTML`, `game.js`
