# تقرير المصالحة والتوحيد الوثائقي D0.2 (Documentation Reconciliation Report)
## مشروع App-Agri-tech — لوحة الإدارة (Admin Dashboard)

| البند | القيمة |
| :--- | :--- |
| **معرّف التقرير** | `D0.2` — Documentation Reconciliation |
| **مرجع التدقيق السابق** | `docs/D0_1_REPOSITORY_AND_DOCUMENTATION_AUDIT.md` (أُبقي كما هو دون تعديل كسجل تاريخي) |
| **نطاق التنفيذ** | ملفات مجلد `docs/` فقط — **صفر تعديلات خارج `docs/` وصفر كود إنتاج** |
| **حالة المستودعات الأخرى** | معزولة تماماً — لم يتم الاطلاع على مستودعي Android أو Backend |
| **الحكم النهائي** | **`COMPLETE — DOCUMENTATION RECONCILIATION`** |

> **تنويه تنظيمي إلزامي:** اكتمال المصالحة الوثائقية **لا يعني** موافقة صاحب المشروع أو وكيل Android أو وكيل Backend، ولا يعني جاهزية المشروع لبدء البرمجة الإنتاجية؛ إذ تبقى قرارات `P0` التسعة (ومراجعة `UDD-018` و`UDD-022`) مفتوحة وتتطلب حسماً بشرياً.

---

## 1. الملفات التي تم تعديلها أو إنشاؤها بالضبط (داخل `docs/` فقط)

### 1.1 ملفات جديدة أُنشئت (3 ملفات)
1. `docs/DOMAIN_GLOSSARY_AND_IDENTIFIERS.md` — المعجم الموحد للأسماء والرموز والصلاحيات وحالات السجلات وأحداث التدقيق (`CON-03`, `CON-06`).
2. `docs/D0_2_OWNER_DECISIONS_REQUIRED.md` — تفصيل قرارات `P0` التسعة ومراجعة `UDD-018` و`UDD-022` مع البدائل والأثر وما يحتاج Android/Backend ونوع المنع.
3. `docs/D0_2_RECONCILIATION_REPORT.md` — هذا التقرير.

### 1.2 ملفات قائمة عُدّلت جراحياً (7 ملفات)
1. `docs/PRODUCT_REQUIREMENTS.md` — توسيع `INV-02` لمنع جميع أشكال التدخل الإداري في القرارات العلمية (`CON-08`)، توضيح رهن أولوية `FR-DQ-02` بـ `UDD-022` (`CON-09`)، وإضافة المعجم وحزمة قرارات المالك في جدول المراجع.
2. `docs/ADMIN_WORKFLOWS.md` — توحيد رموز الصلاحيات وأحداث التدقيق (`farm.view`, `PII_VIEWED`, `EXPORT_REQUESTED`, `FARM_MERGE_PROPOSED`, `IMAGE_ORIGINAL_URL_ISSUED`)، توحيد أنواع مشكلات الجودة (`MISSING_IMAGE`, `IMAGE_UPLOAD_FAILED`, `CONTRACT_VIOLATION_GT6_IMAGES`)، وفصل `uploadStatus` عن `integrityStatus` (`CON-01`, `CON-03`, `CON-06`).
3. `docs/ROLE_PERMISSION_MATRIX.md` — استبدال `diagnosis.override_confirmed` بـ `diagnosis.revise_confirmed` و`diagnosisStatus` بـ `reviewStatus`، إضافة القسم `2.1` لمقارنة بدائل `role` مقابل `roles[]` دون حسم `UDD-002` (`CON-05`)، فصل صلاحيات `info_request` العلمية عن جودة الصور (`CON-01`)، فصل `field_agent.view_summary` عن `user.view` (`CON-11`)، إضافة `role_matrix.view` وجعل `role_matrix.manage` و`audit.view` لغير `SUPER_ADMIN` معطّلة افتراضياً (`CON-02`, `CON-05`)، وإضافة ملاحظة موحّدة حول استبعاد عمود `FIELD_AGENT`.
4. `docs/DASHBOARD_DATA_REQUIREMENTS.md` — إضافة `MERGE_PROPOSED` إلى `FarmDuplicateCandidate.status` (`CON-06`)، جعل `Visit.gpsLocation` و`gpsAccuracyMeters` قابلين للغياب مع تنبيه جودة دون إحداثي وهمي (`CON-07`)، إعادة ضبط `EvidenceImage` لفصل المقبول `1..6` عن الصور الزائدة `7+` وتوثيق بدائل الحجر الثلاثة ومخاطرها دون فرض مخطط نهائي، وجعل حقول الرفع (`objectStorageKey`, `mimeType`, `sizeBytes`, `sha256`, `capturedAt`, `uploadedAt`) قابلة للغياب عند `MISSING`/`FAILED`/`PENDING` (`CON-07`)، وتوثيق `role` أو `roles[]` رهن `UDD-002` (`CON-05`)، ومواءمة `DataQualityIssue.issueType` (`CON-03`).
5. `docs/BACKEND_API_DEPENDENCY_REGISTER.md` — الحفاظ على جميع المجموعات الـ27 بحالة `NOT IMPLEMENTED` | `PROPOSED`، وتحديث `API-001` (`role | roles[]`)، و`API-008` (`gps?` وفصل الصور الزائدة وملاحظة `UDD-019` لغياب `POST /visits`)، و`API-011` (حقول قابلة للغياب + `uploadStatus` + `integrityStatus` + `contractStatus`)، و`API-016` (صلاحيات `info_request` المفصولة)، و`API-018` (`CANCELLED`)، و`API-019` (فصل `GET /api/v1/field-agents`)، و`API-020` (توضيح عمليات تعديل المصفوفة كاحتمال مشروط رهن `UDD-002`)، و`API-024` (المعجم الموحد).
6. `docs/DASHBOARD_INFORMATION_ARCHITECTURE.md` — تصحيح المبدأ 1 إلى «11 عنصراً رئيسياً + عنصري مساعدة وحساب (إجمالي 13)» (`CON-04`)، وتوحيد وصول `/audit-log` ليكون `SUPER_ADMIN` فقط افتراضياً رهن `UDD-017` (`CON-02`).
7. `docs/UNRESOLVED_DESIGN_DECISIONS.md` — تحديث `UDD-005` و`UDD-008` و`UDD-017` (ليشمل `AGRI_EXPERT`)، ووضع توصية مراجعة رفع `UDD-018` و`UDD-022` إلى `P0`، وتعداد قرارات `P0` التسعة صراحةً في بوابة الجاهزية (`CON-10`).

### 1.3 ملفات داخل `docs/` لم تُعدَّل (بقيت كما هي)
- `docs/DASHBOARD_UI_SPECIFICATION.md`
- `docs/DASHBOARD_SECURITY_REQUIREMENTS.md`
- `docs/ARCHITECTURE_DECISION_RECORDS.md`
- `docs/D0_1_REPOSITORY_AND_DOCUMENTATION_AUDIT.md`

---

## 2. التناقضات التي تم إصلاحها

| المعرّف | حالة الإصلاح | ملخص ما تم |
| :--- | :---: | :--- |
| `CON-01` | **تم إصلاح التناقض التوثيقي** *(القرار التشغيلي رهن `UDD-005`)* | فصل `info_request.create_scientific`/`close_scientific` (حصري لـ `AGRI_EXPERT`) عن `create_image_quality`/`close_image_quality`، وتوضيح أن صلاحية `SUPER_ADMIN` مفتوحة رهن `UDD-005`. |
| `CON-02` | **تم إصلاح التناقض التوثيقي** *(الرؤية الجزئية رهن `UDD-017`)* | ضبط `audit.view` و`/audit-log` ليكونا لـ `SUPER_ADMIN` فقط افتراضياً، وتوسيع `UDD-017` ليشمل `AGRI_EXPERT` أيضاً دون منح صلاحيات غير مبررة. |
| `CON-03` | **تم إصلاحه بالكامل** | إنشاء `DOMAIN_GLOSSARY_AND_IDENTIFIERS.md` وتوحيد كل الرموز وإلغاء المرادفات القديمة (أثبت فحص `grep` = **0 تطابق** للرموز الملغاة في الوثائق النشطة)، وفصل `uploadStatus` عن `integrityStatus`. |
| `CON-04` | **تم إصلاحه بالكامل** | تعديل نص المبدأ 1 في `DASHBOARD_INFORMATION_ARCHITECTURE.md` ليطابق فعلياً الـ 13 عنصراً (11 وحدة + عنصرا مساعدة وحساب). |
| `CON-05` | **تم توثيق البدائل دون حسم** | إضافة مقارنة `role` vs `roles[]` vs «دور إداري + اعتماد علمي» وأثرها على المصادقة و`API-001/019` والتدقيق، وتوثيق عمليات `role_matrix.manage` المشروطة في `API-020`. |
| `CON-06` | **تم إصلاحه بالكامل** | إضافة `MERGE_PROPOSED` إلى `FarmDuplicateCandidate.status` و`CANCELLED` إلى `API-018`. |
| `CON-07` | **تم إصلاح التناقض النموذجي** *(بديل الصور الزائدة رهن `UDD-008`)* | فصل المقبول `1..6` عن الزائد `7+` مع توثيق 3 بدائل ومخاطرها دون فرض مخطط نهائي، وجعل حقول الرفع والملف قابلة للغياب عند `MISSING`/`FAILED`/`PENDING`، وجعل `gpsLocation` قابلاً للغياب في `Visit` و`API-008`. |
| `CON-08` | **تم إصلاحه بالكامل** | توسيع `INV-02` ليحظر جميع أشكال التدخل الإداري في القرارات العلمية (وليس `CONFIRMED` فقط). |
| `CON-09` | **تم إبراز التعارض وربطه** *(حسم الأولوية لصاحب المشروع)* | ربط `FR-DQ-02` صراحةً بـ `UDD-022` وإدراج `UDD-022` (مع `UDD-018`) في توصية الرفع إلى `P0` ضمن `UDD` و`D0_2_OWNER_DECISIONS_REQUIRED.md`. |
| `CON-10` | **تم إصلاحه بالكامل** | تعديل بوابة الجاهزية لتعداد قرارات `P0` التسعة صراحةً والتنبيه بأن `UDD-004` و`UDD-007` من `P1`. |
| `CON-11` | **تم إصلاحه بالكامل** | فصل `GET /api/v1/field-agents` للقراءة المرجعية المحدودة (`field_agent.view_summary`) عن إدارة المستخدمين (`API-019`)، وتوضيح سبب غياب `POST /api/v1/visits` رهن `UDD-019`. |

---

## 3. التناقضات/المسائل التي لم تُحسم عمداً (تتطلب قرار صاحب المشروع أو بيانات خارجية)

1. **البديل النهائي لتعامل النظام مع الصور الزائدة (`7+`)** — رهن `UDD-008` (ثلاثة بدائل موثقة في `DASHBOARD_DATA_REQUIREMENTS.md` و`D0_2_OWNER_DECISIONS_REQUIRED.md`).
2. **`role` المفرد مقابل `roles[]` + `actingRole` وإتاحة تعديل مصفوفة الصلاحيات (`role_matrix.manage`)** — رهن `UDD-002`.
3. **نطاق `SUPER_ADMIN` و`ADMIN` في إنشاء/إغلاق `InfoRequest` لفئة جودة الصور** — رهن `UDD-005`.
4. **هل يُسمح لـ `ADMIN` أو `AGRI_EXPERT` بعرض جزئي في `/audit-log`؟** — رهن `UDD-017` (الوضع الافتراضي الآن: `DENY`).
5. **أولوية `UDD-018` (`OpenAPI`/Pagination) و`UDD-022` (رموز فشل المزامنة)** — يُوصى برفعهما إلى `P0` أو خفض `FR-DQ-02` إلى `P1`.
6. **تبعيات قالب البدء الموجودة خارج `docs/` (`express`, `@google/genai`, `metadata.json`)** — رهن `UDD-023` / `ADR-010`.

---

## 4. القرارات التي تحتاج إلى صاحب المشروع
جميع القرارات التسعة `P0` (`UDD-001`, `UDD-002`, `UDD-003`, `UDD-005`, `UDD-006`, `UDD-008`, `UDD-009`, `UDD-010`, `UDD-013`) إضافةً إلى مراجعة `UDD-018` و`UDD-022` مفصّلة في `docs/D0_2_OWNER_DECISIONS_REQUIRED.md`.

---

## 5. المعلومات التي لا يمكن التحقق منها من داخل هذه البيئة
1. **المخطط الفعلي لتطبيق Android** (أسماء الأعراض، الحقول، هل يرسل `expectedSha256` و`EXIF` و`gpsAccuracyMeters`، كيفية ترقيم الصور `0..5` أو `1..6`، آلية تقارير فشل المزامنة، ودعم الرد على `InfoRequest`).
2. **قرارات وتصميم Backend** (لأن الخادم المركزي غير منفذ بعد، ولا يوجد مستودع Backend مرئي هنا).
3. **تاريخ Git الكامل للمشروع** (لأن مجلد `.git/` غير موجود في مساحة العمل `/app/applet`؛ `NO_GIT_REPO`).

---

## 6. تأكيدات الالتزام بالقيود والتحقق الآلي
- **التحقق من المعجم والرموز:** نتيجة `grep` على الوثائق النشطة (مع استثناء جدول المرادفات الملغاة في المعجم وسجل `D0.1` التاريخي) أعادت **`ZERO_LINGERING_DEPRECATED_IDS`**.
- **التحقق من حالة API:** عدد مجموعات `API` = **`27`**، وعدد الأسطر الموسومة صراحةً بـ `NOT IMPLEMENTED | PROPOSED` = **`27`** (لم يُحوَّل أي API مقترح إلى منفذ أو معتمد).
- **تأكيد عدم تعديل أي ملف خارج `docs/`:** تم التحقق من بقاء جميع الملفات خارج `docs/` بأحجامها الأصلية بالضبط (`package.json`: 860، `index.html`: 670، `metadata.json`: 139، `tsconfig.json`: 561، `vite.config.ts`: 1,776، `.env.example`: 445، `.gitignore`: 73، `src/App.tsx`: 116، `src/index.css`: 23، `src/main.tsx`: 159 — إجمالي 4,822 بايت دون أي تغيير).
- **تأكيد عدم تنفيذ Git:** لا يوجد مجلد `.git` (`NO_GIT_REPO`)، ولم يُنفَّذ `git init`.
- **تأكيد عدم بدء البرمجة:** لم يُكتب أي كود إنتاج أو واجهات Dashboard أو تكامل API.

---

## 7. الحكم النهائي

### **`COMPLETE — DOCUMENTATION RECONCILIATION`**

*(اكتملت المصالحة الوثائقية وإصلاح التناقضات القابلة للحسم داخلياً داخل `docs/` فقط، مع إبقاء جميع القرارات المعتمدة على صاحب المشروع أو Android أو Backend مفتوحة وموثقة دون أي افتراض أو موافقة مدّعاة. لا يمثّل هذا الحكم إذناً ببدء البرمجة قبل حسم قرارات `P0`).*
