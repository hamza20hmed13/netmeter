# NetMeter

عداد استهلاك إنترنت لأندرويد (Kotlin + Compose Material 3).

## التشغيل
1. فك الضغط وافتح مجلد `NetMeter` في Android Studio (JDK 17 أو أحدث حسب إصدار الاستوديو المدمج).
2. انتظر Gradle Sync (أول مرة محتاجة إنترنت).
3. شغّل على موبايل حقيقي (الإيموليتور لا يعطي أرقام موبايل داتا واقعية).
4. من الشاشة الرئيسية اضغط «فتح الإعدادات» وفعّل الوصول لبيانات الاستخدام لـ NetMeter.
5. الاختبارات: `./gradlew testDebugUnitTest` — بناء APK: `./gradlew assembleDebug`.

## 1. المعمارية

```
UI (Compose) → ViewModel → UsageRepository (domain) ← UsageRepositoryImpl (data)
                                                       ├─ SystemStatsSource  (NetworkStatsManager)
                                                       ├─ TrafficStatsSource (fallback)
                                                       └─ Room
```

```
NetMeter/
├─ settings.gradle.kts, build.gradle.kts, gradle.properties
└─ app/
   ├─ build.gradle.kts                      ← الاعتماديات
   └─ src/
      ├─ main/AndroidManifest.xml           ← الصلاحيات
      ├─ main/java/com/hamza/netmeter/
      │  ├─ NetMeterApp.kt, MainActivity.kt
      │  ├─ domain/   Models, Logic, UsageRepository
      │  ├─ data/     UsageRepositoryImpl, SettingsStore
      │  │  ├─ network/  SystemStatsSource, TrafficStatsSource
      │  │  └─ db/       Database (Room)
      │  ├─ service/  SpeedMeterService, SampleWorker, BootReceiver
      │  └─ ui/       AppRoot, HomeScreen, AppsScreen, SettingsScreen, ViewModels
      ├─ main/res/
      └─ test/        LogicTest
```

## 2. ما يعتمد على إصدار أندرويد

| API | الأثر | المعالجة |
|---|---|---|
| 26–28 | قراءة الموبايل تحتاج `subscriberId` | طلب `READ_PHONE_STATE`، ويُقرأ للشريحة الافتراضية فقط |
| 29+ | `subscriberId` محجوب | تمرير `null` = مجموع كل الشرائح (لا يمكن فصل SIM1 عن SIM2) |
| 31+ | قيود تشغيل الخدمات من الخلفية، وألوان ديناميكية | `try/catch` وإعادة التشغيل عند فتح التطبيق |
| 33+ | `POST_NOTIFICATIONS` | طلب وقت التشغيل |
| 34+ | نوع إلزامي للـ Foreground Service | `specialUse` (مراجعة إضافية لو هتنشر على Play) |
| 35 | `dataSync` محدود بـ 6 ساعات | لذلك لم نستخدمه |

## 3. الأخطاء الشائعة وتفاديها

1. **الصلاحية لا تظهر كنافذة:** `PACKAGE_USAGE_STATS` تتفعل يدويا من الإعدادات. نفحصها بـ `AppOpsManager`.
2. **"إعداد مقيّد" للـ APK المثبت يدويا:** في بعض الإصدارات الحديثة افتح معلومات التطبيق ← القائمة ⋮ ← السماح بالإعدادات المقيدة.
3. **العدادات تُصفّر بعد Restart:** `TrafficStats` فقط. نقارن `BOOT_COUNT`. إحصائيات `NetworkStatsManager` يحفظها النظام.
4. **فقد بيانات في الوضع الاحتياطي:** ما استُهلك بين آخر قراءة (كل 15 دقيقة تقريبا) وإيقاف الجهاز يضيع، وما يعبر منتصف الليل قد يُحسب لليوم التالي.
5. **جهاز لا يدعم العداد:** `TrafficStats.UNSUPPORTED` (‎-1) يُتجاهل بدل جمعه.
6. **فترات قصيرة غير دقيقة:** النظام يجمع في خانات زمنية كبيرة (قد تكون ساعتين)، فبداية اليوم قد تكون تقديرية.
7. **VPN:** قد يُحسب الاستهلاك مرتين في `TrafficStats` (تأثيره على عداد السرعة)، أو يظهر باسم تطبيق الـ VPN.
8. **UID مشترك أو محذوف:** نعرض «(+n)» و«تطبيقات محذوفة» و«Hotspot».
9. **مجموع التطبيقات لا يساوي إجمالي الجهاز:** طبيعي بسبب رؤوس الحزم وطريقة التجميع.
10. **توفير البطارية الشديد (بعض أجهزة Xiaomi وOppo وغيرها):** قد يقتل الخدمة أو يؤخر WorkManager. استثنِ التطبيق من توفير البطارية لو لاحظت ذلك.
11. **التنبيه ليس لحظيا:** يُفحص كل 15 دقيقة أو أكثر، فلا تعتمد عليه كقاطع للبيانات.
12. **وحدات القياس:** نحسب 1GB = 1024MB. راجع طريقة حساب شركتك.
13. **Google Play:** `QUERY_ALL_PACKAGES` و`specialUse` يحتاجان تبريرا، ومتطلبات `targetSdk` قد تكون أعلى من 35 وقت النشر.
