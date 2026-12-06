# دليل البناء داخل Gradle لمشروع «متجري الذكي» (SmartStoreApp)

هذا المشروع مجهّز بهيكلة Gradle قياسية (`settings.gradle.kts`, `build.gradle.kts`, `app/build.gradle.kts`) وبدون أي إضافة ناقصة مثل `LogSender AAR`.

## خطوات البناء داخل Gradle:
1. فك ضغط الملف المضغوط `SmartStoreApp-Gradle-v3.zip`.
2. افتح المجلد `SmartStoreApp` كمشروع Gradle (في Android Studio أو بيئة تدعم Gradle على الجهاز).
3. نفّذ مهمة البناء:
   - لبناء حزمة التثبيت التجريبية: `./gradlew assembleDebug` (أو عبر زر Build / Run في البيئة).
   - لبناء حزمة الإصدار: `./gradlew assembleRelease`.
4. إذا واجهت مشكلة في اتصال الشبكة أثناء مزامنة Gradle داخل بيئة الهاتف، تأكد من السماح بالوصول إلى الإنترنت لتحميل مكونات Gradle/AndroidX لأول مرة، أو استخدم نسخة Gradle محلية مهيأة مسبقاً على جهازك.
