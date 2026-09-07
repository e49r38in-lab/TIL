# Ajax와 JSON — 배열([])과 객체({}), fetch·async/await

> 날짜: 2026-09-07 · 분야: Web · JavaScript
> 한 줄: **JSON의 `[ ]`는 배열, `{ }`는 객체이고, `fetch()`로 요청을 보내고 `await`로 응답을 기다린 뒤 `res.ok`를 확인해 처리한다.**

## 1. 한 줄 정의

- **배열(array)**: `["coding", "cooking"]` — 순서가 있는 목록 → 반복문으로 돌 수 있다.
- **객체(object)**: `{"city": "Busan"}` — 이름(key)과 값(value)의 묶음.

## 2. 오늘 코드에서 본 것

```js
const res = await fetch(`slow.jsp?name=${encodeURIComponent(name)}&sec=${sec}`);
if (!res.ok) {
  throw new Error(`저장 실패 (${res.status})`);
}
const json = await res.json();
result.textContent = "저장 성공. 서버가 받은 데이터 : " + JSON.stringify(json.received);
// finally { btn.disabled = false; btn.textContent = "저장"; }
```

| 코드 | 하는 일 |
|---|---|
| `async function` / `await` | 서버 응답을 기다리는 동안 다음 줄로 넘어가지 않게 함 |
| `fetch(...)` | 서버에 요청 보내기 |
| `if (!res.ok) throw new Error(...)` | 응답이 실패면 오류로 처리 |
| `JSON.stringify(json.received)` | 받은 데이터를 문자열로 바꿔 화면에 표시 |
| `keyup` | 키를 뗄 때 실행 |

## 3. 같은 날 본 실습 워크북

- `CarProjectEdu-실습워크북.html`: 요청 → ① 화면 → ② Controller → ③ Service → ④ DAO → DB → 응답 흐름으로 기능 58개를 순서대로 정리한 JSP 실습 워크북(JDK 21·Tomcat 9, Dynamic Web Project `CarProjectEdu`).

## 4. 자문자답

1. **Q.** `["coding", "cooking"]`과 `{"city": "Busan"}`은 각각 무엇인가?
   **A.** 앞은 배열, 뒤는 객체.
2. **Q.** `await`는 왜 쓰나?
   **A.** `fetch`로 보낸 요청의 응답이 올 때까지 기다리려고.

## 출처 · 근거

- Notion (2026-09-07): 「9/7(Mon)」
- Google Drive (2026-09-07 수정): `CarProjectEdu-실습워크북.html`
