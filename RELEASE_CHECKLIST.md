# Release checklist · Byte Orbit
# چک‌لیست انتشار

[Real Labs master checklist](https://github.com/reallabsprojects/reallabsprojects/blob/main/RELEASE_CHECKLIST.md) · [Current public release](https://github.com/reallabsprojects/byte-orbit/releases/tag/v0.3.1) · [Website](https://reallabsprojects.github.io/byte-orbit/)

**Audit date / تاریخ بررسی:** 2026-12-22. **Tag:** `v0.3.1`. **Main evidence snapshot:** [`39ed034`](https://github.com/reallabsprojects/byte-orbit/tree/39ed0342547dcae69841ae81b3cce4e55392ec87).

**Scope / دامنه:** v0.3.1 (03.1) unsigned x64 portable technical preview and separate Chrome theme/icons; not Byte OS. / ویجت مستقل از Byte OS، پرتابل بی‌امضا.

`[x]` = documented evidence at the pinned snapshot (not a blanket certification). `[ ]` = pending or not verified for the stated build; do not tick without evidence. / تایید فقط برای شواهد مشخص این نسخه؛ موارد باز باید مستند و آزموده شوند.

## Current-release record / وضعیت نسخهٔ فعلی

- [x] Release stage and exact public scope / نوع انتشار و محدوده: v0.3.1 (03.1) unsigned x64 portable technical preview and separate Chrome theme/icons; not Byte OS. / ویجت مستقل از Byte OS، پرتابل بی‌امضا.
- [x] Tag and public download identity / تطبیق تگ و فایل: `v0.3.1`; public release API identifies it as a prerelease. README identifies the current release; website and release page returned HTTP 200 on this audit. Review all labels again for each new build.
- [x] Recorded QA and limits / گزارش آزمون و محدودیت: Public notes describe graphics startup hotfix and privacy defaults; no current clean-system/multi-monitor verification established by this audit. / آزمون سادهٔ راه‌اندازی در سیستم تمیز و چند نمایشگر هنوز لازم است.
- [ ] Clean installation/upgrade/rollback or supported portable/host startup / نصب و ارتقا و بازگردانی کامل: only the checks documented above are evidenced; complete outstanding product-specific gates below.
- [x] Direct release assets, SHA-256 manifest and downloads / پیوست ریلیز و هش: Native release assets / فایل‌های پیوست ریلیز. A checksum is not a publisher signature; see links below. Retest exact bytes and manifest before new release.
- [x] Visual evidence is scoped / تصویر و دمو: Dashboard image shows version 03 and sample data; Chrome New Tab is separate. / نمای ۰۳ با دادهٔ نمونه، تم کروم جدا.
- [x] License and third-party rights are documented / حقوق و مجوز: Native app and identity closed-source, all rights reserved; companion readable files do not imply an OSS license; see [README](README.md) and third-party notices.
- [x] Existing project guides and support / راهنما، مستندات و گزارش مشکل: [release notes](RELEASE-NOTES-v0.3.1.md), [privacy](PRIVACY.md), [changelog](CHANGELOG.md), [README](README.md). Issue templates exist. Creator: Amir Mirbagheri · Real Labs.
- [ ] Scan source/artifact secrets for the next release and record SHA-256/SBOM/provenance for new artifact / بررسی مجدد اسرار و فایل‌ها؛ no new build is produced by this documentation change.
- [ ] Final public verification before announcing a new release / بررسی پروفایل، صفحهٔ ریلیز، سایت، دانلود برای نسخهٔ بعدی.

## Versioned downloads / دانلود و صحت فایل

Native release assets / فایل‌های پیوست ریلیز

- [Byte-Orbit-Icon-Pack.zip](https://github.com/reallabsprojects/byte-orbit/releases/download/v0.3.1/Byte-Orbit-Icon-Pack.zip) — HTTP 200 on audit
- [Real-Labs-Byte-Orbit-03.1-Windows-x64-Preview.zip](https://github.com/reallabsprojects/byte-orbit/releases/download/v0.3.1/Real-Labs-Byte-Orbit-03.1-Windows-x64-Preview.zip) — HTTP 200 on audit
- [Real-Labs-Chrome-Theme-1.0.zip](https://github.com/reallabsprojects/byte-orbit/releases/download/v0.3.1/Real-Labs-Chrome-Theme-1.0.zip) — HTTP 200 on audit
- [SHA256SUMS.txt](https://github.com/reallabsprojects/byte-orbit/releases/download/v0.3.1/SHA256SUMS.txt) — HTTP 200 on audit

## Product-specific release gates / آزمون‌های لازم قبل از نسخهٔ بعدی

- [ ] Clean Windows 10/11 x64 portable startup, graphic initialization, hide/show, click-through, multi-monitor/DPI and exit without persistent changes. / تست پرتابل و چند نمایشگر.
- [ ] Test weather/market/ping integrations opt-in, local data isolation, separate Chrome theme removal, settings backup/restore; keep privacy defaults off. / حریم خصوصی و بازگردانی.
- [ ] Verify signature and current-build screenshots before stable claim; preserve prior docs ZIP links and version aliases until migration is verified. / امضا، تصویر واقعی و لینک‌های قدیمی.

## Required for every next release / الزامات هر انتشار بعدی

- [ ] Record exact tag, commit, version, supported platforms, release type, build commands, artifact names, platform/architecture, and rollback path. / ثبت نسخه، محیط و مسیر بازگردانی.
- [ ] Run automated tests and user-visible smoke; record pass/fail/skip and unsupported paths; distinguish live device/network from simulation. / ثبت نتایج واقعی.
- [ ] Verify checksums against exact downloadable bytes, verify publisher signatures if claimed, and ensure download links work. / هش و امضای واقعی.
- [ ] Update FA/EN README, About, changelog, versioned release notes, site, actual current-build image/demo and known limitations. / هماهنگی تمام مستندات و رسانه‌ها.
- [ ] Check third-party licenses, artwork/fonts, privacy/security documentation and source/asset secret scans; do not publish private data or broaden licensing. / بررسی حقوق، حریم خصوصی و امنیت.
- [ ] Confirm backup/restore where user data is held, accessibility and performance; preserve existing release tags and assets. / حفظ داده و نسخه‌های قبلی.
- [ ] Verify public links and actual release state after publishing, then announce to approved channels; track genuine feedback, issues and traffic. / بررسی پس از انتشار و بازخورد واقعی.

**Release sign-off / تأیید نهایی:** pending for the next release. A documentation audit is not a new binary release, stability claim or security certification.

## V2 evidence receipt / ثبت شواهد نسخهٔ دوم

Keep every historical record above unchanged. The next candidate must be evaluated against the [master release checklist](https://github.com/reallabsprojects/reallabsprojects/blob/main/RELEASE_CHECKLIST.md). Record PASS, PARTIAL, FAIL, UNVERIFIED or N/A with a reason, exact commit/artifact, test environment and dated evidence; an unchecked P0 (or unresolved P0 PARTIAL) blocks a release. N/A needs an explicit product-scope reason. No score overrides a blocking gate.

- [ ] G01–G04: review README/hero, About/topics/social preview, folder structure and original/third-party scope, support/examples/recovery and versioned links. / بررسی معرفی، ساختار، حقوق و مستندات.
- [ ] G05–G06: record source/build scope, actual CI/test outcomes and contribution/triage evidence; do not infer test success from a workflow file. / ثبت ساخت، تست، CI و مشارکت.
- [ ] G07–G09: record exact release/tag/asset provenance, hashes/signature as applicable, security checks, privacy, supported-platform usability/accessibility and current visual evidence. / ثبت منشأ، امضا، امنیت و تجربه کاربر.
- [ ] G10: owner approves exact candidate; verify public readback after publication, keep prior artifact and report regressions or pause promotion. / تایید مالک، بررسی پس از انتشار و بازخورد.

### Candidate-specific evidence / شواهد ویژهٔ محصول
- [ ] Record native app build provenance, signing, settings recovery and widgets on the claimed Windows/DPI/multi-monitor configurations. / ثبت منشأ ساخت، امضا و آزمایش تنظیمات و نمایشگر.
- [ ] Track the native ZIP, icon pack and Chrome companion separately; do not remove the historical compatibility ZIP paths or imply optional integrations are verified. / تفکیک بسته‌ها و حفظ مسیرهای قدیمی.

Receipt: candidate commit and tag; exact artifact/SHA-256; dated environment; commands/result and skips; privacy/rights/security scope; links/screenshots; rollback decision; owner sign-off. Preserve old releases and never imply that this documentation update is an app release.

فرم ثبت: کامیت و تگ، هش فایل، تاریخ و محیط، دستور و نتیجهٔ واقعی با موارد اجرا‌نشده، دامنهٔ امنیت و حقوق، لینک و شواهد تصویری، تصمیم بازگردانی و تأیید مالک. این بخش انتشار نرم‌افزار نیست.

[Support and recovery / پشتیبانی و بازگردانی](docs/preview-support.md)
