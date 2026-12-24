# تصمیمات فنی و تحلیل چالش‌ها (Technical Decisions & ADR Summary)

در این سند مهم‌ترین تصمیمات معماری، مصالحه‌ها (Trade-offs) و راه‌حل‌های ارائه‌شده برای مشکلات واقعی زیرساختی پروژه مستند شده‌اند.

---

## تصمیم 1: اشتراک‌گذاری IP سرویس‌های LoadBalancer با Cilium LB-IPAM

- **زمینه:** تعداد IPهای در دسترس در شبکه محدود است و تفکیک سرویس‌های مانیتورینگ (`Grafana` روی پورت `80` و `VMSingle` روی پورت `8428`) نباید مستلزم مصرف دو IP مجزا باشد.
- **تصمیم:** استفاده از قابلیت **IP Sharing** در Cilium LB-IPAM با تنظیم `lbipam.cilium.io/ips: "172.16.2.114"` و `lbipam.cilium.io/sharing-key: "zgZpYmjS0wfx"` برای هر دو سرویس `Grafana` و `VMSingle`.
- **پیامد:** هر دو سرویس بدون تداخل پورت از طریق یک IP (`172.16.2.114`) قابل دسترسی هستند و `Grafana` و `VMSingle` هر دو در دسترس ابزارها و iframeهای Ray Dashboard قرار می‌گیرند.

---

## تصمیم 2: انتخاب OpenEBS LVM LocalPV به‌عنوان موتور ذخیره‌سازی

- **زمینه:** دیتابیس `VMSingle` (`20Gi`) و `Grafana` (`5Gi`) نیازمند حجم دائمی با عملکرد مناسب روی دیسک محلی نودها هستند.
- **تصمیم:** فعال‌سازی موتور `lvm-localpv` و غیرفعال‌سازی موتورهای سنگین‌تر یا پیچیده‌تر (`mayastor`, `zfs`, `rawfile`, `hostpath`) همراه با `volumeBindingMode: WaitForFirstConsumer` در [`storageClass.yaml`](../services/openebs/additional-resources/storageClass.yaml).
- **مزایا:** سربار صفر در مقایسه با ذخیره‌سازی توزیع‌شده (مانند Mayastor)، پشتیبانی از تغییر اندازه دیسک (`allowVolumeExpansion: true`) و تضمین زمان‌بندی صحیح پاد روی نود دارای حجم.

---

## تصمیم 3: دور زدن محدودیت AppArmor در Ubuntu 26.04 / containerd / Kubernetes v1.36.5

- **مشکل مشاهده‌شده:** پس از راه‌اندازی پادهای `VMAgent`، `VMAlert` و پردازش‌های داخلی `RayService`، عملیات بارگذاری مجدد پیکربندی (`/-/reload` از طریق `SelfSIGHUP()`) یا سیگنال‌دهی بین‌پردازشی درون پاد با خطای `permission denied` و کرش‌لوپ مواجه می‌شد (به‌دلیل پروفایل‌های تو در توی AppArmor در Ubuntu 26.04 / containerd).
- **تصمیم:** افزودن تنظیم زیر در `spec.securityContext` برای [`vmagent.yaml`](../services/victoriametrics/additional-resources/vmagent.yaml)، [`vmalert.yaml`](../services/victoriametrics/additional-resources/vmalert.yaml)، [`vmsingle.yaml`](../services/victoriametrics/additional-resources/vmsingle.yaml) و هد پاد [`01-rayService.yaml`](../services/qwen-service/01-rayService.yaml):

  ```yaml
  securityContext:
    appArmorProfile:
      type: Unconfined
  ```

- **نتیجه:** عملیات `SelfSIGHUP` و ارسال سیگنال میان پردازش‌های کانتینر بدون محدودیت AppArmor و بدون نیاز به اعطای دسترسی کامل `privileged` انجام می‌شود.

---

## تصمیم 4: معماری تک‌پاد و ایمیج ازپیش‌ساخته‌شده برای استنتاج CPU-Only در `qwen-service`

- **چالش‌های اولیه:**
  1. نبود GPU و محدودیت منابع نود `worker1` (حدود `5400m` CPU و `14.8 GiB` حافظه قابل تخصیص).
  2. شکست معماری دوپادی و نصب پکیج در زمان اجرا (`runtime_env.pip`) به‌دلیل گرسنگی CPU و Timeout در `gcs_server`.
  3. تداخل باینری (ABI) میان پکیج‌های `numpy`، `pandas`، `pyarrow` و `scipy`، نیاز `vllm._C_AVX2` به `libnuma.so.1`، ناسازگاری `protobuf` با `ray.serve 2.44.1` (`FieldDescriptor.label`)، نیاز `torch._inductor` به `g++` و خطای `cloudpickle` روی `@serve.ingress(app)` در FastAPI جدید.
- **تصمیمات گرفته‌شده:**
  1. **معماری تک‌پاد روی `worker1`:** حذف `workerGroupSpecs` (`workerGroupSpecs: []`)، پین کردن پاد به `worker1`، اختصاص `requests: 3 CPU / 6Gi` و `limits: 5 CPU / 12Gi` و تنظیم `num-cpus: "4"` در Ray.
  2. **ساخت ایمیج اختصاصی `ac-serve-api:v0.1.2`:** انتقال کد سرور (`main:entrypoint`) و تمام کتابخانه‌های سازگارشده (`vllm+cpu` و وابستگی‌های سیستمی) به ایمیج کانتینر و حذف کامل `ConfigMap` کد و `initContainer` نصب پکیج.
  3. **بهینه‌سازی متغیرهای محیطی CPU:** تنظیم `VLLM_TARGET_DEVICE=cpu`، `VLLM_CPU_KVCACHE_SPACE=2`، `VLLM_CPU_OMP_THREADS_BIND=nobind` و `TORCH_COMPILE_DISABLE=1` برای اجرای پایدار استنتاج بدون کامپایلر در زمان اجرا.

---

## تصمیم 5: استفاده از سرویس‌های استاتیک KubeRay در `HTTPRoute` و یکپارچه‌سازی Ray Dashboard

- **انتخاب سرویس در Gateway:** فایل [`03-httpRoute.yaml`](../services/qwen-service/03-httpRoute.yaml) مستقیماً به سرویس‌های استاندارد `qwen-service-head-svc` (پورت‌های `8265` و `8080`) و `qwen-service-serve-svc` (پورت `8000`) متصل شد.
- **یکپارچه‌سازی مانیتورینگ Ray با Grafana و VictoriaMetrics:**
  - نام‌گذاری فایل [`04-podMonitor.yaml`](../services/qwen-service/04-podMonitor.yaml) با نوع واقعی `ServiceMonitor` انجام شده تا بر اساس لیبل‌های استاندارد KubeRay (`ray.io/identifier: qwen-service-head`) متریک‌های پورت `metrics` را به `VMAgent` تحویل دهد.
  - در [`values.override.yaml`](../services/kube-prometheus-stack/values.override.yaml)، قابلیت `allow_embedding: true` و `auth.anonymous.enabled: true` (`Viewer`) فعال شده و در `01-rayService.yaml` آدرس `RAY_GRAFANA_IFRAME_HOST=http://172.16.2.114` و `RAY_PROMETHEUS_HOST` تنظیم شده‌اند تا پنل‌های Grafana درون Ray Dashboard بدون خطای CORS/X-Frame-Options بارگذاری شوند.
