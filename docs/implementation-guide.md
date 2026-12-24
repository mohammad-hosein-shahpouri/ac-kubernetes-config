# روند پیاده‌سازی و استقرار (Implementation Guide)

این مستند چگونگی پیاده‌سازی ساختار GitOps، ترتیب منطقی استقرار کامپوننت‌ها، همگام‌سازی وابستگی‌ها با Argo CD Sync Waves و مراحل تکامل پروژه تا وضعیت فعلی را توضیح می‌دهد.

---

## ۱. پیش‌نیازهای کلاستر

پیش از اعمال مانیفست‌های این مخزن، موارد زیر روی کلاستر کوبرنتیز برقرار است:

- **شبکه CNI:** Cilium با قابلیت **LB-IPAM** فعال جهت تخصیص IPهای `172.16.2.45`, `172.16.2.108` و `172.16.2.114`.
- **دیسک‌های LVM روی نودها:** وجود Volume Group مطابق با الگوی `lvmvg.*` برای سرویس‌دهی OpenEBS LVM LocalPV.
- **نصب اولیه Argo CD:** در فضای نام `argocd` همراه با اعمال تنظیمات [`services/argocd/values.override.yaml`](../services/argocd/values.override.yaml) برای دسترسی به پنل Argo CD روی `172.16.2.108`.
- **اتصال به مخزن Git:** مخزن `https://github.com/mohammad-hosein-shahpouri/ac-kubernetes-config.git` روی برنچ `develop`.

---

## ۲. ترتیب استقرار و راه‌اندازی (Deployment Sequence)

فرایند پیاده‌سازی به ۶ فاز وابسته تقسیم می‌شود تا پیش‌نیازهای هر لایه (CRDها، Storage، Gateway و اپراتورها) پیش از بارهای کاری اصلی آماده باشند:

```mermaid
flowchart TD
    Step1["فاز ۱: پروژه Argo CD<br/>appProject.yaml"] --> Step2["فاز ۲: ذخیره‌سازی<br/>apps/openebs.yaml -> StorageClass openebs-lvm"]
    Step2 --> Step3["فاز ۳: شبکه و Gateway<br/>apps/envoyproxy.yaml -> GatewayClass envoyproxy"]
    Step2 --> Step4["فاز ۴: پشته مانیتورینگ<br/>kube-prometheus-stack -> victoriametrics -> adapter & ping-exporter"]
    Step3 --> Step5["فاز ۵: اپراتور Ray<br/>apps/kuberay-operator.yaml"]
    Step4 --> Step6["فاز ۶: سرویس استنتاج Qwen<br/>apps/qwen-service.yaml"]
    Step5 --> Step6
```

### فاز ۱: تعریف `AppProject`

اعمال فایل [`appProject.yaml`](../appProject.yaml) پروژه `arvancloud-challenge` را با لیست سفید Namespaceهای مجاز (`kube-system`, `openebs`, `ray-system`, `envoyproxy`, `monitoring`) ایجاد می‌کند.

### فاز ۲: زیرساخت ذخیره‌سازی (`openebs`)

1. اپلیکیشن [`apps/openebs.yaml`](../apps/openebs.yaml) چارت `openebs` نسخه `4.6.2` را با مقادیر [`services/openebs/values.override.yaml`](../services/openebs/values.override.yaml) نصب می‌کند.
2. به‌عنوان منبع سوم (`additional-resources`)، فایل [`storageClass.yaml`](../services/openebs/additional-resources/storageClass.yaml) اعمال شده و کلاس `openebs-lvm` را می‌سازد.
3. از این مرحله به بعد، `VMSingle` و `Grafana` می‌توانند PVCهای خود را دریافت کنند.

### فاز ۳: لایه Gateway (`envoyproxy`)

1. اپلیکیشن [`apps/envoyproxy.yaml`](../apps/envoyproxy.yaml) چارت `gateway-helm` (`1.10.0`) را در namespace `envoyproxy` مستقر می‌کند.
2. هم‌زمان منبع `additional-resources` فایل [`gatewayClass.yaml`](../services/envoyproxy/additional-resources/gatewayClass.yaml) را اعمال می‌کند تا `GatewayClass` با نام `envoyproxy` آماده پذیرش آبجکت‌های `Gateway` باشد.

### فاز ۴: پشته مانیتورینگ و پایش

استقرار این لایه در چهار اپلیکیشن اما با ترتیب وابستگی زیر انجام می‌شود:

1. **`kube-prometheus-stack` ([`apps/kube-prometheus-stack.yaml`](../apps/kube-prometheus-stack.yaml)):**
   - نصب CRDهای استاندارد (`ServiceMonitor`, `PodMonitor`, `PrometheusRule`) برای جلوگیری از خطای نبود CRD در اپلیکیشن‌های بعدی.
   - نصب `prometheus-node-exporter`، `kube-state-metrics` و `Grafana` (متصل به سرویس `VMSingle` و `VMAlertmanager`).
   - نکته: گزینه `ApplyOutOfSyncOnly=true` همراه با `ServerSideApply=true` برای مدیریت CRDهای بزرگ فعال است.

2. **`victoriametrics` ([`apps/victoriametrics.yaml`](../apps/victoriametrics.yaml)):**
   - چارت `victoria-metrics-operator` (`0.69.0`) را با `SkipDryRunOnMissingResource=true` نصب می‌کند (زیرا CRDهای VictoriaMetrics هم‌زمان با منابع `additional-resources` ایجاد می‌شوند).
   - همگام‌سازی منابع اضافی با **Argo CD Sync Waves** کنترل می‌شود:
     - **Wave 0 (پیش‌فرض):** خود اپراتور و CRDهای VictoriaMetrics و RBAC پایه نصب می‌شوند.
     - **Wave 1:** ایجاد [`vmsingle.yaml`](../services/victoriametrics/additional-resources/vmsingle.yaml) (`VMSingle`)، [`vmagent.yaml`](../services/victoriametrics/additional-resources/vmagent.yaml) (`VMAgent`) و [`vmalertmanager.yaml`](../services/victoriametrics/additional-resources/vmalertmanager.yaml) (`VMAlertmanager`).
     - **Wave 2:** ایجاد [`vmalert.yaml`](../services/victoriametrics/additional-resources/vmalert.yaml) (`VMAlert` نیازمند آماده بودن `VMSingle` و `VMAlertmanager`) و [`vmagent-token-secret.yaml`](../services/victoriametrics/additional-resources/vmagent-token-secret.yaml) (وابسته به ServiceAccount ساخته‌شده برای `vmagent-victoriametrics` در Wave 1).

3. **`prometheus-adapter` ([`apps/prometheus-adapter.yaml`](../apps/prometheus-adapter.yaml)) و `ping-exporter` ([`apps/ping-exporter.yaml`](../apps/ping-exporter.yaml)):**
   - `prometheus-adapter` به پورت `8428` سرویس `vmsingle-victoriametrics` متصل می‌شود.
   - `ping-exporter` به‌صورت `DaemonSet` با `podAnnotations` مستقر شده و توسط `inlineScrapeConfig` داخل `VMAgent` اسکرپ می‌شود.

### فاز ۵: اپراتور KubeRay (`kuberay-operator`)

اپلیکیشن [`apps/kuberay-operator.yaml`](../apps/kuberay-operator.yaml) چارت `kuberay-operator` (`1.7.0`) را در namespace `ray-system` نصب کرده و CRDهای `RayCluster` و `RayService` را ثبت می‌کند.

### فاز ۶: سرویس استنتاج `qwen-service`

اپلیکیشن [`apps/qwen-service.yaml`](../apps/qwen-service.yaml) مانیفست‌های پوشه [`services/qwen-service/`](../services/qwen-service/) را مستقیماً همگام‌سازی می‌کند:

1. [`01-rayService.yaml`](../services/qwen-service/01-rayService.yaml): استقرار `RayService` با نام `qwen-service` و ایمیج آماده `ac-serve-api:v0.1.2`.
2. [`02-gateway.yaml`](../services/qwen-service/02-gateway.yaml): تعریف `ray-gateway` با کلاس `envoyproxy` و IP ثابت `172.16.2.45`.
3. [`03-httpRoute.yaml`](../services/qwen-service/03-httpRoute.yaml): اتصال مسیرهای `8265` (Dashboard)، `8080` (Metrics) و `8000` (Serve API) به سرویس‌های `qwen-service-head-svc` و `qwen-service-serve-svc`.
4. [`04-podMonitor.yaml`](../services/qwen-service/04-podMonitor.yaml): تعریف یک `ServiceMonitor` با `honorLabels: true` روی پورت `metrics` هد پاد برای جمع‌آوری متریک‌های Ray و Ray Serve توسط `VMAgent`.

---

## ۳. روند تکامل پیاده‌سازی `qwen-service` (از نمونه اولیه تا نسخه پایدار)

بر اساس تاریخچه گیت و گزارش [`ai-usage.md`](../ai-usage.md)، استقرار سرویس `Qwen` سه مرحله تکامل را طی کرده است:

1. **نسخه اولیه (دوپادی با `runtime_env.pip`):**
   - نصب پکیج‌ها در زمان اجرا از طریق `runtime_env` و جداسازی Head/Worker باعث اشباع CPU، اختلال در `gcs_server` و خطاهای `Deadline Exceeded` می‌شد.
2. **نسخه میانی (تک‌پاد روی `worker1` با `initContainer` و `ConfigMap`):**
   - حذف `workerGroupSpecs` و انتقال نصب وابستگی‌ها (`vllm-0.17.1+cpu` سازگار با `GLIBC 2.35`, `pandas`, `pyarrow`, `scipy`, `libnuma1`, `protobuf<7`) به `initContainer` در مسیر `/opt/deps` و قرار دادن کد سرور در `00-configmap.yaml` (`qwen-serve-code`).
   - بازنویسی هندلر سرو مدل بدون `@serve.ingress(app)` برای رفع خطای سریال‌سازی `cloudpickle` در FastAPI جدید و اضافه‌کردن Endpointهای `/v1/models`، `/v1/completions`، `/v1/chat/completions` و `/generate`.
3. **نسخه نهایی و فعلی (ایمیج Docker آماده `ac-serve-api:v0.1.2`):**
   - تمامی کدهای برنامه (`main:entrypoint`) و وابستگی‌های باینری داخل ایمیج `ghcr.io/mohammad-hosein-shahpouri/ac-serve-api:v0.1.2` بسته‌بندی شدند.
   - فایل `00-configmap.yaml`، `initContainer` و مانت‌های `/opt/deps` به‌طور کامل حذف شدند که زمان راه‌اندازی پاد را به‌شدت کاهش داده و تکرارپذیری محیط اجرا را تضمین می‌کند.

---

## ۴. نکات عملیاتی و نگهداری

- **تداخل احتمالی `apps/ray-cluster.yaml`:** مانیفست‌های [`services/ray-cluster/additional-resources/`](../services/ray-cluster/additional-resources/) نیز آبجکت‌هایی با همان نام `ray-gateway` و `ray-cluster-route` در namespace `ray-system` تعریف می‌کنند. در محیط عملیاتی نباید هم‌زمان هر دو اپلیکیشن `ray-cluster` و `qwen-service` در Argo CD فعال باشند.
- **اعتبارسنجی دسترسی سرویس‌ها پس از استقرار:**
  - پنل Argo CD: `http://172.16.2.108`
  - Grafana: `http://172.16.2.114`
  - VictoriaMetrics (`VMSingle` UI/API): `http://172.16.2.114:8428`
  - Ray Dashboard: `http://172.16.2.45:8265`
  - LLM Serve API: `http://172.16.2.45:8000`
