# Portable preview support / راهنمای پیش‌نمایش پرتابل

**Scope:** native Windows v0.3.1 unsigned portable preview, separate icon pack and Chrome companion. This is not Byte OS. See [quick start](../README.md), [privacy](../PRIVACY.md) and [versioned notes](../RELEASE-NOTES-v0.3.1.md).

| Symptom | Safe response |
|---|---|
| Download mismatch or Windows warning | Stop: compare the named ZIP's SHA-256 to the manifest; do not bypass protection. |
| Missing visuals or widgets | Confirm the whole portable folder was extracted with EXE, Art and configuration together. Preserve the old folder. |
| Cards hidden | The documented shortcuts are Ctrl + Alt + B (widget manager) and Ctrl + Alt + H (hide/restore). Use tray Exit Byte Orbit to stop. |
| Missing weather/market/device data | These are optional and off in the fresh sample configuration. Keep them off for offline troubleshooting. They depend on external providers/devices; data may be stale. |

**Recovery boundary:** exit using the tray, keep existing folder and configuration intact, use a separate fresh folder with sample settings only when allowed by security policy. Never post Orbit.ini or Feed.ini; no automatic profile migration, multi-monitor recovery or signed installer is established by this guide.

**فارسی:** ویجت ویندوز، بستهٔ آیکون و همراه کروم جدا هستند؛ بایت اوربیت با بایت او اس یکی نیست. در صورت اختلاف هش یا هشدار ویندوز اجرا نکنید. کل پوشهٔ پرتابل را نگه دارید. با Ctrl + Alt + B مدیر ویجت و با Ctrl + Alt + H نمایش کارت‌ها را کنترل کنید. خروج از Tray، حفظ تنظیمات قبلی و پوشهٔ جدا با نمونهٔ آفلاین مسیر پیشنهادی بررسی است. اتصال‌های خارجی را برای عیب‌یابی آفلاین روشن نکنید و Orbit.ini یا Feed.ini را نفرستید.
