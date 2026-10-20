# Video Hub and Cinema Watch Experience Guide (v4.6.3)

### Introduction

Welcome to the comprehensive guide for the MyAds **Video Hub & Cinema Watch Experience**, introduced in version **v4.6.3**. 

Prior to v4.6.3, video content shared across the platform was coupled with general forum categories and community feed posts. The Video Hub completely decouples video streaming into an independent, cinema-grade video ecosystem featuring curated genres, an obsidian hero banner, YouTube-style filter bars, and standalone immersive watch pages.

---

## 🚀 Key Innovations in v4.6.3

* **Decoupled 13-Genre Catalog (`VideoCategoryCatalog`):** Video categorization is fully emancipated from forum structures, featuring 13 dedicated entertainment and knowledge genres.
* **Obsidian Cinema Hero Banner:** High-impact hero section showcasing trending or featured videos with ambient backdrop lighting and instant play triggers.
* **YouTube-Style Filter Bar:** Smooth horizontal scrollable genre pills with active state indicators for seamless, zero-reload category filtering.
* **Standalone Cinema Watch Page (`/video/watch/{id}`):** Dedicated theater-mode viewing page optimized for focus and engagement.
* **Custom Horizontal Action Toolbar:** Responsive actions bar supporting Like/React, 1-Click Share Popover, Responsive Embed Modal (`<iframe>`), and Report.
* **Resilient Autoplay Switch:** Client-side toggle with `localStorage` memory (`myads_video_autoplay`) to automatically play the next recommended video.
* **Up Next & Related Recommendations Sidebar:** Intelligent vertical queue displaying related video cards with duration badges and author verification.

---

## 1. Video Hub Architecture & Dedicated Genres

The Video Hub is powered by the `VideoCategoryCatalog` service, organizing video content into 13 high-demand genres:

```
┌─────────────────────────────────────────────────────────────┐
│                 VIDEO CATEGORY CATALOG (13 GENRES)          │
├───────────────────┬───────────────────┬─────────────────────┤
│ 🎮 Gaming         │ 💻 Technology     │ 🎵 Music            │
│ 📚 Education      │ 😂 Comedy         │ 🌿 Lifestyle        │
│ ⚽ Sports         │ 📰 News & Politics│ 🎬 Entertainment    │
│ 🪙 Crypto & Web3  │ 💼 Business       │ 🎨 Animation        │
│ 🔬 Science        │                   │                     │
└───────────────────┴───────────────────┴─────────────────────┘
```

Each genre has dedicated metadata, slug routing (`/video?genre=gaming`), and custom icon styling for clear visual hierarchy.

---

## 2. Navigating the Video Hub (`/video`)

When members visit `/video`, they experience a modern video platform interface:

```mermaid
graph TD
    Hero[Obsidian Cinema Hero Banner - Featured / Trending]
    Filters[YouTube-Style Filter Bar - 13 Genre Pills]
    Grid[Responsive Video Grid - Duration Badges & Avatars]
    Watch[Standalone Watch Page /video/watch/{id}]

    Hero --> Filters
    Filters --> Grid
    Grid --> Watch
```

### Key Elements of the Hub:
1. **Obsidian Hero Banner:** Displays the highest-velocity video of the week against a darkened glassmorphic backdrop with uploader credentials and immediate play buttons.
2. **Horizontal Genre Bar:** Scrollable chips allowing users to switch between genres effortlessly.
3. **Video Cards:** High-resolution thumbnails, precise video duration badges (e.g., `12:45`), view counters, published timestamp, and creator badges.

---

## 3. Standalone Cinema Watch Page (`/video/watch/{id}`)

Clicking any video launches the dedicated Cinema Watch experience:

### A. Immersive Cinema Canvas
* **Responsive 16:9 Theater View:** Full container width with ambient darkened margins to maximize focus on video playback.
* **Supported Players:** Seamlessly handles native HTML5 MP4/WebM videos as well as embedded external players (YouTube, Vimeo).

### B. Custom Horizontal Action Toolbar
Directly below the video player, an obsidian-styled toolbar provides all vital actions:
* **Like / Reaction Button:** Real-time engagement counter that updates immediately via AJAX.
* **Share Popover:** One-click copy link, QR code, and instant share shortcuts for WhatsApp, Telegram, X, and Facebook.
* **Embed Modal (`<iframe>`):** Generates responsive HTML iframe code for third-party websites and blogs:
  ```html
  <iframe src="https://yourdomain.com/video/embed/42" width="640" height="360" frameborder="0" allowfullscreen></iframe>
  ```
* **Report:** Allows community members to flag inappropriate content directly to administrators.

### C. Resilient Autoplay Switch
* Positioned prominently next to the "Up Next" queue.
* Remembers user preferences in the browser's `localStorage` (`myads_video_autoplay`).
* When enabled, automatically transitions to the next related video 3 seconds after the current video ends, complete with a visual countdown timer and a cancel button.

---

## 4. Submitting and Sharing Videos

Users can publish videos to the Video Hub through multiple pathways:

1. **Direct Native Video Upload:** Upload high-definition MP4/WebM files with custom thumbnail selection.
2. **External Video Embedding:** Paste a link from YouTube, Vimeo, or Dailymotion; the system automatically retrieves the video title, description, and high-definition thumbnail.
3. **Genre Assignment:** Select one of the 13 official catalog genres to ensure discovery across category feeds.
4. **Tags & Descriptions:** Add descriptive keywords to improve internal search discovery and Google Video SEO.

---

## 5. SEO & Video Schema.org Integration

Every video in the Hub is enhanced with structured data for optimal search engine performance:

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "VideoObject",
  "name": "MyAds v4.6.3 Architecture Walkthrough",
  "description": "Comprehensive walkthrough of the modern forum, clips 2.0, and directory.",
  "thumbnailUrl": "https://yourdomain.com/uploads/videos/thumbs/example.jpg",
  "uploadDate": "2026-10-20T00:00:00+01:00",
  "contentUrl": "https://yourdomain.com/uploads/videos/example.mp4",
  "embedUrl": "https://yourdomain.com/video/embed/42"
}
</script>
```

This guarantees rich video snippets in Google Search results, complete with thumbnail previews and duration indicators.

---

*Original Knowledge Base Source: [دليل مركز الفيديو وتجربة المشاهدة السينمائية في MyAds](https://www.adstn.ovh/kb/myads:%D8%AF%D9%84%D9%8A%D9%84%20%D9%85%D8%B1%D9%83%D8%B2%20%D8%A7%D9%84%D9%81%D9%8A%D8%AF%D9%8A%D9%88%20%D9%88%D8%AA%D8%AC%D8%B1%D8%A8%D8%A9%20%D8%A7%D9%84%D9%85%D8%B4%D8%A7%D9%87%D8%AF%D8%A9%20%D8%A7%D9%84%D8%B3%D9%8A%D9%86%D9%85%D8%A7%D8%A6%D9%8A%D8%A9%20%D9%81%D9%8A%20MyAds)*
