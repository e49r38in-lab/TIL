# Git add·commit·push 흐름과 Expansion 개념 검색 기능

> 날짜: 2026-11-03 · 분야: Git · JavaScript
> 한 줄: **변경 확인(`git status`) → `git add .` → `git commit -m` → `git push origin main` 순서로 올리고, 검색 기능은 `useMemo`로 nodes를 검색어에 맞춰 거른다.**

## 1. Git 명령 흐름

```bash
git status                      # 1. 변경 사항 확인
git add .                       # 2. 변경 파일 추가
git commit -m "커밋 내용"        # 3. 커밋
git push origin main            # 4. 원격에 올리기

git branch
git remote -v
git remote add origin https://github.com/Saeo-kim/the-expansion.git
git push -u origin main
```

## 2. Expansion 검색 기능 (matchedNodes)

```js
const matchedNodes = useMemo(() => {
  const keyword = query.trim().toLowerCase();
  if (!keyword) return [];
  return nodes.filter((node) => {
    const region = regions.find((item) => item.id === node.region);
    const searchableText = [
      node.name, node.desc, region?.name, ...(node.keywords || []),
    ].join(' ').toLowerCase();
    return searchableText.includes(keyword);
  });
}, [query]);
```

| 코드 | 하는 일 |
|---|---|
| `query.trim().toLowerCase()` | 앞뒤 공백 제거, 대소문자 구분 없애기 |
| `nodes.filter(...)` | 조건에 맞는 개념만 골라냄 |
| `node.name`·`desc`·`region?.name`·`keywords` | 이름·설명·영역 이름·키워드까지 검색 대상 |

## 3. 같은 날 정리한 용어·메모

- OAuth 용어: Authorization Code, Client ID, Redirect URI, Set-Cookie, **Bearer Token**, 401 Unauthorized, Resource Owner.
- Expansion 요구: 검색이 특정 항목만 나오는 문제 수정, 위치 겹침, 행성별 상단 버튼.
- VS Terminal: `cd .\the-expansion-main`, `npm.cmd install`, `npm.cmd run dev`, `code .`
- 매니저 화면 수정 목록: 클릭 시 상세 안 보임, 진행 박스 클릭 안 됨, Setting 없음 등.

## 4. 자문자답

1. **Q.** 변경 파일을 커밋하고 원격 main에 올리는 최소 순서는?
   **A.** `git add .` → `git commit -m "..."` → `git push origin main`.
2. **Q.** `useMemo`로 검색 결과를 만드는 이유는?
   **A.** `query`가 바뀔 때만 다시 계산하려고 — 의존성 배열 `[query]`.

## 출처 · 근거

- Notion (2026-11-03): 「[Git]」, 「Todo」, 「VS Terminal」, 「왜 모르지…바보」, 「매니저 수정」, 「11/03(Tue)」
