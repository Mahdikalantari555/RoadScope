# RoadScope — راهنمای کامل ورود همکار جدید (از صفر)

> این سند برای کسی نوشته شده که **هیچ پیش‌زمینه‌ای** از پروژه ندارد. همهٔ مفاهیم و مخفف‌ها در بخش گلاسری توضیح داده شده‌اند.

---

## ۱. RoadScope چیست؟ (یک پاراگراف)

**RoadScope** (نام جدید پلتفرم **UAI = Urban Accident Intelligence**) یک **پلتفرم وب پژوهشی** است که:

- تصادفات جاده‌ای را **روی شبکهٔ خیابان‌ها** (نه روی صفحهٔ مسطح) تحلیل می‌کند.
- گزارش‌های شهروندی (VGI) را با **عدم‌قطعیت** مدیریت و ادغام می‌کند.
- ایمنی را با مدل‌های آماری (**Empirical Bayes**) ارزیابی و اولویت‌بندی می‌کند.
- نتایج را به صورت **نقشه‌های تعاملی (WebGL)** و **فایل‌های GeoJSON/CSV** خروجی می‌دهد.

پروژه یک **prototype پژوهشی** است (نه محصول تولیدی): دادهٔ تهران مصنوعی است، احراز هویت واقعی ندارد، و نتایج برای تصمیمات ایمنی واقعی اعتبارسنجی نشده‌اند.

---

## ۲. گلاسری مفاهیم و مخفف‌ها

| مخفف/اصطلاح | معنی | توضیح ساده |
|---|---|---|
| **CRS** (Coordinate Reference System) | سیستم مختصات | نحوهٔ تبدیل نقاط زمین به اعداد (متر یا درجه) |
| **EPSG** | کد استاندارد CRS | مثلاً EPSG:4326 = WGS84 (درجهٔ جغرافیایی)، EPSG:25832 = UTM zone 32N (متری) |
| **WGS84** | سیستم جهانی مختصات | «درجهٔ عرض/طول» که GPS می‌دهد |
| **UTM** | Universal Transverse Mercator | تقسیم زمین به ۶۰ zone؛ هر zone متری است (برای محاسبهٔ فاصله) |
| **GeoJSON** | فرمت JSON برای دادهٔ جغرافیایی | استاندارد OGC برای نقاط/خطوط/پلیگون‌ها |
| **PostGIS** | افزونهٔ مکانی PostgreSQL | پایگاه‌دادهٔ رابطه‌ای با توابع GIS |
| **SpatiaLite** | SQLite + GIS | نسخهٔ سبک/خودکفا برای اجرا محلی |
| **R*Tree** | ایندکس فضایی | جستجوی سریع «کدام اشیاء نزدیک این نقطه‌اند» |
| **MAUP** | Modifiable Areal Unit Problem | مشکل: نتیجهٔ تحلیل به نحوهٔ تقسیم مناطق بستگی دارد |
| **LRS** (Linear Referencing System) | سیستم مرجع خطی | موقعیت را با «فاصله از ابتدای جاده» بیان می‌کند (نه X,Y) |
| **Lixel** | Linear Pixel | تکهٔ یکنواخت جاده (مثلاً ۱۰/۲۵/۵۰ متر) — واحد تحلیل |
| **G_L (Lixel Dual Graph)** | گراف دوگانهٔ لیکسل‌ها | گرافی که گره‌ها = لیکسل‌ها، یال‌ها = مجاورت/اتصال شبکه‌ای |
| **Dijkstra** | الگوریتم کوتاه‌ترین مسیر | یافتن کوتاه‌ترین مسیر در گراف (با وزن) |
| **VGI** (Volunteered Geographic Information) | اطلاعات جغرافیایی داوطلبانه | گزارش‌های شهروندان (مثل گزارش تصادف در اپ) |
| **Map-matching** | اسنپ کردن نقطه به جاده | پیدا کردن نزدیک‌ترین جاده به یک نقطهٔ GPS |
| **Conflation** | ادغام/تطبیق داده | ترکیب چند منبع دادهٔ جغرافیایی |
| **KDE** (Kernel Density Estimation) | برآورد چگالی کرنلی | «نقشهٔ گرما» از نقاط |
| **NKDE** (Network KDE) | KDE روی شبکه | چگالی که فقط روی جاده‌ها محاسبه می‌شود (نه صفحه) |
| **Planar Distortion Bias (Δ)** | تحریف صفحه‌ای | اختلاف KDE مسطح vs NKDE |
| **PAI** (Predictive Accuracy Index) | شاخص دقت پیش‌بینی | چقدر hot-spotها با تصادفات واقعی منطبق‌اند |
| **RRI** (Recapture Rate Index) | شاخص بازگشت | نرخ شناسایی مجدد نقاط پرخطر |
| **RMSE** | ریشهٔ میانگین مربعات خطا | معیار خطای پیش‌بینی |
| **Spearman ρ** | همبستگی رتبه‌ای | مقایسهٔ رتبهٔ پیش‌بینی vs واقعیت |
| **Getis-Ord G\*** | آمار hot-spot | شناسایی خوشه‌های فضایی معنادار |
| **Moran's I** | خودهمبستگی فضایی | آیا مقادیر مجاور شبیه‌اند؟ |
| **FDR** (False Discovery Rate) | نرخ خطای کاذب | تصحیح چندآزمون (Benjamini–Hochberg) |
| **DBSCAN / N-DBSCAN** | خوشه‌بندی مبتنی بر تراکم | گروه‌بندی نقاط نزدیک به هم |
| **EB** (Empirical Bayes) | بیز تجربی | «جمع‌کردن» تخمین‌های ناپایدار به میانگین |
| **SPF** (Safety Performance Function) | تابع عملکرد ایمنی | مدل پیش‌بینی تعداد تصادفات (معمولاً NB) |
| **NB** (Negative Binomial) | توزیع دوجمله‌ای منفی | برای دادهٔ شمارشی با overdispersion |
| **PSI** (Potential for Safety Improvement) | پتانسیل بهبود ایمنی | اختلاف EB vs SPF → اولویت مداخله |
| **RTM** (Regression to the Mean) | بازگشت به میانگین | نوسان کاذب در نقاط پرتصادف |
| **RBAC** | کنترل دسترسی مبتنی بر نقش | چه کسی چه کاری می‌تواند بکند |
| **CMV** (Coordinated Multiple Views) | نماهای هماهنگ | چند نمای همزمان با brush مشترک |
| **WebGL** | رندر گرافیکی در مرورگر | نمایش سریع نقشه‌های سنگین |
| **FastAPI** | فریمورک Python برای API | بک‌اند REST |
| **Pydantic** | اعتبارسنجی داده | schema validation |
| **NumPy/SciPy** | کتابخانه‌های عددی Python | محاسبات ماتریسی/گراف |
| **Shapely** | هندسهٔ Python | عملیات geometry |
| **PyProj/PROJ** | تبدیل CRS | تبدیل مختصات |
| **NetworkX** | گراف Python | ساخت/تحلیل گراف |
| **React** | فریمورک UI | فرانت‌اند |
| **MapLibre GL JS** | رندر نقشهٔ WebGL | نمایش نقشهٔ تعاملی |

---

## ۳. معماری ۴ لایه

۱. **Presentation (frontend/)** — React 18 + TypeScript + MapLibre GL JS (WebGL2). نماهای هماهنگ (CMV)، brush دوطرفه، ماتریس ۷×۲۴، نقشهٔ ۳×۳.
۲. **API (backend/app/api/)** — FastAPI + Pydantic v2. RBAC، jobهای پس‌زمینه، export GeoJSON/CSV.
۳. **Computation (backend/app/services/)** — NumPy/SciPy/NetworkX/Shapely/PyProj. محاسبات در فضای متریک (EPSG:25832)، تبدیل به 4326 فقط در مرز serialization.
۴. **Persistence (migrations/, db.py)** — ۱۵ جدول رابطه‌ای-مکانی، R*Tree/GiST، PostGIS یا SpatiaLite+SQLite.

---

## ۴. ساختار پوشه‌ها

```
backend/
  app/
    api/          # pilot_routes, research_routes, routes, tehran_preview
    services/     # همهٔ موتورهای محاسباتی (nkde, map_matching, risk_eb, ...)
    tests/        # pytest
  requirements.txt
frontend/
  src/
    components/   # workspaces: Analytics, CitizenReport, SpatialLab, RiskEb, ...
    hooks/, utils/
migrations/       # 001 postgis, 002 spatialite, 003 directed network, ...
scripts/          # تولید سناریو تهران، extract graph, render figures
docs/
  presentation/   # ارائهٔ Reveal.js فارسی (HTML)
openspec/         # proposals/specs
```

---

## ۵. جریان داده (از تولید تا تحلیل)

۱. **تولید سناریو** (`scripts/`) — شبکهٔ تهران (مصنوعی) + فرآیند نقطه‌ای Poisson/Cox با شدت λ(e,m,t).
۲. **ذخیره** در SQLite/PostGIS با CRS متریک.
۳. **پردازش**: Lixel subdivision → Lixel Dual Graph → Dijkstra.
۴. **VGI**: گزارش شهروندی → map-matching → conflation → credibility score.
۵. **تحلیل**: NKDE, Getis-Ord, Moran, N-DBSCAN, EB/PSI.
۶. **خروجی**: نقشهٔ WebGL + GeoJSON/CSV.

---

## ۶. امکانات توسعه (Development Capabilities)

- **Backend**: FastAPI + pytest. تست‌ها در `backend/tests/`.
- **Frontend**: Vite + React + TypeScript + Vitest.
- **DB**: SQLite (local) یا PostGIS (docker).
- **CRS guard**: تست‌های initialization برای جلوگیری از اشتباه CRS.
- **OpenSpec**: proposals/specs در `openspec/`.
- **Run scripts**: `docker compose up --build` یا محلی (بخش ۸).

ماژول‌های کلیدی backend/services:
- `map_matching.py` — اسنپ احتمالاتی
- `spatial_lab.py` — NKDE, Getis-Ord, Moran, DBSCAN
- `risk_eb_engine.py` — EB/PSI
- `point_process_sim.py` — شبیه‌سازی ground truth
- `network_generator.py` — تولید شبکه
- `study_area_service.py` — ثبت منطقهٔ مطالعه
- `ingest.py` — ورود شبکهٔ خارجی
- `directed_topology/transport.py` — شبکهٔ جهت‌دار

---

## ۷. خروجی‌های قابل ایجاد (Deliverables)

- **نقشه‌های تعاملی** (hot-spot, NKDE vs Planar Δ, bivariate 3×3).
- **فایل‌های GeoJSON/CSV** (lixels, events, metrics).
- **گزارش‌های pilot** (PilotReportWorkspace).
- **نمودارهای آماری**: EB shrinkage, PAI curves, CURE diagnostics.
- **ارائهٔ Reveal.js فارسی** (`docs/presentation/roadscope_presentation_fa.html`).

---

## ۸. نحوهٔ اجرا و تست

```bash
# کانتینر
cp .env.example .env
docker compose up --build

# محلی
PYTHONPATH=backend pytest -v backend/tests
cd frontend && npm run build
cd ../backend && uvicorn app.main:app --host 0.0.0.0 --port 8000
```

تست‌ها: `pytest` (backend) + `vitest` (frontend).

---

## ۹. ارزش علمی و قابلیت تبدیل به مقاله

**سهم‌های نوآورانه:**
1. مقایسهٔ مستقیم NKDE vs Planar KDE با نقشهٔ Δ → اندازه‌گیری تحریف صفحه‌ای.
2. Lixel Dual Graph با provenance والد و elevation → جلوگیری از short-circuit.
3. Map-matching با پیشینهٔ سلسله‌مراتب جاده + توپولوژی → حل ابهام زیرپل/روپل.
4. VGI Credibility Score چندشاهدی.
5. EB RTM smoothing + PSI برای اولویت‌بندی مداخلات.
6. Benchmarking کمی (PAI, RRI, RMSE, Spearman ρ) در برابر λ(e,m,t).
7. Region-agnostic ingestion (جهانی).

**قابلیت reproducibility**: سناریوی سنتتیک با seed ثابت → نتایج قابل بازتولید.

**محدودیت‌ها (صادقانه)**: دادهٔ تهران مصنوعی؛ احراز هویت کلاینت‌محور؛ prototype.

---

## ۱۰. منابع داخلی

- `README.md` — شروع سریع
- `ARCHITECTURE.md` — معماری و فرمول‌ها
- `IMPLEMENTATION_PLAN_FA.md` — برنامهٔ پیاده‌سازی
- `LITERATURE_REVIEW_FA.md` — مرور ادبیات
- `docs/OPERATIONS.md` — عملیات/امنیت
- `docs/IMPLEMENTATION_STATUS.md` — وضعیت پیاده‌سازی
- `docs/presentation/roadscope_presentation_fa.html` — ارائهٔ فارسی

---
*تهیه‌شده برای همکار جدید جهت ورود سریع به پروژه.*
