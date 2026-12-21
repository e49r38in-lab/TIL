# 06 · DevOps · Kubernetes

클라우드 네이티브 환경에서 **서비스가 떠 있고 부하를 견디는 과정**을 기록합니다. 컨테이너·쿠버네티스·오토스케일링·무중단 배포 쪽입니다.

- 시작일: 2026-12-21
- 원칙: 글에서 읽은 수치와 내가 클러스터에서 직접 잰 수치를 구분해서 적는다. 재현 전에는 "글에서 읽은 것"이라고 표시한다.

## 다룰 예정 주제

- [x] 오토스케일링이 안 늘어난다 — HPA가 0%를 보는 이유와 requests · Metrics Server 설정
- [ ] requests와 limits, QoS 클래스 — 노드 압박 때 어떤 파드가 먼저 축출되는가
- [ ] readiness / liveness probe — 새 파드에 트래픽을 언제 보낼까
- [ ] 무중단 배포(rolling update)와 PodDisruptionBudget
- [ ] 클러스터 오토스케일링 — 노드가 부족할 때 파드는 왜 Pending인가

## 기록

| 날짜 | 기록 |
|---|---|
| 2026-12-21 | [오토스케일링이 안 늘어난다 — HPA가 0%를 보는 이유와 requests · Metrics Server 설정](2026-12-21-hpa-0-percent-requests-metrics-server.md) |

> 파일 이름: `YYYY-MM-DD-주제-키워드.md` · 템플릿: [`../_templates/til-template.md`](../_templates/til-template.md)
