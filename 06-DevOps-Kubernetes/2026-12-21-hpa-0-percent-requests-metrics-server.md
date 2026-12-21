# 오토스케일링이 안 늘어난다 — HPA가 0%를 보는 이유와 requests · Metrics Server 설정

> 날짜: 2026-12-21 · 분야: DevOps · Kubernetes (오토스케일링)
> 한 줄: **HPA의 CPU 사용률은 "사용량 ÷ requests.cpu"이고 그 값을 Metrics Server가 15초마다 갖다 주므로 — requests가 없으면 0%(또는 unknown), Metrics Server가 죽으면 unknown이 된다.**

## 0. 오늘 한 일

- 읽은 글: 「오토스케일링이 안 늘어난다 — HPA가 0%를 보는 이유와 requests 설정」(퇴근후개발자, 2026-12-20 18:00)
  <https://autotack.tistory.com/entry/hpa-requests-autoscaling-troubleshooting>
- 오늘은 글을 읽고 정리만 했다. **직접 클러스터에 띄워서 재현한 기록은 아니다.**
- ⚠️ 이 노트의 숫자(120m/300m, 60~100초, 40~60% 등)는 **전부 글에서 읽은 것**이다. 7장(Metrics Server 설정)은 글이 아니라 내가 아는 일반 쿠버네티스 지식으로 보충한 것이라 따로 표시했다.
- 연결: 학원 클라우드 네이티브·DevOps 과정에서 다룬 영역이고, 정보처리기사 5과목(정보시스템 구축관리)의 가상화·클라우드와도 이어진다.

## 1. 한 줄 정의

- **HPA(HorizontalPodAutoscaler)**: Deployment 같은 워크로드의 **파드 수를 지표(주로 CPU)에 따라 늘리고 줄이는** 쿠버네티스 리소스.
  - 계산식: `원하는 파드 수 = ceil(현재 파드 수 × 현재 지표값 ÷ 목표값)`
  - CPU 목표가 `Utilization: 70`이면 "현재 지표값"은 **파드들의 평균 `(CPU 사용량 ÷ requests.cpu)`** 다.
- **requests**: 컨테이너가 **평소에 쓰겠다고 예약하는 양**. 스케줄러가 노드를 고를 때도 쓰고, **HPA가 100%로 삼는 기준선**이기도 하다.
- **limits**: 컨테이너가 쓸 수 있는 **상한선**. HPA의 계산에는 쓰이지 않는다.
- **Metrics Server**: 노드의 kubelet에서 CPU·메모리 사용량을 긁어 `metrics.k8s.io` API로 노출하는 클러스터 애드온. `kubectl top`과 HPA가 이 API를 본다.
- **QoS 클래스**: requests·limits 설정에 따라 붙는 파드 등급(Guaranteed / Burstable / BestEffort). 노드가 압박받을 때 누가 먼저 축출되는지에 영향.

## 2. 증상 — "CPU는 90% 쓰는데 HPA는 0%"

부하 테스트를 돌렸는데 파드가 하나도 안 늘었다. `kubectl get hpa`는 이렇게 나온다.

```bash
kubectl get hpa
```

```
NAME        REFERENCE              TARGETS         MINPODS   MAXPODS   REPLICAS
web-hpa     Deployment/web-app     cpu: 0%/70%     2         10        2
```

- 글쓴이는 처음에 metrics-server가 죽은 줄 알고 한참 찾았다. **실제 원인은 컨테이너에 `resources.requests`가 없었던 것.**
- CPU 사용률 = `사용량 ÷ requests` 인데 **분모가 없으니 계산 자체가 안 된다.**
- `kubectl describe hpa`의 Events에 이유가 그대로 찍힌다.

```
Events:
  Type     Reason                    Message
  Warning  FailedGetResourceMetric    missing request for cpu
```

- `missing request for cpu` — **이 한 줄이면 원인 판별 끝.** limit이 있어도 소용없다. limit은 상한이고 requests는 기준선이다.

## 3. 진단 순서 — "Metrics Server 문제"와 "requests 문제"를 가른다

```bash
# 1) 메트릭 API가 살아 있는가
kubectl get apiservice v1beta1.metrics.k8s.io
kubectl top pods -n web

# 2) HPA 이벤트에 이유가 찍혀 있는가
kubectl describe hpa web-hpa -n web | tail -20
```

| 확인 결과 | 원인 | 다음에 볼 곳 |
|---|---|---|
| `kubectl top`이 `error: Metrics API not available` (또는 `top` 값이 `<unknown>`) | **Metrics Server**가 없거나 비정상 | 7장 (metrics-server 파드·APIService·kubelet 통신) |
| `kubectl top`은 정상, HPA만 `0%` 또는 `<unknown>` + 이벤트 `missing request for cpu` | **requests.cpu 누락** | 4장 (requests 설정) |
| `kubectl top`도 requests도 정상, 그런데 `<unknown>` + 다른 이벤트 | 지표 수집 지연·권한·파드 미준비 | describe 이벤트 문구를 그대로 읽기 |

**핵심 구분**: `top`이 정상인데 HPA만 0%라면 십중팔구 **requests 누락**이다. `top`부터 실패하면 HPA를 들여다보기 전에 Metrics Server를 본다.

## 4. requests는 "평소 쓰는 양"이 아니라 실측으로 잡는다

| requests가... | HPA에서 생기는 일 |
|---|---|
| 너무 낮음 | 조금만 바빠도 비율이 쉽게 100%를 넘어 **과도하게 스케일 아웃** |
| 너무 높음 | 실제 부하가 있어도 비율이 낮게 보여 **안 늘어남** |
| 없음 | 분모가 없어 **계산 불가 → 0% / unknown** |

글에서는 5분간 실측해서 잡았다.

```bash
# 5분간 파드별 CPU 사용량 수집
kubectl top pods -n web --containers | grep web-app
```

- 글 사례 실측: 파드당 CPU **평소 120m, 부하 시 300m**, 메모리 **180Mi**
- 기준: requests = **부하 시 값의 약 40~60%**, limit = **부하 시 값의 1.5~2배**
- 그래서 이 글의 값: `requests.cpu 200m`, `requests.memory 256Mi`, `limits.cpu 700m`, `limits.memory 384Mi`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
  namespace: web
spec:
  replicas: 2
  selector:
    matchLabels: { app: web-app }
  template:
    metadata:
      labels: { app: web-app }
    spec:
      terminationGracePeriodSeconds: 40
      containers:
        - name: web-app
          image: registry.example.com/web-app:1.14.2
          resources:
            requests:
              cpu: 200m
              memory: 256Mi
            limits:
              cpu: 700m
              memory: 384Mi
          readinessProbe:
            httpGet: { path: /health/ready, port: 8080 }
            initialDelaySeconds: 5
            periodSeconds: 5
          livenessProbe:
            httpGet: { path: /health/live, port: 8080 }
            initialDelaySeconds: 20
            periodSeconds: 10
          lifecycle:
            preStop:
              exec:
                command: ["sh", "-c", "sleep 10"]
```

## 5. QoS 클래스 — requests와 limits를 같이 본다

| QoS 클래스 | 조건 | 노드 압박 시 |
|---|---|---|
| **Guaranteed** | 모든 컨테이너에 requests와 limits가 있고 **둘이 같음** | 가장 늦게 축출 |
| **Burstable** | requests와 limits가 다르거나 일부만 설정 | 중간 — **운영 서비스는 대개 여기** |
| **BestEffort** | requests·limits가 **아예 없음** | **가장 먼저 축출** |

- 최소한 **requests는 반드시** 넣는다. requests만 있어도 HPA 분모가 생기고 BestEffort에서 빠진다.

## 6. HPA는 "평균"을 본다 — 파드별 편차 확인

- HPA의 CPU 사용률은 **타깃 파드들의 평균**이다.
- 파드 3개 중 1개가 300%, 2개가 10%면 평균은 `(300+10+10)/3 ≈ 107%`.
- 문제는 **그 1개가 이미 죽어가고 있어도 평균은 멀쩡해 보인다**는 것.

```bash
kubectl top pods -l app=web-app -n web --sort-by cpu
```

- 편차가 크면 **스케일링보다 부하 분산이 먼저**다. 세션 고정(sticky session)이나 특정 파드에 롱커넥션이 몰리는 구조면 HPA를 늘려도 새 파드로 트래픽이 안 간다.

## 7. Metrics Server 설정 포인트 *(보충 — 글에는 `top`·apiservice 확인까지만 나옴)*

> 아래는 글 내용이 아니라 **내가 아는 일반 쿠버네티스 지식**으로 보충한 부분이다. 플래그 이름 등은 공식 문서(13장)에서 한 번 더 확인할 것.

- HPA는 kubelet에서 직접 지표를 받지 않는다. **Metrics Server가 만들어 주는 `metrics.k8s.io` API**를 거쳐 `metrics.k8s.io/v1beta1`의 `pods` 지표를 읽는다.
- Metrics Server는 기본 **15초(`--metric-resolution=15s`)** 마다 노드 kubelet의 리소스 지표를 긁는다 → 글의 지연 표 첫 줄(15초)과 같은 값.

```bash
# Metrics Server가 살아 있는지
kubectl get pods -n kube-system -l k8s-app=metrics-server
kubectl logs -n kube-system deploy/metrics-server
kubectl get apiservice v1beta1.metrics.k8s.io
kubectl top nodes
kubectl top pods -A
```

| 증상 | 흔한 원인 | 확인·조치 포인트 |
|---|---|---|
| `x509: cannot validate certificate ... doesn't contain any IP SANs` | kubelet 인증서가 사설 CA 서명 | **학습 클러스터 한정** `--kubelet-insecure-tls` (운영에서는 인증서를 제대로 신뢰하게) |
| `dial tcp <node>:10250: connect: connection refused` / timeout | control plane → kubelet **10250** 포트 차단, 노드 주소 타입 문제 | 방화벽·보안그룹 10250 허용, `--kubelet-preferred-address-types=InternalIP,Hostname` |
| `apiservice`가 `AVAILABLE False` | metrics-server 파드 미기동·CrashLoop, APIService 미등록 | 파드 이벤트·로그 → 재기동 |
| `kubectl top`은 되는데 HPA만 `<unknown>` | (Metrics Server 문제가 아님) 요청이 HPA로 못 가는 상태 | `kubectl describe hpa` 이벤트 문구 확인 → 3장 |
| EKS·GKE·AKS | 관리형 클러스터는 Metrics Server가 기본 설치 | 보통 이 단계에서는 안 막힘 |

## 8. 스케일 동작을 직접 정한다 — `behavior`

글에서는 기본 HPA가 꽤 공격적이어서 **스케일 인(줄이는 쪽)이 너무 빨라 파드가 계속 생성·삭제를 반복(플래핑)** 했다고 한다. `behavior`로 안정화 구간을 준다.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-hpa
  namespace: web
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web-app
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 30
      policies:
        - type: Percent
          value: 100
          periodSeconds: 30
        - type: Pods
          value: 4
          periodSeconds: 30
      selectPolicy: Max
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
        - type: Pods
          value: 1
          periodSeconds: 60
```

- `scaleDown.stabilizationWindowSeconds: 300` = **"5분 동안 계속 낮았을 때만 줄인다"**. 글쓴이는 이거 하나로 플래핑이 사라졌다고 한다.
- `scaleUp`은 빠르게 가고 싶어서 30초로 짧게 뒀다.

## 9. 늘어나기까지 걸리는 시간 · 스케일 인 장애 · 노드 용량

**① 지연 (글 사례)**

| 단계 | 소요 |
|---|---|
| 메트릭 수집 주기(metrics-server) | 15초 |
| HPA 반응 | 15~30초 |
| 스케줄링 | 1~5초 |
| 이미지 풀(캐시 시) | 5~10초 |
| 앱 기동 + readiness 통과 | 25~40초 |
| **합계** | **약 60~100초** |

- 부하가 갑자기 3배로 뛰는 트래픽(오픈런, 알림 발송 직후)은 HPA가 못 따라간다 → **시간을 아는 이벤트는 사전 스케일**이 답. 글에서는 KEDA의 cron 트리거로 이벤트 10분 전에 미리 늘린다.

```yaml
# KEDA cron — 이벤트 전에 미리 늘리기
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: web-preopen
  namespace: web
spec:
  scaleTargetRef:
    name: web-app
  minReplicaCount: 2
  maxReplicaCount: 10
  triggers:
    - type: cron
      metadata:
        timezone: Asia/Seoul
        start: "50 9 * * *"
        end: "30 10 * * *"
        desiredReplicas: "8"
```

**② 스케일 인이 502를 만드는 경우 — 세 가지를 같이 설정**

- `preStop` 훅에서 10초 대기 (엔드포인트에서 빠지는 시간 확보)
- `terminationGracePeriodSeconds`를 `preStop`보다 길게 (예: 40초)
- 앱이 **SIGTERM**을 받으면 새 요청을 거부하고 처리 중인 것만 마무리

```python
# FastAPI 예시
import signal, asyncio

shutting_down = asyncio.Event()

def handle_sigterm(*_):
    shutting_down.set()

signal.signal(signal.SIGTERM, handle_sigterm)

@app.middleware("http")
async def reject_when_shutting(request, call_next):
    if shutting_down.is_set():
        return JSONResponse({"error": "shutting down"}, status_code=503)
    return await call_next(request)
```

```yaml
# PodDisruptionBudget — 노드 드레인 같은 작업에서 한 번에 다 죽지 않게
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-pdb
  namespace: web
spec:
  minAvailable: 1
  selector:
    matchLabels: { app: web-app }
```

- `minAvailable: 1` = 파드가 2개일 때 1개만 내려갈 수 있다. 확장에 유연한 비율형은 `maxUnavailable: 25%`.

**③ 노드가 없으면 파드는 Pending**

- HPA가 10개로 늘렸는데 노드에 자리가 없으면 `kubectl describe pod`에 `0/3 nodes are available: 3 Insufficient cpu`가 나온다.
- Cluster Autoscaler·Karpenter가 있으면 노드가 늘지만 그 시간(2~5분)은 HPA보다 훨씬 길다 → **maxReplicas와 노드 용량을 같이 계산**해야 한다.

```
필요 노드 수 ≈ ceil( (파드 수 × requests.cpu) / (노드 allocatable × 0.8) )
```

- 글 예: 파드 10개 × 200m = 2 CPU, 노드 allocatable 3.9 CPU의 80% = 3.1 CPU → 노드 1대면 충분. 여유가 없으면 maxReplicas를 낮추는 게 아니라 노드 풀을 키우거나 requests를 조정한다.

## 10. 내 말로 다시 정리

> HPA는 "켜 두면 알아서 되는" 기능이 아니다. 세 가지가 있다.
> **기준선(requests)** — 백분율의 만점이 없으면 비율이 안 나온다.
> **관점(평균)** — 한 파드가 터져도 평균에 묻힌다.
> **지연(기동 시간)** — 늘리기로 해도 새 파드가 일할 수 있을 때까지 60~100초 걸린다.
> 이 세 가지만 이해하면 대부분의 "안 늘어난다" 상황은 10분 안에 설명된다.

## 11. 암기 포인트

- **HPA CPU 사용률 = 사용량 ÷ requests.cpu.** limit은 상한, requests는 기준선.
- `kubectl top` 실패 = **Metrics Server** / `top`은 되는데 HPA가 0%·unknown = **requests 누락** → `describe hpa`의 `missing request for cpu`.
- requests = **부하 시 실측의 40~60%**, limits = **1.5~2배**.
- QoS: **Guaranteed(같음) > Burstable(다름) > BestEffort(없음)** — BestEffort가 먼저 축출.
- HPA는 **평균**을 본다 → 편차가 크면 스케일링보다 **부하 분산(sticky·롱커넥션)** 먼저.
- `scaleDown.stabilizationWindowSeconds: 300` → 5분 동안 낮아야 줄인다 = **플래핑 방지**.
- 스케일 인 안전 3종: **preStop 10초 → terminationGracePeriodSeconds > preStop → SIGTERM 처리** (+ PDB).
- 파드 기동 합계 **약 60~100초** → 예고된 트래픽은 **사전 스케일**(KEDA cron).
- 노드 수 ≈ **ceil((파드 수 × requests.cpu) ÷ (allocatable × 0.8))** — 파드가 Pending이면 노드 용량을 본다.

## 12. 자문자답

1. **Q.** `kubectl top pods`는 정상인데 `kubectl get hpa`가 `cpu: 0%/70%`를 보여 준다. 가장 먼저 무엇을 보나?
   **A.** `kubectl describe hpa`의 Events다. `missing request for cpu`가 있으면 컨테이너 `resources.requests.cpu`가 빠진 것 → HPA가 분모(기준선)를 못 구해 계산하지 못한다. `top`이 정상이므로 Metrics Server는 살아 있다.

2. **Q.** requests를 아주 낮게(예: 50m) 잡으면 무슨 일이 생기나? 반대로 너무 높으면?
   **A.** 낮으면 조금만 바빠도 비율이 100%를 쉽게 넘어 과도하게 스케일 아웃한다. 높으면 실제 부하가 있어도 비율이 낮게 보여 늘지 않는다. 그래서 실측(평소·부하 시 사용량)을 잡고 부하 시 값의 40~60%로 정한다.

3. **Q.** 파드 3개 중 1개가 CPU 300%, 2개가 10%다. HPA는 어떻게 반응하고, 무엇을 더 봐야 하나?
   **A.** 평균이 약 107%로 목표 70%를 넘어서긴 하지만, 뜨거운 파드 1개가 이미 병목이거나 죽어가고 있어도 평균은 멀쩡해 보인다. `kubectl top pods ... --sort-by cpu`로 편차를 보고, 크면 스케일링보다 세션 고정·롱커넥션 같은 부하 분산 문제부터 본다.

4. **Q.** `kubectl top`이 `error: Metrics API not available`을 낸다. HPA가 0%를 보는 것과 무엇이 다른가?
   **A.** 이건 HPA 계산 전 단계인 `metrics.k8s.io` API 자체가 없는 것 → Metrics Server 파드·APIService·kubelet 10250 통신을 본다. 0%는 지표는 오는데 분모(requests)가 없는 것이다.

5. **Q.** 스케일 인(파드 감소) 때 502가 터지지 않게 하려면?
   **A.** `preStop` 10초 대기로 엔드포인트에서 빠질 시간을 주고, `terminationGracePeriodSeconds`를 preStop보다 길게 두고, 앱이 SIGTERM을 받으면 새 요청은 거부하고 처리 중인 요청만 마무리하게 한다. 여기에 PDB(`minAvailable: 1` 또는 `maxUnavailable: 25%`)를 건다.

## 13. 아직 모름 / 다음에 볼 것

- ❓ **7장 Metrics Server 보충은 내 기본 지식**이다. 플래그 이름(`--kubelet-insecure-tls`, `--kubelet-preferred-address-types`, `--metric-resolution`)과 10250 통신 요구사항을 공식 문서(metrics-server GitHub · Kubernetes docs)에서 확인해 표로 다듬기
- ❓ 직접 재현: requests를 지운 Deployment에서 `kubectl get hpa`가 `0%`로 찍히는지 `<unknown>`으로 찍히는지, `describe hpa` 이벤트 문구가 정확히 무엇인지 클러스터 버전별로 확인
- ❓ kind/minikube에서 Metrics Server에 `--kubelet-insecure-tls`가 실제로 필요한지, 없이도 되는 환경과의 차이
- ❓ HPA `autoscaling/v1`과 `autoscaling/v2` 차이 — `behavior`·복수 메트릭은 v2부터
- ❓ 정보처리기사 5과목(정보시스템 구축관리)의 가상화·클라우드·오토스케일링 용어와 이 노트를 연결해 정리
- ❓ 글의 수치(120m/300m, 60~100초)는 글 사례다. 내 실습에서 직접 잰 값으로 다시 쓰기

---

### 참고
- 「오토스케일링이 안 늘어난다 — HPA가 0%를 보는 이유와 requests 설정」, 퇴근후개발자 (2026-12-20 18:00) — <https://autotack.tistory.com/entry/hpa-requests-autoscaling-troubleshooting>
- Kubernetes 공식 문서 Horizontal Pod Autoscaling · Metrics Server (7장 보충 확인용 — 아직 대조 전)
- 이전 노트: [LLM API 비용 절감 — 토큰 계측부터 캐싱·라우팅·배치까지](../05-AI-LLM/2026-12-20-llm-api-cost-caching-model-routing-batch.md) · [N+1 쿼리 — 로그로 찾고 고치기](../03-CS-Network-DB/2026-12-19-n-plus-one-query-diagnosis-fix.md) · [DevOps · Kubernetes README](README.md)
