# سُطور

تطبيق قراءة عربي مبني على صفحة الويب `index.html`، ويعمل دون اتصال بعد تثبيت التطبيق باستثناء خدمات PDF وOCR التي تُحمّل من الإنترنت.

## بناء APK

يتطلب Android SDK وJDK 17 أو أحدث. من مجلد المشروع شغّل:

```sh
gradle assembleDebug
```

ملف التثبيت الناتج:

```text
app/build/outputs/apk/debug/app-debug.apk
```

يُبنى APK تجريبي تلقائيًا عند رفع تغييرات Android أو تشغيل سير العمل يدويًا، ويُتاح للتنزيل كعنصر `sotoor-debug-apk` من تبويب Actions.
