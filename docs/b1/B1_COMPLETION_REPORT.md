# تقرير إتمام المرحلة B1 (B1 Completion Report)
## مشروع App-Agri-tech — Backend Architecture & API Contract Design

| البند | القيمة |
| :--- | :--- |
| **المرحلة** | `B1` — Backend Architecture & API Contract Design |
| **تاريخ التقرير** | `2026-12-27` |
| **حالة المراجع** | وثائق Dashboard `D0.2`: **مقروءة دون تعديل (`VERIFIED` بالبصمة `SHA-256`)** \| تقرير تدقيق Android: **غير مرفق وغير موجود (`GAP-AND-01` — `UNRESOLVED`)** |
| **حالة التنفيذ** | **صفر كود برمجي، صفر SQL migrations، صفر endpoints منفَّذة** |
| **الحكم النهائي** | **`PARTIALLY COMPLETE — BLOCKED ON MISSING ANDROID AUDIT REPORT & P0 OWNER APPROVALS`** |

> **تصريح أمانة مهم:** هذا التصميم **مسودة قابلة للمراجعة والاعتماد** ولا يعني بأي حال أن Backend جاهز للتنفيذ أو أن التكامل مع Android أو Dashboard جاهز، ولا يفترض موافقة Dashboard أو Android على أي تصميم.

---

## 1. المخرجات الستة التي أُنشئت (داخل `docs/b1/` فقط)

| # | الملف | المحتوى |
| :---: | :--- | :--- |
| 1 | `docs/b1/B1_BACKEND_ARCHITECTURE.md` | المبادئ المعمارية، مقارنة خيارات المكدس (`Node.js/TS` vs `Python/FastAPI` vs `Go`)، المخطط المفاهيمي `Modular Monolith`، حدود الوحدات الـ10، ونقاط المواءمة |
| 2 | `docs/b1/B1_DATABASE_DESIGN.md` | التصميم المنطقي لـ `PostgreSQL + PostGIS` و`Object Storage`، تقسيم 6 Schemas، القيود الصلبة (`Append-Only`, `is_confirmed_diagnosis = FALSE`, فصل صور `1..6`) دون أي migrations |
| 3 | `docs/b1/B1_API_CONTRACT.md` | مسودة عقد `REST/JSON` لـ `API-001..API-027` (Dashboard) وقسم معزول لـ `AND-API-01..AND-API-06` (Android — كلها `UNRESOLVED` لغياب تقرير التدقيق) |
| 4 | `docs/b1/B1_OPEN_DECISIONS_REGISTER.md` | سجل يجمع `GAP-AND-01` + قرارات `UDD-001..024` + قرارات Backend المستجدة `BD-001..006` مع تصنيف كل بند |
| 5 | `docs/b1/B1_CONTRACT_VALIDATION_PLAN.md` | 25 سيناريو تحقق (`VAL-01..VAL-25` — جميعها `NOT EXECUTED`) تغطي العقد والصلاحيات السلبية والفصل العلمي وحد الصور الست و`PostGIS` |
| 6 | `docs/b1/B1_COMPLETION_REPORT.md` | هذا التقرير |

---

## 2. المراجع المستخدمة وتوثيق النقص الحرج

- **المراجع المقروءة فقط (دون تعديل):** جميع الملفات الـ14 الموجودة في `docs/*.md` (مخرجات `D0`, `D0.1`, `D0.2`).
- **المرجع المفقود الحرج (`GAP-AND-01`):** ذُكر في الطلب *«تقرير تدقيق Android المرفق»*، لكن بعد فحص مساحة العمل كاملةً (`find . -maxdepth 3`) **لم يُعثر على أي ملف لتقرير تدقيق Android** ولم يُرفق ضمن نص الطلب.
  - **أثر ذلك على `B1`:** لم يُختلق أي حقل أو ادعاء عن مستودع Android، ووُسِمت جميع مسارات استقبال Android (`AND-API-01..06`) وحقول `visits`/`affected_zones`/`sync_failure_events` وحالة `UDD-009` و`UDD-022` صراحةً بـ **`UNRESOLVED`**.

---

## 3. ملخص تصنيف القرارات

- **`VERIFIED` (مستمد من `D0.2` أو قيود الطلب الصريحة فقط):** Backend مصدر وحيد للحقيقة، منع `Firebase/Firestore`، `PostgreSQL+PostGIS` + `Object Storage` خاص، الفصل الصارم للسلطة العلمية لـ `AGRI_EXPERT`، منع دخول `FIELD_AGENT` لـ Dashboard، استقلال التشخيص عن العلاج والذكاء الاصطناعي، السجلات التاريخية `Append-Only`، حد 6 صور، التوقيت `UTC` و`EPSG:4326`، وقراءة ملفات `D0.2` الـ14 دون تعديل.
- **`PROPOSED`:** `Modular Monolith`، مكدس `Core API` (`Node.js/TS` + خيار `Python Scientific Worker` لاحقاً)، فصل `/api/v1/field/*`، تصميم الجداول والـ Schemas، `UUIDv7`، `Idempotency-Key`، `expectedVersion`/`ETag`، نقل `is_current` إلى `farms.current_boundary_id` (`BD-005`)، وخطة `VAL-01..VAL-25`.
- **`UNRESOLVED`:** **`GAP-AND-01` (تقرير تدقيق Android)**، `AND-API-01..06`، مخطط الزيارات والمناطق المصابة والصور (`UDD-009`)، ترقيم الصور و`SHA-256`/`EXIF`، بديل الصور `7+` (`UDD-008`)، دعم Android لـ `InfoRequest` (`UDD-005`)، رموز فشل المزامنة (`UDD-022`)، المعجم العلمي الرسمي للسودان (`UDD-010`)، مصدر الحدود الإدارية (`UDD-014`)، ومصادر `Sentinel`/الطقس و`AI` (`UDD-021`).
- **`REQUIRES OWNER APPROVAL`:** جميع قرارات `P0` التسعة (`UDD-001`, `002`, `003`, `005`, `006`, `008`, `009`, `010`, `013`)، إضافة إلى `UDD-004`, `007`, `011`, `012`, `015`, `016`, `017`, `018` *(يُوصى برفعها إلى `P0`)*, `019`, `020`, `022` *(يُوصى برفعها إلى `P0`)*, `023`, `024`، وقرارات Backend المستجدة `BD-001`, `BD-002`, `BD-003`, `BD-004`, `BD-006`.

---

## 4. جميع نقاط المواءمة الإلزامية بين Backend وAndroid وDashboard

| النقطة | Backend ↔ Android | Backend ↔ Dashboard | المرجع / القرار |
| :--- | :--- | :--- | :--- |
| **1. المصادقة والهوية** | توافق نظام حسابات المندوب ومنع تداخل البريد/الهوية | اختيار `OIDC` vs جلسات `HttpOnly` و`MFA` ومنع `FIELD_AGENT` | `UDD-001`, `AND-API-01`, `API-001` |
| **2. الأدوار والصلاحيات** | دور `FIELD_AGENT` معزول على `/api/v1/field/*` | حسم `role` vs `roles[]` + `actingRole` و`role_matrix.manage` | `UDD-002`, `BD-006`, `API-019/020` |
| **3. مخطط الزيارة والمناطق المصابة** | مطابقة الحقول الفعلية (`symptoms`, `cropStage`, `affectedZones`, `gpsAccuracyMeters`, `clientVisitId`) | عرض `gps?` القابل للغياب والكتالوج الموحّد | `GAP-AND-01`, `UDD-009`, `UDD-010`, `AND-API-03`, `API-008` |
| **4. الصور (حد 6 صور) و`EXIF`/`SHA-256`** | ترقيم `0..5` أم `1..6`، هل يرسل `SHA-256` و`EXIF`، وسلوك إعادة الرفع | بديل الصور الزائدة `7+`، فصل `uploadStatus`/`integrityStatus`/`contractStatus`، `Signed URLs` | `GAP-AND-01`, `UDD-008`, `UDD-015`, `AND-API-04`, `API-010/011` |
| **5. طلبات المعلومات الإضافية** | هل يدعم Android استلام `InfoRequest` والرد بـ `AgentResponse`؟ | فصل `*_scientific` (خبير) عن `*_image_quality` (`ADMIN`/`SUPER_ADMIN`) | `UDD-005`, `AND-API-05`, `API-016` |
| **6. فشل المزامنة** | رموز الأخطاء وآلية رفع التقرير وحقول الجهاز المسموحة | توافق أولوية `FR-DQ-02` (`P0`) مع `UDD-022` | `GAP-AND-01`, `UDD-022`, `AND-API-06`, `API-025` |
| **7. عقد `OpenAPI` والترقيم والتسمية** | توافق `UTC` و`EPSG:4326` | حسم `camelCase` vs `snake_case` و`page` vs `cursor` | `UDD-018` |
| **8. الخصوصية والـ GIS** | معرفة هل يجمع Android `ownerName`/`ownerContact` | تقنيع `PII`/تقريب الإحداثيات ومزوّد خريطة الأساس ووحدات المساحة | `UDD-006`, `UDD-007`, `UDD-013`, `UDD-014` |
| **9. تبعيات قالب Dashboard** | غير منطبق | حسم إزالة `express`/`@google/genai` أو حصرها في `BFF` رقيق | `UDD-023` |

---

## 5. تأكيد الالتزام بالقيود والتحقق من عدم تعديل وثائق `D0.2`

- لم تُعدَّل أي وثيقة من وثائق `D0.2` الـ14 (يُثبَت بفحص `sha256sum -c /tmp/d02_checksums.sha256` المرفق في نهاية التنفيذ).
- لم يُعدَّل أي ملف خارج `docs/b1/` (`package.json`, `src/*`, `index.html`, `metadata.json`, إلخ).
- لم تُكتب أي سطور كود إنتاج أو `SQL migrations` أو `endpoints`.
- لم يُحسم أي قرار `P0` نيابةً عن صاحب المشروع.
- لم يُدَّعَ أن أي اختبار تكامل نُفِّذ أو نجح، ولم يُدَّعَ أن التكامل جاهز.

---

## 6. الخطوة التالية المطلوبة لرفع المنع والانتقال إلى `B2`

1. إرفاق **تقرير تدقيق Android** الفعلي لسد `GAP-AND-01` ومراجعة `B1_DATABASE_DESIGN` و`AND-API-01..06`.
2. مراجعة صاحب المشروع وحسم القرارات `P0` التسعة + `UDD-018` و`UDD-022` + `BD-001/002/003/006`.
3. بعد ذلك فقط يُنشأ ملف `openapi.yaml` الرسمي ويبدأ الانتقال إلى مرحلة التنفيذ (`B2`).
