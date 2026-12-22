# اپلیکیشن اندروید شیرازه

این پروژه یک پوسته Android WebView برای نمایش مستقیم وب‌سایت https://shiraze.ir است. صفحات داخلی با همان URL در WebView باز می‌شوند؛ لینک‌های خارج از دامنه در مرورگر دستگاه باز خواهند شد.

## ساخت APK
1. Android Studio را نصب کنید.
2. پوشه `ShirazeAndroid` را با گزینه Open باز کنید.
3. اجازه دهید Gradle Sync و دریافت Android SDK انجام شود (compileSdk 35).
4. از مسیر **Build > Build Bundle(s) / APK(s) > Build APK(s)** خروجی بگیرید.
5. فایل خروجی در `app/build/outputs/apk/debug/app-debug.apk` قرار می‌گیرد.

## نکته درباره لینک مستقیم خبرها
پروژه لینک‌های HTTPS با دامنه `shiraze.ir` و `www.shiraze.ir` را به اپ تحویل می‌گیرد. برای تأیید خودکار Android App Links باید روی دامنه فایل زیر منتشر شود:
`https://shiraze.ir/.well-known/assetlinks.json`
این فایل باید با مقدار SHA-256 گواهی امضای نسخه نهایی اپ تکمیل شود. تا پیش از انتشار آن، لینک‌های داخل سایت در اپ درست کار می‌کنند؛ اما باز شدن خودکار لینک‌های بیرونی در اپ تضمین‌شده نیست.

## نکته انتشار
برای انتشار عمومی، اپ باید با کلید امضای اختصاصی release امضا شود. فایل debug صرفاً برای تست است.

## ساخت APK بدون نصب Android Studio (با GitHub Actions)
1. یک حساب GitHub بسازید یا وارد حساب خود شوید.
2. یک Repository جدید بسازید و فایل ZIP پروژه را در رایانه Extract کنید.
3. تمام محتویات پوشه `ShirazeAndroid` را در Repository بارگذاری کنید (پوشه `.github` نیز باید بارگذاری شود).
4. از زبانه Actions، اجرای workflow با نام `Build Shiraze APK` را باز کنید. در اولین بار ممکن است لازم باشد گزینه فعال‌سازی Actions را تأیید کنید.
5. پس از سبز شدن اجرای workflow، از بخش Artifacts فایل `Shiraze-debug-APK` را دانلود کنید. فایل داخل آن `app-debug.apk` است.

این خروجی نسخه Debug برای نصب و آزمایش است؛ برای انتشار رسمی در بازار یا Google Play باید نسخه Release امضاشده ساخته شود.
