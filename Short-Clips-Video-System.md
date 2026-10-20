# Short Clips Video System (Clips 2.0)

### Introduction

Welcome to the MyAds **Clips 2.0** video system guide! Originally introduced in earlier releases and completely re-engineered in **v4.6.3**, the Clips ecosystem is an enterprise-grade, high-engagement vertical short video platform integrated seamlessly into the MyAds social network and advertising exchange.

Whether you are showcasing short tutorials, creative reels, product teasers, or community highlights, Clips 2.0 delivers a TikTok/Reels-grade immersive viewing experience across modern desktop browsers, mobile web, and the native MyAds mobile app (Flutter 3.27+).

---

## 🚀 Key Highlights in Clips 2.0 (v4.6.3)

* **Discovery Tabs & Direct Routing:** Explore content effortlessly with dedicated feed tabs:
  * `/clips` or `/clips/latest`: Real-time chronological stream of the newest community clips.
  * `/clips/trending`: Algorithmically curated viral clips based on recent view velocity, likes, and comment engagement.
  * `/clips/following`: Personalized feed featuring exclusively creators you follow.
  * Direct Deep Linking: Direct URL queries (e.g., `/clips?clip={id}` or dynamic hash updates `#clip-{id}`) automatically open and snap to the target clip.
* **Anti-Fraud 2.5s View Engine:** High-integrity view tracking requiring at least **2.5 seconds of continuous playback** before registering a view, backed by session and IP deduplication to prevent bot spam.
* **Desktop Keyboard Controls:** Complete hotkey navigation support (`↑` / `↓` to cycle clips, `Space` to play/pause, `M` to mute/unmute).
* **Double-Tap Heart Pop:** Instant micro-interaction allows mobile and desktop users to double-tap any video canvas to trigger a floating heart animation and record an instant like.
* **Direct Upload Modal:** Quick upload drawer/modal directly on `/clips` allowing creators to publish videos without leaving their viewing session.
* **Companion REST API:** Full headless endpoints (`/api/clips`, `/api/clips/trending`, `/api/clips/following`, `/api/clips/{id}/view`) powering both web components and mobile apps.

---

## 1. Creating and Uploading Clips

You can publish short clips across web and mobile interfaces:

### A. Direct Quick Upload on `/clips` (Web)
1. Navigate to `/clips` (or any discovery sub-tab).
2. Click the **+ New Clip** button located in the sticky navigation header.
3. Select your short video file (MP4, WebM, or MOV up to the platform's configured size limit).
4. Add a catchy title, description, and relevant hashtags (e.g., `#TechTips`, `#DesignReels`).
5. Set the privacy level (**Public**, **Followers Only**, or **Private**).
6. Click **Publish**; the clip is immediately uploaded, processed, and assigned `s_type=14`.

### B. Via the Community Home Feed
1. On the **Community Feed** (`/`), click on the **Upload Video / Clip** icon in the post creator.
2. Select your video file.
3. Write your caption with **@Mentions** and **#Hashtags**.
4. Publish directly to both the main timeline and the Clips stream.

### C. Via Native MyAds Mobile App (Flutter)
1. Launch the MyAds mobile app.
2. Tap the central **Create (+)** button on the bottom navigation bar and select **Short Clip**.
3. Record directly using your camera or choose a clip from your device gallery.
4. Trim, preview, add tags, and publish instantly.

---

## 2. Viewing & Interaction Ergonomics

Clips 2.0 provides an ultra-responsive, zero-friction viewing experience:

### Desktop Experience & Hotkeys
* **Next / Previous Clip:** Press `Arrow Down` (`↓`) or `Page Down` to scroll down to the next clip; press `Arrow Up` (`↑`) or `Page Up` to return to the previous clip.
* **Play / Pause:** Tap the `Spacebar` or click anywhere on the video canvas.
* **Audio Toggle:** Tap `M` to toggle mute/unmute globally.
* **Comments Drawer:** Click the comment bubble icon to open an off-canvas drawer that lets you read and post replies in real-time without pausing or obscuring the video.

### Mobile & Touch Gestures
* **Smooth Snap Scrolling:** Vertical CSS scroll-snapping ensures that every swipe smoothly locks into the next full-height video canvas.
* **Intersection Observer Auto-Play:** Offscreen clips automatically pause and unload audio resources to preserve device memory and battery, while the currently visible clip resumes instantly.
* **Double-Tap to Like:** Double-tap on the video screen to trigger an emerald/ruby heart pop micro-animation and register your like.
* **Tap for Audio:** Single tap toggles mute/unmute state with a floating volume indicator badge.

---

## 3. High-Integrity View Tracking Engine

To ensure fair analytics and prevent artificial view inflation for advertisers and creators, Clips 2.0 implements a verified playback verification mechanism:

1. **Continuous Playback Timer:** When a clip enters the active viewport and begins playing, an internal timer monitors playback duration.
2. **2.5-Second Threshold:** If the user scrolls past the clip in under 2.5 seconds, no view is recorded. Once 2.5 seconds of uninterrupted playback elapse, a secure beacon or AJAX call is dispatched to `POST /clips/{id}/view`.
3. **Session Deduplication:** Views are deduplicated per session/cookie identifier within a configurable window (default: 24 hours), guaranteeing genuine metrics.
4. **PTS Points Rewards:** Creators can earn PTS engagement points based on verified views, tied directly to the `PointLedgerService`.

---

## 4. Companion REST API Endpoints

Clips 2.0 exposes a clean set of JSON API routes for mobile applications and headless integrations:

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/clips` | Fetch paginated latest clips feed | Optional |
| `GET` | `/api/clips/trending` | Fetch algorithmically ranked trending clips | Optional |
| `GET` | `/api/clips/following` | Fetch clips from accounts followed by user | Yes (Sanctum/Session) |
| `POST` | `/api/clips/{id}/view` | Record a verified continuous view (>2.5s) | No (Session/IP tracked) |
| `POST` | `/api/clips/{id}/like` | Toggle reaction/like on a specific clip | Yes |
| `GET` | `/api/clips/{id}/comments` | Fetch paginated comments for a clip | Optional |
| `POST` | `/api/clips/{id}/comment` | Submit a comment on a clip | Yes |

---

## 5. Creator Best Practices & SEO

* **Hook in the First 3 Seconds:** Use compelling visual movement or titles right away to retain viewers beyond the 2.5s verified view threshold.
* **Optimal Dimensions:** Use vertical 9:16 aspect ratio (1080x1920 recommended) for full-screen edge-to-edge immersion.
* **Hashtags for Discovery:** Add 3–5 targeted hashtags to ensure your clip surfaces in trending discovery feeds.
* **Structured Data:** Clips 2.0 automatically injects Schema.org `VideoObject` JSON-LD metadata including `uploadDate`, `thumbnailUrl`, `contentUrl`, and `description`, maximizing indexability in Google Video Search.
* **Boost with PTS:** Creators can utilize **Promoted Posts** to sponsor their short clips directly within the main community feed.

---

*Original Knowledge Base Source: [دليل نظام المقاطع القصيرة (Clips) في MyAds: إنشاء، مشاركة، والتفاعل](https://www.adstn.ovh/kb/myads:%D8%AF%D9%84%D9%8A%D9%84%20%D8%A6%D8%B8%D8%A7%D9%85%20%D8%A7%D9%84%D9%85%D9%82%D8%A7%D8%B7%D8%B9%20%D8%A7%D9%84%D9%82%D8%B5%D9%8A%D8%B1%D8%A9%20%28Clips%29%20%D9%81%D9%8A%20MyAds:%20%D8%A5%D9%86%D8%B4%D8%A7%D8%A1%D8%8C%20%D9%85%D8%B4%D8%A7%D8%B1%D9%83%D8%A9%D8%8C%20%D9%88%D8%A7%D9%84%D8%AA%D9%81%D8%A7%D8%B9%D9%84)*
