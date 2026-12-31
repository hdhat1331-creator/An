نسخه اصلاح‌شده ساخت APK

این بسته برای مخزن جدید GitHub است:
- Channel-Hub-App.zip: سورس رابط برنامه اندروید
- .github/workflows/build-apk.yml: ساخت APK در GitHub Actions

رفع خطا:
مرحله setup-android دیگر به ورودی تعاملی لایسنس وابسته نیست. لایسنس‌ها با yes به‌صورت خودکار پذیرفته می‌شوند و SDK لازم نصب می‌شود.

روش:
۱) فایل‌ها را در ریشه مخزن جدید آپلود کن.
۲) Actions > Build Channel Hub APK > Run workflow
۳) از بخش Artifacts فایل Channel-Hub-APK را دانلود کن.

توجه: اپ به Worker فعلی متصل است. این بسته workflow ساخت APK را اصلاح می‌کند؛ برای اصلاح مسیر دانلود رسانه در سرور، باید Worker سمت Cloudflare نیز نسخه اصلاح‌شده داشته باشد.
