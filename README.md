# TMT Geo Spoofer

A Chrome extension that makes the browser's location, timezone and language match the IP of your VPN, and cuts the sites you choose when the IP breaks their rules.

**[Download the latest version](https://github.com/mohammadsharifi73/TMT-Geo-Spoofer/releases/latest/download/tmt-geo-spoofer.zip)**

## Install

1. Unzip the file and keep the folder somewhere permanent, such as Documents. Not in `AppData`: Chrome does not let the updater write there.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and choose the `tmt-geo-spoofer` folder.
4. Remove or turn off GeoMirror and Kill Switch if you have them. They change the same settings and would conflict.
5. Reload the tabs that were already open.
6. For incognito windows, click **Details** on the extension's card and turn on **Allow in Incognito**. Chrome only lets you do this yourself.

## نصب

۱. فایل zip را باز کنید و پوشه را جایی دائمی مثل Documents نگه دارید. داخل `AppData` نگذارید، چون کروم آنجا اجازهٔ آپدیت نمی‌دهد.
۲. صفحهٔ `chrome://extensions` را باز و **Developer mode** را روشن کنید.
۳. روی **Load unpacked** بزنید و پوشهٔ `tmt-geo-spoofer` را انتخاب کنید.
۴. اگر GeoMirror و Kill Switch را دارید، خاموش یا حذفشان کنید؛ همان تنظیمات را تغییر می‌دهند و تداخل دارند.
۵. تب‌هایی را که از قبل باز بودند دوباره بارگذاری کنید.
۶. برای پنجرهٔ ناشناس، در کارت افزونه روی **Details** بزنید و **Allow in Incognito** را روشن کنید. کروم این کار را فقط به خود شما اجازه می‌دهد.

## Updates

Each time Chrome starts, the extension looks for a new version on GitHub and offers it with **Update** and **Remind me later**. The first time, choose the folder the extension was installed from. After that only Chrome's own question about saving changes is left. The extension then restarts by itself and keeps its settings. Kill Switch pauses for a moment during that restart, so keep your VPN on.

## آپدیت

هر بار که کروم باز می‌شود، افزونه نسخهٔ جدید را در گیت‌هاب بررسی می‌کند و پیام «آپدیت» یا «بعداً یادآوری کن» می‌دهد. بار اول پوشهٔ افزونه را انتخاب کنید؛ از آن به بعد فقط اجازهٔ خود کروم برای ذخیرهٔ تغییرات می‌ماند. بعد افزونه خودش دوباره بارگذاری می‌شود و تنظیماتش می‌ماند. کیل سوییچ در آن لحظه مکث می‌کند، پس VPN را روشن نگه دارید.

## What it changes

| Signal | How |
| --- | --- |
| GPS location | `navigator.geolocation` returns a street near the VPN's exit IP |
| Timezone | All local-time methods of `Date`, `Intl` and `Temporal` |
| Language | `navigator.language(s)`, `Intl` and the `Accept-Language` header. Either the language of the IP's country or always English |
| Chinese & Persian fonts | Installed Persian fonts are hidden from font fingerprinting (and Chinese fonts too, unless the exit IP is in a Chinese-speaking region). To the common probes (element and canvas measurement, in page, frames and workers) a hidden font looks like one that was never installed. |

This also holds inside same-origin frames, Web Workers and Shared Workers, and in incognito windows once you allow it.

With an Iranian IP (VPN off), no profile is made from it: sites keep seeing the last location abroad, or a neutral one (UTC, English, no position) if there is none yet.

## Kill Switch rules

Every protected site has rules of its own, which also cover all its subdomains. Change them in the Kill Switch tab, even before you turn protection on, or for all sites in the full page (**Manage all sites and rules**).

| Rule | Default | Effect |
| --- | --- | --- |
| Iran IP Block | On | The site is cut on an Iranian IP |
| Country Lock | No country | The site opens only with an IP of the chosen countries |
| IP whitelist | Empty | With at least one entry, the site opens only with those IPs or ranges |
| IP blacklist | Empty | The site never opens with these IPs or ranges |
| Lock to current IP | Off | When the IP changes, the site stays cut until you accept the new one |
| Check before every opening | Off | The IP is checked each time the site is opened, even if it is already open in a tab |

All rules that are on must pass, and the blacklist always wins. While the IP is unknown, the site is cut. If the connection has both an IPv4 and an IPv6 address, both must pass.

While a protected site is open, the IP is checked about once a second. The zero-leak lock also forces protected sites through your VPN app's local proxy.

The full page also has default rules for newly protected sites, one set of rules for several sites at once, a log of what was cut and why, notifications, the flag of the IP's country on the icon, and export and import. The log stays in the browser and never includes incognito windows.
The **Extensions** tab lists your other extensions, each with a switch. A guarded extension is turned off whenever your IP is Iranian or unconfirmed, and turned back on once it is safe. Chrome gives an extension no way to cut only another extension's network, so the whole extension is disabled instead. Extensions that provide a VPN or proxy are left out, so your VPN keeps running.

## Limits

- Service Workers still see the computer's real timezone, language and fonts. An extension cannot change them. The keyboard layout (`navigator.keyboard.getLayoutMap()`) is also left as it is.
- If a site's security policy only allows its own worker files (`worker-src 'self'`), its workers run unchanged and also see the real values. The alternative would be to break the site or weaken its security.
- Shared Workers are no longer shared between tabs while spoofing is on.
- The font list is matched by name, so it hides the common Persian and Chinese font families, not every possible one.
- A page can still detect an installed font through a stylesheet `@font-face` whose source is `local("Font Name")`, which is not covered. The ordinary measurement probes are.
- A guarded extension is fully disabled and its pages close while it is cut; it takes a few seconds to turn off or back on, and about 15 seconds if the IP cannot be confirmed at all. It may also run for a moment when Chrome starts. If you remove TMT Geo Spoofer while it holds an extension off, turn that extension back on by hand in `chrome://extensions`.
- Without the zero-leak lock, a site that is already open can see a new IP for up to about a second, until the next check. The lock closes that gap for a VPN that drops, but not for a VPN that stays connected and changes its exit IP. A second address in the other IP family (IPv6 beside IPv4) can take about 10 seconds to be noticed.
- IP country databases differ. The one a site uses may name another country than the one shown here.
- It does not hide your IP, and it does not affect other programs.

## Privacy

There is no account, telemetry or server of our own. Settings stay in the browser. The extension contacts only:

- IP lookup: `ipapi.co`, `ipwho.is`, `ipinfo.io`, `reallyfreegeoip.org`, `cloudflare.com`, `1.1.1.1` and its IPv6 address, `api.country.is`, `get.geojs.io`. They see your current IP. With the flag on the icon turned on, one of them is asked about every 10 seconds.
- Updates: `github.com`, each time Chrome starts and when you update.
- Maps: `overpass-api.de`, `overpass.kumi.systems`, `maps.mail.ru`, `api.bigdatacloud.net`. They receive approximate coordinates of the exit IP or the chosen street.

## Credits

Built on TMT's own Kill Switch and on GeoMirror (MIT). Licences of the included parts are in the `licenses/` folder of the download.
