# Byte Orbit · Real Labs

**An adjustable widget desk for Windows.** Place a clock, focus timer, today's tasks and system meters on your desktop without opening another browser tab. Use the widget manager to show, pin, lock, or make each card click-through.

**میز ویجت قابل‌تنظیم برای ویندوز.** ساعت شمسی، تایمر تمرکز، کارهای امروز و نمودار سیستم را کنار پنجره‌های کاری بگذارید. نمایش، قفل، سنجاق و عبور کلیک هر کارت را جدا تنظیم کنید.

**Channel:** unsigned technical preview · closed-source native Windows app · Windows 10/11 x64 target · portable ZIP. This is not a Microsoft-signed installer, a general-availability build, or investment software.

**Latest public version: [v0.3.1 (03.1)](https://github.com/reallabsprojects/byte-orbit/releases/tag/v0.3.1).** Optional integrations and hardware combinations are not all verified. The GitHub-generated repository source archives are not the application source.

[Product page](https://reallabsprojects.github.io/byte-orbit/) · [معرفی فارسی](https://reallabsprojects.github.io/byte-orbit/fa/) · [Release history / تاریخچهٔ انتشار](CHANGELOG.md)

## Get started / شروع
1. Download the [Windows x64 portable ZIP](https://github.com/reallabsprojects/byte-orbit/releases/download/v0.3.1/Real-Labs-Byte-Orbit-03.1-Windows-x64-Preview.zip) and [SHA256SUMS.txt](https://github.com/reallabsprojects/byte-orbit/releases/download/v0.3.1/SHA256SUMS.txt) from [Releases](https://github.com/reallabsprojects/byte-orbit/releases/tag/v0.3.1). Compare the ZIP's SHA-256 before use: in your download folder, run `Get-FileHash .\Real-Labs-Byte-Orbit-03.1-Windows-x64-Preview.zip -Algorithm SHA256` in PowerShell and match the named line in SHA256SUMS.txt. Stop if it differs. Extract the whole ZIP into a new writable folder and keep the EXE, `Art/` and configuration together. A checksum is not a publisher signature.
2. Run `ByteOrbit.exe` if allowed by your Windows security policy. If the file is blocked, stop. Do not disable Windows security. Keep existing folders intact.
3. **Ctrl + Alt + B** opens Widget Manager; **Ctrl + Alt + H** hides or restores cards. Right-click the tray icon and choose **Exit Byte Orbit** to stop the program.

آخرین نسخهٔ عمومی، [۰۳٫۱ (v0.3.1)](https://github.com/reallabsprojects/byte-orbit/releases/tag/v0.3.1)، پرتابل و بدون امضای دیجیتال است. هش ZIP را با فایل SHA256SUMS.txt مطابقت دهید. کل ZIP را استخراج کنید و فایل اجرایی را از همان پوشه باز کنید. این بستهٔ قابل‌حمل نصاب ندارد. فایل‌های قبلی و تنظیمات محافظتی ویندوز را دست نزنید. آرشیو سورس خودکار گیت‌هاب سورس برنامه را شامل نمی‌شود.

## Interface previews / پیش‌نمایش محیط

### Windows widgets / ویجت‌های ویندوز
<img src="./docs/assets/dashboard.webp" alt="Byte Orbit widget manager with clock, system monitor, Today's tasks, and quick actions" width="880">

Version 03 UI preview with sample data · پیش‌نمایش نسخهٔ ۰۳ داشبورد و ویجت‌ها با دادهٔ نمونه

### Chrome theme and Byte New Tab / تم و تب جدید کروم
<img src="./docs/chrome/byte-new-tab.png" alt="Real Labs graphite-and-lime Byte Orbit animated New Tab for desktop Chrome" width="880">

The Graphite + Lime theme and optional animated New Tab are separate. The image shows the optional Byte New Tab. · تصویر، نمای تب متحرک اختیاری بایت را نشان می‌دهد.

[Chrome setup guide / آموزش نصب تم و تب بایت](https://reallabsprojects.github.io/byte-orbit/chrome/)

## Eight cards
- **Clock & Byte:** local time, Solar Hijri date and focus timer
- **System:** CPU, GPU and memory readings, storage and network activity
- **Today:** three local tasks and optional reminders
- **Weather, Markets, Phone Link:** optional sources, off by default in the portable distribution
- **Spotify / media** and **Quick actions:** depend on Windows or compatible installed applications

Default configuration does not opt into weather, markets, ping, Outlook, To Do, Phone Link or sensor data. If a source is enabled, availability depends on the network, data provider and device. Market display is informational and may be stale or missing. See [Privacy and data](PRIVACY.md).

## Design assets
Download the [icon pack from the v0.3.1 release](https://github.com/reallabsprojects/byte-orbit/releases/download/v0.3.1/Byte-Orbit-Icon-Pack.zip) and check it against the release SHA256SUMS.txt. The companion icon pack uses a 24-unit system, graphite surfaces and lime accents. It includes 24 SVGs, PNG sizes, documentation and the original application .ico. The companion files do not change the executable's built-in visuals.

## Google Chrome theme / تم کروم

[Chrome theme, optional animated New Tab, and bilingual installation guide](https://reallabsprojects.github.io/byte-orbit/chrome/). Download [the 1.0 browser companion ZIP](https://github.com/reallabsprojects/byte-orbit/releases/download/v0.3.1/Real-Labs-Chrome-Theme-1.0.zip) from the release; verify it against the same SHA256SUMS.txt. This is separate from the Windows widget.

[Complete v0.3.1 release notes / یادداشت کامل انتشار](RELEASE-NOTES-v0.3.1.md).

GitHub Releases is the canonical download location. The two historic website paths (Byte-Orbit-Icon-Pack.zip and chrome/Real-Labs-Chrome-Theme-1.0.zip) were direct download links on the original official site and remain as unchanged compatibility copies of the v0.3.1 assets. New release ZIPs belong only in Releases; do not add them to docs/.

مرجع اصلی دانلود، بخش Releases گیت‌هاب است. دو مسیر قدیمی سایت فقط برای حفظ لینک‌های منتشرشده و بدون تغییر محتوا باقی مانده‌اند. بسته‌های جدید را فقط در Releases منتشر کنید.

## Rights and third-party notices / حقوق نرم‌افزار

Copyright © 2026 Amir Mirbagheri / Real Labs. All rights reserved in the original Byte Orbit native application, Real Labs branding and product visual assets. The Windows application is a compiled, closed-source technical preview; the public repository provides distribution information, website assets and the separate companion files. Public access to the repository or a companion archive (including readable Chrome theme / New Tab files) does not grant an open-source license or additional permission to redistribute original code or visual assets.

Optional Windows, media, weather and hardware integrations depend on separately supplied software or services; their own terms still apply. The v0.3.1 preview does not bundle the optional dependencies. See the [privacy and data guide](PRIVACY.md), package-specific instructions (including START-FA-EN.md in the portable ZIP and GUIDE-FA-EN.html in the Chrome ZIP), and supplied notices, if any. This section does not apply the original-project rights notice to third-party components.

© ۲۰۲۶ امیر میرباقری / ریال لبز. تمام حقوق کد بومی اصیل و هویت بصری بایت اوربیت محفوظ است. برنامهٔ ویندوز یک پیش‌نمایش اجرایی متن‌بسته است؛ عمومی بودن مخزن و خوانا بودن فایل‌های همراه کروم به معنی مجوز متن‌باز یا اعطای حق جدید بازتوزیع کد و آثار بصری نیست. شرایط نرم‌افزارها و سرویس‌های شخص ثالث مستقل و به قوت خود باقی‌اند.

## Support
Report the exact app version, Windows version, error text and whether the app was extracted into a fresh folder. Remove personal data before attaching a screenshot. Do **not** post `Orbit.ini` or `Feed.ini` from your own profile.

© Real Labs · Powered by Amir Mirbagheri.

[Release readiness checklist / چک‌لیست انتشار و وضعیت آزمون‌ها](RELEASE_CHECKLIST.md)

[Preview troubleshooting and recovery / راهنمای رفع مشکل و بازگردانی](docs/preview-support.md) · [Contribution guide / راهنمای مشارکت](CONTRIBUTING.md) · [Security reporting / گزارش امنیتی](SECURITY.md).

## Start exploring in about 60 seconds

Read v0.3.1 sample widget preview; optional isolated executable evaluation only with exact ZIP checksum and OS security policy; no Byte OS equivalence.

This is a short orientation, not an installation-time promise. Prepare documented prerequisites before running local examples. See the [release readiness checklist](RELEASE_CHECKLIST.md) for known limits and exact version evidence.

[Roadmap and feedback priorities](ROADMAP.md) · [راهنمای فارسی](README.fa.md)

**Feedback:** Report version/OS/DPI and focus/visibility without personal configuration files. [Issues](https://github.com/reallabsprojects/byte-orbit/issues). Use SECURITY for vulnerability reports; no private data.
