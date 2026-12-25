# مستندات پیکربندی کوبرنتیز چالش ابر آروان (`ac-kubernetes-config`)

این مخزن شامل مانیفست‌های **GitOps** برای استقرار و مدیریت یک کلاستر کوبرنتیز مجهز به **Argo CD**، زیرساخت ذخیره‌سازی محلی (**OpenEBS LVM**)، گیت‌وی شبکه (**Envoy Gateway** با **Cilium LB-IPAM**)، سرویس‌دهی مدل زبانی بزرگ روی CPU (**KubeRay + Ray Serve + vLLM** برای مدل `Qwen`) و پشته کامل مانیتورینگ و پایش (**VictoriaMetrics + Grafana + Exporters + Prometheus Adapter**) است.

---

## فهرست مستندات

- **[معماری سیستم (`docs/architecture.md`)](docs/architecture.md):** تشریح لایه‌های معماری، توپولوژی کلاستر، جریان ترافیک شبکه، مسیر متریک‌ها و تعامل کامپوننت‌ها.
- **[روند پیاده‌سازی (`docs/implementation-guide.md`)](docs/implementation-guide.md):** ترتیب گام‌به‌گام استقرار، الگوی چندمنبعی Argo CD، همگام‌سازی Waveها، تنظیمات کلیدی و راهنمای نگهداری.
- **[تصمیمات فنی و چالش‌ها (`docs/technical-decisions.md`)](docs/technical-decisions.md):** دلیل انتخاب فناوری‌ها، بازبینی‌های معماری (مهاجرت از Prometheus به VictoriaMetrics و بازطراحی `qwen-service`) و راه‌حل مشکلات واقعی محیط اجرا.
- **[بنچمارک و بهینه‌سازی (`docs/benchmark.md`)](docs/benchmark.md):** کانفیگ قبل/بعد از بهینه‌سازی منابع، روش تست بار و نتایج مقایسه‌ای.
- **[گزارش تغییرات هوش مصنوعی (`ai-usage.md`)](ai-usage.md):** تاریخچه خلاصه تغییرات ثبت‌شده با کمک ابزارهای هوشمند.

---

## نمای کلی معماری

```mermaid
flowchart TB
    Git["Git Repository<br/>(develop branch)"] --> Argo["Argo CD<br/>Project: arvancloud-challenge"]

    subgraph Platform["زیرساخت و سرویس‌های پایه"]
        OpenEBS["OpenEBS 4.6.2<br/>StorageClass: openebs-lvm"]
        Envoy["Envoy Gateway 1.10.0<br/>GatewayClass: envoyproxy"]
        KubeRayOp["KubeRay Operator 1.7.0<br/>ns: ray-system"]
    end

    subgraph AI["سرویس هوش مصنوعی (ns: ray-system)"]
        RayGW["Gateway: ray-gateway<br/>IP: 172.16.2.45"]
        HTTPRoute["HTTPRoute: ray-cluster-route"]
        QwenSvc["RayService: qwen-service<br/>ac-serve-api:v0.1.2 (worker1)"]
    end

    subgraph Monitoring["پشته مانیتورینگ (ns: monitoring)"]
        VMOp["VictoriaMetrics Operator 0.69.0"]
        VMAgent["VMAgent (scrape 15s)"]
        VMSingle["VMSingle (:8428)<br/>IP: 172.16.2.114"]
        VMAlert["VMAlert + VMAlertmanager (:9093)"]
        Grafana["Grafana (:80)<br/>IP: 172.16.2.114"]
        Exporters["Node Exporter + kube-state-metrics<br/>+ ping-exporter"]
        PromAdapter["Prometheus Adapter 5.5.0"]
    end

    Argo --> Platform
    Argo --> AI
    Argo --> Monitoring

    Envoy --> RayGW --> HTTPRoute --> QwenSvc
    OpenEBS --> VMSingle
    OpenEBS --> Grafana
    Exporters --> VMAgent
    QwenSvc -->|"/metrics (:8080)"| VMAgent
    VMAgent -->|"remoteWrite"| VMSingle
    VMSingle --> Grafana
    VMSingle --> VMAlert --> VMAlertmanager
    VMSingle --> PromAdapter
    Grafana -.->|"iframe Dashboard"| QwenSvc
```

---

## فهرست اپلیکیشن‌های Argo CD

تمامی اپلیکیشن‌ها تحت پروژه [`appProject.yaml`](appProject.yaml) (`arvancloud-challenge`) تعریف شده‌اند و از برنچ `develop` مخزن همگام‌سازی می‌شوند:

| اپلیکیشن | فایل تعریف | نوع / چارت و نسخه | Namespace | توضیح |
| :--- | :--- | :--- | :--- | :--- |
| **Argo CD** | [`services/argocd/values.override.yaml`](services/argocd/values.override.yaml) | Helm Override | `argocd` | رابط وب Argo CD با IP اختصاصی `172.16.2.108` |
| **OpenEBS** | [`apps/openebs.yaml`](apps/openebs.yaml) | `openebs` (`4.6.2`) | `openebs` | موتور ذخیره‌سازی LocalPV LVM و `StorageClass` با نام `openebs-lvm` |
| **Envoy Proxy** | [`apps/envoyproxy.yaml`](apps/envoyproxy.yaml) | `gateway-helm` (`1.10.0`) | `envoyproxy` | کنترلر Kubernetes Gateway API و تعریف `GatewayClass` (`envoyproxy`) |
| **KubeRay Operator** | [`apps/kuberay-operator.yaml`](apps/kuberay-operator.yaml) | `kuberay-operator` (`1.7.0`) | `ray-system` | اپراتور مدیریت `RayCluster` و `RayService` |
| **Qwen Service** | [`apps/qwen-service.yaml`](apps/qwen-service.yaml) | Raw Manifests | `ray-system` | استقرار سرویس استنتاج LLM مبتنی بر Ray Serve + vLLM (`ac-serve-api:v0.1.2`) |
| **Ray Cluster (Legacy)** | [`apps/ray-cluster.yaml`](apps/ray-cluster.yaml) | `ray-cluster` (`1.7.0`) | `ray-system` | پیکربندی اولیه کلاستر Ray (جایگزین‌شده با `qwen-service`) |
| **kube-prometheus-stack** | [`apps/kube-prometheus-stack.yaml`](apps/kube-prometheus-stack.yaml) | `kube-prometheus-stack` (`96.9.1`) | `monitoring` | CRDها، `nodeExporter`، `kubeStateMetrics` و `Grafana` (بدون Prometheus و Alertmanager داخلی) |
| **VictoriaMetrics** | [`apps/victoriametrics.yaml`](apps/victoriametrics.yaml) | `victoria-metrics-operator` (`0.69.0`) | `monitoring` | موتور مرکزی متریک (`VMSingle`, `VMAgent`, `VMAlert`, `VMAlertmanager`) |
| **Prometheus Adapter** | [`apps/prometheus-adapter.yaml`](apps/prometheus-adapter.yaml) | `prometheus-adapter` (`5.5.0`) | `monitoring` | تبدیل متریک‌های VictoriaMetrics به Custom/Resource Metrics API کوبرنتیز |
| **Ping Exporter** | [`apps/ping-exporter.yaml`](apps/ping-exporter.yaml) | `ping-exporter` (`1.2.1`) | `monitoring` | پایش تاخیر و دسترس‌پذیری ICMP بین تمامی ۵ نود کلاستر |

---

## نقاط دسترسی و آدرس‌های شبکه (Cilium LB-IPAM)

بر اساس تنظیمات فایل‌های پروژه و [`ping-exporter`](services/ping-exporter/values.override.yaml)، توپولوژی گره‌ها و IPهای LoadBalancer به شرح زیر است:

- **گره‌های کلاستر:**
  - Control Plane: `master1` (`172.16.2.15`), `master2` (`172.16.2.241`), `master3` (`172.16.2.108`)
  - Workers: `worker1` (`172.16.2.45`), `worker2` (`172.16.2.114`)
- **سرویس‌های Expose شده:**
  - **Argo CD Server:** `172.16.2.108` (با `lbipam.cilium.io/sharing-key: "rjCzPOjq7wBw"`)
  - **Grafana & VMSingle (اشتراکی روی یک IP):** `172.16.2.114` (با `lbipam.cilium.io/sharing-key: "zgZpYmjS0wfx"`؛ Grafana روی پورت پیش‌فرض `80` و VMSingle روی پورت `8428`)
  - **Ray / Qwen Gateway (`ray-gateway`):** `172.16.2.45` (پورت‌های `8000` برای Serve API، `8265` برای Ray Dashboard و `8080` برای Metrics در `HTTPRoute` فعال هستند؛ Listenerهای `10001` و `6379` نیز در `Gateway` تعریف شده‌اند)

---

## ساختار مخزن

```text
.
├── appProject.yaml                         # تعریف پروژه Argo CD و محدوده Namespaceها
├── ai-usage.md                             # لاگ تغییرات انجام‌شده با هوش مصنوعی
├── apps/                                   # فایل‌های Application مربوط به Argo CD
├── docs/                                   # مستندات جامع معماری، پیاده‌سازی و تصمیمات فنی
└── services/
    ├── argocd/                             # تنظیمات سرویس LoadBalancer برای Argo CD
    ├── envoyproxy/                         # مقادیر Helm و GatewayClass
    ├── kube-prometheus-stack/              # Grafana، Node Exporter، KSM و ServiceMonitorهای Control Plane
    ├── kuberay-operator/                   # مقادیر اپراتور KubeRay
    ├── openebs/                            # تنظیمات LVM LocalPV و StorageClass (openebs-lvm)
    ├── ping-exporter/                      # DaemonSet پایش ICMP نودهای کلاستر
    ├── prometheus-adapter/                 # اتصال Resource Metrics به VMSingle
    ├── qwen-service/                       # RayService، Gateway، HTTPRoute، ServiceMonitor و داشبوردها
    ├── ray-cluster/                        # مانیفست‌های اولیه RayCluster (منسوخ/مرجع)
    └── victoriametrics/                    # VMSingle، VMAgent، VMAlert، VMAlertmanager و توکن RBAC
```
