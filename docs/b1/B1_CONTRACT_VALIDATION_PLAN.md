# المرحلة B1 — خطة التحقق من العقد (Contract Validation Plan)
## مشروع App-Agri-tech — خطة اختبار وتحقق قبل وأثناء مرحلة التنفيذ

| البند | القيمة |
| :--- | :--- |
| **حالة جميع الاختبارات** | **`NOT EXECUTED` (خطة مستقبلية — لا يوجد كود أو خادم يعمل حالياً)** |
| **الهدف** | التحقق من توافق العقد المستقبلي (`OpenAPI v3.1`) بين Backend وDashboard وAndroid، وإنفاذ الثوابت الأمنية والعلمية والمكانية |
| **التصنيف العام** | **`PROPOSED`** |

---

## 1. طبقات التحقق المطلوبة

### 1.1 تحقق المخطط والعقد (`OpenAPI` Schema Validation)
| المعرّف | سيناريو التحقق | النتيجة المتوقعة | الاعتماد | الحالة |
| :--- | :--- | :--- | :--- | :---: |
| `VAL-01` | تطابق أسماء الحقول والـ Enums مع `DOMAIN_GLOSSARY_AND_IDENTIFIERS.md` | 0 رموز ملغاة (`FARM_VIEW`, `CONTRACT_VIOLATION_GT6`, `MISSING_EVIDENCE`, إلخ) | `UDD-018` | `NOT EXECUTED` |
| `VAL-02` | تحقق `JSON` لصورة بحالة `MISSING` أو `FAILED` بدون `uploadedAt` أو `mimeType` أو `sizeBytes` | نجاح التحقق دون فرض قيم وهمية | `CON-07` | `NOT EXECUTED` |
| `VAL-03` | تحقق `JSON` لزيارة بدون `gpsLocation` | نجاح التحقق مع توليد `DataQualityIssue (MISSING_FIELD)` وعدم اختراع `(0,0)` | `CON-07` | `NOT EXECUTED` |
| `VAL-04` | تطابق مخططات `AND-API-01..06` مع تقرير تدقيق Android الفعلي | مطابقة 100% أو قائمة تحويل (`adapter`) موثقة | **`GAP-AND-01` / `UDD-009`** | **`UNRESOLVED`** |

### 1.2 اختبارات الصلاحيات السلبية والفصل العلمي (Negative RBAC & Scientific Authority)
| المعرّف | السيناريو | النتيجة الإلزامية على الخادم | التصنيف |
| :--- | :--- | :--- | :---: |
| `VAL-05` | `FIELD_AGENT` يحاول استدعاء `POST /api/v1/auth/login` أو أي مسار Dashboard | **`403 ROLE_NOT_ALLOWED_ON_DASHBOARD`** + تسجيل `AUTH_ACCESS_DENIED_ROLE` | `VERIFIED` (قاعدة `SEC-003`) / `NOT EXECUTED` |
| `VAL-06` | `ADMIN` يحاول تأكيد تشخيص عبر `API-014` (`CONFIRMED`) | **`403 EXPERT_ROLE_REQUIRED_FOR_CONFIRMATION`** + تسجيل `FORBIDDEN_DIAGNOSIS_ESCALATION_ATTEMPT` | `VERIFIED` (قاعدة `WF-07`) / `NOT EXECUTED` |
| `VAL-07` | `SUPER_ADMIN` (بلا اعتماد `AGRI_EXPERT` نشط) يحاول تنفيذ `diagnosis.mark_suspected` أو `mark_insufficient` أو `confirm` أو `revise_confirmed` أو `treatment.recommend` | **`403`** + تسجيل محاولة مرفوضة في `AuditLogEntry` | `VERIFIED` (قاعدة `INV-02`) / `NOT EXECUTED` |
| `VAL-08` | `AGRI_EXPERT` باعتماد منتهٍ (`EXPIRED` أو `REVOKED`) يحاول إصدار تشخيص | **`403 EXPERT_CREDENTIAL_EXPIRED`** | `PROPOSED` / `NOT EXECUTED` |
| `VAL-09` | مستخدم `STATE_SCOPED` يحاول الوصول إلى `farmId` أو `visitId` أو `imageId` في ولاية أخرى (`IDOR`) | **`403 OUT_OF_SCOPE`** في العرض والبحث المكاني والتصدير | `VERIFIED` (قاعدة `SEC-005`) / `NOT EXECUTED` |
| `VAL-10` | `ADMIN` أو `SUPER_ADMIN` يحاول إرسال `info_request` بفئة `SCIENTIFIC` | **`403`** (حصري لـ `AGRI_EXPERT`) | `REQUIRES OWNER APPROVAL` (`UDD-005`) / `NOT EXECUTED` |
| `VAL-11` | `READ_ONLY_ANALYST` يحاول استدعاء أي عملية كتابة (`POST/PATCH/PUT/DELETE`) أو طلب `PII` محجوبة | **`403`** أو استجابة مقنّعة حسب `UDD-006` | `REQUIRES OWNER APPROVAL` (`UDD-006`) / `NOT EXECUTED` |
| `VAL-12` | أي محاولة لإسناد صلاحية علمية لغير `AGRI_EXPERT` عبر `API-020` (إذا فُعِّل التعديل) | **`422 SCIENTIFIC_SEPARATION_VIOLATION`** | `REQUIRES OWNER APPROVAL` (`UDD-002`) / `NOT EXECUTED` |

### 1.3 اختبارات استقلال التشخيص عن العلاج والذكاء الاصطناعي
| المعرّف | السيناريو | النتيجة الإلزامية | الحالة |
| :--- | :--- | :--- | :---: |
| `VAL-13` | إضافة سجل علاج (`TreatmentRecord`) لزيارة حالتها `SUSPECTED` أو `UNREVIEWED` | تبقى `visits.review_status` **دون تغيير تماماً** وتُرجع `diagnosisIndependenceNotice: true` | `NOT EXECUTED` |
| `VAL-14` | محاولة إرسال `isConfirmedDiagnosis: true` مع توقع نموذج AI أو إدخال مباشر في `model_predictions` | رفض قيد قاعدة البيانات/الخادم (`CHECK (is_confirmed_diagnosis = FALSE)`) | `NOT EXECUTED` |
| `VAL-15` | استعلام عن مزرعة بلا زيارات أو بصور غائمة (`CLOUD_MASKED`) | يُرجع `NO_DATA` / `CLOUD_MASKED` صراحةً — **لا** يظهر «سليم» أو «0 مخاطر» | `NOT EXECUTED` |

### 1.4 اختبارات حد الصور الست وسلامة التخزين (`Object Storage`)
| المعرّف | السيناريو | النتيجة الإلزامية | الحالة |
| :--- | :--- | :--- | :---: |
| `VAL-16` | رفع 6 صور صحيحة لزيارة واحدة (`slotIndex 1..6`) | `contractStatus = WITHIN_LIMIT`, `uploadStatus = UPLOADED`, والتحقق من `SHA-256` و`MIME` | `NOT EXECUTED` |
| `VAL-17` | وصول صورة رقم `7` لنفس الزيارة | سلوك مطابق تماماً للبديل المعتمد في `UDD-008` (أ: `422` / ب: حجر منفصل / ج: وسم `EXCESS_CONTRACT_VIOLATION` و`slotIndex = null`) + `CONTRACT_VIOLATION_GT6_IMAGES` | **`UNRESOLVED` (`UDD-008`)** |
| `VAL-18` | صورة مرفوعة ببصمة `SHA-256` غير مطابقة أو ملف تالف | `uploadStatus = UPLOADED` (بقيت منفصلة!) و`integrityStatus = HASH_MISMATCH` أو `CORRUPTED` + `CORRUPTED_IMAGE` | `NOT EXECUTED` |
| `VAL-19` | انتهاء صلاحية `Signed URL` أو الوصول المباشر إلى `Object Storage` بدون توقيع | رفض الوصول (`403`) وعدم تسريب محتوى `private bucket` | `NOT EXECUTED` |

### 1.5 اختبارات عدم القابلية للتعديل والتزامن والـ `GIS`
| المعرّف | السيناريو | النتيجة الإلزامية | الحالة |
| :--- | :--- | :--- | :---: |
| `VAL-20` | محاولة تنفيذ `UPDATE` أو `DELETE` على `audit_log_entries`, `expert_reviews`, `visit_revisions`, أو `farm_boundary_versions` | رفض مباشر على مستوى PostgreSQL (`permission denied` / trigger error) وعدم وجود أي endpoint للـ `PUT/DELETE` | `NOT EXECUTED` |
| `VAL-21` | إرسال تعديلين متزامنين لنفس المزرعة/الزيارة بنفس `expectedVersion` | ينجح الأول ويُرفض الثاني بـ **`409 VERSION_CONFLICT`** | `NOT EXECUTED` |
| `VAL-22` | إعادة إرسال نفس طلب الزيارة/الدمج/القرار بنفس `Idempotency-Key` | عدم إنشاء سجل مكرر وإرجاع نفس النتيجة المرجعية | `NOT EXECUTED` |
| `VAL-23` | إرسال مضلع غير مغلق أو متقاطع ذاتياً إلى `API-004` | **`422 INVALID_GEOMETRY`** وعدم كسر `farms.current_boundary_id` | `NOT EXECUTED` |
| `VAL-24` | تنفيذ دمج مزرعتين عبر `API-006` مع فشل اصطناعي في منتصف المعاملة | تراجع كامل (`ROLLBACK`) دون فقدان أي زيارة أو معرّف قديم | `NOT EXECUTED` |
| `VAL-25` | تنفيذ تصحيح إداري عبر `API-009` على زيارة تحمل تشخيصاً `CONFIRMED` مع محاولة تغيير `reviewStatus` | **`403 SCIENTIFIC_FIELD_LOCKED`** عند لمس حقل علمي، وإنشاء `VisitRevision` + `triggered_expert_alert = true` للتصحيح الإداري المشروع | `NOT EXECUTED` |

---

## 2. آلية التحقق المقترحة بين المستودعات الثلاثة (عند بدء التنفيذ لاحقاً)
1. **توليد العقد الرسمي:** يعتمد وكيل Backend ملف `openapi.yaml` (`OpenAPI v3.1`) كمصدر مرجعي ينقله صاحب المشروع يدوياً إلى مستودعي Dashboard وAndroid.
2. **Consumer-Driven Checks:** التحقق من أمثلة الاستجابات (`fixtures`) التي تحاكي: البيانات الكاملة، `MISSING_IMAGE`، `NO_DATA`، `gps = null`، `403 EXPERT_ROLE_REQUIRED_FOR_CONFIRMATION`، وأخطاء `409/422`.
3. **موافقة صريحة قبل الانتقال إلى `B2`/`D1`:** لا تُعتمد نتائج المواءمة إلا بتوثيق خطي من صاحب المشروع يثبت استلام الفرق الثلاثة لنفس إصدار `openapi.yaml`.

---

## 3. معايير الخروج من مرحلة التحقق (قبل أي إطلاق إنتاجي)
- اجتياز `100%` من اختبارات `VAL-01..VAL-25` آلياً في بيئة `staging`.
- إثبات فحص `dist/` ومستودع Dashboard للتأكد من خلوّهما من أي أسرار أو اتصال مباشر بـ DB أو Firebase.
- إغلاق جميع بنود `P0` و`GAP-AND-01` في `B1_OPEN_DECISIONS_REGISTER.md`.
