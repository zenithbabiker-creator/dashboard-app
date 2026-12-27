# المرحلة B1 — مسودة عقد واجهات البرمجة (API Contract Draft)
## مشروع App-Agri-tech — Backend ↔ Dashboard ↔ Android

| البند | القيمة |
| :--- | :--- |
| **حالة العقد** | **مسودة تصميمية (`PROPOSED` / `UNRESOLVED`) — غير منفَّذة وغير معتمدة** |
| **الصيغة المقترحة** | REST / JSON + GeoJSON (`EPSG:4326`) فوق `HTTPS` — يُحوَّل لاحقاً إلى `OpenAPI v3.1` بعد حسم `UDD-018` |
| **ملاحظة مرجعية** | لا توجد أي موافقة مدّعاة من وكيل Dashboard أو Android. **تقرير تدقيق Android غير مرفق** ولذلك قسم استقبال Android بأكمله موسوم **`UNRESOLVED`** |

---

## 1. الاتفاقيات الموحدة للمسودة (`PROPOSED` / `REQUIRES OWNER APPROVAL`)

| البند | المواصفة المقترحة | التصنيف |
| :--- | :--- | :---: |
| **البادئة والإصدار** | `/api/v1/...` لـ Dashboard؛ ومسار معزول مقترح `/api/v1/field/...` لتطبيق Android (لتسهيل سياسات المصادقة ومنع تسرّب الصلاحيات) | `PROPOSED` |
| **تسمية الحقول في JSON** | تُعرض `camelCase` في مسودة `D0.2` (قرار النهائي `camelCase` vs `snake_case` معلق في `UDD-018`) | `REQUIRES OWNER APPROVAL` (`UDD-018`) |
| **الترقيم (Pagination)** | `page` + `pageSize` (افتراضي `20`، أقصى `100`) للجداول التشغيلية، و`cursor` + `limit` لـ `audit-logs` والصور الكبيرة (رهن `UDD-018`) | `REQUIRES OWNER APPROVAL` (`UDD-018`) |
| **التوقيت** | `ISO 8601` بتوقيت `UTC` فقط (مثال: `2026-12-27T11:30:00Z`) | `VERIFIED` (مبدأ `D0.2`) |
| **الإحداثيات** | `GeoJSON` `[lng, lat]` بنظام `EPSG:4326` | `VERIFIED` (مبدأ `D0.2`) |
| **Idempotency** | ترويسة `Idempotency-Key` مطلوبة لعمليات الإنشاء/الدمج/قرارات الخبير الحساسة (مخزنة في `idempotency_keys`) | `PROPOSED` |
| **التحكم بالتعارض** | `expectedVersion` (أو `If-Match / ETag`) في التعديلات ← `409 VERSION_CONFLICT` | `PROPOSED` |
| **شكل الخطأ الموحد** | `{ code, message, fieldErrors?, correlationId }` بدون `stack trace` أو كشف داخلي | `PROPOSED` |

### رموز الأخطاء الأمنية والعلمية الإلزامية (`PROPOSED`)
- `401 UNAUTHENTICATED` — جلسة غائبة/منتهية.
- `403 ROLE_NOT_ALLOWED_ON_DASHBOARD` — محاولة `FIELD_AGENT` دخول مسارات Dashboard (`SEC-003`).
- `403 EXPERT_ROLE_REQUIRED_FOR_CONFIRMATION` — محاولة غير `AGRI_EXPERT` تنفيذ قرار علمي/تأكيد تشخيص (`WF-07` / `SEC-004`).
- `403 EXPERT_CREDENTIAL_EXPIRED` — انتهاء/تعليق اعتماد `AGRI_EXPERT` (`UDD-003`).
- `403 OUT_OF_SCOPE` — تجاوز النطاق الجغرافي (`IDOR/BOLA` — `SEC-005`).
- `403 SCIENTIFIC_FIELD_LOCKED` — محاولة تعديل حقول التشخيص عبر مسار التصحيح الإداري (`API-009`).
- `403 PII_EXPORT_DENIED` — طلب تصدير `PII` غير مسموح للدور (`UDD-006/007`).
- `422 SCIENTIFIC_SEPARATION_VIOLATION` — محاولة ربط علاج أو AI بتأكيد تشخيص تلقائياً أو منح صلاحية علمية لغير `AGRI_EXPERT`.
- `422 INVALID_GEOMETRY` — مضلع غير مغلق/متقاطع ذاتياً/خارج النطاق المعتمد.
- `422 IMAGE_CONTRACT_LIMIT_EXCEEDED` — مخالفة حد 6 صور (إذا اعتُمد البديل أ في `UDD-008`).

---

## 2. عقود لوحة الإدارة (Dashboard APIs — مواءَمة مع `D0.2` `API-001..API-027`)

*(جميع البنود أدناه **غير منفَّذة** وتنتظر مراجعة صاحب المشروع وحسم القرارات المذكورة).*

| المعرّف | العمليات المقترحة | الصلاحيات الأساسية | نقاط التحقق / القيود | التصنيف |
| :--- | :--- | :--- | :--- | :---: |
| **`API-001`** | `POST /auth/login`, `logout`, `refresh`, `GET /auth/me` *(واختيارياً `POST /auth/active-role` للبديل ب/ج)* | عام للدخول؛ منع `FIELD_AGENT` | رهن `OIDC` vs جلسات `HttpOnly` (`UDD-001`) و`role` vs `roles[]` (`UDD-002`) | `REQUIRES OWNER APPROVAL` |
| **`API-002`** | `GET /farms` | `farm.view` + Scope | ترقيم وتصفية خادمية | `PROPOSED` |
| **`API-003`** | `GET /farms/{farmId}` | `farm.view` + Scope | تقنيع `PII` رهن `UDD-006`؛ تسجيل `PII_VIEWED` عند الكشف | `PROPOSED` / `REQUIRES OWNER APPROVAL` |
| **`API-004`** | `GET/POST /farms/{farmId}/boundaries` | `farm.boundary_history.view` / `farm.boundary.update` | `ST_IsValid` + `Append-Only` + `reason` + `expectedVersion` | `PROPOSED` |
| **`API-005`** | `POST /farms`, `PATCH /farms/{farmId}`, `POST /farms/{farmId}/archive` | `farm.create` / `farm.update` / `farm.archive` | لا حذف فيزيائي؛ `reason` إلزامي؛ `AuditLog` قبل/بعد | `PROPOSED` |
| **`API-006`** | `GET /farms/duplicates`, `POST /farms/duplicates/{id}/resolve`, `POST /farms/merge` | `farm.duplicate.resolve` / `farm.merge` | `MERGE_PROPOSED` قبل الدمج (رهن `UDD-004`)؛ معاملة `ACID` + `farm_aliases` + `Idempotency-Key` | `PROPOSED` / `REQUIRES OWNER APPROVAL` |
| **`API-007`** | `GET /visits` | `visit.view` + Scope | فلاتر متعددة + ترقيم خادمي | `PROPOSED` |
| **`API-008`** | `GET /visits/{visitId}` *(لا `POST /visits` يدوياً حالياً رهن `UDD-019`)* | `visit.view` + Scope | `gps?` قابل للغياب/التقنيع؛ فصل الصور `WITHIN_LIMIT (1..6)` عن أي `EXCESS` | `PROPOSED` / `UNRESOLVED` (`UDD-009`) |
| **`API-009`** | `GET/POST /visits/{visitId}/revisions` | `visit.history.view` / `visit.correct_admin` | قفل حقول التشخيص (`403 SCIENTIFIC_FIELD_LOCKED`)؛ تنبيه خبير عند التعديل الجوهري | `PROPOSED` |
| **`API-010`** | `GET /images` | `image.metadata.view` | فلاتر منفصلة لـ `uploadStatus`, `integrityStatus`, `contractStatus` | `PROPOSED` |
| **`API-011`** | `GET /images/{imageId}`, `POST /images/{imageId}/view-url` | `image.metadata.view` / `image.view_original` | حقول ملف/رفع قابلة للغياب عند `MISSING`/`FAILED`؛ `Signed URL` قصير (رهن `UDD-015`) | `PROPOSED` / `REQUIRES OWNER APPROVAL` |
| **`API-012`** | `POST /images/{imageId}/integrity-flags` | `image.flag_integrity` | تدقيق `IMAGE_INTEGRITY_FLAGGED` | `PROPOSED` |
| **`API-013`** | `GET /expert-reviews/queue` | `review.view` | عدادات منفصلة؛ لا خلط مع `NO_DATA` | `PROPOSED` |
| **`API-014`** | `POST /visits/{visitId}/expert-reviews` | **`AGRI_EXPERT` فقط** (`diagnosis.*`) | تحقق `ExpertCredential = ACTIVE` + `scientificRationale` + `Append-Only` + `Idempotency-Key`؛ رفض غير الخبراء وتسجيل `FORBIDDEN_DIAGNOSIS_ESCALATION_ATTEMPT` | `VERIFIED` (القاعدة) / `UNRESOLVED` (الكتالوج `UDD-010`) |
| **`API-015`** | `GET /visits/{visitId}/expert-reviews` | `review.history.view` | عرض كل التاريخ دون حذف | `PROPOSED` |
| **`API-016`** | `GET /info-requests`, `POST /visits/{id}/info-requests`, `POST /info-requests/{id}/close` | مفصولة: `*_scientific` لـ `AGRI_EXPERT`، `*_image_quality` رهن `UDD-005` | ربط `AgentResponse` معلق على Android | `REQUIRES OWNER APPROVAL` (`UDD-005`) / `UNRESOLVED` |
| **`API-017`** | `GET /treatments`, `GET /treatments/{id}`, `POST /treatments` | `treatment.view` / `recommend` (خبير) / `record_execution` | يعيد `diagnosisIndependenceNotice: true`؛ لا يلمس `reviewStatus` | `VERIFIED` (الاستقلال) / `PROPOSED` |
| **`API-018`** | `GET /follow-ups`, `POST /treatments/{id}/follow-ups`, `POST /treatments/{id}/outcomes`, `GET /farms/{id}/compare-visits` | `treatment.view` / `followup.schedule` / `evaluate_outcome_expert` | حالات `SCHEDULED/COMPLETED/OVERDUE/CANCELLED`؛ `SLA` رهن `UDD-012` | `PROPOSED` / `REQUIRES OWNER APPROVAL` |
| **`API-019`** | `GET/POST /users`, `GET/PATCH /users/{id}`, `suspend`, `revoke-sessions`, `PUT /expert-credential`, ومنفصل **`GET /field-agents`** | `SUPER_ADMIN` للمستخدمين؛ `field_agent.view_summary` للمندوبين (مع `ADMIN`) | منع تعليق آخر `SUPER_ADMIN`؛ إنهاء فوري للجلسات؛ `role` vs `roles[]` (`UDD-002`) | `PROPOSED` / `REQUIRES OWNER APPROVAL` |
| **`API-020`** | `GET /roles` *(ومشروط مستقبلاً: `PUT /roles/{code}/permissions`)* | `role_matrix.view` / `role_matrix.manage` (معطّلة افتراضياً) | حظر إسناد أي صلاحية علمية لغير `AGRI_EXPERT` (`422 SCIENTIFIC_SEPARATION_VIOLATION`) | `REQUIRES OWNER APPROVAL` (`UDD-002`) |
| **`API-021`** | `GET /gis/features`, `POST /gis/spatial-search` | `farm.view` / `visit.geo.view` + Scope | `bbox` محدود المساحة (`413`) + `EPSG:4326` + تقنيع رهن `UDD-006` + `Cluster` رهن `UDD-013` | `PROPOSED` / `REQUIRES OWNER APPROVAL` |
| **`API-022`** | `GET /scientific/observations`, `datasets`, `risk-layers` | `scientific.view` | بيانات وصفية إلزامية + `NO_DATA`/`CLOUD_MASKED`/`STALE` | `UNRESOLVED` (`UDD-021` — مستقبلي) |
| **`API-023`** | `GET /scientific/ai-predictions`, `POST .../feedback` | `ai_prediction.view` / `feedback` (`AGRI_EXPERT` فقط) | ثابت `isConfirmedDiagnosis: false` | `UNRESOLVED` (`UDD-021` — مستقبلي) |
| **`API-024`** | `GET/PATCH /data-quality/issues` | `dq.view` / `dq.manage` | 12 قيمة `issueType` موحّدة؛ `resolutionNote` إلزامي للإغلاق | `PROPOSED` |
| **`API-025`** | `GET /sync-failures` (+ `POST .../acknowledge` مقترح) | `sync.view` | رموز الأخطاء معلقة على تقرير Android (`UDD-022`) | `UNRESOLVED` (`UDD-022`) |
| **`API-026`** | `GET /audit-logs` | `audit.view` (`SUPER_ADMIN` افتراضياً رهن `UDD-017`) | **قراءة فقط** — لا `POST/PUT/PATCH/DELETE`؛ `cursor` pagination | `VERIFIED` (عدم التعديل) / `REQUIRES OWNER APPROVAL` (`UDD-017`) |
| **`API-027`** | `POST /exports`, `GET /exports`, `GET /exports/{id}` | `*.export` | مهام خلفية + `Signed URL` مؤقت + تدقيق `EXPORT_REQUESTED/DOWNLOADED` | `REQUIRES OWNER APPROVAL` (`UDD-007`) |

---

## 3. مسودة عقود استقبال تطبيق Android (`/api/v1/field/...` — **غير متحقَّق منها كلياً**)

> **تحذير حرج:** نظراً لعدم إرفاق **تقرير تدقيق Android**، فإن جميع المسارات التالية مجرد **مقترحات مبدئية (`UNRESOLVED`)** لاستكمال الصورة المعمارية أمام صاحب المشروع ووكيل Android، وليست مطابقةً مؤكدة لتطبيق Android القائم!

| المعرّف | العملية المقترحة | الغرض | المعلومات الناقصة من تقرير Android | التصنيف |
| :--- | :--- | :--- | :--- | :---: |
| **`AND-API-01`** | `POST /api/v1/field/auth/login` (أو `OIDC`) | مصادقة المندوب الزراعي على Android فقط (دون صلاحيات Dashboard) | آلية الهوية والتخزين الحالية في تطبيق Android | `UNRESOLVED` (`UDD-001`, `UDD-009`) |
| **`AND-API-02`** | `POST /api/v1/field/farms/sync` | مزامنة إنشاء/تحديث المزرعة وحدودها من الميدان | شكل مضلع الحدود، `clientFarmId`، دقة GPS، تعامل Offline | `UNRESOLVED` (`UDD-009`) |
| **`AND-API-03`** | `POST /api/v1/field/visits/sync` | مزامنة الزيارة والمناطق المصابة والأعراض (مع `clientVisitId` للـ Idempotency) | الحقول الفعلية، الأعراض، مراحل النمو، `gpsAccuracyMeters`، توقيت الجهاز | `UNRESOLVED` (`UDD-009`, `UDD-010`) |
| **`AND-API-04`** | `POST /api/v1/field/visits/{id}/images/presign` و`.../confirm` | رفع مباشر آمن إلى `Object Storage` عبر رابط رفع موقّت ثم التحقق من `SHA-256` و`MIME` والمسح الأمني | ترقيم الصور (`0..5` أم `1..6`)، هل يحسب Android `SHA-256`؟ هل يبقي `EXIF`؟ سلوك إعادة الرفع | `UNRESOLVED` (`UDD-008`, `UDD-009`) |
| **`AND-API-05`** | `GET /api/v1/field/info-requests`, `POST .../{id}/responses` | استلام طلبات المعلومات الإضافية وإرسال ردود المندوب | هل يدعم تطبيق Android هذه الميزة حالياً أم تتطلب تطويراً؟ | `UNRESOLVED` (`UDD-005`, `UDD-009`) |
| **`AND-API-06`** | `POST /api/v1/field/sync-failures` | رفع تقارير فشل المزامنة من الأجهزة الميدانية | رموز الأخطاء، عدد المحاولات، حقول الجهاز المسموحة للخصوصية | `UNRESOLVED` (`UDD-022`) |

---

## 4. عقود الأحداث الداخلية والبيانات الوصفية (`PROPOSED`)
- مثال استجابة `API-011` (`GET /api/v1/images/{imageId}`):
```json
{
  "id": "01950f3a-...",
  "farmId": "01950f10-...",
  "visitId": "01950f20-...",
  "contractStatus": "WITHIN_LIMIT",
  "slotIndex": 2,
  "uploadStatus": "UPLOADED",
  "integrityStatus": "VERIFIED",
  "capturedAt": "2026-12-27T08:12:00Z",
  "uploadedAt": "2026-12-27T09:05:14Z",
  "mimeType": "image/jpeg",
  "sizeBytes": 1843200,
  "sha256": "...",
  "exifSummary": null,
  "signedUrl": "https://object-storage.internal/...(expires in 3m)",
  "expiresAt": "2026-12-27T11:38:00Z"
}
```
*(مثال توضيحي فقط لتوضيح الفصل بين `uploadStatus` و`integrityStatus` و`contractStatus` — الأسماء النهائية رهن `UDD-018` و`UDD-009`).*
