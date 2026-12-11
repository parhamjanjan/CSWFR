<div align="center">
 
# 🏛️ CSWFR Focus Hall
### Study Together, in a 3D Library · درس بخوانیم، با هم، در یک کتابخانه‌ی سه‌بعدی
 
*A serverless, single-file, multiplayer 3D study room — with live camera, screen sharing, study-time tracking, an exam hall, a personal bookshelf, and a Snakes & Ladders game that unlocks a hidden floor.*
 
*یک اتاق مطالعه‌ی سه‌بعدی و چندنفره، بدون سرور و در یک فایل — با دوربین و اشتراک صفحه، ثبت زمان مطالعه، سالن آزمون، قفسه‌ی کتاب شخصی و بازی مار و پله که یک طبقه‌ی مخفی را باز می‌کند.*
 
<br>
 
![Single File](https://img.shields.io/badge/Single%20File-HTML-e9bf7c?style=for-the-badge&logo=html5&logoColor=white)
![Three.js](https://img.shields.io/badge/3D-Three.js-8b7cf6?style=for-the-badge&logo=threedotjs&logoColor=white)
![Transport](https://img.shields.io/badge/Transport-WebSocket%20%2F%20MQTT-34d399?style=for-the-badge)
![No WebRTC](https://img.shields.io/badge/WebRTC-Not%20Needed-fb5470?style=for-the-badge)
![Serverless](https://img.shields.io/badge/Backend-Serverless-c98f3d?style=for-the-badge)
 
**[English](#-english) · [فارسی](#-فارسی)**
 
</div>
 
---
 
<a id="-english"></a>
 
# 🇬🇧 English
 
## 📑 Table of Contents
 
1. [What is Focus Hall?](#1-what-is-focus-hall)
2. [Feature Overview](#2-feature-overview)
3. [Quick Start](#3-quick-start)
4. [How to Use](#4-how-to-use)
5. [Architecture](#5-architecture)
6. [The Socket-Only Video Pipeline](#6-the-socket-only-video-pipeline)
7. [Data Usage & Optimisation](#7-data-usage--optimisation)
8. [Study Tracking & Face Presence](#8-study-tracking--face-presence)
9. [Snakes & Ladders and the Upper Floor](#9-snakes--ladders-and-the-upper-floor)
10. [Exam Hall & Personal Bookshelf](#10-exam-hall--personal-bookshelf)
11. [Accounts, Progress & Recovery](#11-accounts-progress--recovery)
12. [Configuration Reference](#12-configuration-reference)
13. [Running Your Own Broker (Recommended)](#13-running-your-own-broker-recommended)
14. [Privacy & Security Notes](#14-privacy--security-notes)
15. [Browser Support](#15-browser-support)
16. [Troubleshooting](#16-troubleshooting)
17. [Project Structure & Tech Stack](#17-project-structure--tech-stack)
 
---
 
## 1. What is Focus Hall?
 
**Focus Hall** is a virtual 3D reading room where people study *together*. You walk around a grand library as an avatar, sit at a desk, switch your camera or screen on, and your presence — and your **verified study time** — is visible to everyone in the room. It is entirely **serverless**: the whole app is one HTML file you can host on any static host (GitHub Pages, Netlify, Cloudflare Pages, an S3 bucket…).
 
This edition has been re-engineered for **hostile networks** (mobile operators and ISPs that block UDP, STUN/TURN, or WebRTC): **every byte travels over a single WebSocket (TCP / TLS)** — presence, positions, chat-like events, **and even video**.
 
> 🎯 **Design goal:** stability first. A delay of 5–10 seconds on video is acceptable; a dropped connection is not.
 
---
 
## 2. Feature Overview
 
### 🌍 3D World
| | |
|---|---|
| 🏛️ **Grand library hall** | Hand-built Three.js scene: PBR materials, procedural textures, bloom, ACES tone-mapping, reflective surfaces, instanced book spines (128 unique designs with readable titles/authors). |
| 🪑 **Seats with desk monitors** | Sit at a chair and your **screen appears on your desk monitor**. |
| 🌳 **Props & atmosphere** | Furniture, rugs, windows, paintings, a wall clock, a front sign, procedural trees and foliage. |
| 🧍 **Avatars** | Detailed male / female avatars with floating name tags, live study timer, and a camera “panel” when the camera is on. |
| 🏃 **Movement** | Walk (WASD), look around (drag / pointer-lock), sit/stand (**E**), stairs and multiple levels. |
| 📱 **Adaptive rendering** | Automatic pixel-ratio scaling keeps the frame time stable on laptops and integrated GPUs; phones use a lighter profile (1.5× pixel cap, smaller shadow map, 2× MSAA). |
| 🕹️ **Mobile-first controls** | Floating analog joystick, right-thumb action buttons, multi-touch look, pinch-zoom, haptic feedback, screen wake-lock while studying. |
| 🪟 **Compact landscape UI** | In landscape the interface shrinks to icon-only: slim header, timer pill, collapsible participants list, auto-fading status messages, side-sheet panels, and a one-tap **Hide UI** immersive mode. |
| 🔊 **Procedural audio** | Oscillator-based sounds (bells, piano notes, ambient drones) — no audio files are downloaded. |
 
### 👥 Multiplayer (all over WebSocket)
| | |
|---|---|
| 🧭 **Presence** | Heartbeat-based member list with automatic expiry of dead clients. |
| 📍 **Position sync** | Compact messages sent **only when you move** (plus a 3-second keep-alive). |
| 📹 **Camera sharing** | Live camera on your avatar’s face panel. |
| 🖥️ **Screen sharing** | Your screen on your desk monitor (you must be seated). Camera and screen are mutually exclusive. |
| 👋 **Reactions** | One-click **Hi / Good morning / Bye / Good night** with emoji pop-ups and a soft chime. |
| 🏆 **Leaderboard** | Live ranking of daily/total study time and game progress. |
| 🔁 **Progress recovery** | Lost your local data? Online members who cached your profile restore it for you. |
 
### 📚 Study Tools
| | |
|---|---|
| ⏱️ **Verified study timer** | Counts only while a **face is detected** (on-device AI, nothing is uploaded). |
| 📅 **Daily statistics** | Per-day totals using the **Asia/Tehran** calendar day. |
| 🎲 **Snakes & Ladders** | Earn one dice roll for every **30 minutes** of verified study. |
| 🗝️ **Hidden upper floor** | A sealed floor, a hall of champions, and a mystery to solve. |
| 📝 **Exam Hall** | Pick 1–600 minutes (with presets), a LED countdown sign and an end-of-exam bell. |
| 📖 **Personal bookshelf** | Attach your own PDFs to shelf slots; stored **locally in IndexedDB**, never uploaded. |
 
### 🔐 Accounts without a server
- Name + password (≥ 8 chars). The password is hashed (**SHA-256**) in the browser; the hash is your account ID.
- **Auto-login** on the next visit (stored locally), with a safe “skip once” after leaving the room.
 
---
 
## 3. Quick Start
 
### Option A — Just open it
1. Put `focus-hall-socket.html` on any **HTTPS** static host (camera & screen capture require a secure context).
2. Open the URL, enter a name and a password, pick an avatar, click **Enter the Reading Room**.
 
### Option B — Local test
```bash
# any static server works
npx serve .
# or
python3 -m http.server 8080
```
Open `http://localhost:8080/focus-hall-socket.html` (localhost counts as secure for camera access).
 
### Before you publish — change these
```js
const ROOM   = "CSWFR";                     // room name
const APP_NS = "focushall-cswfr-k7q2x9";    // ← make this a long, private, random string!
```
`APP_NS` isolates your rooms on the shared broker **and** is the source of the video-encryption key. Never leave the default.
 
---
 
## 4. How to Use
 
### Controls
| Action | Desktop | Mobile |
|---|---|---|
| Move | `W A S D` | **analog floating joystick** (left thumb; push to the outer ring to run) |
| Look | Click & drag / pointer-lock | Drag with any free finger (multi-touch aware) |
| Sit / Stand | `E` or the **Sit** button | big **Sit/Stand** thumb button |
| Interact / leave special areas | `F` | **✋ Act** thumb button |
| Zoom (while seated) | Mouse wheel | **Pinch** with two fingers |
| Hide the interface | **Hide UI** | **Hide UI** (tap ☰ to bring it back) |
| Fullscreen | **Fullscreen** | **Fullscreen** |
| Share camera | **Share Camera** | same |
| Share screen *(must be seated)* | **Share Screen** | same |
| Start/stop study | **Study** button | same |
| Reactions | 😀 menu | same |
| Leave | **Leave** button | same |
 
### Typical session
1. Join → walk to a free chair → press **E**.
2. Click **Study** → allow the camera (used locally for face presence).
3. Optionally **Share Screen** or **Share Camera** so others see you (they will see it ~4–7 s later).
4. Study. Every 30 verified minutes gives you one dice roll in the **Snakes & Ladders** tab.
5. Visit the **Exam Hall** for timed sessions, or the **bookshelf** to open your PDFs.
 
---
 
## 5. Architecture
 
```mermaid
flowchart LR
    subgraph Browser A
        A1[Three.js world]
        A2[MediaRecorder<br/>2-second segments]
        A3[MQTT client<br/>WebSocket / TLS]
    end
    subgraph Relay
        B[(MQTT broker<br/>wss :443)]
    end
    subgraph Browser B
        C3[MQTT client<br/>WebSocket / TLS]
        C2[Segment player<br/>→ canvas.captureStream]
        C1[Three.js world]
    end
    A2 --> A3
    A1 <--> A3
    A3 <-->|TCP| B
    B <-->|TCP| C3
    C3 --> C2 --> C1
```
 
There is **no peer-to-peer link, no UDP, no STUN/TURN, no PeerJS cloud**. The broker is a dumb relay: it never needs to understand your data.
 
### Topics
| Topic | Purpose | QoS |
|---|---|---|
| `<ns>/<room>/m` | Membership heartbeat, reactions, study-profile sync | 0 / 1 |
| `<ns>/<room>/p` | Avatar positions | 0 |
| `<ns>/<room>/v/<memberId>` | Video segments of one member | 0 |
| `<ns>/<room>/d/<memberId>` | Direct messages (progress recovery) | 1 |
 
### Resilience features
- **Broker fail-over:** an ordered list of brokers; the first reachable one wins.
- **Auto-return:** while on a fallback broker, a probe tries the preferred brokers every 45 s and switches back when they recover.
- **Background-proof timers:** heartbeat, position keep-alive, and video recording run on **Web Worker timers**, so they are not throttled when the tab is hidden (a classic cause of “ghost” disappearing users).
- **Keep-alive 20 s** to survive aggressive mobile NAT timeouts.
- **Stale cleanup:** members expire after 16 s of silence; video streams after 14 s without segments.
 
---
 
## 6. The Socket-Only Video Pipeline
 
```mermaid
sequenceDiagram
    participant S as Sender
    participant B as Broker (WebSocket)
    participant V as Viewer
    V->>B: heartbeat: "I am watching S" (w:[S])
    B->>S: heartbeat
    Note over S: watchers() > 0 → start recording
    loop every ~2 seconds
        S->>S: MediaRecorder → self-contained segment
        S->>S: AES-GCM encrypt, split into ≤30 KB packets
        S->>B: publish v/S (binary)
        B->>V: forward
        V->>V: reassemble → decrypt → play → paint canvas
    end
    Note over V: canvas.captureStream() → 3D VideoTexture
```
 
**Sender**
1. The camera/screen track is drawn onto a small fixed-size canvas at a low frame-rate.
2. `MediaRecorder` records **one independent ≈2-second file at a time** (every file starts with a keyframe, so any segment can be played alone and late joiners need no init-segment).
3. The blob is encrypted (AES-GCM) and cut into packets with an 11-byte header (kind, segment id, part index, part count, container type, encryption flag).
4. Congestion control: if the socket’s send queue is backed up, the segment is skipped and the bitrate is reduced (×0.7, floor 35 %), then recovered gradually.
 
**Receiver**
1. Packets are reassembled by `(sender, kind, segment id)`; incomplete segments are discarded after 9 s.
2. Segments are decrypted and played back-to-back in a hidden `<video>`.
3. Frames are painted onto a canvas; `canvas.captureStream()` provides a normal `MediaStream` for the 3D scene.
4. The queue is limited to 3 segments. If it grows, playback speeds up (1.15×–1.5×) and the oldest segments are dropped, so latency never accumulates.
 
**Codec choice (automatic):** VP9 → VP8 → WebM → H.264/MP4 (Safari).
 
**Typical latency:** ~4–7 seconds. Typical bitrate: camera ≈ 55 kbps, screen ≈ 150 kbps.
 
---
 
## 7. Data Usage & Optimisation
 
| Technique | Effect |
|---|---|
| **Watch-driven uplink** | Nobody watching you → *nothing is recorded or sent*. |
| **Subscribe only when needed** | Viewers unsubscribe from video topics when the tab is hidden or they are not in the 3D room. |
| **Tiny cams** | 320×240 @ 8 fps, VP9/VP8. |
| **Low-fps screens** | up to 960×540 @ 4 fps — static study screens compress extremely well. |
| **Adaptive bitrate** | Auto-throttling under congestion. |
| **Movement-only positions** | ~70-byte messages, only on change (+3 s keep-alive). |
| **One connection** | A single WebSocket carries everything; no ICE negotiation chatter. |
| **Local-only heavy data** | Books (IndexedDB) and face detection never touch the network. |
 
Rough guide for a viewer: **~7 KB/s per camera** and **~19 KB/s per screen** currently being watched.
 
---
 
## 8. Study Tracking & Face Presence
 
- Press **Study** to start the timer; it **only counts while your face is present**.
- Face detection uses MediaPipe **Tasks-Vision** running **fully on-device** (WASM); no frames are uploaded for detection.
- A grace period (3 s) avoids flicker when you briefly look away.
- The detector reuses the camera stream when your camera is already on; otherwise it opens a tiny low-resolution stream (320×240, ≤ 8 fps) just for presence.
- Time is stored per **Tehran calendar day** and totalled across days.
- Your label above the avatar shows `● Name  HH:MM:SS` while studying (`○` when idle).
 
---
 
## 9. Snakes & Ladders and the Upper Floor
 
A full multiplayer **100-square** board:
 
- 🪜 **9 ladders** and 🐍 **10 snakes**.
- **1 dice roll per 30 minutes** of verified study (`DICE_EVERY = 1800` s). Unused rolls accumulate.
- Overshoot rule: rolling past 100 bounces you back; reaching **exactly 100** = **a win** 🏆 — your token returns to the start for another run, and your **win counter** grows.
- Everyone’s token, wins and last move are visible live; a ticker announces moves and celebrations fire on wins.
- The roll history is deterministic and merge-safe, so progress converges between clients.
 
**The upper floor** is sealed behind uncanny gates at the stairs. Entry is controlled by `REQUIRED_WINS` (currently `0`, i.e. open; set it to `1`, `3`… to require game wins). Upstairs you will find a quiet study corner, a **Hall of Champions**, and a **mystery** with unsettling surprises. We will not spoil the rest. 👻
 
---
 
## 10. Exam Hall & Personal Bookshelf
 
### 📝 Exam Hall (east annex)
- Set **1–600 minutes** (quick presets included).
- A **LED countdown sign** and wall clock show the remaining time; the room status text updates while the exam runs.
- An end-of-exam **bell** (procedurally synthesised) rings when time is up.
- Rows of exam desks, a chalkboard, a rules board and an honour plaque set the mood.
 
### 📖 Personal Bookshelf
- Walk up to your shelf, click a glowing empty slot, give the book a title and choose a **PDF**.
- Files are stored in **IndexedDB** in your browser (per account) — they are **never uploaded**.
- Click a book on the shelf to open its PDF in a new tab; remove books any time.
- When the browser blocks pop-ups, use the **Open** button in the Books panel.
 
---
 
## 11. Accounts, Progress & Recovery
 
| Item | Where it lives |
|---|---|
| Login (name, password, gender) | `localStorage` (for auto-login) |
| Your statistics (days, rolls) | `localStorage`, keyed by your hashed ID |
| Other members’ cached profiles | `localStorage` (used for the leaderboard) |
| Books | `IndexedDB` |
| Account identity | `SHA-256(password)` — no server-side account exists |
 
**Progress recovery:** if you open Focus Hall in a new browser (or after clearing storage) and have *no* data, the app politely asks **each online member, one by one**, whether they cached a profile for your account. The first valid answer is **merged** (never overwritten downwards: per-day maxima, longest roll list) and then shared back. If nobody has it, you are treated as a new account. Requests are directed messages and rate-limited.
 
---
 
## 12. Configuration Reference
 
All settings are constants in the single `<script type="module">`.
 
| Constant | Default | Meaning |
|---|---|---|
| `ROOM` | `"CSWFR"` | Room name (part of every topic). |
| `APP_NS` | `"focushall-cswfr-k7q2x9"` | **Change me.** Topic namespace + video-key seed. |
| `MQTT_BROKERS` | 4 WSS brokers | Ordered fail-over list. Override with `window.FH_BROKERS = [...]` before the script runs. |
| `HEARTBEAT_MS` | `5000` | Presence heartbeat. |
| `MEMBER_TTL_MS` | `16000` | Time before a silent member is removed. |
| `SEG_MS` | `2000` | Video segment length (lower = less latency, more overhead). |
| `CFG[0]` (camera) | `320×240, 8 fps, 55 kbps` | Camera upload profile. |
| `CFG[1]` (screen) | `960×540, 4 fps, 150 kbps` | Screen upload profile. |
| `CHUNK` | `30000` | Max bytes per MQTT packet (keep under your broker’s limit). |
| `VIDEO` | `640×480 @ 10 fps` | Local capture only (preview & face detection). |
| `DICE_EVERY` | `1800` | Seconds of study per dice roll. |
| `REQUIRED_WINS` | `0` | Wins needed to enter the upper floor. |
| `MAX_PROFILE_BYTES` | `20 KB` | Max accepted profile payload. |
 
**Example — use only your own broker**
```html
<script>window.FH_BROKERS = ["wss://mqtt.example.com:443/mqtt"];</script>
```
 
---
 
## 13. Running Your Own Broker (Recommended)
 
Public brokers are free but **rate-limited, shared and occasionally down**. For a stable class/community room, run one small broker and point `FH_BROKERS` at it.
 
**Mosquitto with WebSockets (behind a TLS reverse proxy on 443):**
```conf
# mosquitto.conf
listener 9001
protocol websockets
allow_anonymous true
max_packet_size 262144
```
```nginx
# nginx — terminate TLS on 443 and proxy /mqtt
location /mqtt {
    proxy_pass http://127.0.0.1:9001;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_read_timeout 3600s;
}
```
Alternatives: **EMQX**, **HiveMQ CE**, **NanoMQ**. Any MQTT-over-WebSocket broker works. Why port **443**? It is the one port practically every operator lets through.
 
---
 
## 14. Privacy & Security Notes
 
- 🔒 **Transport:** all connections use `wss://` (TLS).
- 🎥 **Video encryption:** segments are AES-GCM encrypted with a key derived from `APP_NS`+`ROOM`. This stops casual wildcard-sniffers on public brokers, **but anyone who reads the page source can derive the key**. For real confidentiality, use a **private authenticated broker** and keep `APP_NS` secret.
- 📨 **Control messages** (names, positions, reactions, profile sync) are **not** encrypted; treat them as visible to anyone who can read the topic.
- 🔑 **Passwords** never leave the browser; only their SHA-256 hash is used as an ID. The hash is visible to other members (it identifies the account) — use a strong, unique password.
- 🙈 **Face detection** is local; no biometric data is transmitted.
- 📚 **Books** stay on your device.
- ⚠️ Since there is no server, a malicious client could send fake study stats. This is a trust-based community tool, not an anti-cheat system.
 
---
 
## 15. Browser Support
 
| Browser | Status |
|---|---|
| Chrome / Edge (desktop & Android) | ✅ Best experience (VP9/VP8, background timers). |
| Firefox | ✅ Supported (`MediaRecorder` WebM). |
| Safari (macOS / iOS 14.3+) | ⚠️ Works with MP4/H.264 recording; screen sharing is limited on iOS. |
| Very old browsers | ❌ Need `MediaRecorder`, WebGL2, Web Workers, `crypto.subtle`. |
 
> Camera/screen capture requires **HTTPS** (or `localhost`).
 
---
 
## 16. Troubleshooting
 
| Symptom | Fix |
|---|---|
| “Could not reach any relay server” | Your network blocks every broker. Add a private broker on **443**. |
| Others can’t see me / I can’t see them | You are likely on different brokers. Use **one** broker (ideally your own) for everybody. |
| Video appears after a few seconds | Normal — segment length + transport + buffering ≈ 4–7 s. |
| Video never appears | Check that the sender is *seated* (screen) and the viewer’s tab is visible; check the browser supports `MediaRecorder`. |
| Choppy / blurry video | Network is congested; bitrate adapts automatically. Increase `CFG` values on good networks. |
| Study timer doesn’t move | Face not detected — improve lighting, stay in frame, allow camera access. |
| Pop-up blocked for PDF | Use the **Open** button in the Books panel. |
| Progress lost | Keep an online member with your cached profile present when you log in on a new device. |
 
---
 
## 17. Project Structure & Tech Stack
 
```
📦 repo
 ├─ focus-hall-socket.html   ← the entire app (HTML + CSS + JS)
 └─ README.md                ← this file
```
 
| Layer | Technology |
|---|---|
| 3D | **Three.js 0.160** (EffectComposer, UnrealBloom, RoundedBox, Reflector) |
| Transport | **MQTT.js 5.10** over **WebSocket / TLS** |
| Video | **MediaRecorder** + **canvas.captureStream** + **AES-GCM (WebCrypto)** |
| Face presence | **MediaPipe Tasks-Vision** (on-device) |
| Storage | `localStorage`, **IndexedDB** |
| Timers | **Web Worker** background timers |
| Audio | **WebAudio** (procedural) |
 
---
 
<br>
 
<a id="-فارسی"></a>
 
<div dir="rtl" align="right">
 
# 🇮🇷 فارسی
 
## 📑 فهرست مطالب
 
1. [فوکوس‌هال چیست؟](#۱-فوکوسهال-چیست)
2. [نمای کلی ویژگی‌ها](#۲-نمای-کلی-ویژگیها)
3. [شروع سریع](#۳-شروع-سریع)
4. [نحوه‌ی استفاده](#۴-نحوهی-استفاده)
5. [معماری](#۵-معماری)
6. [خط لوله‌ی ویدیو بر پایه‌ی سوکت](#۶-خط-لولهی-ویدیو-بر-پایهی-سوکت)
7. [مصرف اینترنت و بهینه‌سازی](#۷-مصرف-اینترنت-و-بهینهسازی)
8. [ثبت زمان مطالعه و تشخیص چهره](#۸-ثبت-زمان-مطالعه-و-تشخیص-چهره)
9. [مار و پله و طبقه‌ی بالا](#۹-مار-و-پله-و-طبقهی-بالا)
10. [سالن آزمون و قفسه‌ی کتاب شخصی](#۱۰-سالن-آزمون-و-قفسهی-کتاب-شخصی)
11. [حساب کاربری، پیشرفت و بازیابی](#۱۱-حساب-کاربری-پیشرفت-و-بازیابی)
12. [مرجع تنظیمات](#۱۲-مرجع-تنظیمات)
13. [راه‌اندازی بروکر اختصاصی (توصیه‌شده)](#۱۳-راهاندازی-بروکر-اختصاصی-توصیهشده)
14. [نکات حریم خصوصی و امنیت](#۱۴-نکات-حریم-خصوصی-و-امنیت)
15. [پشتیبانی مرورگرها](#۱۵-پشتیبانی-مرورگرها)
16. [عیب‌یابی](#۱۶-عیبیابی)
17. [ساختار پروژه و فناوری‌ها](#۱۷-ساختار-پروژه-و-فناوریها)
 
---
 
## ۱. فوکوس‌هال چیست؟
 
**فوکوس‌هال** یک سالن مطالعه‌ی مجازی سه‌بعدی است که در آن افراد **با هم** درس می‌خوانند. شما به شکل یک آواتار در یک کتابخانه‌ی باشکوه قدم می‌زنید، پشت میز می‌نشینید، دوربین یا صفحه‌ی خود را روشن می‌کنید و حضور شما — و **زمان مطالعه‌ی تأییدشده‌تان** — برای همه‌ی اعضای اتاق دیده می‌شود. کل برنامه **بدون سرور** است: فقط یک فایل HTML که روی هر هاست استاتیکی (GitHub Pages، Netlify، Cloudflare Pages، …) اجرا می‌شود.
 
این نسخه برای **شبکه‌های محدودشده** (اپراتورها و ISPهایی که UDP، STUN/TURN یا WebRTC را مسدود می‌کنند) بازطراحی شده است: **همه‌چیز از یک WebSocket (روی TCP و TLS) عبور می‌کند** — حضور، موقعیت، رویدادها و **حتی ویدیو**.
 
> 🎯 **هدف طراحی:** پایداری مهم‌تر از همه‌چیز است. تأخیر ۵ تا ۱۰ ثانیه‌ای در ویدیو قابل‌قبول است؛ قطع شدن اتصال نه.
 
---
 
## ۲. نمای کلی ویژگی‌ها
 
### 🌍 دنیای سه‌بعدی
| | |
|---|---|
| 🏛️ **سالن بزرگ کتابخانه** | صحنه‌ی Three.js با متریال‌های PBR، بافت‌های رویه‌ای، بلوم، ACES، سطوح بازتابنده و عطف کتاب‌های نمونه‌برداری‌شده (۱۲۸ طرح یکتا با عنوان و نویسنده‌ی خوانا). |
| 🪑 **صندلی‌ها با مانیتور** | روی صندلی بنشینید تا **صفحه‌ی شما روی مانیتور میزتان** نمایش داده شود. |
| 🌳 **اجزا و فضاسازی** | مبلمان، فرش، پنجره، تابلو، ساعت دیواری، تابلوی سردر، درخت و شاخ‌وبرگ رویه‌ای. |
| 🧍 **آواتارها** | آواتار مرد/زن با نام شناور، زمان مطالعه‌ی زنده و پنل دوربین هنگام روشن بودن دوربین. |
| 🏃 **حرکت** | راه رفتن (WASD)، نگاه کردن (کشیدن / pointer-lock)، نشستن و برخاستن (**E**)، پله و چند طبقه. |
| 📱 **رندر تطبیقی** | تنظیم خودکار pixel-ratio برای ثابت ماندن نرخ فریم روی لپ‌تاپ و کارت گرافیک ضعیف؛ روی موبایل پروفایل سبک‌تر (سقف ۱٫۵ برابر، سایه‌ی کوچک‌تر، MSAA دوبرابر). |
| 🕹️ **کنترل مخصوص موبایل** | جوی‌استیک آنالوگ شناور، دکمه‌های عمل برای انگشت راست، نگاه چندلمسی، زوم با دو انگشت، لرزش لمسی و جلوگیری از خاموش شدن صفحه هنگام مطالعه. |
| 🪟 **رابط فشرده‌ی landscape** | در حالت افقی رابط به آیکن‌های کوچک تبدیل می‌شود: هدر باریک، تایمر جمع‌وجور، فهرست قابل‌جمع شرکت‌کنندگان، پیام‌های محوشونده، پنل‌های کناری و حالت **Hide UI** با یک لمس. |
| 🔊 **صدای رویه‌ای** | صداها (زنگ، نت پیانو، زمزمه‌ی محیطی) با نوسان‌ساز ساخته می‌شوند — بدون دانلود فایل صوتی. |
 
### 👥 چندنفره (همه از طریق WebSocket)
| | |
|---|---|
| 🧭 **حضور** | فهرست اعضا با heartbeat و حذف خودکار کلاینت‌های از دست‌رفته. |
| 📍 **همگام‌سازی موقعیت** | پیام‌های فشرده که **فقط هنگام حرکت** ارسال می‌شوند (به‌علاوه‌ی نگه‌دارنده‌ی ۳ ثانیه‌ای). |
| 📹 **اشتراک دوربین** | تصویر زنده روی پنل صورت آواتار. |
| 🖥️ **اشتراک صفحه** | صفحه‌ی شما روی مانیتور میزتان (باید نشسته باشید). دوربین و صفحه هم‌زمان فعال نمی‌شوند. |
| 👋 **واکنش‌ها** | با یک کلیک: **سلام / صبح بخیر / خداحافظ / شب بخیر** با ایموجی و صدای ملایم. |
| 🏆 **جدول رتبه‌بندی** | رتبه‌ی زنده‌ی زمان مطالعه و پیشرفت بازی. |
| 🔁 **بازیابی پیشرفت** | اطلاعات محلی‌تان پاک شده؟ اعضای آنلاین که پروفایل شما را ذخیره کرده‌اند آن را بازمی‌گردانند. |
 
### 📚 ابزارهای مطالعه
| | |
|---|---|
| ⏱️ **تایمر مطالعه‌ی تأییدشده** | فقط وقتی **چهره‌ی شما دیده شود** شمارش می‌کند (هوش مصنوعی روی خود دستگاه؛ چیزی آپلود نمی‌شود). |
| 📅 **آمار روزانه** | مجموع هر روز بر اساس تقویم **آسیا/تهران**. |
| 🎲 **مار و پله** | به‌ازای هر **۳۰ دقیقه** مطالعه‌ی تأییدشده یک تاس. |
| 🗝️ **طبقه‌ی مخفی** | طبقه‌ای مهر و موم‌شده، تالار قهرمانان و یک معما. |
| 📝 **سالن آزمون** | ۱ تا ۶۰۰ دقیقه (با گزینه‌های آماده)، تابلوی LED شمارش معکوس و زنگ پایان. |
| 📖 **قفسه‌ی کتاب شخصی** | PDFهای خودتان را در جایگاه‌های قفسه بگذارید؛ **به‌صورت محلی در IndexedDB** ذخیره می‌شود و هرگز آپلود نمی‌شود. |
 
### 🔐 حساب کاربری بدون سرور
- نام + رمز عبور (حداقل ۸ نویسه). رمز در مرورگر **SHA-256** می‌شود و همین هش شناسه‌ی حساب شماست.
- **ورود خودکار** در دفعات بعد (ذخیره‌ی محلی)، با «یک‌بار رد کردن» امن پس از خروج از اتاق.
 
---
 
## ۳. شروع سریع
 
### روش الف — مستقیم باز کنید
۱. فایل `focus-hall-socket.html` را روی یک هاست استاتیک با **HTTPS** بگذارید (دسترسی به دوربین و صفحه نیازمند محیط امن است).
۲. آدرس را باز کنید، نام و رمز را وارد کنید، آواتار را انتخاب کنید و روی **Enter the Reading Room** بزنید.
 
### روش ب — آزمایش محلی
```bash
# هر سرور استاتیکی کافی است
npx serve .
# یا
python3 -m http.server 8080
```
آدرس `http://localhost:8080/focus-hall-socket.html` را باز کنید (localhost برای دوربین «امن» حساب می‌شود).
 
### پیش از انتشار این‌ها را تغییر دهید
```js
const ROOM   = "CSWFR";                     // نام اتاق
const APP_NS = "focushall-cswfr-k7q2x9";    // ← یک رشته‌ی طولانی، خصوصی و تصادفی بگذارید!
```
`APP_NS` اتاق‌های شما را روی بروکر مشترک ایزوله می‌کند و **منبع کلید رمزنگاری ویدیو** هم هست. هرگز مقدار پیش‌فرض را نگه ندارید.
 
---
 
## ۴. نحوه‌ی استفاده
 
### کنترل‌ها
| عملیات | دسکتاپ | موبایل |
|---|---|---|
| حرکت | `W A S D` | **جوی‌استیک آنالوگ شناور** (انگشت چپ؛ تا حلقه‌ی بیرونی = دویدن) |
| نگاه کردن | کلیک و کشیدن / pointer-lock | کشیدن با هر انگشت آزاد (چندلمسی) |
| نشستن / برخاستن | `E` یا دکمه‌ی **Sit** | دکمه‌ی بزرگ **Sit/Stand** |
| تعامل / خروج از مکان‌های ویژه | `F` | دکمه‌ی **✋ Act** |
| زوم (هنگام نشستن) | چرخ ماوس | **پینچ** با دو انگشت |
| پنهان کردن رابط | **Hide UI** | **Hide UI** (با ☰ برمی‌گردد) |
| تمام‌صفحه | **Fullscreen** | **Fullscreen** |
| اشتراک دوربین | **Share Camera** | مشابه |
| اشتراک صفحه *(باید نشسته باشید)* | **Share Screen** | مشابه |
| شروع/توقف مطالعه | دکمه‌ی **Study** | مشابه |
| واکنش‌ها | منوی 😀 | مشابه |
| خروج | دکمه‌ی **Leave** | مشابه |
 
### یک جلسه‌ی معمول
۱. وارد شوید → به یک صندلی خالی بروید → **E** را بزنید.
۲. روی **Study** کلیک کنید → اجازه‌ی دوربین را بدهید (فقط برای تشخیص حضور، به‌صورت محلی).
۳. در صورت تمایل **Share Screen** یا **Share Camera** را بزنید تا دیگران شما را ببینند (با حدود ۴ تا ۷ ثانیه تأخیر).
۴. مطالعه کنید. هر ۳۰ دقیقه‌ی تأییدشده یک تاس در تب **Snakes & Ladders** می‌گیرید.
۵. برای جلسه‌های زمان‌دار به **سالن آزمون** یا برای باز کردن PDFهایتان به **قفسه‌ی کتاب** بروید.
 
---
 
## ۵. معماری
 
```mermaid
flowchart LR
    subgraph مرورگر A
        A1[دنیای Three.js]
        A2[MediaRecorder<br/>قطعه‌های ۲ ثانیه‌ای]
        A3[کلاینت MQTT<br/>WebSocket / TLS]
    end
    subgraph رله
        B[(بروکر MQTT<br/>wss :443)]
    end
    subgraph مرورگر B
        C3[کلاینت MQTT<br/>WebSocket / TLS]
        C2[پخش‌کننده‌ی قطعه<br/>← canvas.captureStream]
        C1[دنیای Three.js]
    end
    A2 --> A3
    A1 <--> A3
    A3 <-->|TCP| B
    B <-->|TCP| C3
    C3 --> C2 --> C1
```
 
در این معماری **هیچ اتصال نظیر‌به‌نظیر، UDP، STUN/TURN یا سرور ابری PeerJS وجود ندارد**. بروکر فقط یک رله‌ی ساده است و لازم نیست داده‌ی شما را بفهمد.
 
### تاپیک‌ها
| تاپیک | کاربرد | QoS |
|---|---|---|
| `<ns>/<room>/m` | heartbeat عضویت، واکنش‌ها، همگام‌سازی پروفایل | ۰ / ۱ |
| `<ns>/<room>/p` | موقعیت آواتارها | ۰ |
| `<ns>/<room>/v/<memberId>` | قطعه‌های ویدیوی یک عضو | ۰ |
| `<ns>/<room>/d/<memberId>` | پیام مستقیم (بازیابی پیشرفت) | ۱ |
 
### ویژگی‌های پایداری
- **جایگزینی خودکار بروکر:** فهرست مرتب‌شده‌ای از بروکرها؛ اولین بروکر در دسترس انتخاب می‌شود.
- **بازگشت خودکار:** وقتی روی بروکر جایگزین هستید، هر ۴۵ ثانیه بروکرهای ترجیحی امتحان می‌شوند و با برگشتن آن‌ها، اتصال منتقل می‌شود.
- **تایمرهای مقاوم در پس‌زمینه:** heartbeat، نگه‌دارنده‌ی موقعیت و ضبط ویدیو روی **تایمر Web Worker** اجرا می‌شوند؛ پس با پنهان شدن تب کند نمی‌شوند (علت رایج «ناپدید شدن» کاربران).
- **Keep-alive ۲۰ ثانیه‌ای** برای تحمل timeoutهای تهاجمی NAT در شبکه‌های موبایل.
- **پاک‌سازی ردپاهای مرده:** عضو بعد از ۱۶ ثانیه سکوت و جریان ویدیو بعد از ۱۴ ثانیه بدون قطعه حذف می‌شود.
 
---
 
## ۶. خط لوله‌ی ویدیو بر پایه‌ی سوکت
 
```mermaid
sequenceDiagram
    participant S as فرستنده
    participant B as بروکر (WebSocket)
    participant V as بیننده
    V->>B: heartbeat: «من S را تماشا می‌کنم» (w:[S])
    B->>S: heartbeat
    Note over S: watchers() > 0 ← شروع ضبط
    loop تقریباً هر ۲ ثانیه
        S->>S: MediaRecorder ← قطعه‌ی مستقل
        S->>S: رمزنگاری AES-GCM و تکه‌تکه کردن (≤ ۳۰ کیلوبایت)
        S->>B: انتشار v/S (باینری)
        B->>V: ارسال
        V->>V: سرهم‌کردن ← رمزگشایی ← پخش ← کشیدن روی canvas
    end
    Note over V: canvas.captureStream() ← VideoTexture سه‌بعدی
```
 
**فرستنده**
۱. تراک دوربین/صفحه با نرخ فریم پایین روی یک canvas کوچک با اندازه‌ی ثابت کشیده می‌شود.
۲. `MediaRecorder` هر بار **یک فایل مستقل حدوداً ۲ ثانیه‌ای** ضبط می‌کند (هر فایل با کی‌فریم شروع می‌شود؛ پس هر قطعه به‌تنهایی قابل پخش است و کاربر تازه‌وارد به init-segment نیاز ندارد).
۳. Blob با AES-GCM رمز می‌شود و با یک هدر ۱۱ بایتی (نوع، شناسه‌ی قطعه، شماره‌ی تکه، تعداد تکه‌ها، نوع کانتینر، پرچم رمزنگاری) به بسته‌ها تقسیم می‌شود.
۴. کنترل ازدحام: اگر صف ارسال سوکت پر شود، قطعه رد می‌شود و بیت‌ریت کم می‌شود (×۰٫۷ با کف ۳۵٪) و سپس به‌تدریج بازمی‌گردد.
 
**گیرنده**
۱. بسته‌ها بر اساس `(فرستنده، نوع، شناسه‌ی قطعه)` سرهم می‌شوند؛ قطعه‌های ناقص بعد از ۹ ثانیه دور ریخته می‌شوند.
۲. قطعه‌ها رمزگشایی و پشت‌سرهم در یک `<video>` پنهان پخش می‌شوند.
۳. فریم‌ها روی canvas کشیده می‌شوند و `canvas.captureStream()` یک `MediaStream` معمولی برای صحنه‌ی سه‌بعدی می‌سازد.
۴. صف حداکثر ۳ قطعه است. اگر بلند شود، سرعت پخش بیشتر می‌شود (۱٫۱۵× تا ۱٫۵×) و قدیمی‌ترین‌ها حذف می‌شوند تا تأخیر انباشته نشود.
 
**انتخاب کدک (خودکار):** VP9 ← VP8 ← WebM ← H.264/MP4 (سافاری).
 
**تأخیر معمول:** حدود ۴ تا ۷ ثانیه. **بیت‌ریت معمول:** دوربین ≈ ۵۵ کیلوبیت‌بر‌ثانیه، صفحه ≈ ۱۵۰ کیلوبیت‌بر‌ثانیه.
 
---
 
## ۷. مصرف اینترنت و بهینه‌سازی
 
| تکنیک | اثر |
|---|---|
| **آپلود وابسته به تماشاگر** | اگر کسی شما را تماشا نکند، *هیچ چیز ضبط یا ارسال نمی‌شود*. |
| **اشتراک فقط در صورت نیاز** | بیننده وقتی تب پنهان است یا در اتاق سه‌بعدی نیست، از تاپیک‌های ویدیو خارج می‌شود. |
| **دوربین کم‌حجم** | ۳۲۰×۲۴۰ با ۸ فریم‌بر‌ثانیه، VP9/VP8. |
| **صفحه با فریم‌ریت پایین** | تا ۹۶۰×۵۴۰ با ۴ فریم‌بر‌ثانیه — صفحه‌های ثابتِ مطالعه عالی فشرده می‌شوند. |
| **بیت‌ریت تطبیقی** | کاهش خودکار در ازدحام. |
| **موقعیت فقط هنگام حرکت** | پیام‌های ≈ ۷۰ بایتی فقط در صورت تغییر (+ نگه‌دارنده‌ی ۳ ثانیه‌ای). |
| **یک اتصال واحد** | یک WebSocket همه‌چیز را حمل می‌کند؛ بدون ترافیک مذاکره‌ی ICE. |
| **داده‌ی سنگین فقط محلی** | کتاب‌ها (IndexedDB) و تشخیص چهره هرگز وارد شبکه نمی‌شوند. |
 
راهنمای تقریبی برای یک بیننده: **حدود ۷ کیلوبایت‌بر‌ثانیه برای هر دوربین** و **حدود ۱۹ کیلوبایت‌بر‌ثانیه برای هر صفحه‌ی** در حال تماشا.
 
---
 
## ۸. ثبت زمان مطالعه و تشخیص چهره
 
- با زدن **Study** تایمر شروع می‌شود و **فقط هنگام حضور چهره‌ی شما** می‌شمارد.
- تشخیص چهره با MediaPipe **Tasks-Vision** و **کاملاً روی دستگاه** (WASM) انجام می‌شود؛ هیچ فریمی برای تشخیص آپلود نمی‌شود.
- یک مهلت ۳ ثانیه‌ای از پرش‌های لحظه‌ای هنگام نگاه کردن به اطراف جلوگیری می‌کند.
- اگر دوربین‌تان روشن باشد، همان جریان استفاده می‌شود؛ وگرنه یک جریان کوچک و کم‌کیفیت (۳۲۰×۲۴۰ با حداکثر ۸ fps) فقط برای تشخیص حضور باز می‌شود.
- زمان بر اساس **روز تقویمی تهران** ذخیره و در کل روزها جمع می‌شود.
- برچسب بالای آواتار هنگام مطالعه `● نام  HH:MM:SS` را نشان می‌دهد (و `○` در حالت استراحت).
 
---
 
## ۹. مار و پله و طبقه‌ی بالا
 
یک صفحه‌ی **۱۰۰ خانه‌ای** چندنفره:
 
- 🪜 **۹ نردبان** و 🐍 **۱۰ مار**.
- **یک تاس به‌ازای هر ۳۰ دقیقه** مطالعه‌ی تأییدشده (`DICE_EVERY = 1800` ثانیه). تاس‌های استفاده‌نشده جمع می‌شوند.
- قانون عبور از ۱۰۰: اگر از خانه‌ی ۱۰۰ بگذرید برمی‌گردید؛ رسیدن **دقیقاً به ۱۰۰** یعنی **یک برد** 🏆 — مهره به شروع برمی‌گردد و **شمارنده‌ی بردها** افزایش می‌یابد.
- مهره‌ها، بردها و آخرین حرکت همه زنده دیده می‌شوند؛ یک نوار خبری حرکت‌ها را اعلام می‌کند و با هر برد جشن اجرا می‌شود.
- تاریخچه‌ی تاس‌ها قطعی و قابل ادغام است؛ پس پیشرفت بین کلاینت‌ها همگرا می‌شود.
 
**طبقه‌ی بالا** پشت دروازه‌های ترسناک کنار پله‌ها مهر و موم شده است. ورود با `REQUIRED_WINS` کنترل می‌شود (فعلاً `0` یعنی باز؛ با `1`، `3` و … ورود به بردهای بازی وابسته می‌شود). بالا یک گوشه‌ی آرام مطالعه، **تالار قهرمانان** و یک **معما** با غافلگیری‌های ترسناک پیدا می‌کنید. بقیه را لو نمی‌دهیم. 👻
 
---
 
## ۱۰. سالن آزمون و قفسه‌ی کتاب شخصی
 
### 📝 سالن آزمون (ضلع شرقی)
- زمان **۱ تا ۶۰۰ دقیقه** را تنظیم کنید (گزینه‌های سریع هم هست).
- یک **تابلوی LED شمارش معکوس** و ساعت دیواری زمان باقی‌مانده را نشان می‌دهند و متن وضعیت اتاق در طول آزمون به‌روز می‌شود.
- با پایان زمان، یک **زنگ** (ساخته‌شده‌ی رویه‌ای) به صدا درمی‌آید.
- ردیف میزهای آزمون، تخته‌ی سیاه، تابلوی قوانین و لوح افتخار فضا را کامل می‌کنند.
 
### 📖 قفسه‌ی کتاب شخصی
- به قفسه‌ی خود نزدیک شوید، روی یک جایگاه خالیِ درخشان کلیک کنید، عنوان کتاب را بنویسید و یک **PDF** انتخاب کنید.
- فایل‌ها در **IndexedDB** مرورگرتان (به تفکیک حساب) ذخیره می‌شوند و **هرگز آپلود نمی‌شوند**.
- روی کتاب کلیک کنید تا PDF در یک تب جدید باز شود؛ هر زمان خواستید کتاب را حذف کنید.
- اگر مرورگر پاپ‌آپ را مسدود کرد، از دکمه‌ی **Open** در پنل کتاب‌ها استفاده کنید.
 
---
 
## ۱۱. حساب کاربری، پیشرفت و بازیابی
 
| مورد | محل نگهداری |
|---|---|
| ورود (نام، رمز، جنسیت) | `localStorage` (برای ورود خودکار) |
| آمار شما (روزها، تاس‌ها) | `localStorage` با کلید هش شناسه‌ی شما |
| پروفایل ذخیره‌شده‌ی دیگران | `localStorage` (برای جدول رتبه‌بندی) |
| کتاب‌ها | `IndexedDB` |
| هویت حساب | `SHA-256(رمز)` — هیچ حسابی روی سرور وجود ندارد |
 
**بازیابی پیشرفت:** اگر فوکوس‌هال را در یک مرورگر جدید (یا پس از پاک کردن داده‌ها) باز کنید و *هیچ* داده‌ای نداشته باشید، برنامه **از هر عضو آنلاین، یکی‌یکی** می‌پرسد که آیا پروفایل حساب شما را نگه داشته است یا نه. اولین پاسخ معتبر **ادغام** می‌شود (هرگز به سمت کمتر بازنویسی نمی‌شود: بیشینه‌ی هر روز و بلندترین فهرست تاس‌ها) و سپس دوباره پخش می‌شود. اگر هیچ‌کس نداشته باشد، حساب جدید فرض می‌شود. درخواست‌ها پیام مستقیم و دارای محدودیت نرخ هستند.
 
---
 
## ۱۲. مرجع تنظیمات
 
همه‌ی تنظیمات ثابت‌هایی در همان `<script type="module">` هستند.
 
| ثابت | پیش‌فرض | معنی |
|---|---|---|
| `ROOM` | `"CSWFR"` | نام اتاق (بخشی از همه‌ی تاپیک‌ها). |
| `APP_NS` | `"focushall-cswfr-k7q2x9"` | **تغییرش دهید.** فضای نام تاپیک‌ها + بذر کلید ویدیو. |
| `MQTT_BROKERS` | ۴ بروکر WSS | فهرست مرتب‌شده‌ی جایگزینی. پیش از اجرای اسکریپت با `window.FH_BROKERS = [...]` بازنویسی می‌شود. |
| `HEARTBEAT_MS` | `5000` | ضربان حضور. |
| `MEMBER_TTL_MS` | `16000` | مهلت حذف عضو ساکت. |
| `SEG_MS` | `2000` | طول قطعه‌ی ویدیو (کمتر = تأخیر کمتر، سربار بیشتر). |
| `CFG[0]` (دوربین) | `320×240، 8fps، 55kbps` | پروفایل آپلود دوربین. |
| `CFG[1]` (صفحه) | `960×540، 4fps، 150kbps` | پروفایل آپلود صفحه. |
| `CHUNK` | `30000` | بیشینه‌ی بایت هر بسته‌ی MQTT (کمتر از حد بروکر نگه دارید). |
| `VIDEO` | `640×480 @ 10fps` | فقط ضبط محلی (پیش‌نمایش و تشخیص چهره). |
| `DICE_EVERY` | `1800` | ثانیه‌ی مطالعه به‌ازای هر تاس. |
| `REQUIRED_WINS` | `0` | تعداد بُرد لازم برای ورود به طبقه‌ی بالا. |
| `MAX_PROFILE_BYTES` | `20 KB` | بیشینه‌ی اندازه‌ی پروفایل پذیرفته‌شده. |
 
**مثال — فقط بروکر خودتان**
```html
<script>window.FH_BROKERS = ["wss://mqtt.example.com:443/mqtt"];</script>
```
 
---
 
## ۱۳. راه‌اندازی بروکر اختصاصی (توصیه‌شده)
 
بروکرهای عمومی رایگان‌اند ولی **محدودیت نرخ دارند، مشترک‌اند و گاهی از دسترس خارج می‌شوند**. برای یک اتاق پایدار (کلاس/جامعه)، یک بروکر کوچک اجرا کنید و `FH_BROKERS` را به آن اشاره دهید.
 
**Mosquitto با WebSocket (پشت پروکسی TLS روی پورت ۴۴۳):**
```conf
# mosquitto.conf
listener 9001
protocol websockets
allow_anonymous true
max_packet_size 262144
```
```nginx
# nginx — پایان TLS روی 443 و پروکسی /mqtt
location /mqtt {
    proxy_pass http://127.0.0.1:9001;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_read_timeout 3600s;
}
```
جایگزین‌ها: **EMQX**، **HiveMQ CE**، **NanoMQ**. هر بروکر MQTT-over-WebSocket کار می‌کند. چرا پورت **۴۴۳**؟ چون تقریباً همه‌ی اپراتورها آن را عبور می‌دهند.
 
---
 
## ۱۴. نکات حریم خصوصی و امنیت
 
- 🔒 **انتقال:** همه‌ی اتصال‌ها `wss://` (TLS) هستند.
- 🎥 **رمزنگاری ویدیو:** قطعه‌ها با AES-GCM و کلیدی مشتق‌شده از `APP_NS`+`ROOM` رمز می‌شوند. این کار جلوی شنودگرهای معمولی (wildcard) در بروکر عمومی را می‌گیرد، **اما هر کس سورس صفحه را ببیند می‌تواند کلید را بسازد**. برای محرمانگی واقعی از یک **بروکر خصوصی با احراز هویت** استفاده کنید و `APP_NS` را محرمانه نگه دارید.
- 📨 **پیام‌های کنترلی** (نام، موقعیت، واکنش، همگام‌سازی پروفایل) رمز **نمی‌شوند**؛ آن‌ها را برای هر کسی که بتواند تاپیک را بخواند قابل‌مشاهده فرض کنید.
- 🔑 **رمز عبور** هرگز مرورگر را ترک نمی‌کند؛ فقط هش SHA-256 آن به‌عنوان شناسه استفاده می‌شود. این هش برای اعضای دیگر دیده می‌شود (هویت حساب است) — پس رمز قوی و یکتا انتخاب کنید.
- 🙈 **تشخیص چهره** محلی است؛ هیچ داده‌ی بیومتریکی ارسال نمی‌شود.
- 📚 **کتاب‌ها** روی دستگاه شما می‌مانند.
- ⚠️ چون سروری وجود ندارد، یک کلاینت مخرب می‌تواند آمار جعلی بفرستد. این یک ابزار جامعه‌محور مبتنی بر اعتماد است، نه سیستم ضدتقلب.
 
---
 
## ۱۵. پشتیبانی مرورگرها
 
| مرورگر | وضعیت |
|---|---|
| Chrome / Edge (دسکتاپ و اندروید) | ✅ بهترین تجربه (VP9/VP8، تایمرهای پس‌زمینه). |
| Firefox | ✅ پشتیبانی می‌شود (`MediaRecorder` با WebM). |
| Safari (macOS / iOS 14.3+) | ⚠️ با ضبط MP4/H.264 کار می‌کند؛ اشتراک صفحه در iOS محدود است. |
| مرورگرهای خیلی قدیمی | ❌ به `MediaRecorder`، WebGL2، Web Worker و `crypto.subtle` نیاز دارند. |
 
> دسترسی به دوربین/صفحه نیازمند **HTTPS** (یا `localhost`) است.
 
---
 
## ۱۶. عیب‌یابی
 
| نشانه | راه‌حل |
|---|---|
| «Could not reach any relay server» | شبکه‌ی شما همه‌ی بروکرها را مسدود کرده. یک بروکر خصوصی روی پورت **۴۴۳** اضافه کنید. |
| دیگران را نمی‌بینم / مرا نمی‌بینند | احتمالاً روی بروکرهای متفاوت هستید. برای همه **یک** بروکر (ترجیحاً از خودتان) تنظیم کنید. |
| ویدیو چند ثانیه بعد ظاهر می‌شود | عادی است — طول قطعه + انتقال + بافر ≈ ۴ تا ۷ ثانیه. |
| ویدیو اصلاً نمی‌آید | بررسی کنید فرستنده *نشسته* باشد (برای صفحه) و تب بیننده قابل‌مشاهده باشد؛ همچنین مرورگر باید از `MediaRecorder` پشتیبانی کند. |
| ویدیوی پرش‌دار / کدر | شبکه شلوغ است؛ بیت‌ریت خودکار تنظیم می‌شود. روی شبکه‌ی خوب مقادیر `CFG` را بالا ببرید. |
| تایمر مطالعه حرکت نمی‌کند | چهره تشخیص داده نمی‌شود — نور را بهتر کنید، داخل کادر بمانید و دسترسی دوربین را بدهید. |
| پاپ‌آپ PDF مسدود شد | از دکمه‌ی **Open** در پنل کتاب‌ها استفاده کنید. |
| پیشرفت از بین رفت | هنگام ورود در دستگاه جدید، یک عضو آنلاین که پروفایل شما را ذخیره کرده حاضر باشد. |
 
---
 
## ۱۷. ساختار پروژه و فناوری‌ها
 
```
📦 repo
 ├─ focus-hall-socket.html   ← کل برنامه (HTML + CSS + JS)
 └─ README.md                ← همین فایل
```
 
| لایه | فناوری |
|---|---|
| سه‌بعدی | **Three.js 0.160** (EffectComposer، UnrealBloom، RoundedBox، Reflector) |
| انتقال | **MQTT.js 5.10** روی **WebSocket / TLS** |
| ویدیو | **MediaRecorder** + **canvas.captureStream** + **AES-GCM (WebCrypto)** |
| حضور چهره | **MediaPipe Tasks-Vision** (روی دستگاه) |
| ذخیره‌سازی | `localStorage`، **IndexedDB** |
| تایمر | تایمرهای پس‌زمینه‌ی **Web Worker** |
| صدا | **WebAudio** (رویه‌ای) |
 
</div>
 
---
 
<div align="center">
 
**Made for focused minds · ساخته‌شده برای ذهن‌های متمرکز** 📚✨
 
</div>
 
