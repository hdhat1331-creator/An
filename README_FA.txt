Channel Hub - مخزن آماده ساخت APK

محتویات مخزن:
1) Channel-Hub-App.zip : سورس برنامه و کد Worker
2) .github/workflows/build-apk.yml : استخراج ZIP، ساخت پروژه اندروید و تولید APK

روش استفاده:
- این فایل‌ها را در ریشه یک مخزن جدید GitHub آپلود کن.
- از تب Actions، گردش کار Build Channel Hub APK را انتخاب و Run workflow بزن.
- پس از موفقیت، وارد اجرای Workflow شو و از بخش Artifacts فایل Channel-Hub-APK را دانلود کن.
- داخل Artifact فایل app-debug.apk قرار دارد.

نکته مهم:
- APK به Worker فعلی متصل است: https://my-vpn-node.aaft5805.workers.dev
- برای رفع نهایی دانلود رسانه، کد app-source/src/index.js را نیز روی Worker فعلی Deploy کن. این فایل در ZIP سورس وجود دارد.
- ساخت APK از طریق GitHub Actions انجام می‌شود؛ لازم نیست Android Studio نصب کنی.
- APK خروجی debug است و برای نصب شخصی مناسب است؛ برای انتشار عمومی باید نسخه release امضاشده ساخته شود.
