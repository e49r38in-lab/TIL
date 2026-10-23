# Eclipse 'An error has occurred. See the log file' 오류 — 해결을 시도한 순서

> 날짜: 2026-10-23 · 분야: 도구 · Eclipse
> 한 줄: **Eclipse 실행 오류 `An error has occurred. See the log file ...configuration/...log`를 만나 eclipse.ini·workspace metadata·스케일링 설정을 차례로 시도했지만 그날은 해결되지 않았다.**

## 1. 오늘 만난 오류

```txt
An error has occurred. See the log file
C:\Users\82103\eclipse\java-2026-06\eclipse\configuration\1792739951907.log
```

## 2. 시도한 방법과 결과

| 순서 | 시도 | 결과 |
|---|---|---|
| 1 | 컴퓨터 재부팅 | 소용없음 |
| 2 | `eclipse.ini`에 `-Xms1024m`, `-Xmx4096m` 추가 | 실패 |
| 3 | `workspace\.metadata\.plugins\org.eclipse.e4.workbench` 폴더 삭제 | 폴더가 없어서 넘어감 |
| 4 | `workspace\.metadata\.lock`, `.lock_info` 삭제 | 삭제했지만 로딩만 계속 |
| 5 | `eclipse.ini`에 `-Dswt.enable.autoScale=true`, `-Dswt.autoScale=100`, `-Dswt.autoScale.method=nearest` 추가 | 실패 |

## 3. 배운 점

- `eclipse.ini`는 Eclipse 폴더 안에 있고, 파일 탐색기에서 확장자까지 보여야 찾을 수 있다.
- `.metadata` 폴더는 여기저기 많다 — 지울 때 어느 workspace의 것인지 확인해야 한다.

## 4. 다음에 볼 것

- ❓ 다음 글에서 다른 블로거 글을 참고해 오류를 푸는 과정을 기록하기로 했다 — 아직 해결 전.

## 5. 자문자답

1. **Q.** eclipse.ini에 추가해 본 설정은?
   **A.** 메모리 `-Xms1024m`/`-Xmx4096m`과 SWT 스케일링 관련 `-Dswt.autoScale=...` 설정.
2. **Q.** metadata에서 지워 본 파일은?
   **A.** `.lock`과 `.lock_info` 파일, 그리고 `org.eclipse.e4.workbench` 폴더(이 폴더는 없었음).

## 출처 · 근거

- 티스토리 「An error has occurred. See the log file 오류 해결 방법」(/41, 2026-10-23 23:20)
