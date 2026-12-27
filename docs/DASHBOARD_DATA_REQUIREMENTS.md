# متطلبات البيانات والكيانات والعلاقات (Dashboard Data Requirements)
## مشروع App-Agri-tech — لوحة الإدارة (Admin Dashboard)

| البند | القيمة |
| :--- | :--- |
| **نوع النموذج** | نموذج مفاهيمي/منطقي (Conceptual / Logical Model) لاحتياجات Dashboard |
| **قاعدة البيانات المقترحة في Backend** | `PostgreSQL + PostGIS` (خيار مقترح — لم يُنفّذ بعد) |
| **تخزين الصور والملفات المقترح** | `Object Storage` (مثل S3-compatible) — لا تُخزن الصور داخل قاعدة البيانات |
| **الحالة** | `PROPOSED` — `REQUIRES DESIGN REVIEW` — `REQUIRES BACKEND IMPLEMENTATION` |

> **تنبيه معماري:** لا يفرض هذا المستند مخطط جداول SQL نهائياً على وكيل Backend، ولا ينشئ قاعدة بيانات بديلة. هدفه تحديد **الكيانات والحقول والعلاقات والقيود** التي تحتاج إليها لوحة الإدارة حتى يراعيها وكيل Backend ويطابقها مع عقود تطبيق Android.

---

## 1. الاتفاقيات البيانية العامة
- **المعرّفات الثابتة:** استخدام معرّفات غير متوقعة وثابتة (مثل `UUID` أو `ULID`) لكل كيان مع فصل المعرّف القادم من جهاز المندوب (`clientTempId`) عن المعرّف المركزي الثابت (`id`).
- **النظام الجغرافي المرجعي (`CRS`):** `EPSG:4326 (WGS84)` لتبادل البيانات (`GeoJSON`)، مع استخدام قياسات مساحية دقيقة (مثل `geography` أو إسقاط UTM مناسب للسودان عند حساب المساحات بالهكتار/الفدان — `UDD-014`).
- **الطوابع الزمنية:** `UTC` مع حفظ الفارق الزمني/وقت الجهاز الميداني منفصلاً لاكتشاف انحراف الساعة (`Clock Skew`).
- **التاريخ وعدم الحذف:** الحقول `createdAt`, `updatedAt`, `archivedAt`, `version` في الكيانات القابلة للمراجعة، مع منع الحذف الفيزيائي للسجلات التاريخية الزراعية.
- **تمثيل غياب البيانات:** التمييز الصريح بين `null` (غير متوفر/لم يُرصد) والقيمة الصفرية `0` (تم الرصد وقيمته صفر).

---

## 2. مخطط العلاقات المفاهيمي (Conceptual ER Diagram)

```text
UserAccount ──(creates/reviews)──> ExpertReview ──(belongs to)──> Visit
     │                                  │                           │
     └──(audit actor)──> AuditLogEntry  └──(cites)──> EvidenceImage │ (up to 6 per Visit)
                                              │                     │
Farm ──(1..N versions)──> FarmBoundaryVersion │              AffectedZone (0..N per Visit)
  │                                           │                     │
  ├──(0..N candidates)──> FarmDuplicateCandidate                    │
  ├──(0..N visits)──────> Visit ──(0..N revisions)──> VisitRevision │
  ├──(0..N treatments)──> TreatmentRecord ──(0..N)──> FollowUpSchedule
  ├──(0..N scientific)──> ScientificObservation (Sentinel/Weather/Climate/Stress)
  └──(0..N ai)──────────> ModelPrediction (NEVER = Confirmed Diagnosis)

Visit ──(0..N)──> InfoRequest ──(0..N)──> AgentResponse
Any Entity ──(0..N)──> DataQualityIssue / SyncFailureEvent
```

---

## 3. توصيف الكيانات الأساسية والحقول المطلوبة

### 3.1 `Farm` (المزرعة)
| الحقل المقترح | النوع المفاهيمي | إلزامي؟ | الوصف / القيود |
| :--- | :--- | :---: | :--- |
| `id` | `UUID/String` | نعم | المعرّف الثابت غير القابل للتغيير |
| `farmCode` | `String` | مستحسن | رمز بشري مختصر للعرض والبحث |
| `name` | `String` | نعم | اسم المزرعة/الحقل |
| `stateCode` / `localityCode` | `String` | نعم | الولاية والمحلية في السودان (نطاق الصلاحيات والبحث) |
| `ownerName` / `ownerContact` | `String (PII)` | اختياري | يخضع لسياسة الإخفاء/التقنيع (`UDD-006`) |
| `cropType` | `Enum/String` | نعم | المحصول (الأساسي: البطاطس؛ قابل للتوسع لمواسم/أصناف) |
| `currentBoundaryId` | `Ref(FarmBoundaryVersion)` | اختياري | مؤشر لأحدث نسخة حدود معتمدة (قد تكون `null` ⇒ `MISSING_BOUNDARY`) |
| `centroid` | `Geo Point` | اختياري | نقطة مركز المزرعة |
| `status` | `Enum` | نعم | `ACTIVE`, `ARCHIVED`, `MERGED_INTO_OTHER` |
| `canonicalFarmId` | `Ref(Farm)` | عند الدمج | يشير للمزرعة الرئيسية إذا دُمج هذا السجل |
| `createdBy` / `createdSource` | `Ref / Enum` | نعم | `ANDROID` / `ADMIN` |
| `version` | `Integer` | نعم | للتحكم بالتعارض (`Optimistic Concurrency`) |
| `createdAt` / `updatedAt` / `archivedAt` | `UTC Timestamp` | نعم | طوابع زمنية |

### 3.2 `FarmBoundaryVersion` (نسخة حدود المزرعة التاريخية)
- الحقول: `id`, `farmId`, `versionNumber`, `geometry` (`Polygon` / `MultiPolygon`), `areaHectares` (محسوبة من الخادم), `geometryValidity` (`VALID`, `INVALID_SELF_INTERSECTION`, `UNCLOSED`, `OUT_OF_BOUNDS`, `ZERO_AREA`), `captureAccuracyMeters?`, `source` (`ANDROID`, `ADMIN`, `GIS_IMPORT`), `changedBy`, `changedAt`, `reason`, `isCurrent`.

### 3.3 `FarmDuplicateCandidate` (مرشح تكرار/تعارض مزارع)
- الحقول: `id`, `farmAId`, `farmBId`, `detectionMethod` (`POLYGON_OVERLAP`, `PROXIMITY`, `NAME_SIMILARITY`, `CLIENT_ID_CONFLICT`), `overlapPercentage?`, `distanceMeters?`, `status` (`OPEN`, `NOT_DUPLICATE`, `NEEDS_FIELD_VERIFICATION`, `MERGE_PROPOSED`, `MERGED`), `resolvedBy?`, `resolvedAt?`, `resolutionNote?`.

### 3.4 `Visit` (الزيارة الزراعية)
| الحقل المقترح | النوع المفاهيمي | إلزامي؟ | الوصف / القيود |
| :--- | :--- | :---: | :--- |
| `id` | `UUID/String` | نعم | المعرّف الثابت للزيارة |
| `clientVisitId` | `String` | من Android | لمنع التكرار عند إعادة المزامنة (`Idempotency`) |
| `farmId` | `Ref(Farm)` | نعم | المزرعة المرتبطة |
| `agentId` | `Ref(UserAccount)` | نعم | المندوب الزراعي المنفّذ |
| `visitedAt` | `UTC Timestamp` | نعم | وقت الزيارة الميدانية المسجّل بالجهاز |
| `uploadedAt` | `UTC Timestamp` | نعم | وقت استلام الخادم للزيارة |
| `clockSkewSeconds` | `Integer` | محسوب | فرق مشبوه بين وقت الجهاز ووقت الخادم |
| `gpsLocation` | `Geo Point` | لا (قابل للغياب — يولّد تنبيه جودة) | إحداثيات `GPS` للزيارة؛ غيابها أو خروجها عن النطاق يولّد `MISSING_FIELD` أو `INVALID_COORDS` ولا يُعوَّض بإحداثي وهمي |
| `gpsAccuracyMeters` | `Number` | لا (مستحسن) | دقة `GPS` بالأمتار (لرسم دائرة الخطأ)؛ قد تغيب إذا غابت الإحداثيات أو لم يرسلها Android (`UDD-009`) |
| `cropStage` | `String/Enum` | اختياري | مرحلة نمو البطاطس (تتطلب مواءمة مع Android/الخبراء) |
| `symptoms` | `Array<SymptomEntry>` | اختياري | أعراض مهيكلة (تُواءم قائمتها في `UDD-010`) |
| `agentNotes` | `Text` | اختياري | ملاحظات المندوب النصية |
| `syncStatus` | `Enum` | نعم | `SYNCED`, `PARTIAL_IMAGES`, `FAILED`, `CONFLICT` |
| `reviewStatus` | `Enum` | نعم | `UNREVIEWED`, `SUSPECTED`, `CONFIRMED`, `INSUFFICIENT_DATA`, `INFO_REQUESTED` |
| `currentExpertReviewId` | `Ref(ExpertReview)` | اختياري | آخر قرار علمي سارٍ |
| `expectedImageCount` | `Integer` | اختياري | عدد الصور المتوقع من Android (`0..6`) |
| `uploadedImageCount` | `Integer` | محسوب | عدد الصور المستلمة فعلياً (`>6` ⇒ مخالفة عقد!) |
| `version` | `Integer` | نعم | للتحكم بالتعارض |

### 3.5 `VisitRevision` (سجل تعديلات الزيارة التاريخي)
- الحقول: `id`, `visitId`, `revisionNumber`, `changeType` (`ADMIN_CORRECTION`, `SYNC_RECONCILIATION`, `FARM_REASSIGN`), `beforeSnapshot` (`JSON`), `afterSnapshot` (`JSON`), `reason`, `changedBy`, `actingRole`, `changedAt`, `triggeredExpertAlert` (`Boolean`).

### 3.6 `AffectedZone` (منطقة مصابة داخل الزيارة)
- الحقول: `id`, `visitId`, `farmId`, `label`, `geometry` (`Point` أو `Polygon`), `gpsAccuracyMeters?`, `estimatedAreaValue?`, `estimatedAreaUnit?`, `reportedSeverity?` (`LOW`, `MEDIUM`, `HIGH`, `UNKNOWN`), `symptomNotes?`, `relatedImageIds[]`.

### 3.7 `EvidenceImage` (الصورة/الدليل المقبول ضمن الحد الأقصى 6 صور)
| الحقل المقترح | النوع المفاهيمي | إلزامي؟ | الوصف / القيود |
| :--- | :--- | :---: | :--- |
| `id` | `UUID/String` | نعم | المعرّف الثابت للصورة |
| `farmId` / `visitId` | `Ref` | نعم | ربط صارم بالمزرعة والزيارة |
| `affectedZoneId` | `Ref(AffectedZone)` | اختياري | ربط بمنطقة مصابة محددة |
| `contractStatus` | `Enum` | نعم | `WITHIN_LIMIT` (الحد الأقصى 6 صور لكل زيارة) أو `EXCESS_CONTRACT_VIOLATION` (وفق البديل المعتمد في `UDD-008`) |
| `slotIndex` | `Integer (1..6)` | لا (قابل للغياب للصور الزائدة/الحجر) | موضع الصورة ضمن الخانات المقبولة `1..6` فقط؛ لا تُخصَّص خانة `7` داخل هذا القيد |
| `objectStorageKey` | `String` | لا (قابل للغياب عند `MISSING`/`FAILED`/`PENDING`) | المسار داخل `Object Storage` الخاص — لا يُكشف مباشرة كرابط عام |
| `mimeType` / `sizeBytes` | `String / Integer` | لا (قابل للغياب عند `MISSING`/`FAILED`/`PENDING`) | نوع وحجم الملف الفعلي بعد الاستلام فقط |
| `expectedSha256` / `computedSha256` | `String` | لا (قابل للغياب عند `MISSING`/`FAILED` أو إن لم يرسله Android `UDD-009`) | بصمة التحقق من سلامة النقل |
| `uploadStatus` | `Enum` | نعم | `UPLOADED`, `PENDING`, `FAILED`, `MISSING` (**مستقلة تماماً عن `integrityStatus`**) |
| `integrityStatus` | `Enum` | نعم | `VERIFIED`, `HASH_MISMATCH`, `CORRUPTED`, `SCAN_FAILED`, `UNVERIFIED` |
| `capturedAt` | `UTC Timestamp` | لا (قابل للغياب إذا لم يصل مع الحزمة) | وقت التصوير الميداني |
| `uploadedAt` | `UTC Timestamp` | لا (قابل للغياب عند `MISSING`/`FAILED`/`PENDING`) | وقت اكتمال الرفع على الخادم |
| `exifMetadata` | `JSON` | اختياري | الأبعاد، الاتجاه، الكاميرا، إحداثيات `EXIF` (إن وجدت) |

> **فصل الصور الزائدة عن حد 6 صور (`7+`) — بدائل غير محسومة (`UDD-008`):**
> **لا يفرض هذا المستند نموذجاً نهائياً** للصور الزائدة قبل موافقة صاحب المشروع ووكيلي Android وBackend؛ وتُوثّق البدائل الثلاثة ومخاطرها كما يلي:
> 1. **بديل أ — الرفض الصريح عند الاستقبال (`HTTP 422`):** تبقى الصور `1..6` فقط في `EvidenceImage`، وتُرفض الصور الزائدة مع تسجيل `SyncFailureEvent` و`DataQualityIssue (CONTRACT_VIOLATION_GT6_IMAGES)`. *الخطر:* احتمالية فقدان دليل ميداني لم يُحفظ على الخادم.
> 2. **بديل ب — جدول حجر منفصل (`ExcessEvidenceQuarantine`):** حفظ الملفات الأصلية وبياناتها التاريخية في `Object Storage` وجدول تدقيق منفصل غير مخلوط مع `EvidenceImage` المقبولة `1..6` لحين قرار بشري. *الخطر:* زيادة تعقيد النمذجة والتخزين وسير عمل الفحص.
> 3. **بديل ج — نفس الجدول مع `contractStatus = EXCESS_CONTRACT_VIOLATION` و`slotIndex = null`:** منع فقدان الصور داخل جدول واحد بشرط فلترة إلزامية `contractStatus = WITHIN_LIMIT` في كل استعلام عرض/تشخيص. *الخطر:* ارتفاع خطر تسريب صورة زائدة إلى واجهة الخبير إذا أُغفل الفلتر في أي استعلام.
>
> **ثابت إلزامي في البدائل التي تحفظ الملف (ب/ج):** عدم حذف الصور الأصلية أو بياناتها التاريخية تلقائياً دون قرار حوكمة موثّق.

### 3.8 `ExpertReview` (قرار/مراجعة الخبير الزراعي)
- الحقول: `id`, `visitId`, `farmId`, `expertUserId` (يجب أن يكون `AGRI_EXPERT` نشطاً ومعتمداً), `actingRole` (ثابت `AGRI_EXPERT`), `decision` (`SUSPECTED`, `CONFIRMED`, `INSUFFICIENT_DATA`), `diagnosisCode?` (من معجم علمي معتمد `UDD-010`), `severityLevel?`, `confidenceLevel` (`LOW`, `MEDIUM`, `HIGH`), `scientificRationale` (إلزامي), `evidenceImageIds[]`, `affectedZoneIds[]`, `replacesReviewId?`, `isSecondOpinion`, `createdAt`.
- **قاعدة بيانات:** سجل **إضافة فقط (Append-Only)** — لا يُعدل قرار سابق ولا يُحذف، بل يُنشأ سجل جديد مع `replacesReviewId`.

### 3.9 `InfoRequest` و `AgentResponse` (طلبات المعلومات الإضافية وردود المندوب)
- `InfoRequest`: `id`, `visitId`, `farmId`, `category` (`SCIENTIFIC`, `IMAGE_QUALITY`), `requestedBy`, `requestedByRole`, `targetAgentId`, `prompt`, `requestedImageSlots[]`, `dueDate?`, `status` (`OPEN`, `ANSWERED`, `OVERDUE`, `CLOSED`), `createdAt`, `closedAt?`.
- `AgentResponse`: `id`, `infoRequestId`, `agentId`, `responseText`, `attachedImageIds[]`, `submittedAt`, `receivedAt`.

### 3.10 `TreatmentRecord` و `FollowUpSchedule` (العلاج والمتابعة)
- `TreatmentRecord`: `id`, `farmId`, `visitId?`, `recordKind` (`RECOMMENDATION`, `EXECUTION`), `interventionType`, `productOrMethod?`, `dosageOrRate?`, `notes`, `appliedAt?`, `performerDescription?`, `recordedBy`, `actingRole`, `linkedReviewId?`, `diagnosisIndependenceNote` (**لا يؤثر مطلقاً على `reviewStatus`**), `createdAt`.
- `FollowUpSchedule`: `id`, `treatmentId`, `farmId`, `baseVisitId?`, `dueDate`, `status` (`SCHEDULED`, `COMPLETED`, `OVERDUE`, `CANCELLED`), `followUpVisitId?`, `outcomeStatus?` (`IMPROVED`, `STABLE`, `WORSENED`, `UNKNOWN_NO_DATA`), `outcomeEvaluatorRole?`, `outcomeNotes?`.

### 3.11 `UserAccount` و `ExpertCredential` (المستخدمون والاعتماد العلمي)
- `UserAccount`: `id`, `displayName`, `email`, `phone?`, `role` أو `roles[]` *(مفتوح — `UDD-002`؛ راجع بدائل `role` المفرد مقابل `roles[]` + `actingRole` في `ROLE_PERMISSION_MATRIX.md` قسم `2.1`)*, `status` (`INVITED`, `ACTIVE`, `SUSPENDED`, `DEACTIVATED`), `scopeType` (`GLOBAL`, `STATE_SCOPED`, `PROJECT_SCOPED`), `scopeValues[]`, `mfaEnabled`, `preferredLocale` (`ar`/`en`), `lastLoginAt?`, `createdAt`.
- `ExpertCredential`: `id`, `userId`, `qualification`, `institution`, `licenseOrRefNumber?`, `verifiedBy`, `validFrom`, `validUntil?`, `status` (`PENDING`, `ACTIVE`, `EXPIRED`, `REVOKED`).

### 3.12 `ScientificObservation` و `ModelPrediction` (مستقبلي — `REQUIRES FUTURE INTEGRATION`)
- `ScientificObservation`: `id`, `sourceType` (`SENTINEL_1`, `SENTINEL_2`, `WEATHER`, `HISTORICAL_CLIMATE`, `STRESS_INDEX`), `sourceProvider`, `farmId?` / `geometry?`, `metricName` (مثل `NDVI`, `EVI`, `NDWI`, `TEMP_MAX`, `HUMIDITY`, `RAINFALL`), `value?`, `unit?`, `dataStatus` (`AVAILABLE`, `NO_DATA`, `CLOUD_MASKED`, `STALE`), `acquiredAt`, `spatialResolutionMeters`, `temporalResolution`, `qualityIndicator`, `cloudCoverPct?`, `ingestedAt`.
- `ModelPrediction`: `id`, `modelName`, `modelVersion`, `farmId`, `visitId?`, `inputObservationIds[]`, `inputImageIds[]`, `predictedLabel`, `confidenceScore`, `uncertaintyNotes`, `generatedAt`, **`isConfirmedDiagnosis: false`** (قيد ثابت على مستوى النموذج والخدمة).

### 3.13 `DataQualityIssue` و `SyncFailureEvent` و `AuditLogEntry`
- `DataQualityIssue`: `id`, `issueType` (`MISSING_FIELD`, `INVALID_COORDS`, `LOW_GPS_ACCURACY`, `MISSING_BOUNDARY`, `INVALID_GEOMETRY`, `DUPLICATE_CANDIDATE`, `MISSING_IMAGE`, `IMAGE_UPLOAD_FAILED`, `CORRUPTED_IMAGE`, `CONTRACT_VIOLATION_GT6_IMAGES`, `CLOCK_SKEW`, `SYNC_CONFLICT` — مطابقة لـ `DOMAIN_GLOSSARY_AND_IDENTIFIERS.md`), `severity` (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`), `entityType`, `entityId`, `summary`, `details`, `status` (`OPEN`, `IN_PROGRESS`, `RESOLVED`, `DISMISSED`), `assigneeId?`, `resolutionNote?`, `detectedAt`, `resolvedAt?`.
- `SyncFailureEvent`: `id`, `agentId`, `deviceId?`, `appVersion?`, `entityType`, `clientTempId?`, `errorCode`, `errorMessageSafe`, `retryCount`, `firstFailedAt`, `lastAttemptAt`, `status` (`OPEN`, `ACKNOWLEDGED`, `ESCALATED`, `RESOLVED`).
- `AuditLogEntry` (**Append-Only**): `id`, `correlationId`, `actorUserId?`, `actingRole?`, `action`, `outcome` (`ALLOWED`, `DENIED`), `entityType`, `entityId?`, `beforeRedacted?`, `afterRedacted?`, `reason?`, `ipAddress?`, `userAgent?`, `occurredAt`.

### 3.14 `ExportJob` (مهام التصدير)
- الحقول: `id`, `requestedBy`, `actingRole`, `resourceType`, `filtersSnapshot`, `format` (`CSV`, `GEOJSON`, `PDF`), `includesPii`, `status` (`QUEUED`, `PROCESSING`, `READY`, `FAILED`, `EXPIRED`), `rowCount?`, `objectStorageKey?`, `expiresAt?`, `createdAt`.
