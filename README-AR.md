# وميض — تطبيق Android

هذا المشروع يحوّل ملف `wameedh-app.html` الأصلي إلى تطبيق Android مستقل باستخدام Android WebView.

## ما تم الحفاظ عليه

- محرر النص العربي وتقسيمه إلى فقرات.
- حجم الخط وسرعة التمرير وتباعد الأسطر والهوامش.
- محاذاة النص والخطوط والألوان.
- تحميل خط TTF/OTF/WOFF من الهاتف.
- المعاينة والإيقاف والاستئناف وإعادة التشغيل.
- ملء الشاشة.
- تسجيل الفيديو من Canvas باستخدام MediaRecorder.
- إعدادات الدقة 1920×1080 و1280×720 ومعدلات 25/30/60 FPS.

## تكامل Android المضاف

- اسم التطبيق: وميض.
- أيقونة التطبيق مأخوذة من ملف `wameedh-logo.svg`.
- ملفات HTML وSVG مضمّنة محلياً داخل التطبيق.
- لا يحتاج التطبيق إلى اتصال إنترنت ولا يطلب صلاحية الإنترنت.
- يفتح اختيار الخطوط منتقي ملفات Android.
- عند انتهاء تسجيل الفيديو، يرسله التطبيق إلى Android ويحفظه في:
  `Movies/Wameedh`
- إبقاء الشاشة مضاءة أثناء الاستخدام.
- ملء الشاشة الحقيقي عبر Android WebView.

## متطلبات البناء

- Android Studio حديث.
- JDK 17.
- Android SDK Platform 35.
- Android Build Tools 35.0.0.
- Gradle 8.9 (يتم تنزيله تلقائياً عند استخدام إعداد GitHub Actions المرفق).

## بناء APK من Android Studio

1. فك ضغط المشروع.
2. افتح مجلد `Wameedh-Android` في Android Studio.
3. وافق على تنزيل Gradle ومكونات Android SDK المطلوبة.
4. انتظر انتهاء Gradle Sync.
5. من القائمة اختر **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
6. سيظهر ملف APK التجريبي في:
   `app/build/outputs/apk/debug/app-debug.apk`

نسخة Debug موقعة تلقائياً بمفتاح debug ويمكن تثبيتها للاختبار. للنشر العام أنشئ مفتاح توقيع خاصاً من Android Studio عبر **Build → Generate Signed Bundle / APK**، واحتفظ بالمفتاح وكلمة مروره خارج المشروع.

## بناء APK عبر GitHub Actions

يوجد workflow جاهز في `.github/workflows/build-apk.yml`.

1. ارفع محتويات المشروع إلى مستودع GitHub.
2. افتح تبويب **Actions**.
3. شغّل **Build Wameedh Android APK** أو ادفع commit إلى `main`.
4. بعد نجاح العملية نزّل artifact باسم `Wameedh-debug-APK`.
5. ستجد داخله `app-debug.apk`.

## ملاحظة مهمة عن صيغة الفيديو

المشروع الأصلي يستخدم `MediaRecorder` ويختار الصيغة التي يدعمها محرك المتصفح. في Android WebView قد تكون الصيغة الناتجة WebM بدلاً من MP4. التطبيق يحفظ الصيغة التي ينتجها المحرك كما هي داخل `Movies/Wameedh` ولا يغيّر امتداد الملف أو يزعم أنه MP4. إضافة تحويل MP4 أصلي عبر Android MediaCodec يمكن تنفيذها كمرحلة منفصلة إذا كان MP4 شرطاً إلزامياً.

## حدود الاختبار

تم فحص بنية HTML والتأكد من عدم وجود مراجع خارجية أو مكتبات CDN. لم يتم بناء APK أو اختباره على محاكي/هاتف داخل بيئة إعداد الملفات هذه لعدم توفر Android SDK وGradle هنا. لذلك يجب تنفيذ البناء والاختبار الفعليين في Android Studio أو عبر GitHub Actions قبل اعتماد نسخة نهائية.

## الملفات

- `app/src/main/assets/index.html`: نسخة التطبيق المعدّلة لتكامل Android.
- `app/src/main/assets/wameedh-logo.svg`: الشعار المضمّن.
- `app/src/main/java/com/wameedh/app/MainActivity.kt`: حاوية Android وواجهة حفظ الفيديو.
- `original-source/`: نسخ الملفات الأصلية دون تعديل.
