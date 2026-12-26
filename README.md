<div align="center">

# 🏛️ CSWFR Focus Hall

### CSWFR · Study Together

**A cozy 3D reading room where you study side by side with people around the world.**<br>
**یک سالن مطالعه‌ی سه‌بعدی و دنج برای درس خواندن کنار آدم‌هایی از سراسر دنیا**

![HTML5](https://img.shields.io/badge/HTML5-single_file-e9bf7c?style=for-the-badge&logo=html5&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-0.160-8b7cf6?style=for-the-badge&logo=threedotjs&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-face_detection-34d399?style=for-the-badge)
![MQTT](https://img.shields.io/badge/MQTT-serverless-c98f3d?style=for-the-badge&logo=mqtt&logoColor=white)

[🇬🇧 English](#en) &nbsp;•&nbsp; [🇮🇷 فارسی](#fa)

</div>

---

<a id="en"></a>

# 🇬🇧 English

## 📖 Contents

[Overview](#en-overview) · [Features](#en-features) · [Controls](#en-controls) · [Getting started](#en-start) · [Configuration](#en-config) · [Architecture](#en-arch) · [Data & privacy](#en-privacy) · [Troubleshooting](#en-help)

<a id="en-overview"></a>
## ✨ Overview

Focus Hall is a virtual study room in **a single `index.html` file**. There is no backend of your own, no build step and no installation. Open it, pick a character, walk to a chair and start studying. Your timer counts **only while your face is visible** to your camera.

<a id="en-features"></a>
## 🎯 Features

### 🏛️ The 3D world
- Library hall with a reading annex, an exam hall, a personal bookshelf and a fireplace with procedural flames.
- Upper floor **Book Café**, reached by a spiral staircase and open to everyone.
- Windows with a living outdoor world: dawn, noon, golden hour and night.
- Boy or girl avatar in school uniform. Other members appear live in the room.
- **Normal mode**: a lightweight video-meeting grid, selected automatically when WebGL is unavailable.

### ⏱️ Smart study timer
- MediaPipe BlazeFace runs **inside your browser**.
- The timer pauses after about 3 seconds without a face.
- Daily totals follow the **Tehran** time zone.
- The screen is kept awake where the browser supports it.

### 🎥 Camera and screen sharing
| | Camera | Screen |
|---|---|---|
| Low-latency path (WebCodecs) | 384×288 · 15 fps · 140 kbps | 1024×576 · 8 fps · 320 kbps |
| Fallback path (MediaRecorder) | 320×240 · 8 fps · 55 kbps | 960×540 · 4 fps · 150 kbps |

Only one of the two can be active at a time. Video is sent only when someone is watching. It travels peer-to-peer over WebRTC when possible, and through MQTT otherwise. Audio is never captured.

### 🏆 Ranking
- **Daily, weekly** (starts Saturday), **monthly** (Persian calendar) and **all-time** boards.
- Top-three podium, 7-day sparklines, live "studying now" marker and the gap to the person above you.
- A streak counts consecutive days with at least 10 minutes of study.

### 🎲 Snakes & Ladders
- Every **30 minutes** of study earns one die.
- Square 100 must be reached exactly. A win is recorded and your token starts again.
- Die odds are weighted: 1, 2, 3 have 1/9 each; 4, 5, 6 have 2/9 each.

| 🪜 Ladders | 🐍 Snakes |
|---|---|
| 1→38, 4→14, 9→31, 21→42, 28→84, 36→44, 51→67, 71→91, 80→94 | 16→6, 47→26, 49→11, 56→53, 62→19, 64→60, 87→24, 93→73, 95→75, 98→78 |

### 🗓️ Planner
| Tab | What it does |
|---|---|
| **Today** | Hour-by-hour timeline: studied as planned 🟢, missed 🔴, unplanned 🟡, upcoming 🟣 |
| **Tasks** | Tasks with date, start time, duration, subject, list, notes, star, search and reminders |
| **Week** | Planned vs. studied chart, time per subject, printable report |
| **Progress** | Points (10 per hour), leagues, badges and an estimated grade out of 20 per subject |

Leagues per week: Training (under 30 h), Beginner (30 h+), Professional (40 h+), Legendary (50 h+).<br>
Planner streak badges require 4 hours a day. The estimated grade is a simple formula, not an academic prediction.

### 📝 Exam hall
Set 1 to 600 minutes (presets: 15, 30, 60, 90, 120). A wall sign and on-screen clock count down, then a bell rings with a flash and vibration. A running exam survives a page reload.

### 📚 Personal bookshelf
Up to **12 PDF books**. Files are stored in your browser (IndexedDB), are never uploaded, and open in a new tab.

### ☕ Book Café
Order at the bar, take a seat upstairs, and a waiter brings your order after **two minutes**. No real payment is involved.

| Coffee | Tea & More | Fresh Bakes |
|---|---|---|
| Espresso €2.80 | Matcha Latte €4.80 | Butter Croissant €3.20 |
| Americano €3.40 | Masala Chai €3.90 | New York Cheesecake €4.60 |
| Cappuccino €4.20 | Jasmine Tea €3.50 | Chocolate Brownie €3.80 |
| Flat White €4.50 | Hot Chocolate €4.20 | Avocado Toast €6.50 |

### 💫 More
- Reactions with sound: 👋 Hi · 🌅 Good morning · 🙌 Bye · 🌙 Good night
- Progress bars for first load, joining, timer setup, camera, screen, books, café and reconnecting.
- Automatic sign-in on your next visit, and automatic reconnection.
- Progress recovery: on a new device, your study time and dice can be restored from online members who cached them.
- Mobile ready: analog joystick, touch buttons, pinch zoom, landscape layout, hide-UI and fullscreen.

<a id="en-controls"></a>
## 🎮 Controls

| Action | Desktop | Touch |
|---|---|---|
| Move | `W` `A` `S` `D` / arrows | Left joystick |
| Run | Left `Shift` | Push joystick to the edge |
| Look | Click and drag | Drag |
| Sit / stand | `E` | 🪑 button |
| Order at café | `F` | ✋ ACT button |
| Zoom (seated) | Mouse wheel | Pinch |

<a id="en-start"></a>
## 🚀 Getting started

The camera requires **HTTPS or `localhost`**. Opening the file by double-click is not recommended.

```bash
# inside the project folder
python -m http.server 8080
# then open http://localhost:8080
```

To publish, upload `index.html` to any static HTTPS host (GitHub Pages, Netlify, Cloudflare Pages…).

**First visit:** enter a name, a password of at least 8 characters, choose a character and press **Enter the Reading Room**.

An internet connection is required. A recent Chrome or Edge gives the best video path.

<a id="en-config"></a>
## ⚙️ Configuration

All settings live inside `index.html`.

| Constant | Default | Meaning |
|---|---|---|
| `ROOM` | `"CSWFR"` | Room name |
| `APP_NS` | `"focushall-cswfr-k7q2x9"` | MQTT topic namespace; change it for your own deployment |
| `MQTT_BROKERS` | 4 public brokers | Message relays, all connected at once |
| `RTC_ICE` | STUN + public TURN | WebRTC servers |
| `DICE_EVERY` | `1800` s | Study time per die |
| `FACE_GRACE` | `3000` ms | Delay before the timer pauses |
| `CAFE_DELIVERY_DELAY` | `120000` ms | Café delivery time |

Use your own servers without editing the module by adding this **before** it:

```html
<script>
  window.FH_BROKERS = ["wss://your-domain.com:443/mqtt"];
  window.FH_ICE = [{ urls: "turn:your-domain.com:3478", username: "user", credential: "pass" }];
</script>
```

<a id="en-arch"></a>
## 🧩 Architecture

```mermaid
flowchart LR
    A["🖥️ Your browser"] <-->|"presence · positions · profiles · video"| B["📡 MQTT brokers"]
    B <--> C["👥 Other members"]
    A <-.->|"video, peer-to-peer (WebRTC)"| C
    A --> D["🧠 MediaPipe<br/>on-device face detection"]
    A --> E["💾 localStorage<br/>IndexedDB"]
```

| Technology | Role |
|---|---|
| Three.js 0.160 | 3D world, avatars, bloom |
| MediaPipe Tasks Vision 0.10.14 | Face detection |
| MQTT.js 5.10.1 | Real-time messaging over WebSocket |
| WebCodecs / MediaRecorder / WebRTC | Video |
| Web Crypto | Password hashing, AES-GCM video packets |
| Web Worker | Network timers that keep running in background tabs |

<a id="en-privacy"></a>
## 🔐 Data, privacy and known limitations

**Stored in your browser:** login, study statistics, cached profiles of other members, planner, bookshelf, exam and view mode.<br>
**Sent to others:** name, position, study status and statistics, reactions, and camera or screen only while you share it.<br>
**Never sent:** face detection frames and PDF files.

> [!WARNING]
> This project suits friendly study groups. It is not designed to protect sensitive data.

- The password is saved **as plain text** in `localStorage`. Do not reuse an important password.
- The account ID is a SHA-256 hash of the **password only**. Two people with the same password share one account. The ID is visible to other members, so weak passwords can be guessed.
- Public MQTT brokers are open to anyone. The video key is derived from values in the source code, so it does not keep video private.
- Statistics are computed on each device and can be altered.
- The ranking includes only members whose profiles your browser has received.
- Public brokers and the public TURN server have no uptime guarantee.

<a id="en-help"></a>
## 🛠️ Troubleshooting

| Problem | Try |
|---|---|
| Camera does not start | Use HTTPS or localhost and allow camera access |
| Timer is paused | Face the camera in good light |
| Cannot reach the server | Check your network or VPN, or use your own broker |
| 3D is slow or missing | Switch to **Normal** mode |
| A saved PDF is unavailable | Browser data was cleared; add the file again |

---

<a id="fa"></a>

<div dir="rtl">

# 🇮🇷 فارسی

## 📖 فهرست

[معرفی](#fa-overview) · [امکانات](#fa-features) · [کنترل‌ها](#fa-controls) · [راه‌اندازی](#fa-start) · [تنظیمات](#fa-config) · [معماری](#fa-arch) · [داده و حریم خصوصی](#fa-privacy) · [رفع مشکل](#fa-help)

<a id="fa-overview"></a>
## ✨ معرفی

‏Focus Hall یک سالن مطالعه‌ی مجازی است که تمام آن در **یک فایل `index.html`** قرار دارد. نه سرور اختصاصی لازم دارد، نه مرحله‌ی build و نه نصب. صفحه را باز کنید، شخصیت خود را انتخاب کنید، روی یک صندلی بنشینید و درس را شروع کنید. تایمر **فقط وقتی چهره‌ی شما جلوی دوربین است** جلو می‌رود.

<a id="fa-features"></a>
## 🎯 امکانات

### 🏛️ دنیای سه‌بعدی
- تالار کتابخانه با بخش مطالعه‌ی جانبی، سالن امتحان، قفسه‌ی کتاب شخصی و شومینه با شعله‌ی زنده
- **کافه کتاب** در طبقه‌ی بالا با پلکان مارپیچ، باز برای همه
- پنجره‌هایی با منظره‌ی زنده: سپیده‌دم، ظهر، غروب طلایی و شب
- آواتار دختر یا پسر با لباس مدرسه و نمایش زنده‌ی بقیه‌ی اعضا
- **حالت Normal:** نمای سبک شبیه جلسه‌ی ویدیویی که در نبود WebGL خودکار فعال می‌شود

### ⏱️ تایمر هوشمند
- تشخیص چهره با MediaPipe **داخل مرورگر خودتان** انجام می‌شود
- اگر حدود ۳ ثانیه چهره‌ای دیده نشود، تایمر متوقف می‌شود
- آمار روزانه بر اساس ساعت **تهران** ثبت می‌شود
- در مرورگرهای پشتیبان، صفحه خاموش نمی‌شود

### 🎥 اشتراک دوربین و صفحه

| مسیر ارسال | دوربین | صفحه |
|---|---|---|
| کم‌تأخیر (WebCodecs) | ‏384×288 · ‏15fps · ‏140kbps | ‏1024×576 · ‏8fps · ‏320kbps |
| جایگزین (MediaRecorder) | ‏320×240 · ‏8fps · ‏55kbps | ‏960×540 · ‏4fps · ‏150kbps |

در هر لحظه فقط یکی از این دو فعال است. ویدیو فقط وقتی ارسال می‌شود که کسی تماشا کند. در صورت امکان مستقیم (WebRTC) و در غیر این صورت از طریق MQTT فرستاده می‌شود. صدا هرگز ضبط نمی‌شود.

### 🏆 رتبه‌بندی
- جدول **روزانه**، **هفتگی** (از شنبه)، **ماهانه** (تقویم شمسی) و **کل**
- سکوی سه نفر برتر، نمودار کوچک ۷ روز اخیر، نشان «در حال مطالعه» و فاصله تا نفر بالاتر
- استمرار یعنی روزهای پشت‌سرهم با حداقل ۱۰ دقیقه مطالعه

### 🎲 مار و پله
- هر **۳۰ دقیقه** مطالعه یک تاس جایزه دارد
- باید دقیقاً به خانه‌ی ۱۰۰ برسید؛ برد ثبت می‌شود و مهره از اول شروع می‌کند
- احتمال تاس برابر نیست: عددهای ۱ تا ۳ هر کدام ۱/۹ و عددهای ۴ تا ۶ هر کدام ۲/۹
- جای نردبان‌ها و مارها در جدول [بخش انگلیسی](#en-features) آمده است

### 🗓️ برنامه‌ریز

| بخش | کاربرد |
|---|---|
| **Today** | خط زمانی ساعت‌به‌ساعت: طبق برنامه 🟢، از دست رفته 🔴، بدون برنامه 🟡، پیش رو 🟣 |
| **Tasks** | کار با تاریخ، ساعت شروع، مدت، درس، فهرست، یادداشت، ستاره، جستجو و یادآور |
| **Week** | نمودار برنامه در برابر عملکرد، زمان هر درس و گزارش قابل چاپ |
| **Progress** | امتیاز (هر ساعت ۱۰ امتیاز)، لیگ، نشان‌ها و نمره‌ی تخمینی از ۲۰ |

لیگ هفتگی: Training (کمتر از ۳۰ ساعت)، Beginner (از ۳۰)، Professional (از ۴۰) و Legendary (از ۵۰ ساعت).
نشان‌های استمرارِ برنامه‌ریز روزی ۴ ساعت مطالعه می‌خواهند. نمره‌ی تخمینی یک فرمول ساده است، نه پیش‌بینی علمی.

### 📝 سالن امتحان
مدت امتحان از ۱ تا ۶۰۰ دقیقه است (دکمه‌های آماده: ۱۵، ۳۰، ۶۰، ۹۰ و ۱۲۰). تابلو و ساعت روی صفحه شمارش معکوس می‌کنند و در پایان، زنگ با فلاش و لرزش به صدا درمی‌آید. امتحان با بارگذاری دوباره‌ی صفحه از بین نمی‌رود.

### 📚 قفسه‌ی کتاب شخصی
حداکثر **۱۲ کتاب PDF**. فایل‌ها داخل مرورگر (IndexedDB) می‌مانند، آپلود نمی‌شوند و در برگه‌ی جدید باز می‌شوند.

### ☕ کافه کتاب
از پیشخوان سفارش دهید، در طبقه‌ی بالا بنشینید و **دو دقیقه** بعد گارسون سفارش را می‌آورد. پرداخت واقعی در کار نیست. منو شامل قهوه، چای و شیرینی است و قیمت‌ها در [بخش انگلیسی](#en-features) آمده‌اند.

### 💫 امکانات دیگر
- واکنش‌های صدادار: 👋 سلام · 🌅 صبح بخیر · 🙌 خداحافظ · 🌙 شب بخیر
- نوار پیشرفت برای بارگذاری اولیه، ورود، تایمر، دوربین، صفحه، کتاب، کافه و اتصال دوباره
- ورود خودکار در دفعه‌ی بعد و اتصال دوباره‌ی خودکار
- بازیابی پیشرفت: در دستگاه جدید، زمان مطالعه و تاس‌ها می‌توانند از حافظه‌ی اعضای آنلاین برگردند
- سازگار با موبایل: جوی‌استیک، دکمه‌های لمسی، زوم با دو انگشت، حالت افقی، مخفی کردن رابط و تمام‌صفحه

<a id="fa-controls"></a>
## 🎮 کنترل‌ها

| کار | کامپیوتر | لمسی |
|---|---|---|
| حرکت | `W` `A` `S` `D` یا کلیدهای جهت | جوی‌استیک چپ |
| دویدن | `Shift` چپ | کشیدن جوی‌استیک تا لبه |
| نگاه کردن | کلیک و کشیدن | کشیدن انگشت |
| نشستن و برخاستن | `E` | دکمه‌ی 🪑 |
| سفارش در کافه | `F` | دکمه‌ی ✋ |
| زوم (حالت نشسته) | چرخ ماوس | دو انگشت |

<a id="fa-start"></a>
## 🚀 راه‌اندازی

دوربین فقط روی **HTTPS یا `localhost`** کار می‌کند. باز کردن فایل با دوبار کلیک توصیه نمی‌شود.

<div dir="ltr">

```bash
python -m http.server 8080
# http://localhost:8080
```

</div>

برای انتشار، `index.html` را روی هر میزبان استاتیک با HTTPS بگذارید (GitHub Pages، ‏Netlify، ‏Cloudflare Pages و مانند آن).

**اولین ورود:** نام و رمزی با حداقل ۸ کاراکتر وارد کنید، شخصیت را انتخاب کنید و دکمه‌ی **Enter the Reading Room** را بزنید. اتصال اینترنت لازم است و نسخه‌های جدید Chrome و Edge بهترین کیفیت ویدیو را می‌دهند.

<a id="fa-config"></a>
## ⚙️ تنظیمات

| ثابت | پیش‌فرض | توضیح |
|---|---|---|
| `ROOM` | `"CSWFR"` | نام اتاق |
| `APP_NS` | `"focushall-cswfr-k7q2x9"` | فضای نام MQTT؛ برای نسخه‌ی خودتان عوضش کنید |
| `MQTT_BROKERS` | ۴ سرور عمومی | واسطه‌های پیام که همزمان متصل می‌شوند |
| `RTC_ICE` | ‏STUN و TURN عمومی | سرورهای WebRTC |
| `DICE_EVERY` | ۱۸۰۰ ثانیه | زمان لازم برای هر تاس |
| `FACE_GRACE` | ۳۰۰۰ میلی‌ثانیه | مهلت پیش از توقف تایمر |
| `CAFE_DELIVERY_DELAY` | ۱۲۰۰۰۰ میلی‌ثانیه | زمان تحویل سفارش |

برای استفاده از سرورهای خودتان می‌توانید `window.FH_BROKERS` و `window.FH_ICE` را پیش از اسکریپت اصلی تعریف کنید ([نمونه‌ی کد](#en-config)).

<a id="fa-arch"></a>
## 🧩 معماری

| فناوری | نقش |
|---|---|
| Three.js 0.160 | دنیای سه‌بعدی، آواتارها و افکت نور |
| MediaPipe 0.10.14 | تشخیص چهره روی دستگاه |
| MQTT.js 5.10.1 | پیام‌رسانی لحظه‌ای روی WebSocket |
| WebCodecs / MediaRecorder / WebRTC | ویدیو |
| Web Crypto | هش رمز و رمزنگاری بسته‌های ویدیو |
| Web Worker | تایمرهای شبکه که در برگه‌ی پس‌زمینه هم کار می‌کنند |

نمودار ارتباطی در [بخش انگلیسی](#en-arch) آمده است.

<a id="fa-privacy"></a>
## 🔐 داده، حریم خصوصی و محدودیت‌ها

**در مرورگر شما ذخیره می‌شود:** اطلاعات ورود، آمار مطالعه، نسخه‌ای از پروفایل دیگران، برنامه، قفسه‌ی کتاب، امتحان و حالت نمایش.

**برای دیگران ارسال می‌شود:** نام، موقعیت، وضعیت و آمار مطالعه، واکنش‌ها، و دوربین یا صفحه فقط هنگام اشتراک.

**هرگز ارسال نمی‌شود:** تصاویر تشخیص چهره و فایل‌های PDF.

> **⚠️ توجه:** این پروژه برای گروه‌های مطالعه‌ی دوستانه مناسب است و برای محافظت از داده‌ی حساس طراحی نشده است.

- رمز عبور **بدون رمزنگاری** در `localStorage` ذخیره می‌شود؛ از رمز مهم خود استفاده نکنید
- شناسه‌ی حساب فقط از **رمز** ساخته می‌شود؛ دو نفر با رمز یکسان یک حساب خواهند داشت. این شناسه برای اعضا قابل مشاهده است، پس رمز ضعیف قابل حدس زدن است
- سرورهای عمومی MQTT برای همه باز هستند و کلید ویدیو از مقادیر داخل کد ساخته می‌شود؛ پس ویدیو خصوصی نیست
- آمار روی هر دستگاه محاسبه می‌شود و قابل دستکاری است
- رتبه‌بندی فقط اعضایی را نشان می‌دهد که پروفایلشان به مرورگر شما رسیده است
- در دسترس بودن سرورهای عمومی تضمینی ندارد

<a id="fa-help"></a>
## 🛠️ رفع مشکل

| مشکل | راه‌حل |
|---|---|
| دوربین روشن نمی‌شود | از HTTPS یا localhost استفاده کنید و دسترسی دوربین را بدهید |
| تایمر متوقف است | در نور مناسب رو به دوربین بنشینید |
| اتصال برقرار نمی‌شود | شبکه یا VPN را بررسی کنید یا سرور خودتان را تنظیم کنید |
| نمای سه‌بعدی کند است | به حالت **Normal** بروید |
| فایل PDF در دسترس نیست | داده‌ی مرورگر پاک شده است؛ فایل را دوباره اضافه کنید |

</div>

---

<div align="center">

**Made for focused minds · ساخته‌شده برای ذهن‌های متمرکز** 🕯️📚

</div>
