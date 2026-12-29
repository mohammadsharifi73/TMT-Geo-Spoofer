<a name="top"></a>

# TMT Geo Spoofer

**[دانلود آخرین نسخه / Download the latest version](https://github.com/mohammadsharifi73/TMT-Geo-Spoofer/releases/latest/download/tmt-geo-spoofer.zip)** · Chrome 120 or newer

**[راهنمای فارسی](#fa)** · **[English guide](#en)**

<a name="fa"></a>

<div dir="rtl">

## راهنمای فارسی

این افزونهٔ کروم موقعیت، منطقهٔ زمانی و زبان مرورگر را با IP وی‌پی‌ان شما یکی می‌کند. همچنین سایت‌هایی را که انتخاب می‌کنید، وقتی IP با قوانین آن‌ها جور نباشد، قطع نگه می‌دارد.

خود افزونه VPN نیست و IP شما را عوض نمی‌کند. کنار یک VPN مثل **[TMT VPN](https://github.com/mohammadsharifi73/TMT-VPN)** استفاده می‌شود.

### فهرست

1. [نصب](#fa-install)
2. [شروع سریع](#fa-quick)
3. [تغییر موقعیت، زمان، زبان و فونت](#fa-spoof)
4. [کیل سوییچ سایت‌ها](#fa-kill)
5. [قوانین هر سایت](#fa-rules)
6. [مدیریت همهٔ سایت‌ها](#fa-manage)
7. [قفل نشتی صفر](#fa-lock)
8. [نگهبانی از افزونه‌های دیگر](#fa-ext)
9. [گزارش، اعلان و پرچم کشور](#fa-log)
10. [پشتیبان‌گیری](#fa-backup)
11. [پنجرهٔ ناشناس](#fa-incognito)
12. [تنظیمات](#fa-settings)
13. [آپدیت](#fa-update)
14. [رفع مشکل](#fa-trouble)
15. [محدودیت‌ها](#fa-limits)
16. [حریم خصوصی](#fa-privacy)

<a name="fa-install"></a>

### نصب

1. فایل zip را از لینک بالای صفحه دانلود و باز کنید. پوشهٔ `tmt-geo-spoofer` را جایی دائمی مثل Documents بگذارید. داخل `AppData` نگذارید، چون کروم آنجا اجازهٔ آپدیت نمی‌دهد.
2. در کروم صفحهٔ `chrome://extensions` را باز و **Developer mode** را روشن کنید.
3. &rlm;**Load unpacked** را بزنید و پوشهٔ `tmt-geo-spoofer` را انتخاب کنید.
4. اگر GeoMirror یا Kill Switch را دارید، خاموش یا حذفشان کنید. همان تنظیمات را تغییر می‌دهند و تداخل دارند.
5. تب‌هایی را که از قبل باز بودند دوباره بارگذاری کنید.

بعد از نصب پوشه را پاک یا جابه‌جا نکنید. کروم افزونه را از همان‌جا اجرا می‌کند.

<a name="fa-quick"></a>

### شروع سریع

1. &rlm;VPN را وصل کنید.
2. روی آیکون افزونه بزنید. در تب **موقعیت** باید شهر IP شما نوشته شده باشد.
3. اگر هنوز موقعیت قبلی را نشان می‌دهد، دکمهٔ **به‌روزرسانی موقعیت** را بزنید.
4. سایتی را که نباید با IP ایران باز شود باز کنید، به تب **کیل سوییچ** بروید و دکمهٔ بزرگ را روشن کنید.
5. صفحه‌های باز را یک بار بارگذاری کنید.

<a name="fa-spoof"></a>

### تغییر موقعیت، زمان، زبان و فونت

همهٔ کلیدها در تب **موقعیت** هستند و هر کدام جدا خاموش و روشن می‌شود.

| گزینه | سایت چه می‌بیند |
| --- | --- |
| **موقعیت GPS** | خیابانی نزدیک IP وی‌پی‌ان |
| **منطقهٔ زمانی** | ساعت و منطقهٔ زمانی همان IP |
| **زبان** | زبان کشور IP، یا همیشه انگلیسی |
| **فونت‌های چینی و فارسی** | فونت‌های فارسی نصب‌شده دیده نمی‌شوند. فونت‌های چینی هم پنهان می‌شوند، مگر IP از منطقه‌ای چینی‌زبان باشد. |

1. کلید اصلی بالای تب را روشن بگذارید.
2. گزینه‌هایی را که نمی‌خواهید خاموش کنید.
3. در ردیف **زبان**، «طبق آی‌پی» یا انگلیسی را انتخاب کنید.
4. اگر پیام بارگذاری آمد، صفحه را دوباره بارگذاری کنید.

با IP ایران (VPN خاموش) مشخصات ایران ساخته نمی‌شود. سایت‌ها آخرین موقعیت خارجی شما را می‌بینند، یا اگر هنوز موقعیتی نبوده، مشخصات خنثی: UTC، انگلیسی و بدون موقعیت.

<a name="fa-kill"></a>

### کیل سوییچ سایت‌ها

سایت محافظت‌شده فقط وقتی باز می‌شود که IP شما با قوانینش جور باشد. تا وقتی IP معلوم نشده، سایت قطع است.

1. سایت را باز کنید و روی آیکون افزونه بزنید.
2. در تب **کیل سوییچ** دکمهٔ بزرگ را روشن کنید.
3. همهٔ زیردامنه‌های سایت هم محافظت می‌شوند.
4. امتحان کنید: VPN را قطع کنید. اگر IP بدون VPN شما ایران باشد، سایت باید با پیام «سایت آفلاین است» قطع شود و با وصل شدن VPN برگردد.

تا وقتی سایت باز است، IP حدود هر یک ثانیه بررسی می‌شود. برای برداشتن محافظت، همان دکمه را خاموش کنید.

<a name="fa-rules"></a>

### قوانین هر سایت

قوانین زیر دکمهٔ کیل سوییچ هستند و هر سایت قوانین خودش را دارد.

| قانون | پیش‌فرض | کار |
| --- | --- | --- |
| **مسدود کردن آی‌پی ایران** | روشن | با IP ایران سایت قطع می‌شود |
| **قفل کشور** | همهٔ کشورها | سایت فقط با IP کشورهای انتخابی باز می‌شود |
| **لیست سفید آی‌پی** | خالی | اگر چیزی در آن باشد، سایت فقط با همان IPها باز می‌شود |
| **لیست سیاه آی‌پی** | خالی | سایت هیچ‌وقت با این IPها باز نمی‌شود |
| **قفل روی آی‌پی فعلی** | خاموش | اگر IP عوض شود، سایت تا تأیید شما قطع می‌ماند |
| **بررسی قبل از هر بار باز شدن** | خاموش | هر بار باز کردن سایت، IP دوباره بررسی می‌شود |

همهٔ قوانین روشن باید برقرار باشند و لیست سیاه همیشه مقدم است. اگر هم IPv4 دارید و هم IPv6، هر دو باید قبول شوند.

**مثال: سایتی که فقط با IP آلمان باز شود**

1. سایت را باز و کیل سوییچ آن را روشن کنید.
2. **قفل کشور** را باز کنید، آلمان را جستجو و انتخاب کنید.

**مثال: حسابی که همیشه باید یک IP ثابت ببیند**

1. با همان IP وصل شوید و سایت را باز کنید.
2. **قفل روی آی‌پی فعلی** را روشن کنید.
3. اگر IP عوض شد و آن را قبول دارید، **ادامه با** را بزنید.

**لیست‌ها:** یک IP یا محدوده مثل `203.0.113.0/24` را بنویسید و **افزودن** را بزنید، یا **افزودن آی‌پی فعلی** را انتخاب کنید.

<a name="fa-manage"></a>

### مدیریت همهٔ سایت‌ها

1. در تب **کیل سوییچ** یا **تنظیمات**، **مدیریت همهٔ سایت‌ها و قوانین** را بزنید.
2. در تب **سایت‌ها** آدرس را بنویسید و **افزودن** را بزنید. لازم نیست سایت باز باشد.
3. برای تنظیم چند سایت با هم، آن‌ها را تیک بزنید، قوانین را انتخاب و اعمال کنید. قوانین قبلی آن سایت‌ها جایگزین می‌شود.
4. در تب **قوانین پیش‌فرض** مشخص کنید سایت‌های جدید با چه قوانینی شروع کنند. سایت‌های فعلی تغییر نمی‌کنند.

<a name="fa-lock"></a>

### قفل نشتی صفر

سایت‌های محافظت‌شده را فقط از پروکسی محلی برنامهٔ VPN رد می‌کند. اگر VPN قطع شود، راه دیگری به اینترنت ندارند و به‌جای رفتن با IP واقعی، قطع می‌مانند.

1. آدرس پروکسی محلی برنامهٔ VPN را پیدا کنید. در TMT VPN پیش‌فرض آن SOCKS5 با آدرس `127.0.0.1:10808` است و پورت در تب «اتصال و آمار» نوشته شده.
2. در تب **کیل سوییچ**، **قفل نشتی صفر** را باز کنید.
3. نوع SOCKS5 یا HTTP و آدرس را وارد کنید و **روشن کردن قفل** را بزنید.

اگر پیام گفت کنترل پروکسی دست افزونهٔ دیگری است، اول پروکسی آن افزونه را خاموش کنید.

<a name="fa-ext"></a>

### نگهبانی از افزونه‌های دیگر

افزونه‌هایی که انتخاب می‌کنید، با IP ایران یا تأییدنشده خاموش و بعد از امن شدن IP دوباره روشن می‌شوند.

1. به تب **افزونه‌ها** بروید.
2. کلید کنار افزونهٔ مورد نظر را روشن کنید.

کروم اجازه نمی‌دهد فقط اینترنت یک افزونه قطع شود، برای همین کل آن خاموش می‌شود و صفحه‌هایش بسته می‌شوند. افزونه‌های VPN و پروکسی انتخاب نمی‌شوند تا VPN شما قطع نشود.

<a name="fa-log"></a>

### گزارش، اعلان و پرچم کشور

در **مدیریت همهٔ سایت‌ها و قوانین**، تب **گزارش و اعلان**:

- **گزارش:** کدام سایت، کی، چرا و با چه IP قطع یا وصل شده است. فقط در مرورگر خودتان می‌ماند.
- **اعلان هنگام قطع شدن سایت:** برای سایت‌هایی که در یک تب باز هستند.
- **پرچم کشور روی آیکون:** کشور IP فعلی را نشان می‌دهد و حدود هر ۱۰ ثانیه بررسی می‌شود.

<a name="fa-backup"></a>

### پشتیبان‌گیری

1. در **مدیریت همهٔ سایت‌ها و قوانین** به تب **پشتیبان** بروید.
2. **ذخیره در فایل** را بزنید. سایت‌ها، قوانینشان و قوانین پیش‌فرض ذخیره می‌شوند.
3. برای برگرداندن، **انتخاب فایل** را بزنید و بعد **افزودن به سایت‌های من** یا **جایگزینی همه** را انتخاب کنید.

کلیدهای تب موقعیت، قفل نشتی صفر و فهرست افزونه‌ها در این فایل نیستند.

<a name="fa-incognito"></a>

### پنجرهٔ ناشناس

1. در تب **تنظیمات**، **باز کردن صفحهٔ افزونه** را بزنید.
2. &rlm;**Allow in Incognito** را روشن کنید.

کروم این اجازه را فقط از خود شما قبول می‌کند. پنجرهٔ ناشناس هیچ‌وقت در گزارش ثبت نمی‌شود.

<a name="fa-settings"></a>

### تنظیمات

- **به‌روزرسانی خودکار:** از ۳۰ دقیقه تا ۷ روز. پیش‌فرض ۶ ساعت است. باز کردن پنجرهٔ افزونه با IP جدید هم موقعیت را به‌روز می‌کند.
- **دقت GPS:** خطایی که به سایت اعلام می‌شود، بین ۵ تا ۵۰۰ متر.
- **توکن ipinfo.io:** اختیاری. سرویس IP پشتیبان را پایدارتر می‌کند.
- **زبان و تم افزونه:** از بالای پنجره عوض می‌شوند.

<a name="fa-update"></a>

### آپدیت

هر بار که کروم باز می‌شود، افزونه نسخهٔ جدید را در همین صفحه بررسی می‌کند.

1. در پیام، **آپدیت** یا **بعداً یادآوری کن** را بزنید.
2. بار اول پوشه‌ای را که افزونه از آن نصب شده انتخاب کنید. مسیر آن در صفحهٔ افزونه جلوی **Loaded from** است.
3. وقتی کروم برای ذخیرهٔ تغییرات اجازه خواست، قبول کنید.
4. افزونه خودش دوباره بارگذاری می‌شود و تنظیمات می‌ماند.

موقع آپدیت VPN را روشن نگه دارید، چون کیل سوییچ در لحظهٔ بارگذاری کوتاه مکث می‌کند.

<a name="fa-trouble"></a>

### رفع مشکل

| مشکل | راه‌حل |
| --- | --- |
| سایت هنوز موقعیت قبلی را می‌بیند | صفحه را دوباره بارگذاری و موقعیت را به‌روز کنید. |
| «موقعیت پیدا نشد» | هیچ سرویس IP جواب نداده. VPN را بررسی و دوباره امتحان کنید. |
| سایت با VPN روشن هم قطع است | دلیل در صفحهٔ قطع و در **گزارش** نوشته شده. قوانین همان سایت را ببینید. |
| با قفل نشتی صفر سایت‌ها باز نمی‌شوند | روشن بودن برنامهٔ VPN و درست بودن پورت را بررسی کنید. |
| یک افزونهٔ دیگر خاموش مانده | تب **افزونه‌ها** را ببینید. اگر TMT Geo Spoofer را حذف کرده‌اید، آن افزونه را در `chrome://extensions` دستی روشن کنید. |
| در صفحهٔ خطاهای کروم، خطای فونت یا worker یک سایت آمده | از خود آن سایت است و به کار افزونه آسیبی نمی‌زند. |

<a name="fa-limits"></a>

### محدودیت‌ها

- افزونه IP شما را پنهان نمی‌کند و روی برنامه‌های بیرون از کروم اثری ندارد.
- &rlm;Service Workerها زمان، زبان و فونت واقعی را می‌بینند. کروم راهی برای تغییرشان نمی‌دهد. چیدمان صفحه‌کلید هم تغییر نمی‌کند.
- بعضی سایت‌ها با سیاست امنیتی خود (<code dir="ltr">worker-src 'self'</code>) جلوی تغییر workerهایشان را می‌گیرند. آن workerها هم مقدار واقعی را می‌بینند.
- وقتی تغییر موقعیت روشن است، Shared Worker بین تب‌ها مشترک نیست.
- فونت‌ها با نام شناخته می‌شوند، پس فونت‌های فارسی و چینی رایج پنهان می‌شوند، نه همهٔ آن‌ها. سایت هنوز می‌تواند با <code dir="ltr">@font-face</code> و <code dir="ltr">local()</code> وجود یک فونت را بفهمد.
- بدون قفل نشتی صفر، سایتی که از قبل باز است ممکن است تا حدود یک ثانیه IP جدید را ببیند. قفل، قطع شدن VPN را پوشش می‌دهد، ولی نه وقتی VPN وصل می‌ماند و IP خروجی‌اش عوض می‌شود.
- تشخیص تغییر آدرس دوم (IPv6 کنار IPv4) ممکن است حدود ۱۰ ثانیه طول بکشد.
- خاموش یا روشن شدن افزونه‌های نگهبانی‌شده چند ثانیه طول می‌کشد و اگر IP اصلاً تأیید نشود حدود ۱۵ ثانیه. موقع باز شدن کروم هم ممکن است لحظه‌ای کار کنند.
- پایگاه‌های IP با هم فرق دارند. ممکن است سایتی کشور دیگری برای IP شما نشان دهد.

<a name="fa-privacy"></a>

### حریم خصوصی

حساب کاربری، ارسال آمار یا سرور اختصاصی ندارد و تنظیمات در مرورگر می‌ماند. فقط با این‌ها تماس می‌گیرد:

- **تشخیص IP:** `ipapi.co`، `ipwho.is`، `ipinfo.io`، `reallyfreegeoip.org`، `cloudflare.com`، `1.1.1.1` و آدرس IPv6 آن، `api.country.is` و `get.geojs.io`. این‌ها IP فعلی شما را می‌بینند. با روشن بودن پرچم کشور، حدود هر ۱۰ ثانیه از یکی پرسیده می‌شود.
- **نقشه:** `overpass-api.de`، `overpass.kumi.systems`، `maps.mail.ru` و `api.bigdatacloud.net`. مختصات تقریبی IP خروجی یا خیابان انتخاب‌شده را می‌گیرند.
- **آپدیت:** `github.com`، هنگام باز شدن کروم و هنگام آپدیت.

</div>

[بالا / Top](#top)

---

<a name="en"></a>

## English guide

This Chrome extension makes the browser's location, timezone and language match the IP of your VPN. It also keeps the sites you choose cut off whenever your IP breaks their rules.

It is not a VPN and does not change your IP. Use it together with one, such as **[TMT VPN](https://github.com/mohammadsharifi73/TMT-VPN)**.

### Contents

1. [Install](#en-install)
2. [Quick start](#en-quick)
3. [Spoof location, time, language and fonts](#en-spoof)
4. [Kill Switch for sites](#en-kill)
5. [Rules of a site](#en-rules)
6. [Manage all sites](#en-manage)
7. [Zero-leak lock](#en-lock)
8. [Guard other extensions](#en-ext)
9. [Log, notifications and country flag](#en-log)
10. [Backup](#en-backup)
11. [Incognito windows](#en-incognito)
12. [Settings](#en-settings)
13. [Updates](#en-update)
14. [Troubleshooting](#en-trouble)
15. [Limits](#en-limits)
16. [Privacy](#en-privacy)

<a name="en-install"></a>

### Install

1. Download the zip from the link at the top and unzip it. Keep the `tmt-geo-spoofer` folder somewhere permanent, such as Documents. Not in `AppData`: Chrome does not let the updater write there.
2. In Chrome, open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and choose the `tmt-geo-spoofer` folder.
4. If you have GeoMirror or Kill Switch, turn them off or remove them. They change the same settings and would conflict.
5. Reload the tabs that were already open.

Do not delete or move the folder afterwards. Chrome runs the extension from it.

<a name="en-quick"></a>

### Quick start

1. Connect your VPN.
2. Click the extension's icon. The **Location** tab should show the city of your IP.
3. If it still shows the old place, click **Update location**.
4. Open a site that must never open with an Iranian IP, go to the **Kill Switch** tab and turn on the large button.
5. Reload the pages that are open.

<a name="en-spoof"></a>

### Spoof location, time, language and fonts

All switches are in the **Location** tab, and each works on its own.

| Option | What sites see |
| --- | --- |
| **GPS location** | A street near the VPN's IP |
| **Timezone** | The time and timezone of that IP |
| **Language** | The language of the IP's country, or always English |
| **Chinese & Persian fonts** | Installed Persian fonts are hidden. Chinese fonts are hidden too, unless the IP is in a Chinese-speaking region. |

1. Keep the main switch at the top on.
2. Turn off any option you do not want.
3. In the **Language** row, choose **By IP** or English.
4. If a reload message appears, reload the page.

With an Iranian IP (VPN off), no Iranian profile is made. Sites see your last location abroad or, if there is none yet, a neutral profile: UTC, English and no position.

<a name="en-kill"></a>

### Kill Switch for sites

A protected site opens only when your IP passes its rules. While the IP is unknown, the site stays cut.

1. Open the site and click the extension's icon.
2. In the **Kill Switch** tab, turn on the large button.
3. All subdomains of the site are protected too.
4. Test it: disconnect the VPN. If your IP without it is Iranian, the site should be cut with "Site is offline" and come back when the VPN does.

While the site is open, the IP is checked about once a second. To stop protecting it, turn the same button off.

<a name="en-rules"></a>

### Rules of a site

The rules are below the Kill Switch button, and every site has its own.

| Rule | Default | Effect |
| --- | --- | --- |
| **Iran IP Block** | On | Cuts the site on an Iranian IP |
| **Country Lock** | Any country | The site opens only with an IP of the chosen countries |
| **IP whitelist** | Empty | With at least one entry, the site opens only with those IPs |
| **IP blacklist** | Empty | The site never opens with these IPs |
| **Lock to current IP** | Off | If the IP changes, the site stays cut until you accept the new one |
| **Check before every opening** | Off | Checks the IP again each time the site is opened |

Every rule that is on must pass, and the blacklist always wins. If you have both an IPv4 and an IPv6 address, both must pass.

**Example: a site that opens only with a German IP**

1. Open the site and turn on its Kill Switch.
2. Open **Country Lock**, then search for Germany and select it.

**Example: an account that must always see one fixed IP**

1. Connect with that IP and open the site.
2. Turn on **Lock to current IP**.
3. If the IP changes and you accept the new one, click **Continue with**.

**Lists:** enter an IP or a range such as `203.0.113.0/24` and click **Add**, or choose **Add current IP**.

<a name="en-manage"></a>

### Manage all sites

1. In the **Kill Switch** or **Settings** tab, click **Manage all sites and rules**.
2. In **Sites**, enter an address and click **Add**. The site does not have to be open.
3. To set several sites at once, tick them, choose the rules and apply. This replaces the rules those sites had.
4. In **Default rules**, choose what newly protected sites start with. Existing sites do not change.

<a name="en-lock"></a>

### Zero-leak lock

Sends protected sites only through your VPN app's local proxy. If the VPN drops, they have no other way out and stay offline instead of using your real IP.

1. Find the local proxy address of your VPN app. In TMT VPN the default is SOCKS5 at `127.0.0.1:10808`, and the port is shown in its **Connect & Stats** tab.
2. In the **Kill Switch** tab, open **Zero-leak lock**.
3. Choose SOCKS5 or HTTP, enter the address and click **Turn on lock**.

If a message says another extension controls the proxy, turn off the proxy of that extension first.

<a name="en-ext"></a>

### Guard other extensions

The extensions you choose are turned off while your IP is Iranian or unconfirmed, and turned back on once it is safe.

1. Open the **Extensions** tab.
2. Turn on the switch beside the extension.

Chrome cannot cut only an extension's network, so the whole extension is disabled and its pages close. VPN and proxy extensions cannot be chosen, so that your VPN keeps running.

<a name="en-log"></a>

### Log, notifications and country flag

In **Manage all sites and rules**, tab **Log and alerts**:

- **Log:** which site was cut or came back, when, why and with which IP. It stays in your browser.
- **Notify when a site is cut:** for sites that are open in a tab.
- **Country flag on the icon:** shows the country of your current IP, checked about every 10 seconds.

<a name="en-backup"></a>

### Backup

1. In **Manage all sites and rules**, open **Backup**.
2. Click **Export to file**. It saves your sites, their rules and the default rules.
3. To restore, click **Choose file**, then **Add to my sites** or **Replace everything**.

The Location switches, the zero-leak lock and the list of guarded extensions are not in this file.

<a name="en-incognito"></a>

### Incognito windows

1. In **Settings**, click **Open extension page**.
2. Turn on **Allow in Incognito**.

Chrome accepts this only from you. Incognito windows are never written to the log.

<a name="en-settings"></a>

### Settings

- **Update automatically:** every 30 minutes to 7 days, 6 hours by default. Opening the extension's window with a new IP also updates the location.
- **GPS accuracy:** the error margin sites are told, 5 to 500 meters.
- **ipinfo.io token:** optional. Makes the backup IP service more reliable.
- **Language and theme of the extension:** change them at the top of the window.

<a name="en-update"></a>

### Updates

Each time Chrome starts, the extension checks this page for a new version.

1. In the message, choose **Update** or **Remind me later**.
2. The first time, choose the folder the extension was installed from. Its path is beside **Loaded from** on the extension page.
3. When Chrome asks to save changes, allow it.
4. The extension reloads by itself and keeps its settings.

Keep your VPN on during an update, because the Kill Switch pauses briefly while the extension reloads.

<a name="en-trouble"></a>

### Troubleshooting

| Problem | What to do |
| --- | --- |
| A site still sees the old location | Update the location and reload the page. |
| "Location not found" | No IP service answered. Check your VPN and try again. |
| A site is cut even with the VPN on | The reason is on the offline page and in the **Log**. Check the rules of that site. |
| Sites do not open with the zero-leak lock | Check that the VPN app is running and the port is right. |
| Another extension stays off | See the **Extensions** tab. If you removed TMT Geo Spoofer, turn that extension on by hand in `chrome://extensions`. |
| Chrome's error page lists a font or worker error of a site | It comes from that site and does not harm the extension. |

<a name="en-limits"></a>

### Limits

- The extension does not hide your IP and does not affect programs outside Chrome.
- Service Workers see the real timezone, language and fonts. Chrome gives no way to change them. The keyboard layout is not changed either.
- Some sites use a security policy (`worker-src 'self'`) that keeps their workers from being changed. Those workers also see the real values.
- Shared Workers are not shared between tabs while spoofing is on.
- Fonts are matched by name, so the common Persian and Chinese fonts are hidden, not every one. A site can still detect a font through `@font-face` with `local()`.
- Without the zero-leak lock, a site that is already open may see a new IP for up to about a second. The lock covers a VPN that drops, but not one that stays connected and changes its exit IP.
- A change of the second address (IPv6 beside IPv4) can take about 10 seconds to be noticed.
- Guarded extensions take a few seconds to turn off or on, and about 15 seconds if the IP cannot be confirmed at all. They may also run for a moment when Chrome starts.
- IP databases differ. A site may place your IP in another country.

<a name="en-privacy"></a>

### Privacy

There is no account, usage reporting or server of our own, and settings stay in the browser. The extension contacts only:

- **IP lookup:** `ipapi.co`, `ipwho.is`, `ipinfo.io`, `reallyfreegeoip.org`, `cloudflare.com`, `1.1.1.1` and its IPv6 address, `api.country.is` and `get.geojs.io`. They see your current IP. With the country flag on, one of them is asked about every 10 seconds.
- **Maps:** `overpass-api.de`, `overpass.kumi.systems`, `maps.mail.ru` and `api.bigdatacloud.net`. They receive the approximate coordinates of the exit IP or the chosen street.
- **Updates:** `github.com`, when Chrome starts and when you update.

[Top](#top)

---

## Credits and licence

Copyright (c) 2026 TMT. All rights reserved. The terms are in the `LICENSE` file of the download.

Built on TMT's own Kill Switch and on GeoMirror (MIT). Licences of the included parts are in the `licenses/` folder of the download.
