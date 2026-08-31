# 무중단 배포에서의 Istio 활용

> 우리 FISA 2차 기술세미나 실습 저장소
> Kubernetes + Istio 환경에서 Blue/Green · Canary 배포와 트래픽 미러링, 헤더/역할 기반 라우팅을 직접 구성하고 검증한 기록입니다.

---

## 목차

1. [프로젝트 목적](#1-프로젝트-목적)
2. [배경 이론](#2-배경-이론)
3. [실습 환경](#3-실습-환경)
4. [환경 구축](#4-환경-구축)
5. [실습 1 — Blue/Green & Canary](#5-실습-1--bluegreen--canary)
6. [실습 2 — MSA 구조에서의 트래픽 제어](#6-실습-2--msa-구조에서의-트래픽-제어)
7. [트러블슈팅](#7-트러블슈팅)
8. [피드백 및 향후 계획](#8-피드백-및-향후-계획)
9. [참고 자료](#9-참고-자료)

---

## 1. 프로젝트 목적

### 왜 이 주제인가

모놀리식 아키텍처에서는 하나의 애플리케이션 안에 모든 기능이 들어 있어 배포 단위가 곧 전체 서비스였습니다. MSA로 전환하면 서비스를 독립적으로 배포할 수 있게 되지만, 대신 **서비스 간 통신이 폭발적으로 늘어납니다.**

카카오톡 이모티콘팀의 Kiali 그래프처럼 수십 개의 서비스가 서로 얽힌 구조에서는 다음 질문에 답하기 어려워집니다.

- 서비스 하나를 새 버전으로 바꾸면 어디까지 영향이 가는가?
- 배포 중 장애가 나면 얼마나 빨리 되돌릴 수 있는가?
- 특정 사용자에게만 새 버전을 보여주려면 코드를 고쳐야 하는가?

이 세 가지를 **애플리케이션 코드 수정 없이** 해결하는 것이 서비스 메시이며, 그 대표 구현체가 Istio입니다.

### 이 저장소에서 확인하려는 것

| 목표 | 검증 방법 |
|---|---|
| 가중치 기반 점진 전환이 실제로 무중단인가 | Grafana에서 Success Rate 100% / RPS 유지 확인 |
| 트래픽 비율이 의도대로 분배되는가 | Kiali 그래프의 엣지 비율 확인 |
| 운영 트래픽에 영향 없이 신버전을 검증할 수 있는가 | Traffic Mirroring |
| 특정 사용자/역할만 신버전으로 보낼 수 있는가 | 헤더 기반 · 역할 기반 라우팅 |

---

## 2. 배경 이론

### 2.1 Service Mesh

> 애플리케이션의 서비스 간 모든 통신을 처리하는 소프트웨어 계층

기존에는 재시도, 타임아웃, 서킷브레이커, mTLS, 메트릭 수집 같은 **크로스커팅 관심사**를 각 서비스가 라이브러리로 직접 구현했습니다(Spring Cloud, Resilience4j, Netflix OSS 등). 이 방식은 언어·프레임워크에 종속되고, 정책을 바꿀 때마다 전 서비스를 재배포해야 합니다.

서비스 메시는 이 기능을 **사이드카 프록시**로 외부화합니다.

```
[기존]   Service A ──────────────▶ Service B

[메시]   Service A ─▶ Proxy ──────▶ Proxy ─▶ Service B
                       │              │
                       └──────┬───────┘
                        Control Plane
```

- **Data Plane**: 각 Pod에 주입된 프록시(Envoy). 실제 트래픽이 지나가는 경로.
- **Control Plane**: 프록시들에게 라우팅 규칙·인증서·설정을 배포하는 두뇌.

코드가 메시를 몰라도 되기 때문에(Mesh-Agnostic), 언어 중립적으로 동일한 정책을 적용할 수 있습니다.

### 2.2 Istio

> Kubernetes 클러스터 내 컨테이너를 연결하고 모니터링하며 보호하는, 구성 가능한 오픈소스 서비스 메시 계층

| 구성 요소 | 역할 |
|---|---|
| **istiod** | Control Plane. Pilot(설정 배포), Citadel(인증서), Galley(설정 검증) 통합 |
| **Envoy Proxy** | Data Plane. 사이드카로 주입되어 모든 인/아웃바운드 트래픽 처리 |
| **Ingress/Egress Gateway** | 메시 경계에서 외부 트래픽 진입/유출 담당 |

**Envoy가 제공하는 기능**

- L3/L4 네트워크 프록시 + HTTP 기반 L7 프록시
- HTTP/1.1 ~ HTTP/2 (HTTP/3) 및 gRPC 지원
- 서비스 디스커버리 및 로드밸런싱, 헬스체크
- Observability (메트릭·트레이싱·로깅)
- Circuit Breaking, Rate Limit
- 동적 구성(xDS) — 재시작 없이 설정 반영

여기서 중요한 것이 **xDS**입니다. 라우팅 가중치를 바꿔도 Pod 재시작이 없기 때문에, 뒤에서 다룰 무중단 전환이 가능합니다.

### 2.3 Istio 핵심 리소스

| 리소스 | 역할 | 비유 |
|---|---|---|
| **Gateway** | 메시 경계의 포트/프로토콜/호스트 정의 | 건물 정문 |
| **VirtualService** | "어떤 요청을 어디로" — 라우팅 규칙 | 안내 데스크 |
| **DestinationRule** | "목적지를 어떻게 나누고 다룰지" — subset 정의, LB, 커넥션 풀 | 층별 안내도 |

```mermaid
flowchart LR
  U[User] --> GW[Gateway<br/>진입점 정의]
  GW --> VS[VirtualService<br/>라우팅 규칙]
  VS --> DR[DestinationRule<br/>subset 정의]
  DR --> V1[Pod v1]
  DR --> V2[Pod v2]
```

DestinationRule이 `version: v1` 라벨을 `v1` subset으로 이름 붙여두면, VirtualService는 그 이름으로 가중치를 지정할 수 있습니다. **라벨 → subset → weight** 이 흐름이 모든 배포 전략의 기반입니다.

### 2.4 무중단 배포 전략

| 전략 | 방식 | 장점 | 단점 |
|---|---|---|---|
| **Recreate** | 구버전 종료 후 신버전 기동 | 단순, 리소스 절약 | 다운타임 발생 |
| **Rolling Update** | Pod를 순차적으로 교체 | K8s 기본 제공, 리소스 효율적 | 두 버전 혼재, 롤백 느림, 비율 제어 불가 |
| **Blue/Green** | 두 환경을 동시에 띄우고 트래픽을 한 번에 전환 | 즉시 전환·즉시 롤백 | 리소스 2배, 전환 순간 전체 위험 노출 |
| **Canary** | 소수 트래픽부터 점진적으로 늘림 | 위험 최소화, 실지표 기반 판단 | 전환 시간 김, 관측 체계 필수 |
| **A/B Testing** | 헤더·쿠키 등 조건으로 분기 | 특정 대상만 타겟팅 | 라우팅 규칙 복잡 |

**실무에서 많이 쓰는 조합: Blue/Green 인프라 위에 Canary 전환**

두 버전을 모두 띄워두는 것(Blue/Green)은 즉시 롤백을 위한 안전망이고, 실제 트래픽 이동은 0% → 10% → 50% → 100%로 점진 진행(Canary)합니다. 이 조합이 가능한 이유는 Istio가 **Pod 개수와 트래픽 비율을 분리**해주기 때문입니다.

> Kubernetes Service만 쓰면 트래픽 비율을 조절하려고 Pod 개수를 늘리고 줄여야 합니다(9:1을 만들려면 Pod 9개:1개). Istio는 Pod가 2개:2개여도 가중치만 90:10으로 설정할 수 있습니다.

---

## 3. 실습 환경

| 항목 | 버전 |
|---|---|
| CPU | 2 vCPU |
| RAM | 8 GB |
| OS | Ubuntu 24.04 LTS |
| Kubernetes | v1.30.14 |
| Istio | v1.27.1 |
| Grafana | v12.0.1 |
| Kiali | v2.12 |
| Backend | Spring |

---

## 4. 환경 구축

### 4.1 시스템 기본 설정

```bash
cat > 01_system_setup.sh <<'SCRIPT'
#!/usr/bin/env bash
set -euo pipefail

echo "[1/8] System update"
sudo apt update && sudo apt -y upgrade

echo "[2/8] Base tools"
sudo apt -y install curl wget jq git vim htop net-tools ca-certificates gnupg lsb-release

echo "[3/8] Disable swap (K8s 권장)"
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab || true

echo "[4/8] Docker Engine 설치"
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) stable" \
| sudo tee /etc/apt/sources.list.d/docker.list >/dev/null
sudo apt update
sudo apt -y install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"

echo "[5/8] kubectl 설치"
sudo snap install kubectl --classic

echo "[6/8] kind 설치"
LATEST_KIND=$(curl -s https://api.github.com/repos/kubernetes-sigs/kind/releases/latest | jq -r .tag_name)
curl -Lo kind "https://kind.sigs.k8s.io/dl/${LATEST_KIND}/kind-linux-amd64"
chmod +x kind && sudo mv kind /usr/local/bin/kind

echo "[7/8] istioctl 설치"
curl -L https://istio.io/downloadIstio | sh -
ISTIO_DIR=$(ls -d istio-* | head -n1)
echo "export PATH=\$PATH:$(pwd)/$ISTIO_DIR/bin" >> ~/.bashrc
source ~/.bashrc

echo "[8/8] UFW 포트 허용"
if command -v ufw >/dev/null 2>&1; then
  sudo ufw allow 8080/tcp  || true   # Ingress
  sudo ufw allow 20001/tcp || true   # Kiali
  sudo ufw allow 3000/tcp  || true   # Grafana
  sudo ufw allow 16686/tcp || true   # Jaeger
fi
SCRIPT

chmod +x 01_system_setup.sh
./01_system_setup.sh
```

> ⚠️ 실행 후 **로그아웃 → 재로그인** 해야 docker 그룹이 적용됩니다.

### 4.2 containerd

Kubernetes와 cgroup 드라이버를 맞추기 위해 `SystemdCgroup = true`로 설정합니다. 이걸 빠뜨리면 kubelet과 containerd가 서로 다른 cgroup을 관리해 Pod가 불안정해집니다.

```bash
sudo apt -y install containerd.io

sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml >/dev/null
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

sudo systemctl enable --now containerd
```

### 4.3 Kubernetes 설치

```bash
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | \
  sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] \
https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /" | \
sudo tee /etc/apt/sources.list.d/kubernetes.list >/dev/null

sudo apt update
sudo apt -y install kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl   # 의도치 않은 버전 업 방지
```

### 4.4 클러스터 초기화 + Calico CNI

```bash
# 커널 모듈 / 네트워크 파라미터
cat <<'EOF' | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
sudo modprobe overlay && sudo modprobe br_netfilter

cat <<'EOF' | sudo tee /etc/sysctl.d/99-k8s.conf
net.bridge.bridge-nf-call-iptables=1
net.bridge.bridge-nf-call-ip6tables=1
net.ipv4.ip_forward=1
EOF
sudo sysctl --system

# 클러스터 초기화
sudo kubeadm init \
  --pod-network-cidr=192.168.0.0/16 \
  --cri-socket=unix:///run/containerd/containerd.sock

mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# CNI 설치
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.4/manifests/calico.yaml

# 단일 노드 구성이므로 control-plane taint 제거
kubectl taint nodes --all node-role.kubernetes.io/control-plane- || true

kubectl get nodes -o wide
```

> `--pod-network-cidr`는 Calico 기본값과 맞춰야 합니다. 다른 값을 쓰면 calico.yaml도 함께 수정해야 합니다.

### 4.5 MetalLB (LoadBalancer)

온프레미스에는 클라우드 LB가 없으므로, `type: LoadBalancer` Service에 IP를 할당해줄 MetalLB를 설치합니다. Istio IngressGateway가 EXTERNAL-IP를 받기 위해 필요합니다.

```bash
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.13.12/config/manifests/metallb-native.yaml

cat <<'EOF' | kubectl apply -f -
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata: { name: default-pool, namespace: metallb-system }
spec:
  addresses:
  - 192.168.1.240-192.168.1.250
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata: { name: l2adv, namespace: metallb-system }
spec: {}
EOF
```

### 4.6 Istio 설치

```bash
istioctl install --set profile=demo -y

# 사이드카 자동 주입 활성화
kubectl label ns default istio-injection=enabled --overwrite

kubectl -n istio-system get pods
```

> `demo` 프로파일은 모든 기능이 켜져 있어 학습용에 적합합니다. 운영에는 `default` 프로파일을 권장합니다.

### 4.7 관측 도구 (Addon)

```bash
cd "$ISTIO_DIR/samples/addons"
kubectl apply -f prometheus.yaml
kubectl apply -f grafana.yaml
kubectl apply -f kiali.yaml
kubectl apply -f jaeger.yaml
cd -

istioctl dashboard kiali   --address 0.0.0.0
istioctl dashboard grafana --address 0.0.0.0
istioctl dashboard jaeger  --address 0.0.0.0
```

| 도구 | 확인하는 것 |
|---|---|
| **Kiali** | 서비스 토폴로지, 버전별 트래픽 분배 비율 |
| **Grafana** | RPS, Success Rate, P50/P90/P99 레이턴시 |
| **Jaeger** | 요청 단위 분산 트레이싱 |
| **Prometheus** | 메트릭 저장소 |

---

## 5. 실습 1 — Blue/Green & Canary

### 5.1 구성도

```mermaid
flowchart LR
  subgraph Outside
    U[User / LoadGen]
  end

  subgraph Kubernetes_Cluster
    subgraph istio_system
      IGW[Istio IngressGateway]
    end

    subgraph default_ns
      SVCWEB[Service web]
      WEBV1[Deployment web-v1]
      WEBV2[Deployment web-v2]
      VSWEB[VirtualService web-vs]
      DRWEB[DestinationRule web-dr]
    end
  end

  U --> IGW --> SVCWEB
  SVCWEB --> WEBV1
  SVCWEB --> WEBV2
  VSWEB --> IGW
  VSWEB --> SVCWEB
  DRWEB --> SVCWEB
```

핵심은 **Service는 하나(`web`)** 라는 점입니다. Service selector는 `app: web`만 보므로 v1/v2 Pod를 모두 포함하고, 그 안에서의 분배는 Istio가 담당합니다.

### 5.2 애플리케이션 배포

```bash
kubectl apply -f manifest/base/web-configmaps.yaml
kubectl apply -f manifest/base/web-deployments.yaml
kubectl apply -f manifest/base/web-service.yaml
```

<details>
<summary>매니페스트 전문 보기</summary>

```yaml
apiVersion: v1
kind: ConfigMap
metadata: { name: nginx-html-v1 }
data:
  index.html: |
    <html><body style="background:#0ea5e9;color:white;font:24px/1.6 sans-serif;text-align:center;">
      <h1>BLUE v1</h1><p>Blue/Green &amp; Canary Demo</p>
    </body></html>
---
apiVersion: v1
kind: ConfigMap
metadata: { name: nginx-html-v2 }
data:
  index.html: |
    <html><body style="background:#10b981;color:white;font:24px/1.6 sans-serif;text-align:center;">
      <h1>GREEN v2</h1><p>Blue/Green &amp; Canary Demo</p>
    </body></html>
---
apiVersion: apps/v1
kind: Deployment
metadata: { name: web-v1, labels: { app: web, version: v1 } }
spec:
  replicas: 2
  selector: { matchLabels: { app: web, version: v1 } }
  template:
    metadata: { labels: { app: web, version: v1 } }
    spec:
      containers:
      - name: nginx
        image: nginx:1.25-alpine
        ports: [{ containerPort: 80 }]
        volumeMounts: [{ name: html, mountPath: /usr/share/nginx/html }]
      volumes: [{ name: html, configMap: { name: nginx-html-v1 } }]
---
apiVersion: apps/v1
kind: Deployment
metadata: { name: web-v2, labels: { app: web, version: v2 } }
spec:
  replicas: 2
  selector: { matchLabels: { app: web, version: v2 } }
  template:
    metadata: { labels: { app: web, version: v2 } }
    spec:
      containers:
      - name: nginx
        image: nginx:1.25-alpine
        ports: [{ containerPort: 80 }]
        volumeMounts: [{ name: html, mountPath: /usr/share/nginx/html }]
      volumes: [{ name: html, configMap: { name: nginx-html-v2 } }]
---
apiVersion: v1
kind: Service
metadata: { name: web, labels: { app: web } }
spec:
  selector: { app: web }     # version 라벨은 보지 않음 → v1/v2 모두 포함
  ports:
  - { name: http, port: 80, targetPort: 80 }
```

> **`version` 라벨이 반드시 필요합니다.** DestinationRule의 subset이 이 라벨로 Pod를 구분하기 때문입니다.

</details>

사이드카 주입 확인:

```bash
kubectl label ns default istio-injection=enabled --overwrite
kubectl rollout restart deploy web-v1 web-v2
kubectl get pods -l app=web -o wide     # READY 2/2 이어야 정상 (app + istio-proxy)
```

### 5.3 Istio 라우팅 설정

```bash
kubectl apply -f manifest/istio/gateway.yaml
kubectl apply -f manifest/istio/web-destinationrule.yaml
kubectl apply -f manifest/istio/web-vs-blue100.yaml
```

```yaml
apiVersion: networking.istio.io/v1beta1
kind: Gateway
metadata: { name: web-gw }
spec:
  selector: { istio: ingressgateway }
  servers:
  - port: { number: 80, name: http, protocol: HTTP }
    hosts: ["*"]
---
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata: { name: web-dr }
spec:
  host: web.default.svc.cluster.local
  subsets:
  - { name: v1, labels: { version: v1 } }
  - { name: v2, labels: { version: v2 } }
---
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata: { name: web-vs }
spec:
  hosts: ["*"]
  gateways: ["web-gw"]
  http:
  - route:
    - destination: { host: web.default.svc.cluster.local, subset: v1 }
      weight: 100
    - destination: { host: web.default.svc.cluster.local, subset: v2 }
      weight: 0
```

### 5.4 부하 발생

```bash
bash scripts/pf_ingress.sh
bash scripts/load_loop.sh

# 또는 직접
export INGRESS=http://VM_IP:8080
for i in {1..400}; do curl -s $INGRESS >/dev/null; done
```

### 5.5 트래픽 전환

가중치를 patch로 바꿉니다. **Pod 재시작이 없습니다** — istiod가 xDS로 Envoy 설정만 갱신합니다.

```bash
# ① Canary 시작 — 90 / 10
kubectl patch virtualservice web-vs --type='json' \
  -p='[{"op":"replace","path":"/spec/http/0/route/0/weight","value":90},
       {"op":"replace","path":"/spec/http/0/route/1/weight","value":10}]'
for i in {1..300}; do curl -s $INGRESS >/dev/null; done

# ② 50 / 50
kubectl patch virtualservice web-vs --type='json' \
  -p='[{"op":"replace","path":"/spec/http/0/route/0/weight","value":50},
       {"op":"replace","path":"/spec/http/0/route/1/weight","value":50}]'
for i in {1..300}; do curl -s $INGRESS >/dev/null; done

# ③ Green 100% — 전환 완료
kubectl patch virtualservice web-vs --type='json' \
  -p='[{"op":"replace","path":"/spec/http/0/route/0/weight","value":0},
       {"op":"replace","path":"/spec/http/0/route/1/weight","value":100}]'

# ④ 롤백 — Blue 100%
kubectl patch virtualservice web-vs --type='json' \
  -p='[{"op":"replace","path":"/spec/http/0/route/0/weight","value":100},
       {"op":"replace","path":"/spec/http/0/route/1/weight","value":0}]'
```

### 5.6 결과

| 단계 | Kiali 실측 분배 | RPS | Success Rate |
|---|---|---|---|
| V1 100% | v1 100% | 66.7 | 100% |
| V1 90 / V2 10 | v1 90.1% / v2 8.9% | 65.0 | 100% |
| V1 50 / V2 50 | v1 49.9% / v2 50.2% | 67.1 | 100% |
| V2 100% | v2 100% | 72.9 | 100% |
| 롤백 → V1 100% | v1 100% | 71.1 | 100% |

**확인된 것**

- 모든 전환 구간에서 5xx 없이 **Success Rate 100% 유지** → 무중단 성립
- 설정한 가중치와 실제 분배 비율이 거의 일치 (오차 ~1%p, 샘플 수에 기인)
- P50/P90/P99 레이턴시가 전환 전후로 유의미한 변화 없음
- 롤백이 **명령 한 줄, 수 초 내** 완료 — Pod 재배포가 없기 때문

---

## 6. 실습 2 — MSA 구조에서의 트래픽 제어

단일 서비스가 아니라 서비스가 서로를 호출하는 구조에서 Istio를 적용합니다. 티켓팅 서비스를 모사했습니다.

### 6.1 구성도

```mermaid
flowchart LR
  subgraph Internet
    U[사용자 / curl]
  end

  subgraph K8s["Kubernetes Cluster"]
    subgraph istio["istio-system"]
      LB[(Service LoadBalancer<br/>istio-ingressgateway)]
      IGW[IngressGateway Pod]
    end

    subgraph def["default ns"]
      GW[Gateway<br/>ticketing-gw]
      VS_TP[VirtualService<br/>ticketpage-vs]

      S_tp[[Service ticketpage:8080]]
      P_tp((Pod ticketpage-v1))

      S_det[[Service details:8080]]
      P_det((Pod details-v1))

      S_rev[[Service reviews:8080]]
      DR_rev[DestinationRule reviews-dr<br/>subsets: v1, v2, v3]
      VS_rev[VirtualService reviews-vs]

      P_rev2((Pod reviews-v2))
      P_rev3((Pod reviews-v3))

      S_rat[[Service ratings:8080]]
      P_rat((Pod ratings-v1))
    end
  end

  U -->|HTTP| LB --> IGW --> GW --> VS_TP --> S_tp --> P_tp

  P_tp -->|GET /details/1| S_det --> P_det
  P_tp -->|GET /reviews/1| S_rev --> VS_rev
  VS_rev -->|route 100%| P_rev2
  VS_rev -.->|mirror| P_rev3

  P_rev2 -->|GET /ratings/1| S_rat --> P_rat
  P_rev3 -->|GET /ratings/1| S_rat
```

**호출 흐름**: `ticketpage` → `details` + `reviews` → `ratings`

앞선 실습과 달리 **동서(East-West) 트래픽**이 존재합니다. 여기서 라우팅 규칙은 IngressGateway가 아니라 **호출자(ticketpage)의 사이드카**에서 적용됩니다. Kiali에서 미러링 배지가 `reviews`가 아닌 `ticketpage` 쪽에 보이는 이유입니다.

### 6.2 Traffic Mirroring

**개념**

운영 트래픽을 그대로 복제해 신버전에도 보내되, **응답은 버립니다.** 사용자는 v2의 응답만 받으므로 v3에 버그가 있어도 영향이 없습니다. "실제 프로덕션 트래픽으로 신버전을 테스트하되 위험은 0"인 방식이라 섀도우 트래픽(Shadow Traffic)이라고도 부릅니다.

```mermaid
flowchart LR
  User --> VS[Virtual Service]
  VS -->|실제 응답| V2
  VS -.->|Mirroring<br/>응답 폐기| V3
```

**YAML**

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews-vs
  namespace: default
spec:
  hosts: ["reviews", "reviews.default.svc.cluster.local"]
  http:
  - route:
    - destination:
        host: reviews.default.svc.cluster.local
        subset: v2
        port: { number: 8080 }
      weight: 100
    mirror:
      host: reviews.default.svc.cluster.local
      subset: v3
      port: { number: 8080 }
    mirrorPercentage: { value: 100 }
```

**결과**

Kiali에서 `reviews` v2로 100% 라우팅되면서 v3로도 동시에 트래픽이 흘러가는 것을 확인했습니다. v3는 `ratings`까지 정상 호출하므로 **다운스트림 연동까지 검증**됩니다.

> ⚠️ 미러링 시 주의: DB 쓰기 같은 부수효과가 있는 요청은 두 번 실행됩니다. 신버전에는 별도 테스트 DB를 붙이거나 멱등성을 보장해야 합니다.

### 6.3 헤더 기반 라우팅

**개념**

가중치 기반 분배는 **요청 단위**로 랜덤하게 결정되므로, 같은 사용자가 새로고침할 때마다 v1과 v2를 오갑니다. UI가 바뀐 버전이라면 사용자 경험이 깨집니다.

헤더 기반 라우팅은 특정 헤더가 있는 요청만 신버전으로 보내 **세션 일관성**을 확보합니다.

```mermaid
flowchart LR
  User -->|X-Canary: true| VS[Virtual Service]
  VS -->|헤더 없음| V1
  VS -->|헤더 매칭| V2
```

**YAML**

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews-vs
  namespace: default
spec:
  hosts: ["reviews", "reviews.default.svc.cluster.local"]
  http:
  - match:
    - headers:
        x-canary:
          exact: "true"
    route:
    - destination:
        host: reviews.default.svc.cluster.local
        subset: v2
        port: { number: 8080 }
      weight: 100
  - route:                      # 기본 경로 (fallback)
    - destination:
        host: reviews.default.svc.cluster.local
        subset: v1
        port: { number: 8080 }
      weight: 100
```

> `match` 블록이 위에 오고 조건 없는 `route`가 아래에 와야 합니다. VirtualService는 **위에서부터 순서대로** 매칭하므로, 순서가 바뀌면 모든 요청이 첫 번째 규칙에 걸립니다.

**검증**

```bash
# 헤더 없음 → v1
$ curl -s "http://$ING/"
{"details":{"title":"김동민 콘서트","id":"1","time":"2025-11-01T19:00:00+09:00",
 "venue":"KSPO DOME"},"service":"ticketpage",
 "reviews":{"version":"v1", ...}}

# 헤더 있음 → v2
$ curl -s -H 'x-canary: true' "http://$ING/"
{"details":{"title":"김동민 콘서트","id":"1","time":"2025-11-01T19:00:00+09:00",
 "venue":"KSPO DOME"},"service":"ticketpage",
 "reviews":{"version":"v2", ...}}
```

### 6.4 역할 기반 라우팅

**개념**

헤더 기반의 응용으로, 사용자 **역할**에 따라 버전을 분기합니다. QA/내부 테스터에게만 신버전을 노출하는 내부 테스트(Dogfooding) 시나리오입니다. 게이트웨이나 인증 계층에서 `x-user-role` 헤더를 주입하면, 클라이언트가 헤더를 조작해 신버전에 접근하는 것도 막을 수 있습니다.

```mermaid
flowchart LR
  User -->|X-Role: Tester| VS[Virtual Service]
  VS -->|일반 사용자| V1
  VS -->|Tester| V2
```

**YAML**

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews-vs
  namespace: default
spec:
  hosts:
  - reviews
  - reviews.default.svc.cluster.local
  gateways:
  - mesh                        # 메시 내부 호출에 적용
  http:
  - match:
    - headers:
        x-user-role:
          exact: "tester"
    route:
    - destination:
        host: reviews.default.svc.cluster.local
        subset: v2
        port: { number: 8080 }
      weight: 100
  - route:
    - destination:
        host: reviews.default.svc.cluster.local
        subset: v1
        port: { number: 8080 }
      weight: 100
```

> `gateways: [mesh]`는 IngressGateway를 통한 진입이 아니라 **메시 내부 서비스 간 호출**에 규칙을 적용한다는 의미입니다. `ticketpage → reviews` 호출을 제어하려면 이 설정이 필요합니다.

**검증**

```bash
$ curl -s "http://$ING/"
... "reviews":{"version":"v1", ...}

$ curl -s -H 'x-user-role: tester' "http://$ING/"
... "reviews":{"version":"v2", ...}
```

### 6.5 세 방식 비교

| 방식 | 사용자 영향 | 세션 일관성 | 주 용도 |
|---|---|---|---|
| 가중치 (Canary) | 있음 (일부 사용자) | ✗ | 점진적 전면 배포 |
| Mirroring | 없음 | — | 부하·호환성 사전 검증 |
| 헤더 기반 | 헤더 보유자만 | ✓ | 특정 클라이언트 대상 A/B |
| 역할 기반 | 특정 역할만 | ✓ | 내부 테스터 Dogfooding |

---

## 7. 트러블슈팅

### 증상: Pod가 계속 CrashLoopBackOff

```
$ kubectl get pods -l app=web
NAME                      READY   STATUS             RESTARTS      AGE
web-v1-747f79f586-7n65d   1/2     CrashLoopBackOff   5 (23s ago)   3m35s
web-v1-7c4944589b-qmdjl   1/2     CrashLoopBackOff   4 (18s ago)   119s
web-v2-84f96b8c9d-ntssr   1/2     CrashLoopBackOff   4 (29s ago)   119s
web-v2-84f96b8c9d-tv4mn   1/2     Error              2 (26s ago)   29s
```

컨테이너별 READY 상태를 보면 사이드카(`istio-proxy`)는 살아있고 앱 컨테이너만 죽고 있었습니다.

```
$ kubectl get pods -l app=web \
    -o custom-columns=NAME:.metadata.name,READY:.status.containerStatuses[*].ready
NAME                      READY
web-v1-747f79f586-7n65d   true,false      # nginx=true, ... 컨테이너 순서에 따라 하나가 false
web-v2-86cc5c747b-8cr9j   true,false
```

### 원인 파악

앱 컨테이너 로그를 직접 확인했습니다.

```
$ POD=$(kubectl get pod -l app=web -o jsonpath='{.items[0].metadata.name}')
$ kubectl logs "$POD" -c nginx --tail=200
...
2025/10/13 14:25:09 [emerg] 1#1: host not found in upstream
  "api.default.svc.cluster.local" in /etc/nginx/nginx.conf:6
nginx: [emerg] host not found in upstream "api.default.svc.cluster.local"
```

**nginx는 기동 시점에 `upstream` 블록의 호스트명을 DNS로 해석합니다.** 해석에 실패하면 설정 오류로 판단하고 즉시 종료합니다. `api` Service를 아직 배포하지 않은 상태여서 DNS 레코드가 없었고, nginx가 부팅하자마자 죽는 루프에 빠진 것입니다.

Istio 문제로 오해하기 쉬운데, 사이드카는 정상이었고 순수하게 **배포 순서**의 문제였습니다.

### 해결

의존 대상인 `api` Service를 먼저 배포했습니다.

```bash
$ kubectl apply -f manifest/base/api-deployments.yaml
deployment.apps/api-v1 created
deployment.apps/api-v2 created

$ kubectl apply -f manifest/base/api-service.yaml
service/api created

$ kubectl get pods -l app=api \
    -o custom-columns=NAME:.metadata.name,READY:.status.containerStatuses[*].ready
NAME                      READY
api-v1-77b756c94d-4tnm8   true,true
api-v1-77b756c94d-fgjbk   true,true
api-v2-fbc556664-8t8lp    true,true
api-v2-fbc556664-n4d6s    true,true
```

### 배운 점 / 재발 방지

| 항목 | 내용 |
|---|---|
| **디버깅 순서** | `kubectl get pods`의 `1/2`를 보면 **어느 컨테이너가 죽는지** 먼저 특정 → `-c <container>`로 로그 확인 |
| **배포 순서** | 참조되는 Service를 먼저 만들 것. Service 객체만 있으면 Endpoint가 비어 있어도 DNS는 해석됨 |
| **근본 대책** | nginx에서 변수를 사용해 런타임 해석으로 미루기 <br/>`resolver kube-dns.kube-system.svc.cluster.local valid=10s;`<br/>`set $upstream api.default.svc.cluster.local;`<br/>`proxy_pass http://$upstream:8080;` |
| **오해 방지** | 사이드카가 붙은 Pod의 장애가 항상 Istio 탓은 아님. 앱 로그를 먼저 볼 것 |

---

## 8. 피드백 및 향후 계획

### 8.1 멘토 피드백 — L4 MSA vs Spring MSA(L7)

**계층별 관점 정리**

| 관점 | 담당 계층 | 예시 | 특징 |
|---|---|---|---|
| L4 | IP:PORT 단위 분산 | Kubernetes Service, 클라우드 LB | 패킷 레벨 라우팅·헬스체크. HTTP 내용을 모름 |
| L7 (애플리케이션) | 코드/라이브러리 | Spring Cloud Gateway, Resilience4j, Feign | 재시도·타임아웃·서킷브레이커를 라이브러리로 구현 |
| L7 (인프라) | 사이드카/게이트웨이 | Istio(Envoy), Linkerd | 동일 기능을 플랫폼으로 외부화. 코드 수정 불필요 |

한 줄 정리: **L4는 "연결 분산", L7은 "요청 단위 제어"**

**"Spring MSA의 컨트롤러를 Istio로 옮길 수 있나?"**

- **컨트롤러 자체는 옮길 수 없습니다.** `@RestController`는 도메인 비즈니스 로직이고, 메시는 트래픽·보안·관측을 담당할 뿐 엔드포인트 구현을 대체하지 않습니다.
- **컨트롤러 주변의 크로스커팅 관심사는 옮길 수 있습니다.**

| Spring에서 | → Istio에서 |
|---|---|
| Resilience4j 재시도/타임아웃/서킷브레이커 | `DestinationRule` (outlierDetection, connectionPool) |
| Gateway의 카나리·헤더 라우팅·미러링 | `VirtualService` |
| 서비스 간 TLS, JWT 검증, 인가 필터 | `PeerAuthentication` / `RequestAuthentication` / `AuthorizationPolicy` |
| Micrometer 수동 계측 | Envoy 기반 텔레메트리 (자동) |

즉 **비즈니스 엔드포인트는 그대로 두고, 트래픽·보안·관측만 외부화**하는 것이 올바른 분리입니다.

**HTTP 버전과 nginx 지원**

| 버전 | 전송 계층 | 특징 |
|---|---|---|
| HTTP/1.1 | TCP | 커넥션 유지는 되나 멀티플렉싱 없음 → HOL 블로킹 영향 큼 |
| HTTP/2 | TCP | 단일 연결 멀티플렉싱, HPACK 헤더 압축. TCP 레벨 HOL은 잔존 |
| HTTP/3 | QUIC(UDP) | 스트림 독립 멀티플렉싱, 0-RTT, 패킷 손실에 강함 (RFC 9114) |

- nginx는 HTTP/2를 오래전부터 지원, **HTTP/3(QUIC)는 1.25.0+** 부터 공식 지원
- 다만 **업스트림 방향 HTTP/3 프록시는 여전히 제한적** — 보통 `클라이언트 ↔ H3 ↔ nginx ↔ H1.1/H2 ↔ 백엔드` 조합
- QUIC은 TLS 1.3 필수이며, 방화벽·LB가 **UDP 443**을 통과시켜야 함

```nginx
server {
    listen 443 ssl http2;          # HTTP/2
    listen 443 quic reuseport;     # HTTP/3 (QUIC)

    ssl_certificate     /etc/ssl/fullchain.pem;
    ssl_certificate_key /etc/ssl/privkey.pem;
    ssl_protocols       TLSv1.3;

    add_header Alt-Svc 'h3=":443"; ma=86400';   # H3 사용 유도

    location / { proxy_pass http://app:8080; }
}
```

### 8.2 향후 계획

1. **Istio mTLS** — `PeerAuthentication`으로 서비스 간 통신 자동 암호화, STRICT 모드 적용
2. **Istio vs Linkerd** — Istio는 L7 정책이 풍부하고 게이트웨이로 엣지까지 커버, Linkerd는 경량·단순·mTLS 기본값에 집중. 동일 시나리오로 오버헤드와 설정 복잡도 비교
3. **Ambient Mesh** — 사이드카 없는 Istio. Pod당 프록시 리소스 부담 제거 효과 측정

**추가 실험 로드맵 (피드백 반영)**

- Resilience4j로 구현한 재시도/서킷브레이커를 `DestinationRule`로 이전하고 동작 동등성 검증
- 컨트롤러의 JWT 검증 필터를 제거하고 `RequestAuthentication` + `AuthorizationPolicy`로 대체
- 손실 네트워크를 에뮬레이션해 HTTP/2 vs HTTP/3 지표 비교

---

## 9. 참고 자료

- [Istio Architecture](https://istio.io/latest/docs/ops/deployment/architecture/)
- [Envoy Proxy](https://www.envoyproxy.io/)
- [서비스 메시 등장 배경](https://mangkyu.tistory.com/307)
- [Istio 개념 정리](https://isn-t.tistory.com/43)
- [Service Mesh 스펙트럼 (MSA School)](https://www.msaschool.io/operation/operation/operation-five/)
- [Service Mesh & Istio](https://gruuuuu.hololy.org/cloud/service-mesh-istio/)
- [F5/NGINX — Building Microservices: IPC](https://www.f5.com/company/blog/nginx/building-microservices-inter-process-communication)
- [카카오 기술블로그 — 이모티콘팀 MSA](https://tech.kakao.com/posts/457)
- [Managing the Kubernetes and Istio ecosystem (Capgemini)](https://www.capgemini.com/insights/expert-perspectives/managing-the-kubernetes-and-istio-ecosystem/)
