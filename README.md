# Byte Orbit · Real Labs

**An adjustable widget desk for Windows.** Place a clock, focus timer, today's tasks and system meters on your desktop without opening another browser tab. Use the widget manager to show, pin, lock, or make each card click-through.

**میز ویجت قابل‌تنظیم برای ویندوز.** ساعت شمسی، تایمر تمرکز، کارهای امروز و نمودار سیستم را کنار پنجره‌های کاری بگذارید. نمایش، قفل، سنجاق و عبور کلیک هر کارت را جدا تنظیم کنید.

**Channel:** unsigned technical preview · Windows 10/11 x64 target · portable ZIP. This is not a Microsoft-signed installer, a general-availability build, or investment software.

**Latest public version: [v0.3.1 (03.1)](https://github.com/reallabsprojects/byte-orbit/releases/tag/v0.3.1).** Optional integrations and hardware combinations are not all verified. The GitHub-generated repository source archives are not the application source.

[Product page](https://reallabsprojects.github.io/byte-orbit/) · [معرفی فارسی](https://reallabsprojects.github.io/byte-orbit/fa/)

## Interface previews / پیش‌نمایش محیط

### Windows widgets / ویجت‌های ویندوز
<img src="./docs/assets/dashboard.webp" alt="Byte Orbit widget manager with clock, system monitor, Today's tasks, and quick actions" width="880">

Version 03 UI preview with sample data · پیش‌نمایش نسخهٔ ۰۳ داشبورد و ویجت‌ها با دادهٔ نمونه

### Chrome theme and Byte New Tab / تم و تب جدید کروم
<img src="./docs/chrome/byte-new-tab.png" alt="Real Labs graphite-and-lime Byte Orbit animated New Tab for desktop Chrome" width="880">

The Graphite + Lime theme and optional animated New Tab are separate. The image shows the optional Byte New Tab. · تصویر، نمای تب متحرک اختیاری بایت را نشان می‌دهد.

[Chrome setup guide / آموزش نصب تم و تب بایت](https://reallabsprojects.github.io/byte-orbit/chrome/)

## Get started / شروع
1. Download the [Windows x64 portable ZIP](https://github.com/reallabsprojects/byte-orbit/releases/download/v0.3.1/Real-Labs-Byte-Orbit-03.1-Windows-x64-Preview.zip) and [SHA256SUMS.txt](https://github.com/reallabsprojects/byte-orbit/releases/download/v0.3.1/SHA256SUMS.txt) from [Releases](https://github.com/reallabsprojects/byte-orbit/releases/tag/v0.3.1). Compare the ZIP's SHA-256 before use. Extract the whole ZIP into a new writable folder and keep the EXE, `Art/` and configuration together. A checksum is not a publisher signature.
2. Run `ByteOrbit.exe` if allowed by your Windows security policy. If the file is blocked, stop. Do not disable Windows security. Keep existing folders intact.
3. **Ctrl + Alt + B** opens Widget Manager; **Ctrl + Alt + H** hides or restores cards. Right-click the tray icon and choose **Exit Byte Orbit** to stop the program.

آخرین نسخهٔ عمومی، [۰۳٫۱ (v0.3.1)](https://github.com/reallabsprojects/byte-orbit/releases/tag/v0.3.1)، پرتابل و بدون امضای دیجیتال است. هش ZIP را با فایل SHA256SUMS.txt مطابقت دهید. کل ZIP را استخراج کنید و فایل اجرایی را از همان پوشه باز کنید. این بستهٔ قابل‌حمل نصاب ندارد. فایل‌های قبلی و تنظیمات محافظتی ویندوز را دست نزنید. آرشیو سورس خودکار گیت‌هاب سورس برنامه را شامل نمی‌شود.

## Eight cards
- **Clock & Byte:** local time, Solar Hijri date and focus timer
- **System:** CPU, GPU and memory readings, storage and network activity
- **Today:** three local tasks and optional reminders
- **Weather, Markets, Phone Link:** optional sources, off by default in the portable distribution
- **Spotify / media** and **Quick actions:** depend on Windows or compatible installed applications

Default configuration does not opt into weather, markets, ping, Outlook, To Do, Phone Link or sensor data. If a source is enabled, availability depends on the network, data provider and device. Market display is informational and may be stale or missing. See [Privacy and data](PRIVACY.md).

## Design assets
The companion icon pack uses a 24-unit system, graphite surfaces and lime accents. It includes 24 SVGs, PNG sizes, documentation and the original application .ico. The companion files do not change the executable's built-in visuals.

## Google Chrome theme / تم کروم

[Chrome theme, optional animated New Tab, and bilingual installation guide](https://reallabsprojects.github.io/byte-orbit/chrome/). This is separate from the Windows widget.

## Support
Report the exact app version, Windows version, error text and whether the app was extracted into a fresh folder. Remove personal data before attaching a screenshot. Do **not** post `Orbit.ini` or `Feed.ini` from your own profile.

© Real Labs · Powered by Amir Mirbagheri.
