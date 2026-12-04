# Privacy Policy — سەڵاتی (Sallaty)

**Last updated: 4 December 2026**

> Published at <https://zorino96.github.io/sallaty/>, from `docs/index.html`.
> Keep the two in step: this file is the readable source, that one is what the
> stores and users actually see.

Sallaty (سەڵاتی) is a prayer-times, Qur'an and adhkar app. This policy explains
what the app does and does not do with your information.

---

## کورتەی کوردی

**ئێمە هیچ زانیارییەکی کەسیت کۆناکەینەوە.**

- هیچ هەژمارێک (account) پێویست نییە.
- هیچ سێرڤەرێکی ئێمە نییە — هەڵبژاردە و تۆمارەکانت تەنها لەناو مۆبایلەکەی خۆتدا دەمێننەوە.
- شوێنەکەت بۆ دیاریکردنی کاتی نوێژ و ئاراستەی قیبلە لەناو مۆبایلەکەدا بەکاردێت، و ناگاتە لای ئێمە. کاتێک پەڕەی مزگەوتە نزیکەکان دەکەیتەوە، کۆردیناتەکان دەنێردرێن بۆ سێرڤەرەکانی OpenStreetMap بۆ دۆزینەوەی مزگەوت. وەشانە کۆنەکان (ئەندرۆید تا 1.0.8 و ئایفۆن تا 1.0.5) بۆ دۆزینەوەی ناوی شار دەینێرن بۆ BigDataCloud.
- ئەگەر ئەپەکە بسڕیتەوە، هەموو زانیارییەکان لەگەڵیدا دەسڕێنەوە.
- ئەپەکە **هیچ ڕیکلامێک پیشان نادات** و هیچ ناسنامەیەکی ڕیکلامی ئامێرەکەت
  بەکارناهێنێت.

## ملخّص بالعربية

**نحن لا نجمع أي بيانات شخصية عنك.**

- لا يتطلّب أي حساب.
- لا نملك أي خادم — تبقى اختياراتك وسجلاتك على هاتفك فقط.
- يُستخدم موقعك داخل الهاتف لتحديد أوقات الصلاة واتجاه القبلة، ولا يصل إلينا. عند فتح صفحة المساجد القريبة تُرسل الإحداثيات إلى خوادم OpenStreetMap للبحث عن المساجد. الإصدارات الأقدم (أندرويد حتى 1.0.8 وآيفون حتى 1.0.5) ترسلها أيضاً إلى BigDataCloud لمعرفة اسم المدينة.
- عند حذف التطبيق تُحذف جميع البيانات معه.
- **لا يعرض التطبيق أي إعلانات**، ولا يستخدم معرّف الإعلان الخاص بجهازك.

---

## 1. Information we collect

**We do not collect any personal data.** Sallaty has no user accounts, no
analytics, no advertising, and no backend server operated by us. We cannot see
who you are or how you use the app. Sections 3 and 5 list the requests the app
makes to other services.

## 2. Information stored on your device

The following stays **only on your device** (in the app's local storage) and is
never transmitted to us:

| Data | Purpose |
|---|---|
| Chosen city / last known coordinates | Calculating prayer times and qibla direction |
| Language, theme, adhan sound, notification settings | Remembering your preferences |
| Qur'an bookmarks and last-read position | Resuming your reading |
| Dhikr counters and congregation-prayer log | Your personal tracking |

Deleting the app deletes all of this.

## 3. Location

If you grant location permission, the app uses your location to pick the nearest
city's official prayer times and to compute the qibla bearing. This happens on
the device, and **we never receive your location**. From version 1.0.8 the
Android app asks only for approximate location.

Your location does leave the device in these cases:

- **Nearby mosques.** Opening that screen sends your coordinates to public
  OpenStreetMap search servers (overpass-api.de, overpass.kumi.systems,
  overpass.openstreetmap.fr) to list the mosques around you.
- **Maps links.** If you choose to open a mosque or a search in Google Maps or
  Apple Maps, the location is passed to that app, under its own privacy policy.
- **City name, older versions only.** Android versions up to 1.0.8 and iPhone
  versions up to 1.0.5 send your coordinates to BigDataCloud
  (api.bigdatacloud.net) to look up the city name. Newer versions work this out
  on the device.

No name, account or advertising identifier is attached to these requests. As
with any internet request, the receiving service can see your IP address. You
may refuse the permission and choose your city manually instead.

## 4. Notifications and alarms

The app schedules local alarms so the adhan sounds at each prayer time, including
when the screen is off. These are local device alarms; no push service and no
network connection is involved.

## 5. Network use

Prayer times for the supported cities, the Qur'an text, translations and adhan
audio are bundled inside the app, so its main features work offline. When a
connection is available the app may also:

- contact **amozhgary.tv** to refresh official prayer times;
- download fonts from **Google Fonts** and **jsDelivr**;
- on Android, ask **Google Play** whether a newer version is available;
- make the location requests described in section 3.

These services can see your IP address, as with any internet request.

## 6. Advertising

**Sallaty shows no adverts.**

Earlier versions carried a single banner supplied by Google AdMob. It was
removed at the request of the people who use the app, who felt that taking
advertising revenue from a religious app was not right. The AdMob SDK is no
longer bundled, the app never reads your device's advertising identifier, and
no advertising network receives anything from it.

We use **no analytics and no other tracking SDKs** either. Sallaty has no
revenue model: it is given away.

## 7. Children

The app is rated 4+ on the App Store and for ages 13 and over on Google Play.
It is not directed at children under 13 and we do not knowingly collect
information from them.

## 8. Content attribution

- Official prayer times: **amozhgary.tv**
- Kurdish translation: *Tafsiri Asan* — Burhan Muhammad-Amin
- Uthmani Qur'an text: **Tanzil.net**
- Adhan recordings: *The Adhan* — Aaqib Azeez (CC BY-SA 4.0, Wikimedia Commons);
  *Adhan al-Fajr* — Fouad Adan (Public Domain Mark 1.0, archive.org)

## 9. Changes

If this policy changes, the updated version will be published at this same
address with a new "Last updated" date.

## 10. Contact

Questions about this policy: **zorinonsd@gmail.com**
