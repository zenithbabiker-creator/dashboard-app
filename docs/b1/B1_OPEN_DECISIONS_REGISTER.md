# المرحلة B1 — سجل القرارات المفتوحة ونقاط المواءمة (Open Decisions Register)
## مشروع App-Agri-tech — Backend ↔ Dashboard ↔ Android

| البند | القيمة |
| :--- | :--- |
| **حالة السجل** | **مفتوح — لم يُحسم أي قرار `P0` نيابةً عن صاحب المشروع** |
| **مرجع المواءمة** | يدمج `UDD-001..UDD-024` من `D0.2` مع قرارات Backend المستجدة (`BD-001..BD-006`) وفجوة تقرير Android |

---

## 1. فجوة مرجعية حرجة (Blocking Missing Input)

| المعرّف | الفجوة | الأثر | التصنيف | المطلوب لرفع المنع |
| :--- | :--- | :--- | :---: | :--- |
| **`GAP-AND-01`** | **تقرير تدقيق Android غير مرفق وغير موجود في مساحة العمل** | لا يمكن التحقق من أي حقل فعلي، أو ترقيم الصور، أو `SHA-256`/`EXIF`، أو آلية `SyncFailureEvent`، أو دعم `InfoRequest` في تطبيق Android | **`UNRESOLVED`** | تزويد وكيل Backend وDashboard بتقرير تدقيق Android الرسمي أو مخطط JSON الفعلي لتحديث `AND-API-01..06` و`B1_DATABASE_DESIGN` |

---

## 2. القرارات الموروثة من Dashboard `D0.2` (`UDD-001..UDD-024`)

*(جميعها مفتوحة دون أي موافقة مدّعاة — تُعرض الأولوية والتصنيف ونطاق المواءمة).*

| المعرّف | الموضوع | الأولوية | التصنيف | يمنع | الفرق المعنية بالمواءمة |
| :--- | :--- | :---: | :---: | :--- | :--- |
| `UDD-001` | آلية المصادقة (`OIDC` vs جلسات `HttpOnly`) و`MFA` | `P0` | `REQUIRES OWNER APPROVAL` | بدء التنفيذ | المالك + Backend + Dashboard + Android |
| `UDD-002` | `role` مفرد vs `roles[]` + `actingRole`، و`role_matrix.manage` | `P0` | `REQUIRES OWNER APPROVAL` | بدء التنفيذ | المالك + Backend + Dashboard |
| `UDD-003` | آلية توثيق واعتماد `AGRI_EXPERT` (`ExpertCredential`) | `P0` | `REQUIRES OWNER APPROVAL` | بدء التنفيذ (المراجعة) | المالك + الجهة العلمية + Backend |
| `UDD-004` | صلاحية دمج المزارع وعتبات التداخل/القرب | `P1` | `REQUIRES OWNER APPROVAL` | تنفيذ الدمج الآلي/الإداري | المالك + Backend + GIS + Dashboard |
| `UDD-005` | نطاق إنشاء/إغلاق `InfoRequest` لـ `ADMIN`/`SUPER_ADMIN` | `P0` | `REQUIRES OWNER APPROVAL` + `UNRESOLVED` | بدء التنفيذ والتكامل | المالك + Android + Backend + Dashboard |
| `UDD-006` | خصوصية `PII` وتقريب الإحداثيات حسب الدور | `P0` | `REQUIRES OWNER APPROVAL` | بدء التنفيذ | المالك + القانوني + Backend + Dashboard |
| `UDD-007` | صيغ وحدود التصدير وصلاحية `READ_ONLY_ANALYST` | `P1` | `REQUIRES OWNER APPROVAL` | تنفيذ `API-027` | المالك + Backend + Dashboard |
| `UDD-008` | بديل معالجة الصور الزائدة `7+` (أ: رفض 422 / ب: جدول حجر / ج: نفس الجدول) | `P0` | `REQUIRES OWNER APPROVAL` + `UNRESOLVED` | بدء التنفيذ والتكامل | المالك + Android + Backend + Dashboard |
| `UDD-009` | المخطط الفعلي لتطبيق Android (`Visit`, `AffectedZone`, `Image`, `EXIF`, `SHA-256`) | `P0` | **`UNRESOLVED`** (`GAP-AND-01`) | التكامل الفعلي وتثبيت الجداول | المالك + Android + Backend + Dashboard |
| `UDD-010` | المعجم العلمي المعتمد للأمراض والأعراض ومراحل البطاطس في السودان | `P0` | **`UNRESOLVED`** + `REQUIRES OWNER APPROVAL` | بدء التنفيذ (القوائم والتشخيص) | الخبراء الزراعيون + المالك + Android + Backend |
| `UDD-011` | حدود الوظائف بين Dashboard وتطبيق الخبير المستقبلي | `P1` | `REQUIRES OWNER APPROVAL` | تخطيط الإصدارات اللاحقة | المالك + Backend + Dashboard |
| `UDD-012` | مهل `SLA` لـ `OVERDUE` ودقة `GPS` المقبولة وعتبة `Clock Skew` | `P1` | `REQUIRES OWNER APPROVAL` | قواعد التنبيه التلقائي | المالك + الخبراء + Android + Backend |
| `UDD-013` | مزود الخرائط الأساسي واستراتيجية البلاطات (`MapLibre`/`Vector Tiles`) | `P0` | `REQUIRES OWNER APPROVAL` | بدء التنفيذ (GIS و`CSP`) | المالك + Backend + Dashboard + GIS |
| `UDD-014` | وحدات المساحة (هكتار/فدان) ومصدر الحدود الإدارية الرسمية للسودان | `P1` | `UNRESOLVED` + `REQUIRES OWNER APPROVAL` | حسابات المساحة والبحث الإداري | المالك + GIS + Backend |
| `UDD-015` | مدة صلاحية `Signed URLs` وتدقيق فتح الصور الأصلية ورؤية `READ_ONLY` | `P1` | `REQUIRES OWNER APPROVAL` | ضبط `API-011` وObject Storage | المالك + الأمن + Backend + Dashboard |
| `UDD-016` | الاحتفاظ بالبيانات (`Retention`) وموقع الاستضافة (`Data Residency`) | `P1` | `REQUIRES OWNER APPROVAL` | إطلاق الإنتاج والنسخ الاحتياطي | المالك + القانوني + البنية التحتية |
| `UDD-017` | رؤية `ADMIN`/`AGRI_EXPERT` الجزئية لسجل التدقيق (`audit.view`) | `P2` | `REQUIRES OWNER APPROVAL` | توسيع `/audit-log` (حالياً `DENY`) | المالك + الأمن + Backend + Dashboard |
| `UDD-018` | معيار `OpenAPI`، `camelCase` vs `snake_case`، و`page` vs `cursor` | `P1` *(يُوصى برفعها إلى `P0`)* | `REQUIRES OWNER APPROVAL` | التكامل الفعلي وتوليد العميل | المالك + Backend + Dashboard + Android |
| `UDD-019` | السماح بإنشاء زيارة يدوياً من Dashboard أم Android فقط | `P2` | `REQUIRES OWNER APPROVAL` | إضافة/حجب `POST /visits` | المالك + Backend + Dashboard |
| `UDD-020` | صيغة الأرقام (`0-9` vs `٠-٩`) والمنطقة الزمنية الافتراضية بالواجهة | `P2` | `REQUIRES OWNER APPROVAL` | ضبط واجهة العرض فقط | المالك + Dashboard |
| `UDD-021` | مصادر `Sentinel-1/2` والطقس وحوكمة نماذج `AI` المستقبلية | `P2` | `UNRESOLVED` (مستقبلي) | وحدة الإنذار المبكر فقط | المالك + الفريق العلمي + Backend |
| `UDD-022` | آلية ورموز تقارير فشل المزامنة من Android (`FR-DQ-02 = P0`!) | `P1` *(يُوصى برفعها إلى `P0`)* | **`UNRESOLVED`** (`GAP-AND-01`) | التكامل الفعلي لـ `API-025` | المالك + Android + Backend + Dashboard |
| `UDD-023` | استضافة Dashboard والتعامل مع تبعيات القالب (`express`, `@google/genai`) | `P1` | `REQUIRES OWNER APPROVAL` | خط النشر (`CI/CD`) وتنظيف القالب | المالك + البنية التحتية + Dashboard |
| `UDD-024` | قنوات الإشعارات خارج اللوحة (بريد / SMS) | `P2` | `REQUIRES OWNER APPROVAL` | خدمة الإشعارات المستقبلية | المالك + Backend |

---

## 3. قرارات Backend المستجدة في المرحلة `B1` (`BD-001..BD-006`)

| المعرّف | القرار المقترح | البدائل | التصنيف | سبب الحاجة للحسم |
| :--- | :--- | :--- | :---: | :--- |
| **`BD-001`** | اختيار مكدس Backend (`Core API`) | `Node.js/TS (Fastify/NestJS)` مقابل `Python/FastAPI` مقابل `Go` | `PROPOSED` / `REQUIRES OWNER APPROVAL` | يحدد بيئة التنفيذ، أدوات `ORM`/Migrations، وخطة `Scientific Worker` لاحقاً |
| **`BD-002`** | نمط النشر الهيكلي الأولي | `Modular Monolith` مقابل `Microservices` | `PROPOSED` / `REQUIRES OWNER APPROVAL` | يؤثر على معاملات DB الذرّية (`ACID`) وتعقيد التشغيل والمراقبة |
| **`BD-003`** | مزوّد `Object Storage` المتوافق مع `S3` | MinIO ذاتي الاستضافة مقابل AWS S3 / GCS / Cloudflare R2 (مع مراعاة `UDD-016`) | `REQUIRES OWNER APPROVAL` | يحدد التكلفة وموقع تخزين الصور ومكتبة توقيع `Signed URLs` |
| **`BD-004`** | أداة مسح البرمجيات الخبيثة وإعادة ترميز المصغّرات | `ClamAV` (ذاتي) مقابل خدمة سحابية + `sharp`/`libvips` | `PROPOSED` / `REQUIRES OWNER APPROVAL` | يضمن تنفيذ ضابط `SEC-006` لرفع الصور الميدانية |
| **`BD-005`** | نقل مؤشر `is_current` من `farm_boundary_versions` إلى `farms.current_boundary_id` فقط | الإبقاء على `is_current` داخل جدول الإصدارات مقابل الاعتماد على المؤشر في `farms` فقط | `PROPOSED` | يحقق **`Append-Only` خالصاً 100%** على `farm_boundary_versions` دون حاجة لأي `UPDATE` |
| **`BD-006`** | فصل مسارات Android (`/api/v1/field/*`) عن Dashboard (`/api/v1/*`) | مسارات مفصولة ببادئتين وسياسات Middleware مختلفة مقابل مسارات مشتركة | `PROPOSED` / `REQUIRES OWNER APPROVAL` | يقلّل احتمال خطأ التفويض أو تسرّب صلاحيات Dashboard للمندوب الميداني |

---

## 4. بوابة القرار المطلوبة للانتقال إلى `B2` (بدء التنفيذ والـ Migrations)
لا يُنتقَل إلى إنشاء `migrations` أو كتابة `endpoints` إلا بعد:
1. تزويد المشروع بـ **تقرير تدقيق Android** لإغلاق `GAP-AND-01` و`UDD-009` و`UDD-022`.
2. حسم قرارات **`P0` التسعة** (`UDD-001`, `002`, `003`, `005`, `006`, `008`, `009`, `010`, `013`) + توصيتي `UDD-018` و`UDD-022`.
3. اعتماد `BD-001`, `BD-002`, `BD-003`, `BD-006`.
4. مراجعة صاحب المشروع لتكامل الوثائق بين Backend وDashboard وAndroid وإصدار ملف `OpenAPI v3.1` مجمَّد للمراجعة.
