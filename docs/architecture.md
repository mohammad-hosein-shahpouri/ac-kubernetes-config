# معماری سیستم

این سند معماری فنی کل پلتفرم تعریف‌شده در مخزن `ac-kubernetes-config` را در پنج لایه اصلی بررسی می‌کند: **GitOps و کنترل دسترسی**، **ذخیره‌سازی**، **شبکه و Gateway**، **زیرساخت هوش مصنوعی (KubeRay و Qwen)** و **پایش و مشاهده‌پذیری (Observability)**.

---

## ۱. توپولوژی زیرساخت و نودها

بر اساس پیکربندی [`services/ping-exporter/values.override.yaml`](../services/ping-exporter/values.override.yaml) و تنظیمات Scheduling در سرویس‌های دیگر:

| نقش | نام نود | آدرس IP | بارهای کاری پین‌شده / ویژه |
| :--- | :--- | :--- | :--- |
| Control Plane | `master1` | `172.16.2.15` | Control Plane کوبرنتیز + DaemonSetها (`node-exporter`, `ping-exporter`, `openebs-lvm`) |
| Control Plane | `master2` | `172.16.2.241` | Control Plane کوبرنتیز + DaemonSetها |
| Control Plane | `master3` | `172.16.2.108` | Control Plane کوبرنتیز + میزبان IP سرویس `argocd-server` |
| Worker | `worker1` | `172.16.2.45` | پاد اصلی `qwen-service` (پین‌شده با `nodeSelector`) + میزبان IP سرویس `ray-gateway` |
| Worker | `worker2` | `172.16.2.114` | میزبان IP اشتراکی `Grafana` و `VMSingle` |

> **نکته:** تمام DaemonSetهای زیرساختی شامل `prometheus-node-exporter`، `ping-exporter` و `openebs` (`lvmNode`) دارای `toleration` با `operator: Exists` هستند تا روی نودهای Control Plane نیز اجرا شوند. همچنین `prometheus-adapter` با `nodeAffinity` اختصاصی و `podAntiAffinity` روی نودهای `control-plane` زمان‌بندی می‌شود.

---

## ۲. لایه GitOps (Argo CD)

مدیریت چرخه عمر تمام سرویس‌ها به‌صورت Declarative توسط Argo CD انجام می‌شود:

- **پروژه مرکزی ([`appProject.yaml`](../appProject.yaml)):**
  - نام پروژه: `arvancloud-challenge` در namespace `argocd`.
  - فضای نام‌های مجاز مقصد (`destinations`): `kube-system`, `openebs`, `ray-system`, `envoyproxy`, `monitoring`.
  - دسترسی کامل به منابع سطح کلاستر (`clusterResourceWhitelist: "*"`) برای ایجاد CRDها، `StorageClass` و `GatewayClass`.
  - فعال‌سازی هشدار برای منابع یتیم (`orphanedResources.warn: true`).
- **الگوی Multi-Source Application:**
  اکثر فایل‌های [`apps/*.yaml`](../apps) از الگوی چندمنبعی Argo CD استفاده می‌کنند:
  1. منبع اول (`helm-chart`): دریافت چارت رسمی Helm (از رجیستری‌های HTTP یا OCI مانند `oci://docker.io/envoyproxy/gateway-helm`).
  2. منبع دوم (`values` با ref): ارجاع به همین مخزن Git (`develop`) برای خواندن `$values/services/<app>/values.override.yaml`.
  3. منبع سوم (`additional-resources` در صورت نیاز): استقرار مانیفست‌های تکمیلی کوبرنتیز (مانند `StorageClass`, `GatewayClass` یا CRهای VictoriaMetrics) در همان چرخه همگام‌سازی.
- **سیاست همگام‌سازی (`syncPolicy`):**
  تمامی اپلیکیشن‌ها دارای `automated.prune: true` و `automated.selfHeal: true` هستند و در صورت استفاده از CRDهای بزرگ از `ServerSideApply=true` و `RespectIgnoreDifferences=true` بهره می‌برند.

---

## ۳. لایه ذخیره‌سازی (OpenEBS LocalPV LVM)

در [`apps/openebs.yaml`](../apps/openebs.yaml) و [`services/openebs/values.override.yaml`](../services/openebs/values.override.yaml):

- از میان موتورهای OpenEBS (`lvm`, `zfs`, `rawfile`, `hostpath`, `mayastor`)، تنها **`local.lvm`** فعال است و موتورهای دیگر (و کامپوننت‌های لاگ‌گیری Loki/Alloy) غیرفعال شده‌اند تا سربار منابع به حداقل برسد.
- در [`services/openebs/additional-resources/storageClass.yaml`](../services/openebs/additional-resources/storageClass.yaml)، کلاس ذخیره‌سازی `openebs-lvm` با مشخصات زیر ساخته می‌شود:
  - `provisioner: local.csi.openebs.io`
  - `volumeBindingMode: WaitForFirstConsumer` (تا حجم روی همان نودی ساخته شود که پاد مصرف‌کننده زمان‌بندی می‌شود)
  - `allowVolumeExpansion: true`
  - `vgPattern: "lvmvg.*"` و `shared: "yes"`
- مصرف‌کنندگان فعلی دیسک دائمی:
  - `VMSingle` با ظرفیت `20Gi` ([`vmsingle.yaml`](../services/victoriametrics/additional-resources/vmsingle.yaml))
  - `Grafana` با ظرفیت `5Gi` ([`values.override.yaml`](../services/kube-prometheus-stack/values.override.yaml))

---

## ۴. لایه شبکه و Ingress (Envoy Gateway + Cilium LB-IPAM)

به‌جای Ingress Controller سنتی، از استاندارد **Kubernetes Gateway API (`v1`)** با کنترلر **Envoy Gateway** (`1.10.0`) و تخصیص IP توسط **Cilium LB-IPAM** استفاده شده است:

```mermaid
flowchart LR
    Client["کلاینت / کاربر"] -->|":8000 (LLM API)"| GW["Gateway: ray-gateway<br/>172.16.2.45"]
    Client -->|":8265 (Ray Dashboard)"| GW
    Client -->|":8080 (Metrics)"| GW

    GW --> Route["HTTPRoute: ray-cluster-route<br/>Match: Host header exact"]
    Route -->|"Host: 172.16.2.45:8000"| ServeSvc["Service: qwen-service-serve-svc:8000"]
    Route -->|"Host: 172.16.2.45:8265"| HeadDash["Service: qwen-service-head-svc:8265"]
    Route -->|"Host: 172.16.2.45:8080"| HeadMetrics["Service: qwen-service-head-svc:8080"]

    ServeSvc --> Pod["Pod: qwen-service head<br/>(worker1)"]
    HeadDash --> Pod
    HeadMetrics --> Pod
```

- **GatewayClass:** در [`gatewayClass.yaml`](../services/envoyproxy/additional-resources/gatewayClass.yaml) کلاس `envoyproxy` با `controllerName: gateway.envoyproxy.io/gatewayclass-controller` تعریف شده است.
- **تخصیص IP اشتراکی در Cilium:**
  - برای `Grafana` (پورت `80`) و `VMSingle` (پورت `8428`) هر دو از `lbipam.cilium.io/ips: "172.16.2.114"` با کلید اشتراک‌گذاری یکسان `lbipam.cilium.io/sharing-key: "zgZpYmjS0wfx"` استفاده کرده‌اند تا هر دو سرویس بدون تداخل پورت روی یک IP در دسترس باشند.
  - برای `ray-gateway` در [`02-gateway.yaml`](../services/qwen-service/02-gateway.yaml) از انوتیشن `io.cilium/lb-ipam-ips: 172.16.2.45` استفاده شده است.
- **مسیریابی در `HTTPRoute`:**
  در [`03-httpRoute.yaml`](../services/qwen-service/03-httpRoute.yaml)، قوانین مسیریابی بر اساس تطبیق دقیق هدر `Host` (`172.16.2.45:8265`, `172.16.2.45:8080`, `172.16.2.45:8000`) ترافیک را به سرویس‌های پایدار ساخته‌شده توسط KubeRay (`qwen-service-head-svc` و `qwen-service-serve-svc`) هدایت می‌کنند.

---

## ۵. لایه سرویس‌دهی هوش مصنوعی (`qwen-service` و KubeRay)

این لایه مسئول اجرای مدل زبانی روی CPU با استفاده از **Ray Serve** و موتور استنتاج **vLLM** است:

- **اپراتور:** [`apps/kuberay-operator.yaml`](../apps/kuberay-operator.yaml) اپراتور KubeRay نسخه `1.7.0` را در فضای نام `ray-system` مستقر می‌کند.
- **ساختار تک‌پاد `RayService` ([`01-rayService.yaml`](../services/qwen-service/01-rayService.yaml)):**
  - از Ray نسخه `2.44.1` استفاده می‌کند و `workerGroupSpecs: []` است؛ یعنی کل Head، GCS، Dashboard و Deployment سرو مدل داخل یک پاد (پین‌شده روی `worker1`) اجرا می‌شوند.
  - ایمیج کانتینر: `ghcr.io/mohammad-hosein-shahpouri/ac-serve-api:v0.1.2` (`imagePullPolicy: Always`).
  - تنظیمات `serveConfigV2`:
    - اپلیکیشن `qwen-app` با `route_prefix: /` و `import_path: main:entrypoint`.
    - دیپلویمنت `qwen_vllm_deployment` با `num_replicas: 1` و `num_cpus: 4` (`num_gpus: 0`).
  - تخصیص منابع پاد: درخواست `3 CPU` و `6Gi RAM`؛ سقف `5 CPU` و `12Gi RAM`؛ همراه با `num-cpus: "4"` در `rayStartParams`.
  - متغیرهای محیطی استنتاج CPU:
    - `VLLM_TARGET_DEVICE=cpu`
    - `VLLM_CPU_KVCACHE_SPACE=2` (اختصاص ۲ گیگابایت برای KV Cache روی CPU)
    - `VLLM_CPU_OMP_THREADS_BIND=nobind`
    - `TORCH_COMPILE_DISABLE=1` (جلوگیری از نیاز به کامپایلر `g++` در زمان اجرا)
  - پروفایل امنیتی `appArmorProfile.type: Unconfined` برای عملکرد صحیح سیگنال‌دهی درون‌پادی در کرنل/کانتینردی میزبان.
- **یکپارچگی داشبورد Ray با Grafana و VictoriaMetrics:**
  پاد `qwen-service` با متغیرهای محیطی `RAY_PROMETHEUS_HOST`, `RAY_PROMETHEUS_NAME=VictoriaMetrics`, `RAY_GRAFANA_HOST` (آدرس داخلی سرویس Grafana) و `RAY_GRAFANA_IFRAME_HOST=http://172.16.2.114` (آدرس قابل دسترس مرورگر کاربر) تنظیم شده است تا نمودارهای Grafana مستقیماً داخل رابط Ray Dashboard نمایش داده شوند.

---

## ۶. لایه مشاهده‌پذیری و مانیتورینگ (Observability)

معماری پایش به‌گونه‌ای طراحی شده است که ضمن استفاده از اکوسیستم CRDهای استاندارد **Prometheus Operator** (`ServiceMonitor`, `PodMonitor`, `PrometheusRule`)، موتور ذخیره‌سازی و جمع‌آوری متریک به‌طور کامل توسط **VictoriaMetrics** جایگزین شود.

```mermaid
flowchart LR
    subgraph Sources["منابع متریک"]
        CP["Control Plane<br/>(APIServer, Kubelet, Etcd, Scheduler, Controller, CoreDNS, Proxy)"]
        NE["Node Exporter &<br/>kube-state-metrics"]
        Ping["ping-exporter<br/>(podAnnotations)"]
        Ray["qwen-service<br/>(:8080/metrics via ServiceMonitor)"]
        VMSelf["VictoriaMetrics Operator<br/>(VMServiceScrape)"]
    end

    subgraph Converter["VictoriaMetrics Operator"]
        Conv["Prometheus CRD Converter<br/>(ServiceMonitor/PodMonitor -> VM*)"]
    end

    CP & NE & Ray -->|CRD| Conv
    Conv --> VMA["VMAgent<br/>(scrape 15s / timeout 12s)"]
    Ping -->|"inlineScrapeConfig<br/>(kubernetes-pods)"| VMA
    VMSelf --> VMA

    VMA -->|"remoteWrite"| VMS["VMSingle (:8428)<br/>Retention: 14d | OpenEBS 20Gi"]
    VMS -->|"PromQL / MetricsQL"| Graf["Grafana (:80)<br/>Default DS: VictoriaMetrics (uid: prometheus)"]
    VMS -->|"Evaluate Rules (15s)"| VMAl["VMAlert"] --> VMAM["VMAlertmanager (:9093)"]
    VMS -->|"Resource Metrics API"| PA["Prometheus Adapter"] --> K8sAPI["Kubernetes Metrics API<br/>(HPA / kubectl top)"]
```

اجزای کلیدی این لایه:

1. **`kube-prometheus-stack` ([`values.override.yaml`](../services/kube-prometheus-stack/values.override.yaml)):**
   - کامپوننت‌های `prometheusOperator`, `prometheus`, `alertmanager` و `defaultRules` غیرفعال شده‌اند.
   - `crds`, `nodeExporter`, `kubeStateMetrics` و `grafana` فعال نگه داشته شده‌اند.
   - تمام `ServiceMonitor`های Control Plane به سکرت توکن اختصاصی `vmagent-victoriametrics-token` (ایجادشده در [`vmagent-token-secret.yaml`](../services/victoriametrics/additional-resources/vmagent-token-secret.yaml)) ارجاع داده شده‌اند تا `VMAgent` مجوز اسکرپ متریک‌های سیستم را داشته باشد.
   - Grafana با `persistence` (۵ گیگابایت روی `openebs-lvm`)، `allow_embedding: true` و دسترسی `auth.anonymous` (نقش `Viewer`) پیکربندی شده است تا نمایش iframe در Ray Dashboard بدون خطای احراز هویت انجام شود.
2. **پشته VictoriaMetrics ([`services/victoriametrics/`](../services/victoriametrics)):**
   - **`victoriametrics` Operator (`0.69.0`):** تبدیل خودکار `PodMonitor`/`ServiceMonitor`/`PrometheusRule` به CRDهای `VMPodScrape`/`VMServiceScrape`/`VMRule` با حفظ `ownerReferences` و افزودن annotationهای نادیده‌گرفتن تغییرات در Argo CD.
   - **`VMSingle`:** دیتابیس متریک تک‌نودی با نگهداری `14d` و حجم `20Gi`.
   - **`VMAgent`:** اسکرپ خودکار تمام منابع تبدیل‌شده (`selectAllByDefault: true`) + دو Job درون‌خطی (`inlineScrapeConfig`) برای اسکرپ بر اساس annotationهای `prometheus.io/scrape: "true"` روی پادها و EndpointSliceها.
   - **`VMAlert` و `VMAlertmanager`:** ارزیابی قوانین هشدار در بازه `15s` و مسیریابی آلرت‌ها.
3. **`prometheus-adapter` ([`values.override.yaml`](../services/prometheus-adapter/values.override.yaml)):**
   - کوئری‌های CPU و Memory کانتینرها و نودها را از `http://vmsingle-victoriametrics.monitoring.svc:8428` می‌خواند و در دسترس API کوبرنتیز قرار می‌دهد.
4. **`ping-exporter` ([`values.override.yaml`](../services/ping-exporter/values.override.yaml)):**
   - به‌صورت `DaemonSet` روی تمام نودها (از جمله masterها) اجرا می‌شود و هر ۲ ثانیه پینگ ICMP به ۵ نود کلاستر می‌فرستد. متریک‌ها در پورت `9427` با `podAnnotations` منتشر شده و توسط `inlineScrapeConfig` در `VMAgent` جمع‌آوری می‌شوند.
