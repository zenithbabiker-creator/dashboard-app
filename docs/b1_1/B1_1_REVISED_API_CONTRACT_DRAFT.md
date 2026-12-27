# المرحلة B1.1 — مسودة عقد API المنقَّح (Revised API Contract Draft)
## مشروع App-Agri-tech — فصل السلوك القائم عن المقترحات والقرارات غير المحسومة

| البند | القيمة |
| :--- | :--- |
| **حالة الوثيقة** | **مسودة تصميمية منقَّحة (`PROPOSED` / `UNRESOLVED` / `REQUIRES OWNER APPROVAL`) — غير منفَّذة وغير معتمدة** |
| **النطاق** | تعكس اقتراحات معالجة فجوات `BGAP-01..BGAP-12` المكتشفة في `B1` دون تعديل ملفات `docs/b1/` الأصلية أو `docs/*.md` (`D0.2`) |
| **تحذير مرجعي** | **لا توجد أي موافقة مدّعاة** من صاحب المشروع أو وكيل Android أو وكيل Dashboard. لم يُرفق ملف `docs/reference/ANDROID_API_AUDIT.md` |
| **مفتاح التصنيف** | `VERIFIED FROM ANDROID SOURCE` (صفر عناصر حالياً) · `VERIFIED` (قاعدة نطاقية مؤكدة في `D0.2`) · `PROPOSED` · `UNRESOLVED` · `REQUIRES OWNER APPROVAL` |

---

## الفصل الأول — السلوك الفعلي المتحقَّق منه من مصدر Android (`VERIFIED FROM ANDROID SOURCE`)

> **لا يوجد — `0` عناصر متحقَّق منها (`NONE`).**
>
> نظراً لعدم وجود `docs/reference/ANDROID_API_AUDIT.md` داخل مساحة العمل وعدم إرفاقه في المحادثة (`GAP-AND-01`)، **لا يُسمح** بإدراج أي مسار أو حقل أو نوع بيانات أو آلية مصادقة أو ترقيم صور أو رمز خطأ بوصفه سلوكاً حالياً مؤكداً لتطبيق Android. راجع `docs/b1_1/B1_1_ANDROID_RECONCILIATION.md`.

---

## الفصل الثاني — الاتفاقيات الموحدة المنقَّحة للمسودة (معالجة `BGAP-05`, `BGAP-06`, `BGAP-07`, `BGAP-10`)

### 2.1 القواعد الأساسية وهيكل الاستجابة والخطأ الموحد

| البند | المواصفة المنقَّحة المقترحة | يعالج الفجوة | التصنيف |
| :--- | :--- | :---: | :---: |
| **البادئة والإصدار** | `/api/v1/...` للوحة الإدارة؛ و`/api/v1/field/...` معزول مقترح لـ Android | `BD-006`, `BGAP-01` | `PROPOSED` / `REQUIRES OWNER APPROVAL` |
| **تسمية حقول JSON** | `camelCase` في الأمثلة التوضيحية فقط؛ الخيار النهائي (`camelCase` vs `snake_case`) مفتوح | `BGAP-06` | `REQUIRES OWNER APPROVAL` (`UDD-018`) |
| **التوقيت والإحداثيات** | `ISO 8601 UTC` فقط، و`GeoJSON` `[lng, lat]` بنظام `EPSG:4326` | — | `VERIFIED` (مبدأ `D0.2`) |
| **التحكم بالتعارض** | `expectedVersion` (أو `If-Match / ETag`) على عمليات التعديل المتنافِسة ← `409 VERSION_CONFLICT` | `BGAP-02/03` | `PROPOSED` |
| **بنية الخطأ الموحدة** | `{ code, message, retryable, retryAfterSeconds?, fieldErrors?, correlationId }` + ترويسة HTTP `Retry-After` عندما `retryable = true` | `BGAP-07` | `PROPOSED` / `REQUIRES OWNER APPROVAL` (`UDD-018`) |
| **الفرز (Sorting)** | قائمة سماح (`Allowlist`) صريحة لكل مورد؛ أي حقل خارج القائمة ← `400 INVALID_SORT_FIELD` | `BGAP-06` | `PROPOSED` |
| **الخصوصية في السجلات** | توحيد تخزين الشبكة بصيغة `ipPrefix` (أو وفق قرار خصوصية صريح) في `auth_sessions` و`audit_log_entries` وعدم تسجيل `stack trace` أو رموز سرية | `BGAP-10` | `PROPOSED` / `REQUIRES OWNER APPROVAL` |

### 2.2 مغلفات الترقيم المقترحة (`Pagination Envelopes` — تعالج `BGAP-06`)

*(الاختيار النهائي بين `page/pageSize` و`cursor/limit` وهجينهما معلق في `UDD-018`)*:

- **نمط الصفحات (`page/pageSize` للجداول التشغيلية القابلة للفرز):**
  - المدخلات: `page` (افتراضي `1`، ≥ `1`)، `pageSize` (افتراضي `20`، أقصى `100`).
  - المخرجات: `{ items: [...], pageInfo: { page, pageSize, totalItems, totalPages, hasNextPage, hasPrevPage }, sortApplied }`
- **نمط المؤشر (`cursor/limit` لسجل التدقيق والصور والمزامنة الكبيرة):**
  - المدخلات: `cursor?` (معتم/opaque وموقّع أو مبني على `(createdAt, id)`)، `limit` (افتراضي `25`، أقصى `100`).
  - المخرجات: `{ items: [...], pageInfo: { nextCursor, limit, hasMore } }`
- **ملاحظة Android:** استراتيجية السحب التزايدي (`updatedSince` / `cursor` / `etag`) في `AND-API-05` تظل **`UNRESOLVED`** بانتظار `ANDROID_API_AUDIT.md`.

### 2.3 معيار الفصل بين `400` و`422` وجدول رموز الأخطاء الكامل (يعالج `BGAP-07`)

- **القاعدة الفاصلة المقترحة:**
  - `400 Bad Request`: خطأ نحوي أو بنية طلب/فلتر/ترقيم/فرز غير صالحة قبل منطق المجال.
  - `422 Unprocessable Entity`: طلب صحيح نحوياً لكنه ينتهك قاعدة مجال زراعية أو علمية أو هندسية أو حد تعاقدي.
  - `409 Conflict`: تعارض حالة أو إصدار أو تكرار مفتاح عدم التكرار بحمولة مختلفة أو تلف/فقدان ملف عند محاولة استخدامه.

| HTTP | الرمز الموحد (`code`) | المعنى | `retryable` | المصدر / الفجوة | التصنيف |
| :---: | :--- | :--- | :---: | :--- | :---: |
| `400` | `INVALID_REQUEST_SYNTAX` | جسم JSON تالف أو معامل مفقود نحوياً | `false` | `BGAP-07` | `PROPOSED` |
| `400` | `INVALID_FILTER` | معامل تصفية غير معرف أو قيمة خارج النطاق | `false` | `BGAP-07` | `PROPOSED` |
| `400` | `INVALID_SORT_FIELD` | حقل فرز خارج قائمة السماح (`Allowlist`) | `false` | `BGAP-06` | `PROPOSED` |
| `400` | `INVALID_BBOX` | إحداثيات `bbox` خارج نطاق `EPSG:4326` أو معكوسة | `false` | `BGAP-07` | `PROPOSED` |
| `401` | `UNAUTHENTICATED` | جلسة غائبة أو منتهية الصلاحية | `false` *(أو تجديد جلسة)* | `B1` | `PROPOSED` |
| `403` | `ROLE_NOT_ALLOWED_ON_DASHBOARD` | محاولة `FIELD_AGENT` دخول مسارات `/api/v1/*` | `false` | `D0.2 SEC-003` | `VERIFIED` (القاعدة) |
| `403` | `EXPERT_ROLE_REQUIRED_FOR_CONFIRMATION` | محاولة غير `AGRI_EXPERT` تنفيذ قرار علمي أو تأكيد تشخيص | `false` | `D0.2 WF-07/SEC-004` | `VERIFIED` (القاعدة) |
| `403` | `EXPERT_CREDENTIAL_EXPIRED` | انتهاء أو تعليق أو سحب اعتماد `AGRI_EXPERT` | `false` | `UDD-003`, `BGAP-11` | `PROPOSED` |
| `403` | `OUT_OF_SCOPE` | تجاوز نطاق الولاية/المشروع (`IDOR/BOLA`) — يُسجَّل في التدقيق | `false` | `BGAP-09/10` | `PROPOSED` |
| `403` | `SCIENTIFIC_FIELD_LOCKED` | محاولة تعديل حقول التشخيص عبر التصحيح الإداري (`API-009`) | `false` | `D0.2`, `BGAP-04` | `VERIFIED` (القاعدة) |
| `403` | `PII_EXPORT_DENIED` | طلب تصدير `PII` غير مسموح للدور | `false` | `UDD-006/007` | `REQUIRES OWNER APPROVAL` |
| `409` | `VERSION_CONFLICT` | عدم تطابق `expectedVersion` / `If-Match` | `true` *(بعد إعادة الجلب)* | `B1`, `BGAP-03` | `PROPOSED` |
| `409` | `IDEMPOTENCY_KEY_PAYLOAD_MISMATCH` | إعادة استخدام `Idempotency-Key` مع جسم طلب مختلف (`request_hash`) | `false` | `BGAP-05` | `PROPOSED` |
| `409` | `FILE_MISSING_OR_CORRUPTED` | طلب رابط عرض أو معالجة لصورة في حالة `MISSING`/`CORRUPTED`/`HASH_MISMATCH` | `false` | `D0.2 API-011`, `BGAP-07` | `PROPOSED` |
| `413` | `AREA_TOO_LARGE` | مساحة `bbox` في البحث المكاني تتجاوز الحد الأقصى | `false` | `D0.2 API-021`, `BGAP-07` | `PROPOSED` |
| `422` | `SCIENTIFIC_SEPARATION_VIOLATION` | محاولة ربط علاج أو AI بتأكيد تلقائي أو إسناد صلاحية علمية لغير خبير | `false` | `D0.2 INV-02/03/07` | `VERIFIED` (القاعدة) |
| `422` | `INVALID_GEOMETRY` | مضلع غير مغلق أو متقاطع ذاتياً أو خارج النطاق المعتمد | `false` | `B1` | `PROPOSED` |
| `422` | `SELF_MERGE_INVALID` | محاولة دمج مزرعة في نفسها أو دمج سجل بحالة `MERGED_INTO_OTHER` | `false` | `BGAP-07/12` | `PROPOSED` |
| `422` | `IMAGE_CONTRACT_LIMIT_EXCEEDED` | تجاوز حد 6 صور *(إذا اعتُمد البديل أ في `UDD-008`)* | `false` | `UDD-008` | `REQUIRES OWNER APPROVAL` |
| `422` | `EXPORT_LIMIT_EXCEEDED` | حجم/صفوف التصدير يتجاوز الحد المسموح للمهمة | `false` | `D0.2 API-027`, `BGAP-07` | `PROPOSED` |
| `429` | `RATE_LIMITED` | تجاوز حد الطلبات؛ يتطلب `Retry-After` | `true` | `BGAP-07` | `PROPOSED` |
| `503` | `TEMPORARILY_UNAVAILABLE` | عطل مؤقت في التخزين أو قاعدة البيانات؛ يتطلب `Retry-After` | `true` | `BGAP-07` | `PROPOSED` |

*(ملاحظة: حالة `IDEMPOTENCY_KEY_PAYLOAD_MISMATCH` مقترحة `409 Conflict` مبدئياً مع قبول `422` كبديل إذا اعتُمد في `OpenAPI v3.1` ضمن `UDD-018`).*

### 2.4 مصفوفة إلزامية `Idempotency-Key` (تعالج `BGAP-05`)

| نطاق العمليات | `Idempotency-Key` | سياسة التخزين المقترحة (`TTL`) | عند تطابق المفتاح والحمولة | عند اختلاف الحمولة | التصنيف |
| :--- | :---: | :--- | :--- | :--- | :---: |
| **`API-004`** (`POST boundaries`), **`API-005`** (`POST farms`, `archive`), **`API-006`** (`resolve`, `merge`), **`API-009`** (`POST revisions`), **`API-014`** (`POST expert-reviews`), **`API-016`** (`POST info-requests`, `close`), **`API-017`** (`POST treatments`), **`API-018`** (`POST follow-ups`, `outcomes`), **`API-027`** (`POST exports`) | **مطلوبة** (`PROPOSED`) | `24h` لعمليات لوحة الإدارة (مفتاح مقيد بـ `(actorUserId, endpoint, key)`) | إرجاع نفس الاستجابة المخزَّنة دون إعادة التنفيذ | `409 IDEMPOTENCY_KEY_PAYLOAD_MISMATCH` | `PROPOSED` |
| **`AND-API-02`** (`farms/sync`), **`AND-API-03`** (`visits/sync`), **`AND-API-04`** (`presign`, `confirm`), **`AND-API-05`** (`responses`), **`AND-API-06`** (`sync-failures`) | **مطلوبة بشدة للمزامنة المتقطعة** | `7d`–`30d` مقترحاً لضعف الشبكة الميدانية (رهن قياس Android) | نفس الاستجابة + نفس `serverId` | `409 IDEMPOTENCY_KEY_PAYLOAD_MISMATCH` | `UNRESOLVED` (`UDD-009`) |
| عمليات `GET` / `HEAD` / `PATCH` الخاضعة لـ `expectedVersion` | غير مطلوبة | — | — | `409 VERSION_CONFLICT` عند تعارض الإصدار | `PROPOSED` |

---

## الفصل الثالث — متطلبات لوحة الإدارة المنقَّحة (`API-001` إلى `API-027` — `PROPOSED` / `UNRESOLVED`)

*(جميع المسارات التالية **غير منفَّذة** ولا تمثل موافقة من أي طرف. يُعرض هنا فقط ما أُضيف أو وُضّح لمعالجة `BGAP-01..BGAP-12` مع الحفاظ على توافق `D0.2` و`B1`.)*

| المعرّف | العمليات المقترحة | أبرز التنقيحات في `B1.1` (دون حسم قرارات المالك) | الفجوة المعالَجة | التصنيف |
| :--- | :--- | :--- | :---: | :---: |
| **`API-001`** | `POST /auth/login`, `logout`, `refresh`, `GET /auth/me` *(اختياري: `POST /auth/active-role`)* | إضافة `client_type = DASHBOARD` على جلسات `auth_sessions`؛ تسجيل `AUTH_REFRESH_FAILED` و`TOKEN_REUSE_DETECTED`؛ فحص سحب/انتهاء `ExpertCredential` فورياً وإسقاط `actingRole` إن وُجد | `BGAP-01`, `BGAP-10`, `BGAP-11` | `REQUIRES OWNER APPROVAL` (`UDD-001/002`) |
| **`API-002`** | `GET /farms` | مغلف `pageInfo` الموحد؛ قائمة فرز مسموحة (`createdAt`, `updatedAt`, `stateCode`, `farmCode`)؛ دعم تصفية `projectCode` مقترح لدعم `PROJECT_SCOPED` | `BGAP-06`, `BGAP-09` | `PROPOSED` |
| **`API-003`** | `GET /farms/{farmId}` | تقنيع `PII` و`gps` حسب مصفوفة `UDD-006`؛ تسجيل `PII_VIEWED`؛ إرجاع `403 OUT_OF_SCOPE` وتدقيقه عند تجاوز النطاق | `BGAP-09`, `BGAP-10` | `PROPOSED` / `REQUIRES OWNER APPROVAL` (`UDD-006`) |
| **`API-004`** | `GET/POST /farms/{farmId}/boundaries` | معالجة المفتاح الأجنبي الدائري (`DEFERRABLE` أو إدخال على خطوتين) وحسم `is_current` تبعاً لـ `BD-005`؛ `Idempotency-Key` + `expectedVersion` + `ST_IsValid` + `reason` | `BGAP-02`, `BGAP-05` | `PROPOSED` |
| **`API-005`** | `POST /farms`, `PATCH /farms/{farmId}`, `POST /farms/{farmId}/archive` | `Idempotency-Key` لعمليتي `POST`؛ تضمين `projectCode` عند الإنشاء إذا أُقر `PROJECT_SCOPED`؛ لا حذف فيزيائي | `BGAP-05`, `BGAP-09` | `PROPOSED` |
| **`API-006`** | `GET /farms/duplicates`, `POST .../resolve`, `POST /farms/merge` | منع الدمج المتعدي المباشر لسجل بحالة `MERGED_INTO_OTHER` (`422 SELF_MERGE_INVALID`)؛ معاملة `ACID` لتحديث `farm_aliases` وإغلاق سلسلة التوجيه | `BGAP-05`, `BGAP-12` | `PROPOSED` / `REQUIRES OWNER APPROVAL` (`UDD-004`) |
| **`API-007`** | `GET /visits` | مغلف `pageInfo` + قائمة فرز مسموحة؛ تعريف معادلة اشتقاق `syncStatus` خادمياً (بما يشمل `HASH_MISMATCH` و`MISSING_IMAGE`) | `BGAP-06`, `BGAP-12` | `PROPOSED` |
| **`API-008`** | `GET /visits/{visitId}` *(لا `POST /visits` يدوياً حالياً رهن `UDD-019`)* | `gps?` قابل للغياب/التقنيع؛ فصل صور `WITHIN_LIMIT (1..6)` عن أي `EXCESS` وفق قرار `UDD-008` | — | `PROPOSED` / `UNRESOLVED` (`UDD-008/009`) |
| **`API-009`** | `GET/POST /visits/{visitId}/revisions` | **`Allowlist` مقترحة للحقول القابلة للتصحيح الإداري فقط** *(مفصلة في 3.1 أدناه)*؛ حظر حقول التشخيص (`403 SCIENTIFIC_FIELD_LOCKED`)؛ قاعدة نقل زيارة عبر الولايات مقترحة ومعلقة | `BGAP-04`, `BGAP-05`, `BGAP-09` | `PROPOSED` / `REQUIRES OWNER APPROVAL` |
| **`API-010`** | `GET /images` | فصل 5 حالات مستقلة في الاستجابة والمرشحات: `uploadStatus`, `integrityStatus`, `contractStatus`, `malwareScanStatus`, `thumbnailGenerationStatus` | `BGAP-06`, `BGAP-08` | `PROPOSED` |
| **`API-011`** | `GET /images/{imageId}`, `POST /images/{imageId}/view-url` | آلة حالات صريحة تمنع ارتداد `VERIFIED` إلى `UNVERIFIED` *(مفصلة في 3.2 أدناه)*؛ إرجاع `409 FILE_MISSING_OR_CORRUPTED` عند عدم الصلاحية؛ حدود رؤية `READ_ONLY_ANALYST` معلقة (`UDD-015`) | `BGAP-07`, `BGAP-08`, `BGAP-09` | `PROPOSED` / `REQUIRES OWNER APPROVAL` |
| **`API-012`** | `POST /images/{imageId}/integrity-flags` | `AuditLog` (`IMAGE_INTEGRITY_FLAGGED`) + قيد انتقال الحالة + `reason` إلزامي | `BGAP-08` | `PROPOSED` |
| **`API-013`** | `GET /expert-reviews/queue` | عدادات منفصلة وعدم خلط `NO_DATA` مع قلة المخاطر أو القبول | `BGAP-06` | `PROPOSED` |
| **`API-014`** | `POST /visits/{visitId}/expert-reviews` | **`AGRI_EXPERT` نشط الاعتماد فقط**؛ تحديد قاعدة `diagnosisCode` حسب القرار *(مفصلة في 3.3 أدناه)*؛ جداول ربط وسيطة للأدلة/المناطق بدل `UUID[]`؛ قفل `visits.version` لمنع تنافس `replacesReviewId` | `BGAP-03`, `BGAP-05`, `BGAP-11` | `VERIFIED` (سلطة الخبير) / `UNRESOLVED` (`UDD-010`) |
| **`API-015`** | `GET /visits/{visitId}/expert-reviews` | قراءة التاريخ الكامل (`Append-Only`) مع مؤشر `replacesReviewId` وسلسلة التعديلات | `BGAP-03` | `PROPOSED` |
| **`API-016`** | `GET /info-requests`, `POST /visits/{id}/info-requests`, `POST .../close` | فصل `*_scientific` (خبير) عن `*_image_quality` (رهن `UDD-005`)؛ إضافة `Idempotency-Key`؛ ربط `AgentResponse` معلق على Android | `BGAP-05`, `BGAP-09` | `REQUIRES OWNER APPROVAL` (`UDD-005`) / `UNRESOLVED` |
| **`API-017`** | `GET /treatments`, `GET /treatments/{id}`, `POST /treatments` | التحقق من أن `linkedReviewId` (إن وُجد) يتبع نفس `farmId`/`visitId`؛ يعيد `diagnosisIndependenceNotice: true`؛ `Idempotency-Key` | `BGAP-05`, `BGAP-12` | `VERIFIED` (الاستقلال) / `PROPOSED` |
| **`API-018`** | `GET /follow-ups`, `POST /treatments/{id}/follow-ups`, `POST .../outcomes`, `GET /farms/{id}/compare-visits` | قيد `CHECK`/خادمي يقصر تقييم النتيجة العلمي على `AGRI_EXPERT` فقط؛ `Idempotency-Key`؛ `SLA` رهن `UDD-012` | `BGAP-05`, `BGAP-12` | `PROPOSED` / `REQUIRES OWNER APPROVAL` |
| **`API-019`** | `GET/POST /users`, `GET/PATCH /users/{id}`, `suspend`, `revoke-sessions`, `PUT /expert-credential`, ومنفصل **`GET /field-agents`** | إضافة حقول `revokedBy`, `revokedAt`, `revocationReason` لاعتماد الخبير؛ قائمة حقول آمنة صريحة لـ `GET /field-agents` *(انظر 3.4 أدناه)*؛ تحديد سلوك `ADMIN` ذي `STATE_SCOPED` | `BGAP-09`, `BGAP-11` | `PROPOSED` / `REQUIRES OWNER APPROVAL` (`UDD-002/003`) |
| **`API-020`** | `GET /roles` *(ومشروط مستقبلاً: `PUT /roles/{code}/permissions`)* | تعطيل التعديل افتراضياً لحين حسم `UDD-002`؛ حظر إسناد صلاحية علمية لغير `AGRI_EXPERT` (`422 SCIENTIFIC_SEPARATION_VIOLATION`) | `BGAP-11` | `REQUIRES OWNER APPROVAL` (`UDD-002`) |
| **`API-021`** | `GET /gis/features`, `POST /gis/spatial-search` | إضافة `413 AREA_TOO_LARGE` و`400 INVALID_BBOX`؛ `EPSG:4326`؛ تقنيع/تقريب `GPS` رهن `UDD-006`؛ `Cluster` ومزوّد بلاطات رهن `UDD-013` | `BGAP-07` | `PROPOSED` / `REQUIRES OWNER APPROVAL` (`UDD-006/013`) |
| **`API-022`** | `GET /scientific/observations`, `datasets`, `risk-layers` | `NO_DATA` / `CLOUD_MASKED` / `STALE`؛ مؤجَّل ومرتبط بـ `UDD-021` | — | `UNRESOLVED` (`UDD-021`) |
| **`API-023`** | `GET /scientific/ai-predictions`, `POST .../feedback` | ثابت `isConfirmedDiagnosis: false`؛ تعليقات `AGRI_EXPERT` فقط؛ مؤجَّل (`UDD-021`) | — | `UNRESOLVED` (`UDD-021`) |
| **`API-024`** | `GET/PATCH /data-quality/issues` | 12 قيمة `issueType`؛ `resolutionNote` إلزامي؛ حدود رؤية `READ_ONLY_ANALYST` معلقة | `BGAP-09` | `PROPOSED` |
| **`API-025`** | `GET /sync-failures` *(+ `POST .../acknowledge` مقترح)* | تصفية `STATE_SCOPED` لـ `ADMIN` مقترحة؛ رموز أخطاء المزامنة معلقة على Android (`UDD-022`) | `BGAP-09` | `UNRESOLVED` (`UDD-022`) |
| **`API-026`** | `GET /audit-logs` | قراءة فقط (`Append-Only`)؛ مغلف `cursor/limit`؛ إضافة أحداث `AUTH_REFRESH_FAILED`, `TOKEN_REUSE_DETECTED`, `EXPERT_CREDENTIAL_EXPIRED_ATTEMPT`, `OUT_OF_SCOPE_ACCESS_DENIED` | `BGAP-06`, `BGAP-10` | `VERIFIED` (عدم التعديل) / `REQUIRES OWNER APPROVAL` (`UDD-017`) |
| **`API-027`** | `POST /exports`, `GET /exports`, `GET /exports/{id}`, *(مقترح: `GET /exports/{id}/download`)* | إضافة `422 EXPORT_LIMIT_EXCEEDED` و`Idempotency-Key`؛ **ملاحظة تدقيق `EXPORT_DOWNLOADED`:** لضمان إثبات التحميل فعلياً يُقترح تمرير التنزيل عبر نقطة بروكسي موقّتة `/exports/{id}/download` (أو استيعاب سجلات وصول `Object Storage`) بدل `Signed URL` مباشر غير مراقَب | `BGAP-05`, `BGAP-07`, `BGAP-10` | `REQUIRES OWNER APPROVAL` (`UDD-007`, `BD-003`) |

### 3.1 قائمة السماح المقترحة للتصحيح الإداري `API-009` (`PROPOSED` — تعالج `BGAP-04`)
- **الحقول المسموح تصحيحها إدارياً (`VisitRevision` مع `reason` إلزامي وبقاء القيمة الأصلية في التاريخ):**
  - `linkedFarmId` *(مع شرط تحقق النطاق: نقل الزيارة إلى مزرعة في ولاية مختلفة يُقترح حصره بـ `SUPER_ADMIN` أو طلب موافقة مزدوجة — **`REQUIRES OWNER APPROVAL`**)*.
  - `adminNotes` / `administrativeTags`.
  - `reportedPlotLabel` أو تسمية القطعة النصية الإدارية.
  - `cropVarietyText` *(إذا صُنّف كخطأ إدخال كتابي؛ وبإشعار آلي لـ `AGRI_EXPERT` إذا كانت الزيارة قيد المراجعة أو مؤكَّدة)*.
  - `scheduledFollowUpLinkRef` (ربط إداري بمتابعة غير علمية).
- **الحقول المقفولة نهائياً عن `API-009` (تُرجع `403 SCIENTIFIC_FIELD_LOCKED` وتُسجَّل في التدقيق):**
  - `reviewStatus`, `diagnosisCode`, `decision`, `scientificRationale`, `confidenceLevel`, `replacesReviewId`, `expertOutcomeEvaluation`, وأي بيانات خام أصلية من الحساسات/الميدان (`rawGps`, `capturedAt`, `sha256`, `originalFieldPayload`).

### 3.2 آلة حالات الصورة المقترحة وفصل الحالات (`API-010/011` — تعالج `BGAP-08`)
- **حالات منفصلة ومستقلة (لا تُدمج في حقل واحد):**
  1. `uploadStatus`: `PENDING` → `UPLOADED` | `FAILED` | `MISSING` *(مع سياسة مقترحة لحذف الكائنات اليتيمة بعد `24h` إن لم يكتمل `confirm`، دون حذف سجل التتبع التاريخي)*.
  2. `integrityStatus`: `UNVERIFIED` → `VERIFIED` | `HASH_MISMATCH` | `CORRUPTED` *(ممنوع ارتداد `VERIFIED` إلى `UNVERIFIED`؛ أي اشتباه لاحق يسجَّل عبر `integrity-flags` وينتقل إلى `CORRUPTED` بقرار موثَّق)*.
  3. `malwareScanStatus`: `PENDING` | `CLEAN` | `INFECTED` | `SCAN_FAILED` | `SKIPPED_UNSUPPORTED` *(مرتبط بـ `BD-004`)*.
  4. `thumbnailGenerationStatus`: `PENDING` | `READY` | `FAILED` | `NOT_APPLICABLE`.
  5. `contractStatus`: `WITHIN_LIMIT` (`slotIndex` `1..6` أو `0..5` رهن Android) | `EXCESS_CONTRACT_VIOLATION` *(رهن قرار `UDD-008`)*.
- **قابلية الغياب:** عند `uploadStatus ∈ {MISSING, FAILED}` تكون `uploadedAt`, `mimeType`, `sizeBytes`, `sha256` قابلة للغياب (`null`).

### 3.3 قواعد قرار الخبير المقترحة في `API-014` (تعالج `BGAP-03` — رهن `UDD-010`)

| `decision` | قاعدة `diagnosisCode` المقترحة | قاعدة `scientificRationale` | التصنيف |
| :--- | :--- | :--- | :---: |
| `CONFIRMED` | **إلزامي** ومن الكتالوج المعتمد | **إلزامي** + دليل واحد على الأقل أو تبرير استثنائي | `VERIFIED` (الإلزام) / `UNRESOLVED` (الكتالوج `UDD-010`) |
| `SUSPECTED` | `PROPOSED`: اختياري أو إلزامي ضمن قائمة الاشتباه *(يحسم ضمن `UDD-010`)* | **إلزامي** | `UNRESOLVED` (`UDD-010`) |
| `INSUFFICIENT_DATA` | **يجب أن يكون `null`** (`PROPOSED` — لمنع تخزين تشخيص غير مسنود) | **إلزامي** (يوضح البيانات/الصور الناقصة) | `PROPOSED` |
| *مراجعة تصحيحية* (`replacesReviewId`) | يتطلب قفل تفاؤلي على `visits.version` لمنع فرعين متنافسين + `reason` | **إلزامي** + `Append-Only` | `PROPOSED` |

### 3.4 قائمة الحقول الآمنة المقترحة لـ `GET /api/v1/field-agents` (`API-019` — تعالج `BGAP-09`, `BGAP-11`)
- **المسموح افتراضياً لـ `ADMIN` (مقيّداً بـ `stateScope` إذا كان `STATE_SCOPED`) و`SUPER_ADMIN`:**
  - `id`, `displayName`, `agentCode?`, `stateScope`, `accountStatus`, `lastSyncAt?`, `openSyncFailureCount` *(لا يشمل `email` أو `phone` أو بيانات مصادقة إلا بقرار خصوصية صريح من المالك ضمن `UDD-006`)*.
- **ملاحظة `ABAC` / `PROJECT_SCOPED` (`BGAP-09`):** لتفعيل `users.scope_type = PROJECT_SCOPED` يلزم إضافة عمود `project_code` (أو جدول ربط `farm_projects`) في تصميم قاعدة البيانات قبل تنفيذ `B2`.

---

## الفصل الرابع — السلوك المستقبلي المقترح لتطبيق Android (`AND-API-01` إلى `AND-API-06` — **`UNRESOLVED` بالكامل**)

> **تحذير:** جميع المسارات الستة أدناه مقترحات تصميمية **غير متحقَّق منها** مقابل مصدر Android (`0` عناصر `VERIFIED FROM ANDROID SOURCE`). تهدف فقط لإبقاء التصميم متماسكاً حتى يُسلَّم تقرير `ANDROID_API_AUDIT.md`.

| المعرّف | العملية المقترحة | الحد الأدنى المطلوب توثيقه من تدقيق Android | التصنيف |
| :--- | :--- | :--- | :---: |
| **`AND-API-01`** | `POST /api/v1/field/auth/login` *(+ `refresh`/`logout` أو `OIDC`)* | آلية الدخول والتخزين الحالية، تدوير التوكن، معرف الجهاز (`deviceId`)، آلية إلغاء الجهاز المفقود | `UNRESOLVED` (`UDD-001`, `UDD-009`, `BGAP-01`) |
| **`AND-API-02`** | `POST /api/v1/field/farms/sync` | `clientFarmId`, شكل المضلع/الحدود، `gpsAccuracyMeters`, `Idempotency-Key`, سلوك التعديل دون اتصال (`Offline`) | `UNRESOLVED` (`UDD-009`, `BGAP-05`) |
| **`AND-API-03`** | `POST /api/v1/field/visits/sync` | `clientVisitId`, الأعراض ومراحل النمو الفعلية، المناطق المصابة، دقة GPS وتوقيت الجهاز، سلوك إعادة الإرسال | `UNRESOLVED` (`UDD-009`, `UDD-010`, `BGAP-05`) |
| **`AND-API-04`** | `POST /api/v1/field/visits/{id}/images/presign` و`.../confirm` | ترقيم الخانة (`0..5` vs `1..6`)، حساب `SHA-256` على الجهاز، حفظ/تجريد `EXIF`، استئناف الرفع المنقطع، سياسة صور `7+` | `UNRESOLVED` (`UDD-008`, `UDD-009`, `BGAP-08`) |
| **`AND-API-05`** | `GET /api/v1/field/info-requests`, `POST .../{id}/responses` | هل الميزة موجودة في Android؟ ما استراتيجية السحب التزايدي (`updatedSince` / `cursor`) والترقيم؟ | `UNRESOLVED` (`UDD-005`, `UDD-009`, `BGAP-06`) |
| **`AND-API-06`** | `POST /api/v1/field/sync-failures` | رموز الأخطاء الميدانية، عدد المحاولات، حقول الجهاز المسموحة للخصوصية، جدولة التراجع (`backoff` / `Retry-After`) | `UNRESOLVED` (`UDD-022`, `BGAP-07`) |

---

## الفصل الخامس — القرارات غير المحسومة التي تمنع تجميد العقد (`Open Decisions` — لم يُحسم أي منها)

| الفئة | المعرّفات | الأثر المباشر على هذا العقد |
| :--- | :--- | :--- |
| **قرارات `UDD` المانعة (المطلوب حسمها من المالك)** | `UDD-001`, `UDD-002`, `UDD-003`, `UDD-005`, `UDD-006`, `UDD-008`, `UDD-009`, `UDD-010`, `UDD-013`, `UDD-018`, `UDD-022` | تجميد `API-001`, `API-010/011`, `API-014`, `API-016`, `API-019/020`, `API-021`, `API-025`, `AND-API-01..06`, تسمية JSON، الترقيم، ومخطط `OpenAPI v3.1` |
| **قرارات `BD` المعمارية** | `BD-001`, `BD-002`, `BD-003`, `BD-006` *(إضافةً إلى `BD-004`, `BD-005`)* | اختيار المكدس التقني، `Modular Monolith`، مزود `Object Storage` وطريقة تدقيق `EXPORT_DOWNLOADED`، وفصل مسارات `/api/v1/field/*` |
| **الدليل الخارجي المفقود** | **`GAP-AND-01` — `docs/reference/ANDROID_API_AUDIT.md`** | شرط إلزامي لتحويل `AND-API-01..06` من `UNRESOLVED` إلى مواصفات متوافقة مع التطبيق الفعلي |

> **التأكيد النهائي:** لا يجوز البدء بتوليد ملفات `OpenAPI v3.1` نهائية أو `migrations` أو كتابة `endpoints` (`Phase B2`) قبل إرفاق `ANDROID_API_AUDIT.md` وحسم قرارات المالك المذكورة أعلاه في `docs/b1_1/B1_1_OWNER_DECISIONS_MATRIX.md`.
