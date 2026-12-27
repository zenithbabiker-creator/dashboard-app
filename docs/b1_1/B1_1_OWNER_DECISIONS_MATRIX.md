# المرحلة B1.1 — مصفوفة قرارات المالك والقرارات الهندسية (Owner Decisions Matrix)
## مشروع App-Agri-tech — تتبع الأثر والاعتماديات (دون حسم أي قرار نيابةً عن المالك)

| البند | القيمة |
| :--- | :--- |
| **القاعدة الإلزامية** | **لم يُحسم أي قرار `P0` أو مكدس تقني أو نموذج مصادقة نيابةً عن صاحب المشروع** |
| **المفتاح** | `VERIFIED` / `PROPOSED` / `UNRESOLVED` / `REQUIRES OWNER APPROVAL` *(لا `VERIFIED FROM ANDROID SOURCE` لغياب التقرير)* |

---

## 1. القرارات المطلوبة من صاحب المشروع (`UDD-001, 002, 003, 005, 006, 008, 009, 010, 013, 018, 022`)

| القرار | الحالة الحالية | الدليل / المرجع | الخيارات الرئيسية | الأثر إذا بقي غير محسوم | القرار المطلوب تحديداً من المالك | الاعتماديات المتأثرة (API / DB) |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| **`UDD-001`** | `REQUIRES OWNER APPROVAL` | `D0.2` + `B1` + `BGAP-01` | (أ) `OIDC`/IdP قياسي؛ (ب) مصادقة مخصصة + `MFA` + كوكيز `HttpOnly` | تعطل بناء الدخول والجلسات وحماية `CSRF` وربط تطبيق الخبير مستقبلاً | اختيار آلية الهوية، سياسة `MFA`، مهل الجلسة، وتوافقها مع هوية Android | `API-001`, `AND-API-01`, `identity.auth_sessions` (`client_type`) |
| **`UDD-002`** | `REQUIRES OWNER APPROVAL` | `D0.2` + `RPM 2.1` + `BGAP-11` | (أ) `role` مفرد (حسابان للشخص المزدوج)؛ (ب) `roles[]` + `actingRole`؛ (ج) `role` إداري + اعتماد علمي مستقل | تعارض تصميم جدول المستخدمين والصلاحيات وخطر تسريب سلطة علمية | حسم نموذج تعدد الأدوار، وحسم إتاحة/منع `role_matrix.manage` لـ `SUPER_ADMIN` | `API-001`, `API-019`, `API-020`, `identity.users`, `identity.user_roles?` |
| **`UDD-003`** | `REQUIRES OWNER APPROVAL` | `D0.2` + `BGAP-11` | (أ) بيانات مرجعية فقط؛ (ب) مرفق + اعتماد ثانٍ (`Four-Eyes`)؛ (ج) تحقق خارجي | ضعف ضمان أن `CONFIRMED` يصدر فقط من خبير مؤهل | تحديد معايير الاعتماد/التجديد/السحب ومن يعتمد الخبراء | `API-014`, `API-019`, `identity.expert_credentials` |
| **`UDD-005`** | `REQUIRES OWNER APPROVAL` + `UNRESOLVED` | `D0.2` + `GAP-AND-01` | (أ) فصل `*_scientific` (خبير) عن `*_image_quality` (`ADMIN`/`SUPER_ADMIN`?)؛ (ب) حصر `InfoRequest` بالخبير فقط؛ (ج) إغلاق إداري موثق بلا أثر علمي | تضارب صلاحيات بين `ADMIN`/`SUPER_ADMIN`/`AGRI_EXPERT` ومجهولية دعم Android | تحديد من ينشئ ويغلق كل فئة + إرفاق دليل دعم Android للرد | `API-016`, `AND-API-05`, `clinical.info_requests`, `agent_responses` |
| **`UDD-006`** | `REQUIRES OWNER APPROVAL` | `D0.2` + `BGAP-09` | (أ) تقنيع `PII` وتقريب `GPS` لـ `READ_ONLY` فقط؛ (ب) كشف كامل مدقق؛ (ج) حجب `PII` عن `AGRI_EXPERT` أيضاً | مخاطر خصوصية المزارعين وتعطل تصميم مخرجات API والتصدير | تحديد مصفوفة رؤية `ownerName/Contact`, `gps`, `EXIF GPS` لكل دور ودقة التقريب | `API-003`, `API-008`, `API-011`, `API-021`, `API-027`, `farms`, `visits` |
| **`UDD-008`** | `REQUIRES OWNER APPROVAL` + `UNRESOLVED` | `D0.2` + `BGAP-08` | (أ) رفض `422`؛ (ب) جدول حجر منفصل `excess_evidence_quarantine`؛ (ج) نفس الجدول مع `contract_status` و`slot_index=NULL` | عدم إمكانية تثبيت مخطط الصور وخطر فقدان أدلة أو تسريب صورة `7+` | اختيار البديل ومن يراجع الصور الزائدة + تأكيد سلوك Android | `API-010/011`, `AND-API-04`, `evidence_images`, `excess_evidence_quarantine?` |
| **`UDD-009`** | **`UNRESOLVED`** | **`GAP-AND-01`** (`ANDROID_API_AUDIT.md` مفقود) | (أ) مواءمة Backend مع Android الحالي؛ (ب) تكييف Android لعقد `OpenAPI` جديد | **مانع قاطع للتكامل** ومسبب لإعادة عمل مكلفة على الجداول والرفع | **توفير تقرير تدقيق Android الفعلي** وتحديد اتجاه المواءمة | `AND-API-01..06`, `API-008/010/011`, `visits`, `affected_zones`, `evidence_images` |
| **`UDD-010`** | **`UNRESOLVED`** + `REQUIRES OWNER APPROVAL` | `D0.2` + `BGAP-03` | (أ) كتالوج مرمَّز بإصدارات يعتمده خبراء السودان؛ (ب) قائمة أولية مرمّزة قابلة للتوسع مع تجميد التاريخ | تعطل بناء قوائم الأعراض والتشخيص والفلاتر وقيود `expert_reviews` | اعتماد الكتالوج الرسمي (AR/EN) وتحديد إلزامية `diagnosis_code` لـ `SUSPECTED` | `API-008`, `API-013`, `API-014`, `diagnosis_catalog`, `symptom_catalog`, `expert_reviews` |
| **`UDD-013`** | `REQUIRES OWNER APPROVAL` | `D0.2` | (أ) `MapLibre` + بلاطات مفتوحة/ذاتية؛ (ب) `MapLibre` + مزود تجاري؛ (ج) `Leaflet` مبدئياً | تعطل تنفيذ خريطة `GIS` وضبط `CSP` وتقدير التكلفة | اختيار مزوّد البلاطات الأساسي والترخيص والعمل بالإنترنت الضعيف | `API-021`, `CSP`, خادم/توكيل البلاطات |
| **`UDD-018`** *(مُوصى برفعها إلى `P0`)* | `REQUIRES OWNER APPROVAL` | `D0.2` + `BGAP-06/07` | التسمية: `camelCase` vs `snake_case`؛ الترقيم: `page/pageSize` vs `cursor` vs هجين | انحراف الأنواع (`Schema Drift`) بين Backend وDashboard وAndroid | اعتماد أسلوب التسمية، بنية الأخطاء (`retryable`)، والترقيم في `OpenAPI v3.1` | **جميع** `API-001..027` و`AND-API-01..06` |
| **`UDD-022`** *(مُوصى برفعها إلى `P0`)* | **`UNRESOLVED`** | `D0.2` (`FR-DQ-02=P0`) + `GAP-AND-01` | (أ) رفع `UDD-022` إلى `P0` ومواءمة Android؛ (ب) خفض `FR-DQ-02` إلى `P1` والاكتفاء بفشل الاستقبال الخادمي في الإصدار 1 | تناقض أولوية مع `PRD` وتعذر تصميم `API-025` و`AND-API-06` | اختيار (أ) أو (ب) وتوفير رموز أخطاء مزامنة Android | `API-025`, `AND-API-06`, `ops_quality.sync_failure_events` |

---

## 2. مراجعة قرارات Backend (`BD-001`, `BD-002`, `BD-003`, `BD-006`)

| القرار | الموضوع | التصنيف الدقيق | الخيارات / الأدلة | التبعيات وأثر التأخير | القرار المطلوب من المالك |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **`BD-001`** | مكدس `Core Backend API` | **`PROPOSED` / `REQUIRES OWNER APPROVAL`** | `Node.js/TS (Fastify/NestJS)` (مفضل مبدئياً للوحدة اللغوية مع Dashboard) مقابل `Python/FastAPI` (مفضل لمعالجة `Sentinel`/ML) مقابل `Go`. *لا يوجد كود Backend بعد.* | يمنع تهيئة مشروع Backend وأدوات الـ migrations وتوليد `OpenAPI` | اعتماد المكدس التقني الرسمي وتحديد وجود `Python Scientific Worker` مستقبلاً |
| **`BD-002`** | النمط الهيكلي الأولي | **`PROPOSED` / `REQUIRES OWNER APPROVAL`** | `Modular Monolith` (مفضل للإصدار 1 لضمان معاملات `ACID` وتقليل تعقيد التشغيل) مقابل `Microservices` | يؤثر على حدود النشر والتكلفة وسهولة إدارة الدمج والمراجعات | الموافقة على `Modular Monolith` مع `Async Background Worker` |
| **`BD-003`** | مزوّد `Object Storage` (`S3-compatible`) | **`REQUIRES OWNER APPROVAL`** *(مرتبط بـ `UDD-016`)* | `MinIO` ذاتي الاستضافة مقابل مزوّد سحابي (`S3`/`GCS`/`R2`)؛ **لا يوجد قرار استضافة أو `data residency` بعد** | يؤثر على التكلفة، توقيع `Signed URLs`، وتدقيق `EXPORT_DOWNLOADED` (`BGAP-10`) | اعتماد المزود وموقع الاستضافة وسياسة النسخ الاحتياطي للصور الأصلية |
| **`BD-006`** | فصل مسارات Android (`/api/v1/field/*`) عن Dashboard (`/api/v1/*`) | **`PROPOSED` / `REQUIRES OWNER APPROVAL`** | مساران مفصولان بسياسات Middleware ومصادقة معزولة (مفضل أمنياً لمنع تسرّب صلاحيات Dashboard) مقابل مسارات موحدة | يؤثر على تصميم البوابة/Gateway، سياسات `CORS`/`Rate Limit`، و`API-001` vs `AND-API-01` | اعتماد الفصل وتوافقه مع هيكل `docs/b1_1/B1_1_REVISED_API_CONTRACT_DRAFT.md` |

*(ملاحظة: قرار `BD-005` الخاص بإزالة `is_current` من `farm_boundary_versions` والاكتفاء بـ `farms.current_boundary_id` يبقى **`PROPOSED`** لمعالجة `BGAP-02`؛ و`BD-004` الخاص بمسح البرمجيات الخبيثة يبقى **`PROPOSED` / `REQUIRES OWNER APPROVAL`**).*
