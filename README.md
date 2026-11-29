<div align="center">

# 🏛️ Focus Hall

### Study together in a 3D reading room — 100% serverless, hosted free on GitHub Pages
### با هم درس بخوانید، در یک کتابخانهٔ سه‌بعدی — کاملاً بدون سرور، رایگان روی GitHub Pages

<br>

![Serverless](https://img.shields.io/badge/backend-none-8b5cf6?style=for-the-badge)
![GitHub Pages](https://img.shields.io/badge/hosted%20on-GitHub%20Pages-181717?style=for-the-badge&logo=github)
![WebRTC](https://img.shields.io/badge/WebRTC-P2P-0ea5e9?style=for-the-badge&logo=webrtc&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-3D-000000?style=for-the-badge&logo=threedotjs&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Face%20Detection-f59e0b?style=for-the-badge)
![Single file](https://img.shields.io/badge/single-index.html-22c55e?style=for-the-badge)

**[🇬🇧 English](#-english) · [🇮🇷 فارسی](#-فارسی)**

</div>

---

# 🇬🇧 English

## ✨ What is Focus Hall?

Focus Hall is a virtual 3D library where friends walk around, pick a chair, and **study side by side** — each person's camera or screen appears on their own desk monitor. Your study time is tracked **only while your face is visible**, and every 30 minutes of real focus earns you a dice for a Snakes & Ladders race against everyone in the room.

No backend. No database. No monthly bill. The whole app is **one `index.html`**.

## 🎯 Features

| | Feature | Details |
|---|---|---|
| 🧍 | **3D reading room** | Walk with `WASD` / arrow keys, `Shift` to run, drag to look around. Touch D-pad on mobile. |
| 🪑 | **Sit & study** | Walk to a free chair and press `E` (or tap *Sit*). Orbit and zoom while seated. |
| 📷 | **Camera sharing** | Your webcam shows on your desk monitor for everyone in the room (peer-to-peer). |
| 🖥️ | **Screen sharing** | Share a window or screen instead of the camera (the two are mutually exclusive). |
| 🧠 | **Face-presence timer** | MediaPipe face detection runs *locally in your browser*. Time is recorded only while a face is seen (short grace period), and pauses otherwise. |
| 🎲 | **Snakes & Ladders** | 1 dice per 30 min of focused study. Climb ladders, dodge snakes, reach square 100. Moves are synced live to the room. |
| 🏆 | **Leaderboard & Hall of Champions** | See who studied the most — daily and total. |
| ⏱️ | **Exam Hall** | Built-in countdown (15 / 30 / 60 / 90 min or custom up to 600) with an on-screen HUD. |
| 📚 | **Personal bookshelf** | Add PDFs to your own shelf. Files **never leave your device** (stored locally in IndexedDB). |
| 👋 | **Room reactions** | *Hi · Good morning · Bye · Good night* pop up for everyone (rate-limited). |
| 🔁 | **Progress recovery** | New browser or cleared storage? Your stats are restored from online members who have cached your profile. |
| 🔐 | **Name + password identity** | Your password is hashed into a private user ID — same credentials = same account on any device. |

## 🧩 How it works (no server!)

```mermaid
flowchart LR
    subgraph Browser A
        A[index.html<br/>3D room + app logic]
    end
    subgraph Browser B
        B[index.html<br/>3D room + app logic]
    end
    GH[(GitHub Pages<br/>static hosting)]
    MQ[(Public MQTT broker<br/>presence · reactions · profiles)]
    PJ[(PeerJS cloud<br/>WebRTC handshake only)]

    GH -- serves the file --> A
    GH -- serves the file --> B
    A <-- "lightweight room messages" --> MQ
    B <-- "lightweight room messages" --> MQ
    A <-. "handshake" .-> PJ
    B <-. "handshake" .-> PJ
    A <== "🎥 video · screen · positions (P2P WebRTC)" ==> B
```

- **GitHub Pages** only serves the static file.
- A **public MQTT broker** (over secure WebSocket) replaces the old Socket.IO server: it carries tiny messages — who is in the room, study status, reactions, profile sync. Multiple brokers are configured with automatic fail-over.
- **PeerJS cloud** performs the WebRTC handshake. After that, **video, screen and avatar positions flow directly between browsers** (peer-to-peer), never through any server.
- **All your data lives in your browser** (`localStorage` / IndexedDB).

## 🚀 Deploy in 2 minutes

1. **Create** a new public repository on GitHub.
2. **Upload** `index.html` and the empty `.nojekyll` file to the repository root.
3. Go to **Settings → Pages**, choose **Deploy from a branch → `main` → `/ (root)` → Save**.
4. Wait ~1 minute, then open `https://USERNAME.github.io/REPO/`.

> 🔒 GitHub Pages is served over **HTTPS**, which browsers require for camera and screen sharing.

### ⚠️ Do this BEFORE you publish

Open `index.html`, find the line below and change it to your own random string:

```js
const APP_NS = "focushall-cswfr-k7q2x9";   // ← make this unique & private
```

Because the MQTT broker is public, this string acts as your room's *secret address*. Anyone who knows it can send messages to your room — so keep it private and don't reuse the default.

## ⚙️ Configuration

| Setting | Where | Purpose |
|---|---|---|
| `APP_NS` | `index.html` | Private namespace (your room's address on the broker) |
| `MQTT_BROKERS` | `index.html` | List of broker URLs tried in order (fail-over) |
| `ROOM` | `index.html` | Room name shown in the header |
| `iceServers` | `index.html` | STUN/TURN servers used by WebRTC |

## 🎮 Controls

| Action | Desktop | Mobile |
|---|---|---|
| Move | `W A S D` / arrows | On-screen D-pad |
| Run | `Shift` | — |
| Look around | Click & drag | Drag |
| Sit / stand | `E` | *Sit* button |
| Interact / leave Hall of Champions | `F` | Tap |
| Zoom (seated) | Scroll | Pinch |

## 🔐 Privacy & honest limitations

- 🎥 Camera and screen streams are **peer-to-peer** — they don't pass through any server.
- 🧠 Face detection runs **locally**; no frames are uploaded anywhere.
- 📚 PDFs stay on your device.
- 🔑 For auto-login, your name and password are **stored in your own browser's `localStorage`**. Don't use a password you use elsewhere, and don't tick "remember" on shared computers.
- 🌐 There is no server-side authentication: it's built for **friends and study groups**, not for hostile environments. Keep `APP_NS` private.
- 📡 Public MQTT/PeerJS services are free community infrastructure with no uptime guarantee. If one is blocked in your country, edit `MQTT_BROKERS`.
- 🧱 Strict corporate or mobile networks may need a TURN server for video; several public ones are preconfigured.
- 👥 Peer-to-peer video works best for **small groups** (every viewer connects directly to every sharer).

## 🛠️ Tech stack

`Three.js` · `WebRTC` · `PeerJS` · `MQTT.js` · `MediaPipe Tasks Vision` · Vanilla JS · Web Audio · IndexedDB / localStorage — no build step, no framework, no backend.

## 🩺 Troubleshooting

| Problem | Try this |
|---|---|
| "Could not connect to the room server" | A broker may be down or blocked — add another WSS broker to `MQTT_BROKERS`. |
| I can't see others | Everyone must use the **same `APP_NS`** and the same deployed version. |
| Camera / screen not working | Use the `https://` URL and allow browser permissions. |
| Video doesn't connect | Network may block P2P — add a TURN server to `iceServers`. |
| Study timer paused | Your face isn't visible — improve lighting and face the camera. |

---

# 🇮🇷 فارسی

<div dir="rtl">

## ✨ فوکوس‌هال چیست؟

فوکوس‌هال یک **کتابخانهٔ مجازی سه‌بعدی** است؛ دوستانتان واردش می‌شوند، یک صندلی انتخاب می‌کنند و **کنار هم درس می‌خوانند**. دوربین یا صفحهٔ هر نفر روی مانیتور میزِ خودش نمایش داده می‌شود. زمان مطالعه‌تان **فقط وقتی ثبت می‌شود که صورتتان دیده شود** و به ازای هر ۳۰ دقیقه تمرکز واقعی، یک تاس می‌گیرید تا در بازی مار و پله با بقیهٔ اتاق رقابت کنید.

بدون بک‌اند. بدون دیتابیس. بدون هزینهٔ ماهانه. کل برنامه **فقط یک فایل `index.html`** است.

## 🎯 قابلیت‌ها

| | قابلیت | توضیح |
|---|---|---|
| 🧍 | **سالن مطالعهٔ سه‌بعدی** | حرکت با `WASD` یا کلیدهای جهت‌نما، دویدن با `Shift`، چرخاندن دید با کشیدن ماوس. در موبایل با دکمه‌های لمسی. |
| 🪑 | **نشستن و مطالعه** | نزدیک یک صندلی خالی بروید و `E` بزنید (یا دکمهٔ *Sit*). هنگام نشستن می‌توانید دید را بچرخانید و زوم کنید. |
| 📷 | **اشتراک دوربین** | تصویر وب‌کم شما روی مانیتور میزتان برای همهٔ اتاق نمایش داده می‌شود (مستقیم، نظیر‌به‌نظیر). |
| 🖥️ | **اشتراک صفحه** | به‌جای دوربین، صفحه یا پنجره‌تان را نشان دهید (دوربین و صفحه هم‌زمان فعال نمی‌شوند). |
| 🧠 | **تایمر مبتنی بر تشخیص چهره** | تشخیص چهره با MediaPipe *داخل مرورگر خودتان* انجام می‌شود. زمان فقط وقتی ثبت می‌شود که صورت دیده شود و در غیر این صورت متوقف می‌شود. |
| 🎲 | **مار و پله** | به ازای هر ۳۰ دقیقه مطالعهٔ متمرکز، یک تاس. از نردبان بالا بروید، از مارها فرار کنید و به خانهٔ ۱۰۰ برسید. حرکت‌ها زنده بین اعضا هماهنگ می‌شود. |
| 🏆 | **جدول رتبه‌بندی و تالار قهرمانان** | ببینید چه کسی بیشتر درس خوانده — روزانه و مجموع. |
| ⏱️ | **سالن امتحان** | شمارندهٔ معکوس داخلی (۱۵ / ۳۰ / ۶۰ / ۹۰ دقیقه یا دلخواه تا ۶۰۰ دقیقه) با نمایشگر روی صفحه. |
| 📚 | **قفسهٔ کتاب شخصی** | PDF‌هایتان را به قفسه اضافه کنید. فایل‌ها **هرگز از دستگاهتان خارج نمی‌شوند** (در IndexedDB مرورگر ذخیره می‌شوند). |
| 👋 | **واکنش‌های اتاق** | «Hi، Good morning، Bye، Good night» برای همه نمایش داده می‌شود (با محدودیت نرخ ارسال). |
| 🔁 | **بازیابی پیشرفت** | مرورگر عوض کردید یا اطلاعاتش پاک شد؟ آمار شما از اعضای آنلاینی که نسخهٔ پروفایلتان را دارند بازیابی می‌شود. |
| 🔐 | **هویت با نام و رمز عبور** | رمز شما به یک شناسهٔ خصوصی هش می‌شود — نام و رمز یکسان یعنی همان حساب، روی هر دستگاه. |

## 🧩 چطور بدون سرور کار می‌کند؟

```mermaid
flowchart LR
    GH[(GitHub Pages<br/>میزبانی فایل ثابت)]
    MQ[(بروکر عمومی MQTT<br/>حضور · واکنش · پروفایل)]
    PJ[(PeerJS Cloud<br/>فقط دست‌دهی WebRTC)]
    A[مرورگر الف]
    B[مرورگر ب]

    GH --> A
    GH --> B
    A <--> MQ
    B <--> MQ
    A -.-> PJ
    B -.-> PJ
    A <==> |"ویدیو · صفحه · موقعیت (P2P)"| B
```

- **GitHub Pages** فقط همان یک فایل را تحویل می‌دهد.
- یک **بروکر عمومی MQTT** (روی WebSocket امن) جای سرور Socket.IO قبلی را می‌گیرد و پیام‌های بسیار سبک را جابه‌جا می‌کند: چه کسی در اتاق است، وضعیت مطالعه، واکنش‌ها و همگام‌سازی پروفایل. چند بروکر با جایگزینی خودکار تنظیم شده است.
- **PeerJS Cloud** فقط مرحلهٔ دست‌دهی WebRTC را انجام می‌دهد. از آن به بعد **ویدیو، صفحه و موقعیت آواتارها مستقیم بین مرورگرها** (نظیر‌به‌نظیر) رد و بدل می‌شود و از هیچ سروری نمی‌گذرد.
- **همهٔ داده‌هایتان در مرورگر خودتان** می‌ماند (`localStorage` و IndexedDB).

## 🚀 انتشار در ۲ دقیقه

1. در GitHub یک repository **عمومی** بسازید.
2. فایل `index.html` و فایل خالی `.nojekyll` را در ریشهٔ repo **آپلود** کنید.
3. به **Settings ← Pages** بروید و **Deploy from a branch ← `main` ← `/ (root)` ← Save** را انتخاب کنید.
4. حدود یک دقیقه صبر کنید و `https://USERNAME.github.io/REPO/` را باز کنید.

> 🔒 GitHub Pages با **HTTPS** سرو می‌شود و مرورگرها برای دوربین و اشتراک صفحه همین را لازم دارند.

### ⚠️ حتماً قبل از انتشار این کار را بکنید

فایل `index.html` را باز کنید، خط زیر را پیدا کنید و مقدارش را به یک رشتهٔ تصادفی و مخصوص خودتان تغییر دهید:

</div>

```js
const APP_NS = "focushall-cswfr-k7q2x9";   // ← make this unique & private
```

<div dir="rtl">

چون بروکر MQTT عمومی است، این رشته نقش «آدرس مخفی» اتاق شما را دارد. هر کس آن را بداند می‌تواند به اتاق پیام بفرستد؛ پس آن را خصوصی نگه دارید و از مقدار پیش‌فرض استفاده نکنید.

## ⚙️ تنظیمات

| تنظیم | محل | کاربرد |
|---|---|---|
| `APP_NS` | `index.html` | فضای‌نام خصوصی (آدرس اتاق شما روی بروکر) |
| `MQTT_BROKERS` | `index.html` | فهرست آدرس بروکرها که به‌ترتیب امتحان می‌شوند |
| `ROOM` | `index.html` | نام اتاق که بالای صفحه نمایش داده می‌شود |
| `iceServers` | `index.html` | سرورهای STUN/TURN برای WebRTC |

## 🎮 کنترل‌ها

| کار | دسکتاپ | موبایل |
|---|---|---|
| حرکت | `W A S D` / کلیدهای جهت‌نما | دکمه‌های روی صفحه |
| دویدن | `Shift` | — |
| چرخاندن دید | کلیک و کشیدن | کشیدن با انگشت |
| نشستن / برخاستن | `E` | دکمهٔ *Sit* |
| تعامل / خروج از تالار قهرمانان | `F` | لمس |
| زوم (هنگام نشستن) | اسکرول | دو انگشت |

## 🔐 حریم خصوصی و محدودیت‌ها (صادقانه)

- 🎥 تصویر دوربین و صفحه **نظیر‌به‌نظیر** است و از هیچ سروری عبور نمی‌کند.
- 🧠 تشخیص چهره **کاملاً محلی** انجام می‌شود؛ هیچ تصویری جایی آپلود نمی‌شود.
- 📚 فایل‌های PDF روی دستگاه خودتان می‌مانند.
- 🔑 برای ورود خودکار، نام و رمز عبورتان در **`localStorage` مرورگر خودتان** ذخیره می‌شود. رمزی که جای دیگر استفاده می‌کنید را اینجا نگذارید و روی کامپیوترهای مشترک از این قابلیت استفاده نکنید.
- 🌐 احراز هویت سمت سرور وجود ندارد: این پروژه برای **دوستان و گروه‌های مطالعه** ساخته شده، نه محیط‌های خصمانه. `APP_NS` را خصوصی نگه دارید.
- 📡 سرویس‌های عمومی MQTT و PeerJS زیرساخت رایگان جامعه‌اند و تضمین پایداری ندارند. اگر در کشور شما یکی مسدود بود، `MQTT_BROKERS` را ویرایش کنید.
- 🧱 در شبکه‌های سخت‌گیر (سازمانی یا بعضی اینترنت‌های موبایل) ممکن است برای ویدیو به TURN نیاز باشد؛ چند سرور عمومی از قبل تنظیم شده است.
- 👥 ویدیوی نظیر‌به‌نظیر برای **گروه‌های کوچک** بهترین کارایی را دارد (هر بیننده مستقیم به هر اشتراک‌گذار وصل می‌شود).

## 🛠️ فناوری‌ها

`Three.js` · `WebRTC` · `PeerJS` · `MQTT.js` · `MediaPipe Tasks Vision` · جاوااسکریپت خالص · Web Audio · IndexedDB / localStorage — بدون build، بدون فریم‌ورک، بدون بک‌اند.

## 🩺 رفع اشکال

| مشکل | راه‌حل |
|---|---|
| «Could not connect to the room server» | احتمالاً بروکر قطع یا مسدود است — یک بروکر WSS دیگر به `MQTT_BROKERS` اضافه کنید. |
| بقیه را نمی‌بینم | همه باید **`APP_NS` یکسان** و همان نسخهٔ منتشرشده را داشته باشند. |
| دوربین / صفحه کار نمی‌کند | از آدرس `https://` استفاده کنید و مجوزهای مرورگر را بدهید. |
| ویدیو وصل نمی‌شود | شاید شبکه P2P را مسدود کرده — یک سرور TURN به `iceServers` اضافه کنید. |
| تایمر مطالعه متوقف شده | صورتتان دیده نمی‌شود — نور را بهتر کنید و رو به دوربین بنشینید. |

</div>

---

<div align="center">

**Made for focus. Built with zero servers. 📖✨**

**ساخته‌شده برای تمرکز. با صفر سرور. 📖✨**

</div>
