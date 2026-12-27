# سجل اعتماديات لوحة الإدارة على الخادم المركزي (Backend API Dependency Register)
## مشروع App-Agri-tech — لوحة الإدارة (Admin Dashboard)

> **تحذير مهم جداً:**
> **لا توجد أي واجهات API منفّذة أو معتمدة حالياً.** الخادم المركزي (Backend) لم يُنفَّذ بعد. جميع الأسماء والمسارات والحقول والأشكال المذكورة أدناه هي **مقترحات احتياجات مستقبلية (`PROPOSED`)** موجَّهة لصاحب المشروع ووكيل Backend لمراجعتها وتصميم العقد النهائي (`OpenAPI`). يُمنع التعامل مع أي بند في هذا السجل باعتباره واجهة موجودة أو جاهزة للربط.

---

## 1. مفتاح الحالات القياسية المستخدمة

| الحالة | المعنى |
| :--- | :--- |
| `NOT IMPLEMENTED` | غير منفذ لا في Dashboard ولا في Backend |
| `PROPOSED` | اقتراح تصميمي من وكيل لوحة الإدارة ويحتاج مراجعة |
| `REQUIRES DESIGN REVIEW` | يتطلب مراجعة وقراراً بين فرق المشروع (Android / Backend / Dashboard / الخبراء) |
| `REQUIRES BACKEND IMPLEMENTATION` | يعتمد تنفيذه الكامل على بناء الخدمة في Backend |
| `REQUIRES FUTURE INTEGRATION` | خاص بمصادر علمية/خدمات خارجية أو تطبيق الخبير في مراحل مستقبلية |

---

## 2. الاتفاقيات العامة المقترحة للعقد المستقبلي (Proposed Contract Conventions)

- **البادئة المقترحة:** `/api/v1/...` (مجرد اقتراح قابل للتغيير من وكيل Backend).
- **الاتصال:** `HTTPS` فقط، صيغة `JSON` (`GeoJSON` للبيانات المكانية بنظام `EPSG:4326` WGS84).
- **التوقيت:** `ISO 8601` بتوقيت `UTC` (مثال: `2026-12-25T10:15:00Z`).
- **التقسيم إلى صفحات (Pagination):** موحد إما بـ `page` + `pageSize` (بحد أقصى مقترح `100`) أو `cursor` + `limit` للقوائم الكبيرة جداً مثل `AuditLogEntry` والصور (`UDD-018`).
- **الأخطاء الموحدة:** `{ code, message, localizedHint?, fieldErrors?, correlationId }` بدون تسريب تفاصيل داخلية أو `stack traces`.
- **عدم التكرار (Idempotency):** دعم ترويسة مقترحة `Idempotency-Key` لعمليات الإنشاء/التعديل الحساسة (مثل تأكيد التشخيص، الدمج، التسجيل الإداري).
- **التحكم بالتعارض (Optimistic Concurrency):** استخدام `version` / `ETag` في التعديلات لمنع الكتابة فوق تعديل مستخدم آخر دون علمه (`409 Conflict`).
- **أكواد الأخطاء العامة المحتملة لجميع العمليات:** `401 UNAUTHENTICATED`, `403 FORBIDDEN`, `404 NOT_FOUND`, `409 CONFLICT`, `422 VALIDATION_ERROR`, `429 RATE_LIMITED`, `500 INTERNAL_ERROR`, `503 SERVICE_UNAVAILABLE`.

---

## 3. السجل التفصيلي للاعتماديات حسب الوحدة

### 3.1 المصادقة والجلسة (Authentication & Session)

#### `API-001` — تسجيل الدخول وإنشاء الجلسة / استرجاع الهوية
- **الغرض:** مصادقة مستخدم لوحة الإدارة وتحديد دوره ونطاقه الجغرافي وصلاحياته الفعّالة.
- **البيانات المطلوبة:** بيانات الاعتماد (وفق قرار `UDD-001`: بريد/هوية + كلمة مرور + `MFA` أو `OIDC`).
- **العمليات المقترحة:** `POST /api/v1/auth/login`، `POST /api/v1/auth/logout`، `POST /api/v1/auth/refresh`، `GET /api/v1/auth/me`.
- **معاملات الطلب:** `email`/`username`, `password`, `mfaCode?` (أو رمز `OIDC`).
- **الاستجابة المتوقعة:** `{ user: { id, displayName, email, role | roles[] (رهن UDD-002), activeRole?, hasActiveExpertCredential?, scope, expertCredentialStatus? }, permissions: string[], preferredLocale, sessionExpiresAt }`.
- **الصلاحيات المطلوبة:** عام لتسجيل الدخول؛ ممنوع دخول دور `FIELD_AGENT` للوحة الإدارة.
- **البحث/التصفية/Pagination:** غير منطبق.
- **الأخطاء المحتملة:** `401 INVALID_CREDENTIALS`, `403 ACCOUNT_SUSPENDED`, `403 ROLE_NOT_ALLOWED_ON_DASHBOARD`, `403 MFA_REQUIRED`, `429 TOO_MANY_ATTEMPTS`.
- **متطلبات Audit Log:** تسجيل النجاح، الفشل، تسجيل الخروج، ورفض الدخول بسبب الدور أو التعليق.
- **الحالة:** `NOT IMPLEMENTED` | `PROPOSED` | `REQUIRES DESIGN REVIEW` | `REQUIRES BACKEND IMPLEMENTATION`.

---

### 3.2 إدارة المزارع والحدود الجغرافية (Farms & GIS Boundaries)

#### `API-002` — استرجاع قائمة المزارع
- **الغرض:** عرض جميع المزارع ضمن النطاق المصرح مع ملخص حالتها.
- **البيانات المطلوبة:** معرّف ثابت، اسم/رمز، ولاية/محلية، حالة السجل، حالة الحدود، عدد الزيارات، آخر زيارة، وجود تنبيه جودة/تكرار.
- **العملية المقترحة:** `GET /api/v1/farms`.
- **معاملات الطلب:** `q`, `farmId`, `state`, `locality`, `agentId`, `boundaryStatus`, `hasDuplicates`, `hasQualityIssues`, `status`, `sortBy`, `sortDir`, `page`, `pageSize`.
- **الاستجابة المتوقعة:** `{ items: FarmSummary[], pageInfo: { page, pageSize, totalItems, totalPages } }`.
- **الصلاحيات المطلوبة:** `farm.view`.
- **البحث والتصفية:** نصي بالاسم/المعرّف، ولاية/محلية، مندوب، حالة السجل/الحدود/الجودة/التكرار.
- **Pagination:** مدعوم من الخادم (`pageSize` افتراضي `20`، أقصى `100`).
- **الأخطاء المحتملة:** `400 INVALID_FILTER`, `401`, `403`.
- **متطلبات Audit Log:** لا يلزم للقراءة الاعتيادية.
- **الحالة:** `NOT IMPLEMENTED` | `PROPOSED` | `REQUIRES BACKEND IMPLEMENTATION`.

#### `API-003` — استرجاع ملف مزرعة تفصيلي
- **الغرض:** عرض تفاصيل المزرعة الكاملة بما فيها الحدود الحالية وملخص التاريخ.
- **البيانات المطلوبة:** جميع حقول `Farm`، المضلع الحالي `GeoJSON`، بيانات المالك/المشغّل (مقنّعة حسب الدور `UDD-006`)، وإحصاءات الزيارات/التشخيصات/العلاجات/مشكلات الجودة.
- **العملية المقترحة:** `GET /api/v1/farms/{farmId}`.
- **معاملات الطلب:** `farmId` (مسار).
- **الاستجابة المتوقعة:** `FarmDetail` (بما فيه `legacyAliases[]` إذا دُمجت مزارع سابقة).
- **الصلاحيات المطلوبة:** `farm.view` + تحقق النطاق الجغرافي.
- **البحث/التصفية/Pagination:** غير منطبق.
- **الأخطاء المحتملة:** `403 OUT_OF_SCOPE`, `404 FARM_NOT_FOUND`.
- **متطلبات Audit Log:** تسجيل `PII_VIEWED` عند كشف بيانات شخصية حساسة للمالك.
- **الحالة:** `NOT IMPLEMENTED` | `PROPOSED` | `REQUIRES BACKEND IMPLEMENTATION`.

#### `API-004` — استرجاع وتحديث تاريخ الحدود الجغرافية للمزرعة
- **الغرض:** عرض جميع إصدارات الحدود `FarmBoundaryVersion` وإضافة نسخة مصحّحة دون حذف التاريخ.
- **العمليات المقترحة:** `GET /api/v1/farms/{farmId}/boundaries`، `POST /api/v1/farms/{farmId}/boundaries` (تصحيح إداري ينشئ نسخة جديدة).
- **معاملات الطلب:** للـ `GET`: `page`, `pageSize`؛ للـ `POST`: `geometry` (`GeoJSON Polygon/MultiPolygon`), `reason`, `sourceRef?`, `expectedVersion`.
- **الاستجابة المتوقعة:** قائمة/سجل `FarmBoundaryVersion` متضمناً `versionNumber`, `areaHectares`, `geometryValidity`, `changedBy`, `changedAt`, `reason`, `diffSummary?`.
- **الصلاحيات المطلوبة:** `farm.boundary_history.view` للعرض؛ `farm.boundary.update` للإنشاء.
- **البحث/التصفية:** تصفية حسب المصدر (`ANDROID`/`ADMIN`) أو النطاق الزمني.
- **Pagination:** مطلوب للـ `GET`.
- **الأخطاء المحتملة:** `409 VERSION_CONFLICT`, `422 INVALID_GEOMETRY` (تقاطع ذاتي/مضلع غير مغلق/خارج نطاق السودان).
- **متطلبات Audit Log:** `FARM_BOUNDARY_VERSION_CREATED` مع مقارنة المساحة/المصدر والسبب.
- **الحالة:** `NOT IMPLEMENTED` | `PROPOSED` | `REQUIRES DESIGN REVIEW` | `REQUIRES BACKEND IMPLEMENTATION`.

#### `API-005` — إضافة/تعديل/أرشفة بيانات مزرعة إدارياً
- **الغرض:** السماح للمديرين بتسجيل مزرعة استثنائية أو تصحيح بيانات إدارية أو أرشفة منطقية (بدون حذف فيزيائي).
- **العمليات المقترحة:** `POST /api/v1/farms`، `PATCH /api/v1/farms/{farmId}`، `POST /api/v1/farms/{farmId}/archive`.
- **معاملات الطلب:** بيانات المزرعة، `reason` (إلزامي للتعديل/الأرشفة)، `expectedVersion`.
- **الاستجابة المتوقعة:** كائن المزرعة المحدّث ورقم النسخة الجديد.
- **الصلاحيات المطلوبة:** `farm.create` / `farm.update` / `farm.archive` (الأرشفة مقترحة لـ `SUPER_ADMIN`).
- **الأخطاء المحتملة:** `403`, `409 VERSION_CONFLICT`, `422 VALIDATION_ERROR`.
- **متطلبات Audit Log:** `FARM_CREATED` / `FARM_UPDATED` (قبل/بعد) / `FARM_ARCHIVED`.
- **الحالة:** `NOT IMPLEMENTED` | `PROPOSED` | `REQUIRES BACKEND IMPLEMENTATION`.

#### `API-006` — إدارة المزارع المكررة والمتعارضة ودمجها
- **الغرض:** استعراض مرشحي التكرار `FarmDuplicateCandidate` وحسمهم (رفض/طلب تحقق ميداني/دمج غير مدمر).
- **العمليات المقترحة:** `GET /api/v1/farms/duplicates`، `POST /api/v1/farms/duplicates/{candidateId}/resolve`، `POST /api/v1/farms/merge`.
- **معاملات الطلب:** للـ `GET`: `status`, `minOverlapPct`, `state`, `page`, `pageSize`؛ للـ `merge`: `canonicalFarmId`, `mergedFarmId`, `reason`, `Idempotency-Key`.
- **الاستجابة المتوقعة:** تفاصيل التداخل ونسبة التشابه / أو نتيجة الدمج وعدد الزيارات المعاد ربطها.
- **الصلاحيات المطلوبة:** `farm.duplicate.resolve` / `farm.merge` (`UDD-004`).
- **Pagination:** مطلوب للـ `GET`.
- **الأخطاء المحتملة:** `409 ALREADY_RESOLVED`, `422 SELF_MERGE_INVALID`, `403`.
- **متطلبات Audit Log:** `FARM_DUPLICATE_DISMISSED` أو `FARM_MERGED` (مع جميع المعرّفات والمبرر).
- **الحالة:** `NOT IMPLEMENTED` | `PROPOSED` | `REQUIRES DESIGN REVIEW` | `REQUIRES BACKEND IMPLEMENTATION`.

---

### 3.3 إدارة الزيارات الزراعية (Agricultural Visits)

#### `API-007` — استرجاع قائمة الزيارات الزراعية
- **الغرض:** عرض الزيارات مع التصفية المتعددة والفرز.
- **البيانات المطلوبة:** `visitId`, `farmId`, `farmName`, `agentId/Name`, `visitedAt`, `uploadedAt`, `syncStatus`, `gpsAccuracyMeters`, `imageCount` (من 6), `reviewStatus`, `hasQualityIssues`.
- **العملية المقترحة:** `GET /api/v1/visits`.
- **معاملات الطلب:** `farmId`, `agentId`, `dateFrom`, `dateTo`, `uploadedFrom`, `uploadedTo`, `reviewStatus`, `syncStatus`, `hasMissingImages`, `maxGpsAccuracy`, `state`, `q`, `sortBy`, `sortDir`, `page`, `pageSize`.
- **الاستجابة المتوقعة:** `{ items: VisitSummary[], pageInfo }`.
- **الصلاحيات المطلوبة:** `visit.view`.
- **Pagination:** مدعوم من الخادم.
- **الأخطاء المحتملة:** `400 INVALID_DATE_RANGE`, `401`, `403`.
- **متطلبات Audit Log:** لا يلزم للقراءة الاعتيادية.
- **الحالة:** `NOT IMPLEMENTED` | `PROPOSED` | `REQUIRES BACKEND IMPLEMENTATION`.

#### `API-008` — استرجاع تفاصيل زيارة كاملة والمناطق المصابة
- **الغرض:** عرض جميع بيانات الزيارة بما فيها `GPS` ودقته، الأعراض، الملاحظات، المناطق المصابة المتعددة، والصور (من 6)، وملخص المراجعة والعلاج.
- **العملية المقترحة:** `GET /api/v1/visits/{visitId}`.
- **الاستجابة المتوقعة:** `VisitDetail` متضمناً `gps?: { lat, lng, accuracyMeters?, capturedAt?, provider? }` (قابل للغياب عند فقد الإحداثيات أو التقنيع وفق `UDD-006`)، `symptoms[]`, `affectedZones[]`, `images[]` (ضمن `WITHIN_LIMIT` `1..6`، وفصل أي `EXCESS_CONTRACT_VIOLATION` وفق `UDD-008`)، `currentReviewSummary`, `treatmentsSummary`, `version`.
- **ملاحظة حول الإنشاء اليدوي (`UDD-019`):** لا يوجد حالياً مسار `POST /api/v1/visits` مقترح لأن الزيارات مصدرها Android أساساً؛ لا يُضاف إلا إذا اعتمد صاحب المشروع `visit.create_manual`.
- **الصلاحيات المطلوبة:** `visit.view` (قد تُقنّع الإحداثيات الدقيقة وفق `UDD-006`).
- **الأخطاء المحتملة:** `403 OUT_OF_SCOPE`, `404 VISIT_NOT_FOUND`.
- **متطلبات Audit Log:** اختياري عند كشف بيانات حساسة.
- **الحالة:** `NOT IMPLEMENTED` | `PROPOSED` | `REQUIRES BACKEND IMPLEMENTATION`.

#### `API-009` — سجل تعديلات الزيارة وإنشاء تصحيح إداري (Immutable Revisions)
- **الغرض:** عرض تاريخ الزيارة الكامل وإنشاء تصحيح إداري كنسخة جديدة دون محو السجل التاريخي.
- **العمليات المقترحة:** `GET /api/v1/visits/{visitId}/revisions`، `POST /api/v1/visits/{visitId}/revisions`.
- **معاملات الطلب:** للـ `POST`: `patchedFields`, `reason` (إلزامي)، `expectedVersion`.
- **الاستجابة المتوقعة:** نسخة `VisitRevision` جديدة متضمنة `revisionNumber`, `before`, `after`, `changedBy`, `actingRole`, `reason`, `triggeredExpertAlert`.
- **الصلاحيات المطلوبة:** `visit.history.view` / `visit.correct_admin`.
- **Pagination:** مطلوب للـ `GET`.
- **الأخطاء المحتملة:** `403 SCIENTIFIC_FIELD_LOCKED` (منع تعديل حقول التشخيص عبر هذا المسار)، `409 VERSION_CONFLICT`, `422 REASON_REQUIRED`.
- **متطلبات Audit Log:** `VISIT_REVISION_CREATED` مع القيم قبل/بعد.
- **الحالة:** `NOT IMPLEMENTED` | `PROPOSED` | `REQUIRES BACKEND IMPLEMENTATION`.

---

### 3.4 إدارة الصور والأدلة (Evidence & Images)

#### `API-010` — استرجاع قائمة الصور والأدلة وحالات السلامة
- **الغرض:** مراقبة جميع الصور أو الصور ذات المشكلات (مفقودة، فاشلة، تالفة، مخالفة حد 6 صور).
- **العملية المقترحة:** `GET /api/v1/images`.
- **معاملات الطلب:** `farmId`, `visitId`, `agentId`, `uploadStatus`, `integrityStatus`, `contractViolation`, `capturedFrom`, `capturedTo`, `hasClockSkew`, `page`, `pageSize`.
- **الاستجابة المتوقعة:** `{ items: EvidenceImageMetadata[], pageInfo }` (مع `thumbnailSignedUrl?` قصيرة العمر).
- **الصلاحيات المطلوبة:** `image.metadata.view`.
- **Pagination:** مدعوم من الخادم.
- **الأخطاء المحتملة:** `400`, `401`, `403`.
- **متطلبات Audit Log:** لا يلزم للقائمة الاعتيادية.
- **الحالة:** `NOT IMPLEMENTED` | `PROPOSED` | `REQUIRES BACKEND IMPLEMENTATION`.

#### `API-011` — إصدار رابط موقّت مؤقت لعرض الصورة الأصلية والبيانات الوصفية
- **الغرض:** عرض الصورة الأصلية بأمان دون كشف Object Storage للعامة.
- **العمليات المقترحة:** `GET /api/v1/images/{imageId}`، `POST /api/v1/images/{imageId}/view-url`.
- **الاستجابة المتوقعة:** بيانات الصورة (`capturedAt?`, `uploadedAt?`, `sizeBytes?`, `mimeType?`, `sha256?`, `exifSummary?`, `uploadStatus`, `integrityStatus`, `contractStatus`, `slotIndex?: 1..6` — قابلة للغياب عند `MISSING`/`FAILED` أو الصور الزائدة `UDD-008`) و`signedUrl?` + `expiresAt?` (مثلاً 2–5 دقائق — `UDD-015`).
- **الصلاحيات المطلوبة:** `image.view_original`.
- **الأخطاء المحتملة:** `404 IMAGE_NOT_FOUND`, `409 FILE_MISSING_OR_CORRUPTED`, `403`.
- **متطلبات Audit Log:** `IMAGE_ORIGINAL_URL_ISSUED` (وفق سياسة `UDD-015`).
- **الحالة:** `NOT IMPLEMENTED` | `PROPOSED` | `REQUIRES DESIGN REVIEW` | `REQUIRES BACKEND IMPLEMENTATION`.

#### `API-012` — وسم حالة سلامة صورة / طلب إعادة رفع
- **الغرض:** تمييز صورة مفقودة أو غير واضحة أو مخالفة للعقد وتتبّع معالجتها.
- **العملية المقترحة:** `POST /api/v1/images/{imageId}/integrity-flags`.
- **معاملات الطلب:** `flagType` (`MISSING`/`CORRUPTED`/`BLURRY`/`REUPLOAD_REQUESTED`), `notes`.
- **الاستجابة المتوقعة:** سجل العلامة المحدّث.
- **الصلاحيات المطلوبة:** `image.flag_integrity`.
- **الأخطاء المحتملة:** `403`, `404`, `422`.
- **متطلبات Audit Log:** `IMAGE_INTEGRITY_FLAGGED`.
- **الحالة:** `NOT IMPLEMENTED` | `PROPOSED` | `REQUIRES BACKEND IMPLEMENTATION`.

---

### 3.5 مراجعة الخبراء والتشخيص العلمي (Expert Review & Diagnosis)

#### `API-013` — قوائم مراجعة الخبراء حسب الحالة العلمية
- **الغرض:** تغذية شاشات: `UNREVIEWED`, `SUSPECTED`, `CONFIRMED`, `INSUFFICIENT_DATA`, `INFO_REQUESTED`.
- **العملية المقترحة:** `GET /api/v1/expert-reviews/queue`.
- **معاملات الطلب:** `reviewStatus`, `assignedExpertId`, `state`, `priority`, `hasAgentResponse`, `dateFrom`, `dateTo`, `q`, `page`, `pageSize`.
- **الاستجابة المتوقعة:** `{ items: ReviewQueueItem[], countsByStatus, pageInfo }`.
- **الصلاحيات المطلوبة:** `review.view`.
- **Pagination:** مدعوم من الخادم.
- **الأخطاء المحتملة:** `400`, `401`, `403`.
- **متطلبات Audit Log:** لا يلزم للقراءة.
- **الحالة:** `NOT IMPLEMENTED` | `PROPOSED` | `REQUIRES BACKEND IMPLEMENTATION`.

#### `API-014` — إرسال قرار مراجعة خبير / تأكيد تشخيص نهائي
- **الغرض:** تسجيل قرار علمي جديد (`SUSPECTED` / `CONFIRMED` / `INSUFFICIENT_DATA` / تعديل تشخيص مؤكد كنسخة جديدة).
- **العملية المقترحة:** `POST /api/v1/visits/{visitId}/expert-reviews`.
- **معاملات الطلب:** `decision` (`SUSPECTED`/`CONFIRMED`/`INSUFFICIENT_DATA`), `diagnosisCode?`, `severity?`, `confidenceLevel`, `scientificRationale` (إلزامي)، `evidenceImageIds[]`, `affectedZoneIds[]`, `replacesReviewId?`, `Idempotency-Key`.
- **الاستجابة المتوقعة:** كائن `ExpertReview` الجديد مع `actingRole = AGRI_EXPERT` و`diagnosisRecordVersion`.
- **الصلاحيات المطلوبة:** **`AGRI_EXPERT` فقط** (`diagnosis.mark_suspected` / `diagnosis.mark_insufficient` / `diagnosis.confirm` / `diagnosis.revise_confirmed`) مع تحقق صلاحية الاعتماد العلمي النشط.
- **الأخطاء المحتملة:** **`403 EXPERT_ROLE_REQUIRED_FOR_CONFIRMATION`**, `403 EXPERT_CREDENTIAL_EXPIRED`, `409 STALE_REVIEW_VERSION`, `422 RATIONALE_REQUIRED`.
- **متطلبات Audit Log:** `EXPERT_REVIEW_SUBMITTED` / `DIAGNOSIS_CONFIRMED` / `DIAGNOSIS_REVISED` / **`FORBIDDEN_DIAGNOSIS_ESCALATION_ATTEMPT`** عند محاولة غير خبير!
- **الحالة:** `NOT IMPLEMENTED` | `PROPOSED` | `REQUIRES DESIGN REVIEW` | `REQUIRES BACKEND IMPLEMENTATION`.

#### `API-015` — سجل مراجعات الخبير وقراراته التاريخية
- **الغرض:** عرض جميع المراجعات والقرارات السابقة لزيارة معينة دون أي حذف.
- **العملية المقترحة:** `GET /api/v1/visits/{visitId}/expert-reviews`.
- **الاستجابة المتوقعة:** `{ items: ExpertReview[] }` مرتبة زمنياً مع توضيح القرار الساري حالياً.
- **الصلاحيات المطلوبة:** `review.history.view`.
- **Pagination:** مدعوم (افتراضي `50`).
- **الأخطاء المحتملة:** `403`, `404`.
- **متطلبات Audit Log:** لا يلزم.
- **الحالة:** `NOT IMPLEMENTED` | `PROPOSED` | `REQUIRES BACKEND IMPLEMENTATION`.

#### `API-016` — طلبات المعلومات الإضافية وردود المندوبين
- **الغرض:** إنشاء ومتابعة `InfoRequest` واستعراض `AgentResponse` المرتبطة القادمة من تطبيق Android مستقبلاً.
- **العمليات المقترحة:** `GET /api/v1/info-requests`، `POST /api/v1/visits/{visitId}/info-requests`، `POST /api/v1/info-requests/{requestId}/close`.
- **معاملات الطلب:** للـ `GET`: `status`, `visitId`, `farmId`, `agentId`, `category` (`SCIENTIFIC`/`IMAGE_QUALITY`), `overdueOnly`, `page`, `pageSize`؛ للـ `POST`: `category`, `prompt`, `requestedImageSlots?`, `dueDate?`.
- **الاستجابة المتوقعة:** `InfoRequest` + قائمة `AgentResponse[]` مع روابط الأدلة.
- **الصلاحيات المطلوبة:** `info_request.view` للعرض؛ للطلبات العلمية (`category = SCIENTIFIC`): `info_request.create_scientific` و`info_request.close_scientific` (محصورة بـ `AGRI_EXPERT`، رهن `UDD-005`)؛ لطلبات جودة الصور (`category = IMAGE_QUALITY`): `info_request.create_image_quality` و`info_request.close_image_quality` (`ADMIN` و`AGRI_EXPERT`؛ وصلاحية `SUPER_ADMIN` مفتوحة رهن `UDD-005`).
- **Pagination:** مطلوب للـ `GET`.
- **الأخطاء المحتملة:** `403`, `404`, `422`.
- **متطلبات Audit Log:** `INFO_REQUEST_CREATED` / `INFO_REQUEST_CLOSED`.
- **الحالة:** `NOT IMPLEMENTED` | `PROPOSED` | `REQUIRES DESIGN REVIEW` | `REQUIRES BACKEND IMPLEMENTATION` | `REQUIRES FUTURE INTEGRATION` (مسار رد Android).

---

### 3.6 إدارة العلاج والمتابعة (Treatment & Follow-up)

#### `API-017` — استرجاع وإنشاء سجلات العلاج والتدخلات الزراعية
- **الغرض:** توثيق وعرض التدخلات والعلاجات (مع الفصل الصارم عن حالة التشخيص).
- **العمليات المقترحة:** `GET /api/v1/treatments`، `GET /api/v1/treatments/{treatmentId}`، `POST /api/v1/treatments`.
- **معاملات الطلب:** للـ `GET`: `farmId`, `visitId`, `treatmentType`, `outcomeStatus`, `dateFrom`, `dateTo`, `overdueFollowUp`, `page`, `pageSize`؛ للـ `POST`: `farmId`, `visitId?`, `recordKind` (`RECOMMENDATION`/`EXECUTION`), `interventionType`, `details`, `appliedAt?`, `performer?`.
- **الاستجابة المتوقعة:** `TreatmentRecord` متضمناً `diagnosisIndependenceNotice: true` (لا يغيّر التشخيص).
- **الصلاحيات المطلوبة:** `treatment.view`؛ `treatment.recommend` للخبير فقط؛ `treatment.record_execution` للمدير/الخبير.
- **Pagination:** مطلوب للـ `GET`.
- **الأخطاء المحتملة:** `403`, `404`, `422`.
- **متطلبات Audit Log:** `TREATMENT_RECORD_CREATED`.
- **الحالة:** `NOT IMPLEMENTED` | `PROPOSED` | `REQUIRES BACKEND IMPLEMENTATION`.

#### `API-018` — إدارة المتابعات والزيارات اللاحقة والمتأخرة والمقارنة الزمنية
- **الغرض:** جدولة الزيارات اللاحقة، رصد المتأخرات (`OVERDUE`)، واسترجاع بيانات المقارنة قبل/بعد، وتسجيل نتيجة العلاج.
- **العمليات المقترحة:** `GET /api/v1/follow-ups`، `POST /api/v1/treatments/{treatmentId}/follow-ups`، `POST /api/v1/treatments/{treatmentId}/outcomes`، `GET /api/v1/farms/{farmId}/compare-visits`.
- **معاملات الطلب:** `status` (`SCHEDULED`/`COMPLETED`/`OVERDUE`/`CANCELLED`), `farmId`, `dueBefore`, `baseVisitId`, `comparisonVisitId`, `page`, `pageSize`.
- **الاستجابة المتوقعة:** قائمة المتابعات / مصفوفة مقارنة زمنية بين ملاحظات وصور ومناطق زيارتين.
- **الصلاحيات المطلوبة:** `treatment.view` / `followup.schedule` / `treatment.evaluate_outcome_expert` (للتقييم العلمي فقط).
- **Pagination:** مطلوب للـ `GET /follow-ups`.
- **الأخطاء المحتملة:** `403`, `404`, `422`.
- **متطلبات Audit Log:** `FOLLOWUP_SCHEDULED` / `TREATMENT_OUTCOME_RECORDED`.
- **الحالة:** `NOT IMPLEMENTED` | `PROPOSED` | `REQUIRES DESIGN REVIEW` | `REQUIRES BACKEND IMPLEMENTATION`.

---

### 3.7 إدارة المستخدمين والأدوار (Users & RBAC)

#### `API-019` — إدارة حسابات المستخدمين والأدوار واعتماد الخبراء
- **الغرض:** استعراض، دعوة/إنشاء، تعديل نطاق، تعليق، إنهاء جلسات المستخدمين، وإدارة اعتماد `AGRI_EXPERT`.
- **العمليات المقترحة:** `GET /api/v1/users`، `GET /api/v1/users/{userId}`، `POST /api/v1/users`، `PATCH /api/v1/users/{userId}`، `POST /api/v1/users/{userId}/suspend`، `POST /api/v1/users/{userId}/revoke-sessions`، `PUT /api/v1/users/{userId}/expert-credential`، ومسار منفصل للقراءة فقط للمندوبين: **`GET /api/v1/field-agents`** (دون بيانات اعتماد أو صلاحيات إدارة).
- **معاملات الطلب:** للـ `GET`: `role`, `status`, `stateScope`, `q`, `page`, `pageSize`؛ للتعديل: `role | roles[]` (رهن `UDD-002`), `scope`, `reason`.
- **الاستجابة المتوقعة:** بيانات الحساب (دون `passwordHash` أو أسرار) + حالة الاعتماد العلمي + عدد الجلسات النشطة.
- **الصلاحيات المطلوبة:** `user.view`, `user.create`, `user.update`, `user.suspend`, `role.assign`, `expert_credential.manage` (حصرية لـ `SUPER_ADMIN`)؛ بينما `GET /api/v1/field-agents` يتطلب `field_agent.view_summary` (متاح أيضاً لـ `ADMIN` ضمن نطاقه).
- **Pagination:** مطلوب للـ `GET`.
- **الأخطاء المحتملة:** `403`, `409 EMAIL_EXISTS`, `409 CANNOT_SUSPEND_LAST_SUPER_ADMIN`, `422`.
- **متطلبات Audit Log:** `USER_CREATED`, `USER_UPDATED`, `USER_ROLE_CHANGED`, `USER_SUSPENDED`, `USER_SESSIONS_REVOKED`, `EXPERT_CREDENTIAL_UPDATED`.
- **الحالة:** `NOT IMPLEMENTED` | `PROPOSED` | `REQUIRES DESIGN REVIEW` | `REQUIRES BACKEND IMPLEMENTATION`.

#### `API-020` — استرجاع (وبشكل مشروط إدارة) مصفوفة الصلاحيات المرجعية
- **الغرض:** عرض تعريف الأدوار والصلاحيات الفعلي كما هو مفعّل على الخادم (لتجنب الانحراف بين الواجهة والخادم). أما عمليات **تعديل** مصفوفة الصلاحيات فهي **غير معتمدة ومعلقة رهن قرار `UDD-002`**.
- **العمليات المقترحة:** `GET /api/v1/roles` (مرجعي للقراءة فقط). *عمليات مستقبلية محتملة فقط إذا اعتمد `UDD-002` تعديل المصفوفة ديناميكياً:* `PUT /api/v1/roles/{roleCode}/permissions` + سجل إصدارات تغيير المصفوفة (لا يُسمح بإسناد أي صلاحية علمية لغير `AGRI_EXPERT` حتى عند التعديل).
- **الصلاحيات المطلوبة:** `role_matrix.view` للعرض (`SUPER_ADMIN`)؛ `role_matrix.manage` للتعديل (معطّلة افتراضياً رهن `UDD-002`).
- **الأخطاء المحتملة:** `403`, `422 SCIENTIFIC_SEPARATION_VIOLATION` (إذا اعتُمد التعديل لاحقاً).
- **متطلبات Audit Log:** لا يلزم للقراءة؛ `ROLE_MATRIX_UPDATED` مع مقارنة قبل/بعد وسبب إلزامي إذا اعتُمد التعديل مستقبلاً.
- **الحالة:** `NOT IMPLEMENTED` | `PROPOSED` | `REQUIRES DESIGN REVIEW` | `REQUIRES BACKEND IMPLEMENTATION`.

---

### 3.8 الخرائط والبحث المكاني (GIS & Spatial Queries)

#### `API-021` — استرجاع طبقات الخريطة والبحث المكاني
- **الغرض:** جلب المزارع، الحدود، المناطق المصابة، ودقة `GPS` ضمن نطاق خريطة (`bbox`) أو مضلع بحث مكاني، مع التجميع العنقودي عند التكبير البعيد.
- **العمليات المقترحة:** `GET /api/v1/gis/features`، `POST /api/v1/gis/spatial-search`.
- **معاملات الطلب:** `bbox` (`minLng,minLat,maxLng,maxLat`), `zoom`, `layers[]` (`farms`, `boundaries`, `affected_zones`, `gps_points`), `geometry?` (`GeoJSON`), `radiusMeters?`, `reviewStatus?`, `dateFrom?`, `dateTo?`.
- **الاستجابة المتوقعة:** `GeoJSON FeatureCollection` مع `crs: EPSG:4326` وخصائص مختصرة لكل عنصر (`featureType`, `id`, `reviewStatus`, `accuracyMeters`, `qualityFlag`).
- **الصلاحيات المطلوبة:** `farm.view` / `visit.geo.view` مع تطبيق النطاق الجغرافي.
- **Pagination / Limits:** حد أقصى لعدد العناصر بالاستجابة أو التحول التلقائي لـ `Cluster` / `Vector Tiles` (`UDD-013`).
- **الأخطاء المحتملة:** `400 INVALID_BBOX`, `413 AREA_TOO_LARGE`, `422 INVALID_GEOMETRY`.
- **متطلبات Audit Log:** لا يلزم للاستعراض العادي.
- **الحالة:** `NOT IMPLEMENTED` | `PROPOSED` | `REQUIRES DESIGN REVIEW` | `REQUIRES BACKEND IMPLEMENTATION`.

---

### 3.9 البيانات العلمية والإنذار المبكر (Scientific Data & Early Warning — مستقبلي)

#### `API-022` — استرجاع بيانات Sentinel-1/2 ومؤشرات الغطاء النباتي والطقس والمناخ والإجهاد
- **الغرض:** عرض السلاسل الزمنية والطبقات العلمية لمزرعة أو منطقة مع بطاقة البيانات الوصفية الإلزامية.
- **العمليات المقترحة:** `GET /api/v1/scientific/observations`، `GET /api/v1/scientific/datasets`، `GET /api/v1/scientific/risk-layers`.
- **معاملات الطلب:** `farmId` أو `bbox`, `sourceType` (`SENTINEL_1`, `SENTINEL_2`, `WEATHER`, `HISTORICAL_CLIMATE`, `STRESS_INDEX`), `metric?` (`NDVI`, `EVI`, `NDWI`, ...), `dateFrom`, `dateTo`, `page`, `pageSize`.
- **الاستجابة المتوقعة:** قيم مرصودة أو روابط طبقات مع الحقول الإلزامية: `source`, `acquiredAt`, `spatialResolutionMeters`, `temporalResolution`, `qualityIndicator`, `cloudCoverPct?`, `dataStatus` (`AVAILABLE`/`NO_DATA`/`CLOUD_MASKED`/`STALE`).
- **الصلاحيات المطلوبة:** `scientific.view`.
- **Pagination:** مطلوب للسلاسل الزمنية الطويلة.
- **الأخطاء المحتملة:** `404`, `503 UPSTREAM_PROVIDER_UNAVAILABLE` (تُعرض كـ `NO_DATA` مع السبب، لا كـ «سليم»).
- **متطلبات Audit Log:** لا يلزم للقراءة.
- **الحالة:** `NOT IMPLEMENTED` | `PROPOSED` | `REQUIRES FUTURE INTEGRATION` | `REQUIRES BACKEND IMPLEMENTATION`.

#### `API-023` — استرجاع نتائج نماذج الذكاء الاصطناعي وتغذية الخبراء الراجعة
- **الغرض:** عرض تنبؤات نماذج الذكاء الاصطناعي بشكل معزول عن التشخيص العلمي المؤكد، مع إتاحة تقييم الخبير لجودة التوقع مستقبلاً.
- **العمليات المقترحة:** `GET /api/v1/scientific/ai-predictions`، `POST /api/v1/scientific/ai-predictions/{predictionId}/feedback`.
- **معاملات الطلب:** `farmId`, `visitId`, `modelVersion`, `dateFrom`, `dateTo`, `page`, `pageSize`.
- **الاستجابة المتوقعة:** `{ predictionId, modelName, modelVersion, inputSources[], generatedAt, predictedLabel, confidenceScore, uncertaintyNote, isConfirmedDiagnosis: false }` (قيمة ثابتة `false`).
- **الصلاحيات المطلوبة:** `ai_prediction.view`؛ `ai_prediction.feedback` لـ `AGRI_EXPERT` فقط.
- **الأخطاء المحتملة:** `403`, `404`.
- **متطلبات Audit Log:** `AI_PREDICTION_FEEDBACK_SUBMITTED`.
- **الحالة:** `NOT IMPLEMENTED` | `PROPOSED` | `REQUIRES FUTURE INTEGRATION` | `REQUIRES DESIGN REVIEW`.

---

### 3.10 مراقبة جودة البيانات والمزامنة والتعارضات (Data Quality & Sync)

#### `API-024` — إدارة مشكلات جودة البيانات والتعارضات
- **الغرض:** استعراض وتحديث حالة مشكلات الجودة وفق المعجم الموحد (`MISSING_FIELD`, `INVALID_COORDS`, `LOW_GPS_ACCURACY`, `MISSING_BOUNDARY`, `INVALID_GEOMETRY`, `DUPLICATE_CANDIDATE`, `MISSING_IMAGE`, `IMAGE_UPLOAD_FAILED`, `CORRUPTED_IMAGE`, `CONTRACT_VIOLATION_GT6_IMAGES`, `CLOCK_SKEW`, `SYNC_CONFLICT`).
- **العمليات المقترحة:** `GET /api/v1/data-quality/issues`، `PATCH /api/v1/data-quality/issues/{issueId}`.
- **معاملات الطلب:** للـ `GET`: `issueType`, `severity`, `status`, `entityType`, `entityId`, `state`, `dateFrom`, `dateTo`, `page`, `pageSize`؛ للـ `PATCH`: `status`, `assigneeId?`, `resolutionNote` (إلزامي عند الإغلاق).
- **الاستجابة المتوقعة:** `DataQualityIssue` مع رابط الكيان المتضرر وتفاصيل الخطأ.
- **الصلاحيات المطلوبة:** `dq.view` / `dq.manage`.
- **Pagination:** مطلوب.
- **الأخطاء المحتملة:** `403`, `409`, `422 RESOLUTION_NOTE_REQUIRED`.
- **متطلبات Audit Log:** `DQ_ISSUE_STATUS_CHANGED`.
- **الحالة:** `NOT IMPLEMENTED` | `PROPOSED` | `REQUIRES BACKEND IMPLEMENTATION`.

#### `API-025` — استعراض أحداث فشل المزامنة من تطبيق Android
- **الغرض:** تتبع حالات فشل الرفع والمزامنة من الأجهزة الميدانية دون افتراض تفاصيل داخلية غير موثقة من وكيل Android.
- **العملية المقترحة:** `GET /api/v1/sync-failures`.
- **معاملات الطلب:** `agentId`, `errorCode`, `status`, `appVersion`, `dateFrom`, `dateTo`, `page`, `pageSize`.
- **الاستجابة المتوقعة:** `{ eventId, agentId, deviceId?, appVersion?, entityType, clientTempId?, errorCode, errorSummary, retryCount, lastAttemptAt, status }`.
- **الصلاحيات المطلوبة:** `sync.view`.
- **Pagination:** مطلوب.
- **الأخطاء المحتملة:** `403`.
- **متطلبات Audit Log:** تسجيل `SYNC_FAILURE_ACKNOWLEDGED` عند الإقرار/التصعيد.
- **الحالة:** `NOT IMPLEMENTED` | `PROPOSED` | `REQUIRES DESIGN REVIEW` (مواءمة رمز الأخطاء مع Android) | `REQUIRES BACKEND IMPLEMENTATION`.

---

### 3.11 سجل التدقيق والتصدير (Audit Log & Exports)

#### `API-026` — استعراض سجل التدقيق (Append-Only Audit Log)
- **الغرض:** تمكين الجهات المخولة من مراجعة جميع العمليات الإدارية والعلمية والأمنية.
- **العملية المقترحة:** `GET /api/v1/audit-logs`.
- **معاملات الطلب:** `actorUserId`, `actingRole`, `action`, `outcome` (`ALLOWED`/`DENIED`), `entityType`, `entityId`, `dateFrom`, `dateTo`, `cursor`, `limit`.
- **الاستجابة المتوقعة:** `{ items: AuditLogEntry[], nextCursor }` (دون أي عمليات `PUT`/`PATCH`/`DELETE`).
- **الصلاحيات المطلوبة:** `audit.view`.
- **Pagination:** يُفضَّل `Cursor Pagination` لحجم السجلات المتزايد.
- **الأخطاء المحتملة:** `403`, `400 INVALID_RANGE`.
- **متطلبات Audit Log:** تسجيل أي تصدير أو بحث أمني موسّع في سجل التدقيق نفسه.
- **الحالة:** `NOT IMPLEMENTED` | `PROPOSED` | `REQUIRES BACKEND IMPLEMENTATION`.

#### `API-027` — طلب ومتابعة مهام التصدير غير المتزامنة (Async Exports)
- **الغرض:** تصدير البيانات بصيغ (`CSV` / `GeoJSON` / `PDF` مقترحة) عبر مهام خادم غير متزامنة وروابط تحميل موقّعة ومؤقتة مع تقنيع `PII` عند الحاجة.
- **العمليات المقترحة:** `POST /api/v1/exports`، `GET /api/v1/exports`، `GET /api/v1/exports/{exportId}`.
- **معاملات الطلب:** `resourceType`, `filters`, `format`, `includePii` (مقيدة بالدور)، `reason`.
- **الاستجابة المتوقعة:** `{ exportId, status: QUEUED|PROCESSING|READY|FAILED|EXPIRED, downloadSignedUrl?, expiresAt?, rowCount? }`.
- **الصلاحيات المطلوبة:** صلاحية التصدير الخاصة بكل مورد (`*.export`).
- **Pagination:** مطلوب لقائمة المهام.
- **الأخطاء المحتملة:** `403 PII_EXPORT_DENIED`, `422 EXPORT_LIMIT_EXCEEDED`.
- **متطلبات Audit Log:** `EXPORT_REQUESTED`, `EXPORT_DOWNLOADED` (مع الفلاتر وحجم الصفوف وما إذا شمل `PII`).
- **الحالة:** `NOT IMPLEMENTED` | `PROPOSED` | `REQUIRES DESIGN REVIEW` | `REQUIRES BACKEND IMPLEMENTATION`.

---

## 4. ملخص إجمالي للاعتماديات
- **إجمالي مجموعات العقود المقترحة:** `27` مجموعة وظيفية (`API-001` إلى `API-027`).
- **المنفّذ فعلياً:** `0` (`NOT IMPLEMENTED`).
- **ما يتطلب تنسيقاً عاجلاً مع وكيل Android عبر صاحب المشروع:** `API-008` (مخطط الزيارة والأعراض والمناطق المصابة)، `API-010/011` (حد 6 صور، البصمة `SHA-256`، `EXIF`)، `API-016` (آلية رد المندوب على `InfoRequest`)، و`API-025` (أحداث فشل المزامنة).
- **ما يتطلب تنسيقاً عاجلاً مع وكيل Backend:** المصادقة والجلسات، RBAC + النطاق الجغرافي، PostgreSQL/PostGIS، Object Storage، سجل التدقيق غير القابل للتعديل، وتوقيع الروابط المؤقتة.
