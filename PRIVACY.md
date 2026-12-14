# Privacy and optional sources / حریم خصوصی

The portable preview includes a fresh sample configuration. It does not import an existing installation. External data sources are **off by default** in that fresh configuration. If you copy an older configuration, your old choices can apply.

- **Local by default:** the app can read local system metrics and work with local tasks, timer and widget layout. Preferences live in the portable directory. Do not share your own configuration or cache.
- **Opt-in requests:** enabling Weather sends the coordinates you configured to its weather provider. Enabling Markets can contact market data providers. Configuring Ping sends ICMP to the target. For the built-in external refreshes to stay off, leave Weather and Markets off and Ping blank.
- **Optional Windows helper:** Outlook, To Do, Phone Link and selected device features depend on compatible Windows apps, sensors, permissions and PowerShell policy. Depending on which integrations you enable, the local cache can include names of meetings or tasks and available notification summaries. Those files are not separately encrypted.
- **Not a price feed for trading:** data availability and freshness are not guaranteed. The time shown is the retrieval time where available, not a transaction timestamp.

در بستهٔ قابل‌حمل، آب‌وهوا، بازار، پینگ و اتصال‌های شخصی پیش‌فرض خاموش‌اند. اطلاعاتی که خودتان وارد می‌کنید و خلاصه‌های اتصال‌های فعال ممکن است در فایل‌های تنظیمات یا کش محلی بمانند. فایل‌های شخصی `Orbit.ini` و `Feed.ini` را ارسال یا عمومی نکنید.
