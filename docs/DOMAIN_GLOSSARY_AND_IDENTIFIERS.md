# المعجم الموحّد للأسماء والرموز والصلاحيات وحالات السجلات وأحداث التدقيق
## مشروع App-Agri-tech — لوحة الإدارة (Admin Dashboard)

| البند | القيمة |
| :--- | :--- |
| **الغرض** | مرجع التسمية الوحيد الموحّد (Single Canonical Glossary) لجميع وثائق لوحة الإدارة — أُنشئ لإصلاح `CON-03` و`CON-06` |
| **الحالة** | `PROPOSED` — `REQUIRES DESIGN REVIEW` (مقترح تصميمي لم يُعتمد بعد من وكيل Backend أو Android) |
| **القاعدة الإلزامية** | يجب استخدام هذه المعرّفات حرفياً عبر جميع ملفات `docs/` وعدم اختراع مرادفات أخرى |

> **تنبيه:** توحيد الأسماء داخل مستودع لوحة الإدارة لا يعني أن Backend أو Android يعتمدان هذه الرموز حالياً؛ يتعين مواءمتها يدوياً عند اعتماد عقد `OpenAPI` ومخطط Android (`UDD-009`, `UDD-018`).

---

## 1. الأدوار (Canonical Roles)

| الرمز الموحّد | الاسم العربي | الوصول للوحة الإدارة | طبيعة السلطة |
| :--- | :--- | :---: | :--- |
| `SUPER_ADMIN` | المدير العام | مسموح | إدارية/أمنية/حوكمة فقط (**غير علمية**) |
| `ADMIN` | المدير الإداري | مسموح | إدارية/تشغيلية فقط (**غير علمية**) |
| `AGRI_EXPERT` | الخبير الزراعي | مسموح (مؤقت/مشارك لحين بناء تطبيق الخبير) | علمية/تشخيصية حصرية (تتطلب `ExpertCredential = ACTIVE`) |
| `READ_ONLY_ANALYST` | محلل القراءة فقط | مسموح (نطاق محدد) | قراءة وتحليل فقط |
| `FIELD_AGENT` | المندوب الزراعي | **ممنوع (`DENY`)** | ميدانية على تطبيق Android فقط |

---

## 2. رموز الصلاحيات (Canonical Permission Keys — lowercase dot-notation)

- **المزارع والحدود:** `farm.view`, `farm.boundary_history.view`, `farm.create`, `farm.update`, `farm.boundary.update`, `farm.archive`, `farm.hard_delete`, `farm.duplicate.resolve`, `farm.merge`, `farm.export`.
- **الزيارات:** `visit.view`, `visit.geo.view`, `visit.history.view`, `visit.correct_admin`, `visit.create_manual`, `visit.hard_delete`, `visit.export`.
- **الصور والأدلة:** `image.view_original`, `image.metadata.view`, `image.flag_integrity`, `image.export`, `image.hard_delete`.
- **مراجعة الخبراء والتشخيص (نطاق علمي حساس):** `review.view`, `review.history.view`, `review.request_second_opinion`, `info_request.view`, `info_request.create_scientific`, `info_request.create_image_quality`, `info_request.close_scientific`, `info_request.close_image_quality`, `diagnosis.mark_suspected`, `diagnosis.mark_insufficient`, `diagnosis.confirm`, `diagnosis.revise_confirmed`, `diagnosis.export`.
  - *أُلغيت المسميات غير الموحدة السابقة:* `FARM_VIEW` ← `farm.view`، `FARM_EXPORT` ← `farm.export`، `diagnosis.override_confirmed` ← `diagnosis.revise_confirmed`.
- **العلاج والمتابعة:** `treatment.view`, `treatment.recommend`, `treatment.record_execution`, `treatment.evaluate_outcome_expert`, `treatment.export`, `followup.schedule`.
- **البيانات العلمية والذكاء الاصطناعي:** `scientific.view`, `scientific.config`, `ai_prediction.view`, `ai_prediction.feedback`.
- **جودة البيانات والمزامنة:** `dq.view`, `dq.manage`, `dq.export`, `sync.view`.
- **المستخدمون والمندوبون والحوكمة:** `user.view`, `field_agent.view_summary`, `user.create`, `user.update`, `user.suspend`, `role.assign`, `expert_credential.manage`, `role_matrix.view`, `role_matrix.manage` (قيد حسم `UDD-002`), `audit.view`, `audit.export`, `audit.modify_delete` (محظور للجميع).

---

## 3. حالات السجلات الموحّدة (Canonical Status Enums)

### 3.1 حالة رفع الصورة (`EvidenceImage.uploadStatus`) — مستقلة تماماً عن سلامة الملف
| القيمة | المعنى |
| :--- | :--- |
| `UPLOADED` | اكتمل وصول الملف إلى الخادم وتخزينه في `Object Storage` |
| `PENDING` | متوقع من الزيارة ولم يكتمل رفعه بعد |
| `FAILED` | فشل الرفع (شبكة/خادم/تجاوز مهلة) |
| `MISSING` | ملف مفقود غير متاح في التخزين رغم وجود سجل مرجعي |

> **قاعدة الفصل (`CON-03`):** القيمة `CORRUPTED` **ليست** جزءاً من `uploadStatus`؛ بل تنتمي حصرياً إلى `integrityStatus`.

### 3.2 حالة سلامة الصورة (`EvidenceImage.integrityStatus`)
| القيمة | المعنى |
| :--- | :--- |
| `VERIFIED` | تم التحقق من `MIME` والحجم وبصمة `SHA-256` والمسح الأمني |
| `HASH_MISMATCH` | البصمة المحسوبة لا تطابق البصمة المتوقعة |
| `CORRUPTED` | الملف تالف أو غير قابل للقراءة/فك الترميز |
| `SCAN_FAILED` | فشل الفحص الأمني للبرمجيات الخبيثة |
| `UNVERIFIED` | لم يكتمل الفحص بعد (أو لا ينطبق عند `MISSING`/`FAILED`) |

### 3.3 حالة قبول الصورة تعاقدياً (`EvidenceImage.contractStatus` / الفصل مقابل الحد الأقصى 6 صور)
| القيمة | المعنى |
| :--- | :--- |
| `WITHIN_LIMIT` | ضمن الخانات المسموحة `1..6` |
| `EXCESS_CONTRACT_VIOLATION` | صورة رقم `7+` تتجاوز حد العقد المعلن لتطبيق Android (المعالجة النهائية رهن `UDD-008`) |

### 3.4 حالة المراجعة العلمية للزيارة (`Visit.reviewStatus`)
`UNREVIEWED` | `SUSPECTED` | `CONFIRMED` | `INSUFFICIENT_DATA` | `INFO_REQUESTED`

### 3.5 حالة مرشح تكرار المزارع (`FarmDuplicateCandidate.status`)
`OPEN` | `NOT_DUPLICATE` | `NEEDS_FIELD_VERIFICATION` | `MERGE_PROPOSED` | `MERGED`

### 3.6 حالة جدولة المتابعة العلاجية (`FollowUpSchedule.status`)
`SCHEDULED` | `COMPLETED` | `OVERDUE` | `CANCELLED`

### 3.7 حالة بيانات الطقس والاستشعار عن بُعد (`ScientificObservation.dataStatus`)
`AVAILABLE` | `NO_DATA` | `CLOUD_MASKED` | `STALE`

---

## 4. أنواع مشكلات جودة البيانات الموحّدة (`DataQualityIssue.issueType`)

| الرمز الموحّد | المرادفات التي تم استبدالها وإلغاؤها | الوصف |
| :--- | :--- | :--- |
| `MISSING_FIELD` | `MISSING_DATA` | نقص حقل أساسي مطلوب |
| `INVALID_COORDS` | — | إحداثيات خارج النطاق أو غير صالحة |
| `LOW_GPS_ACCURACY` | — | دقة `GPS` أضعف من العتبة المعتمدة (`UDD-012`) |
| `MISSING_BOUNDARY` | — | مزرعة بلا مضلع حدود |
| `INVALID_GEOMETRY` | — | مضلع متقاطع ذاتياً/غير مغلق/صفر المساحة |
| `DUPLICATE_CANDIDATE` | — | اشتباه تكرار أو تداخل مزارع |
| `MISSING_IMAGE` | `MISSING_EVIDENCE` | صورة مفقودة |
| `IMAGE_UPLOAD_FAILED` | `FAILED_UPLOAD` | فشل رفع صورة |
| `CORRUPTED_IMAGE` | — | صورة تالفة أو فشل تحقق البصمة/المسح |
| `CONTRACT_VIOLATION_GT6_IMAGES` | `CONTRACT_VIOLATION_GT6`, `DATA_CONTRACT_VIOLATION` | وصول أكثر من 6 صور لزيارة واحدة |
| `CLOCK_SKEW` | — | انحراف مشبوه بين وقت الجهاز ووقت الخادم |
| `SYNC_CONFLICT` | — | تعارض بين نسختين مرفوعتين |

---

## 5. أسماء أحداث سجل التدقيق الموحّدة (`AuditLogEntry.action`)

- **المصادقة والوصول:** `AUTH_LOGIN_SUCCESS`, `AUTH_LOGIN_FAILED`, `AUTH_LOGOUT`, `AUTH_ACCESS_DENIED_ROLE`.
- **المزارع والحدود:** `FARM_CREATED`, `FARM_UPDATED`, `FARM_ARCHIVED`, `FARM_BOUNDARY_VERSION_CREATED`, `FARM_DUPLICATE_DISMISSED`, `FARM_MERGE_PROPOSED`, `FARM_MERGED`.
- **الزيارات والصور:** `VISIT_REVISION_CREATED`, `IMAGE_ORIGINAL_URL_ISSUED` *(ألغيت `IMAGE_ACCESS_ORIGINAL`)*, `IMAGE_INTEGRITY_FLAGGED`.
- **المراجعة العلمية والتشخيص:** `EXPERT_REVIEW_SUBMITTED`, `DIAGNOSIS_CONFIRMED`, `DIAGNOSIS_REVISED`, `FORBIDDEN_DIAGNOSIS_ESCALATION_ATTEMPT`, `INFO_REQUEST_CREATED`, `INFO_REQUEST_CLOSED`.
- **العلاج والمتابعة:** `TREATMENT_RECORD_CREATED`, `FOLLOWUP_SCHEDULED`, `TREATMENT_OUTCOME_RECORDED`.
- **الذكاء الاصطناعي والجودة:** `AI_PREDICTION_FEEDBACK_SUBMITTED`, `DQ_ISSUE_STATUS_CHANGED`, `SYNC_FAILURE_ACKNOWLEDGED`.
- **الحوكمة والتصدير والخصوصية:** `USER_CREATED`, `USER_UPDATED`, `USER_ROLE_CHANGED`, `USER_SUSPENDED`, `USER_SESSIONS_REVOKED`, `EXPERT_CREDENTIAL_UPDATED`, `ROLE_MATRIX_UPDATED` (رهن `UDD-002`), `PII_VIEWED`, `EXPORT_REQUESTED`, `EXPORT_DOWNLOADED`.
