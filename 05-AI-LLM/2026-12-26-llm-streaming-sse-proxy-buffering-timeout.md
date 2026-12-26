# LLM 스트리밍이 중간에 멈출 때 — SSE 응답 헤더·nginx 프록시 버퍼링·타임아웃 점검 순서

> 날짜: 2026-12-26 · 분야: AI · LLM 백엔드 연동 / SSE · 리버스 프록시
> 한 줄: **LLM 스트리밍(SSE)이 열 글자쯤에서 멈추거나 한 번에 우르르 나오면, 코드보다 중간 계층(curl → 도메인/프록시 → 응답 헤더·gzip → nginx → ALB·CDN → 앱 미들웨어)이 버퍼링하거나 유휴 타임아웃으로 끊는 경우를 먼저 층별로 지워 본다.**

## 0. 오늘 한 일

- 읽은 글: 「챗봇 답변이 열 글자에서 끊긴다 — LLM 스트리밍 SSE와 프록시 버퍼링 잡기」(퇴근후개발자, 2026-12-25)
  <https://autotack.tistory.com/entry/llm-streaming-sse-proxy-buffering-timeout>
- 내 로컬 프로젝트에는 아직 LLM 스트리밍(SSE) 엔드포인트와 nginx 리버스 프록시가 붙어 있지 않아 직접 재현은 하지 못했다.
- ⚠️ 본문의 증상("열 글자에서 멈춤", "3초 뒤 전체 답변 도착"), 기본 타임아웃 수치, 원인(nginx `proxy_buffering` 기본값 + 앱 전역 gzip 미들웨어, 해제 후 첫 토큰 300ms)은 **전부 원문에서 읽은 내용**이다. 내가 직접 측정한 값이 아니다.

## 1. 한 줄 정의 — SSE 스트리밍이 일반 HTTP와 다른 이유

- LLM API 스트리밍은 대부분 **SSE(Server-Sent Events)** 형식(`Content-Type: text/event-stream`)을 쓴다.
- 연결을 열어 둔 채 조각을 계속 흘려보내기 때문에, 버퍼링·압축·타임아웃·중간 프록시 중 **하나라도 응답을 모아서 한 번에 보내면** 스트리밍이 깨진다.

```text
data: {"choices":[{"delta":{"content":"안녕"}}]}

data: {"choices":[{"delta":{"content":"하세요"}}]}

data: [DONE]
```

## 2. 층별 확인 순서 (원문 6단계 정리)

### 1단계: 서버를 떠나서 흐르는지 직접 확인 (`curl -N`)

프록시를 빼고 애플리케이션부터 본다.

```bash
curl -N --no-buffer \
  -H 'Content-Type: application/json' \
  -H 'Accept: text/event-stream' \
  -d '{"model":"gpt-4.1","stream":true,"messages":[{"role":"user","content":"1부터 30까지 세어줘"}]}' \
  http://localhost:8000/api/chat
```

- `-N`(`--no-buffer`)을 빼면 curl 자체 버퍼링 때문에 정상 스트림도 한 번에 나온다.
- 로컬에서 실시간으로 찍히고 도메인(`https://api.example.com/api/chat`)에서만 몰려 오면 **리버스 프록시 또는 CDN**이 원인이다.
- 로컬에서도 몰려 오면 **서버나 라이브러리**가 버퍼링하고 있다.

### 2단계: 응답 헤더와 gzip 압축 여부

SSE 응답에 빠지면 안 되는 헤더 4가지:

```text
Content-Type: text/event-stream; charset=utf-8
Cache-Control: no-cache, no-transform
Connection: keep-alive
X-Accel-Buffering: no
```

- `no-transform`: CDN·프록시가 응답을 압축·변형하려고 모으는 것을 막는다.
- `X-Accel-Buffering: no`: nginx 설정을 직접 수정할 수 없는 환경(호스팅, 매니지드 프록시)에서 버퍼링을 끄는 헤더.
- 확인 명령:

```bash
curl -sS -D - -o /dev/null https://api.example.com/api/chat -d @body.json \
  -H 'Content-Type: application/json' | grep -iE 'content-type|cache-control|x-accel|content-encoding'
```

- `content-encoding: gzip`이 보이면 gzip이 버퍼를 채울 때까지 작은 조각을 모으고 있을 가능성이 높다.

### 3단계: nginx 설정 (스트리밍 경로만 별도 `location` 분리)

```nginx
location /api/chat {
    proxy_pass http://app_backend;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_buffering off;
    proxy_cache off;
    gzip off;
    chunked_transfer_encoding on;
    proxy_read_timeout 600s;
    proxy_send_timeout 600s;
}
```

- 핵심은 `proxy_buffering off`.
- `proxy_http_version 1.1`이 없으면 HTTP/1.0으로 통신해 `chunked` 전송이 안 된다.
- `Connection ""`으로 `Connection: close`가 남는 것을 막는다.
- nginx 기본 `proxy_read_timeout`은 **60초**라, 긴 생성 중 60초 넘게 조각이 안 오면 연결이 끊긴다.
- 전역 `gzip off`가 부담스러우면 스트리밍 엔드포인트만 별도 `location`으로 분리하는 편이 안전하다.

### 4단계: 클라우드 앞단 유휴 타임아웃과 하트비트

| 구간 | 기본 유휴 타임아웃 (원문 표) | 비고 |
| --- | --- | --- |
| AWS ALB | 60초 | `idle_timeout` 조정 가능(최대 4000초) |
| Cloudflare | 100초 | 초과 시 524, Enterprise는 조정 가능 |
| API Gateway(REST) | 29초 | 통합 타임아웃 |
| nginx | `proxy_read_timeout` 60초 | 서버 설정 |
| Node.js `server.requestTimeout` | 300초 | 18 버전대 기본 |

- 연결이 열린 뒤 **첫 토큰까지 데이터가 아직 안 온 시간도 유휴로 계산**된다. 그래서 긴 프롬프트일수록 첫 글자 전에 끊길 수 있다.
- 타임아웃을 늘리는 것과 함께, 15~20초마다 SSE 주석 하트비트(`: ping\n\n`)를 보내 유휴 타이머를 리셋한다.
- Express에서는 `res.flushHeaders()`를 호출하지 않으면 헤더가 첫 `write` 때까지 대기한다.

### 5단계: 애플리케이션 레벨 flush / 압축 미들웨어 제외

- FastAPI: `StreamingResponse(..., media_type="text/event-stream")`에 `Cache-Control: no-cache, no-transform`, `X-Accel-Buffering: no`를 붙인다.
- Flask: `Response(stream_with_context(gen()), mimetype="text/event-stream")`를 쓰고, `GZipMiddleware`나 `flask-compress`에서 스트리밍 경로를 제외한다.

### 6단계: 끊겼을 때 이어받기 (`id` + `Last-Event-ID`)

- 모바일 네트워크처럼 타임아웃과 무관하게 끊기는 환경에서는 각 이벤트에 `id:`를 붙이고, 재연결 시 클라이언트가 `Last-Event-ID` 헤더로 마지막 지점을 보낸다.
- 단, **LLM 호출 자체를 이어받는 것이 아니라 서버가 생성된 조각을 버퍼에 들고 있어야** 재전송할 수 있다. 버퍼 없이 재호출하면 같은 답변을 처음부터 다시 만들고 토큰 비용도 두 배가 된다.
- 짧은 대화라면 UI에 "다시 생성" 버튼을 두는 편이 단순하다.

## 3. 원문 사례 결론 & 다음에 직접 해볼 것

- 원문 사례의 원인은 **nginx `proxy_buffering` 기본값(on)** 과 **애플리케이션 전역 gzip 미들웨어** 두 가지였고, 둘 다 끈 뒤 첫 토큰이 300ms 만에 도착했다고 한다.
- 핵심 관점: **스트리밍은 "빠르게 보이게 하는 기술"이 아니라 "연결을 오래 살려 두는 기술"이다.**
- 나중에 Spring Boot(`SseEmitter` / `WebFlux`)로 LLM 스트리밍을 붙일 때는:
  1. `curl -N`으로 로컬·프록시 경유를 나눠 확인하기
  2. `X-Accel-Buffering: no`, `Cache-Control: no-cache, no-transform`과 압축 제외 설정 점검하기
  3. 첫 토큰 지연 대비 15~20초 주기 heartbeat 주석 보내기

## 출처 · 근거

- 퇴근후개발자, 「챗봇 답변이 열 글자에서 끊긴다 — LLM 스트리밍 SSE와 프록시 버퍼링 잡기」 (2026-12-25)
  <https://autotack.tistory.com/entry/llm-streaming-sse-proxy-buffering-timeout>
