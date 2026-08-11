# Java I/O FileInputStream과 @Controller·@GetMapping

> 날짜: 2026-08-11 · 분야: Java · Spring
> 한 줄: **`FileInputStream("music/shop_music.mp3")`로 파일을 열고 닫았고, Spring에서는 `@Controller` 클래스에 `@GetMapping("/shop")`을 붙여 요청 주소와 화면(`products`)을 연결했다.**

## 1. 한 줄 정의

- **Java I/O**: `FileInputStream`처럼 파일을 읽고 쓰는 스트림.
- **@Controller / @GetMapping**: Spring MVC에서 이 클래스가 컨트롤러라고 표시하고, `GET /shop` 요청이 오면 이 메서드를 실행하라고 매핑.

## 2. 오늘 작성한 파일

```java
@Controller
public class HomeController {
    @GetMapping("/shop")
    public String shop() {
        return "products";
    }
}
```

```java
public class MusicTest {
    public static void main(String[] args) throws IOException {
        FileInputStream input = new FileInputStream("music/shop_music.mp3");
        System.out.println("음악 파일을 찾았습니다!");
        input.close();
    }
}
```

## 3. 내 말로 다시 정리

> `FileInputStream`은 파일을 찾아 열어 주고, 다 쓰면 `close()`로 닫는다.
> 컨트롤러의 `@GetMapping("/shop")`은 "주소 `/shop`으로 GET 요청이 오면 `shop()`이 돌려주는 `"products"` 화면을 보여 줘"라는 뜻이다.
> 오늘 할 일 메모: 쇼핑몰 + 음악(Java I/O, 파일 읽기/쓰기·스트림), 브라우저 재생은 HTML/JS, 파일 저장·전달은 서버/S3, 문의 채팅 + AI 챗봇.

## 4. 자문자답

1. **Q.** `@GetMapping("/shop")`은 무엇을 연결하나?
   **A.** `GET /shop` 요청과 `shop()` 메서드를 연결한다 — 반환 "products"로 화면을 찾는다.
2. **Q.** `FileInputStream`을 쓰고 난 뒤 해야 하는 일은?
   **A.** `input.close()`로 스트림을 닫는다.

## 출처 · 근거

- Google Drive (2026-08-11 수정): `HomeController.java`, `MusicTest.java`, `shop_music.mp3`
- Notion (2026-08-11): 「ToDoList(3가지)」, 「8/11(Tues)」
