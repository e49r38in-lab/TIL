# Token의 여러 의미와 Notation vs Annotation

> 날짜: 2026-10-31 · 분야: CS · 용어
> 한 줄: **Token은 분야마다 다른 뜻(프로그래밍 언어의 최소 단위, 인증·API 토큰, AI 텍스트 단위 등)이고, Notation은 표현 규칙, Annotation은 대상에 붙이는 추가 정보(`@Service`, `@Override`)다.**

## 1. 분야별 Token

| 분야 | Token이 의미하는 것 |
|---|---|
| 프로그래밍 언어 | 소스 코드를 구성하는 가장 작은 의미 단위 (`price = 10000` → Identifier, Operator, Number) |
| 웹 보안 | 인증·접근 권한을 증명하는 데이터 |
| AI | 입력과 출력을 처리하는 텍스트 단위 |
| 결제 | 민감한 결제 정보를 대체하는 값 |
| 블록체인 | 디지털 자산·권리를 나타내는 단위 |

## 2. 웹 개발에서 쓰는 토큰

| 토큰 | 주요 역할 |
|---|---|
| JWT (JSON Web Token) | 인증 정보 전달. **Java·Python 등 언어와 무관한 표준** |
| Access Token | 보호된 서비스·API 접근 |
| Refresh Token | Access Token 재발급 |
| ID Token | 로그인한 사용자의 신원 전달 |
| OAuth Token | 외부 서비스 접근 권한 위임 |
| CSRF Token | 위조된 요청 방지 |
| Session ID | 서버에 저장된 로그인 상태 연결 |

- 토큰을 직접 팔기보다 "토큰을 소비하게 만드는 가치 있는 기능"이 중요하다(예: AI 분석 10토큰, 심층 분석 30토큰).

## 3. Notation vs Annotation

| 구분 | Notation | Annotation |
|---|---|---|
| 한국어 | 표기법·표기 방식 | 주석·부가 정보 |
| 핵심 | 정보를 표현하는 규칙 | 대상에 추가 정보를 붙이는 것 |
| 예 | JSON 표기법 (`{ }`, `:`, `,`) | Java의 `@Service`, `@Override` |

- JSON = JavaScript **Object Notation** — JavaScript 객체 **표기법**이라는 뜻. Java·Python에서도 JSON을 써서 데이터를 주고받는다.

## 4. 자문자답

1. **Q.** JWT는 Java 전용인가?
   **A.** 아니다. JSON Web Token은 언어와 무관한 토큰 형식이다.
2. **Q.** `@Override`는 notation인가 annotation인가?
   **A.** annotation — 메서드가 부모·인터페이스의 메서드를 재정의한다는 추가 정보를 붙인다.

## 출처 · 근거

- Notion (2026-10-31): 「Token이라는 개념은 공통적인가?/풀스택을 배우는데 왜 Java 중심으로 가르치는가?」, 「여러 종류의 토큰」, 「Notation(노테이션)」, 「notation, annotation」, 「Token(토큰)을 이용한 수익화」, 「[4. Spring Boot로 구현한다면?]」
