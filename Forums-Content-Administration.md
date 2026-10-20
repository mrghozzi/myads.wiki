# Forums Content Administration (Forum 2.0 Architecture)

### Introduction

This comprehensive guide is designed for MyAds platform administrators and community moderators operating on version **v4.6.3**. 

In v4.6.3, the forum engine underwent a massive architectural transformation (Forum 2.0), introducing streamlined routing, zero-reload AJAX discussion streams, a floating composer drawer, multi-editor suites, and an interactive drag-and-drop category tree.

---

## 🚀 Key Innovations in Forum 2.0 (v4.6.3)

* **Streamlined Modern Routing:** Clean, compact URLs for categories and discussions:
  * Index: `/forum`
  * Categories: `/f{id}` or `/f{id}-{slug}` (e.g., `/f1-general-announcements`)
  * Topics: `/t{id}` or `/t{id}-{slug}` (e.g., `/t42-welcome-to-v463`)
* **Interactive Drag-and-Drop Category Tree (`/admin/forum/categories`):** AJAX-powered nesting and reordering for categories and sub-forums without manual numeric order input.
* **Zero-Reload Discussion Streams:** Instant AJAX filters: **All Discussions**, **Unanswered**, **Solved**, **Pinned**, and **Following**.
* **Floating / Docked Composer Drawer:** Bottom-anchored composer with live Markdown preview that stays accessible as users scroll through topics.
* **Sticky Scrubber Timeline:** Vertical progress scrubber for long discussions allowing readers to jump to specific dates or reply numbers.
* **Multi-Editor Suite:** Seamless support for **MyAds Markdown** (default), **Quill.js Rich Text**, and **SCEditor BBCode**.
* **Emerald "Best Answer" Solution:** Mark accepted solutions with automated PTS rewards and featured placement at the top of the discussion.
* **Colored Category Badges:** Custom hex colors and FontAwesome icons for instant visual category recognition.

---

## 1. Forum Categories Administration (`/admin/forum/categories`)

Categories provide the hierarchical foundation for all community discussions. In v4.6.3, category management features an AJAX drag-and-drop tree:

```mermaid
graph TD
    Root[Forum Categories Root]
    Cat1[Announcements & Updates - Color: #3B82F6]
    Cat2[Support & Helpdesk - Color: #10B981]
    Sub1[Bug Reports - Subforum of Cat2]
    Sub2[Feature Requests - Subforum of Cat2]
    Cat3[General Discussion - Color: #8B5CF6]

    Root --> Cat1
    Root --> Cat2
    Cat2 --> Sub1
    Cat2 --> Sub2
    Root --> Cat3
```

### Accessing Category Management
1. Log in to the Admin Dashboard.
2. From the sidebar navigation, navigate to **Community** > **Forums** > **Categories** (`/admin/forum/categories`).

### Adding or Editing a Category
Click **Add New Category** (or the Edit icon on an existing item) to configure:
* **Name & Slug:** Human-readable title and SEO-friendly slug.
* **Parent Category:** Select a parent category to create a nested sub-forum, or leave as root.
* **Description:** Informative summary displayed under the category banner.
* **Accent Color:** Hex color picker (e.g., `#3B82F6`) used for category tags and header accents.
* **Icon Class:** FontAwesome 6 icon class (e.g., `fas fa-bullhorn`, `fas fa-life-ring`).
* **Visibility Level (`visibility` field in `ForumCategory`):**
  * `0` — **Public:** Visible to all visitors including anonymous guests.
  * `1` — **Members Only:** Accessible only by logged-in, authenticated members.
  * `2` — **Moderators & Staff Only:** Private section restricted to administrative team.

### Drag-and-Drop Reordering
Simply grab any category row by its handle and drag it vertically to reorder, or indent slightly to nest it as a sub-forum. The hierarchy and order are updated asynchronously via AJAX.

---

## 2. Topic & Content Moderation

Moderators can oversee topics both from the frontend topic interface and the admin panel (`/admin/forum/topics`):

### A. Topic Controls
* **Pinning Topics (`is_pinned`):** Pinned topics remain anchored at the top of category lists and the `/forum` stream. Ideal for platform rules, major updates, and tutorials.
* **Locking Topics (`is_locked`):** Disables the reply composer for standard users while keeping the discussion readable. Useful for resolved inquiries or expired events.
* **Moving Topics:** Easily change a topic's assigned category if an author posted in the wrong section.
* **Deleting Topics:** Soft-deletes or permanently purges violating content and associated replies.

### B. Emerald "Best Answer" Resolution
For support and question topics:
1. The topic author or any moderator can click **Mark as Best Answer** on any helpful comment.
2. The selected reply is duplicated to the top of the discussion directly beneath the original post with an emerald **✓ Best Answer** banner.
3. The answer author is automatically credited with bonus PTS points via `PointLedgerService`.
4. The topic receives a **Solved** status badge in the community stream.

---

## 3. The Multi-Editor Suite

To accommodate different writing styles and formatting preferences, Forum 2.0 provides three distinct editor engines:

| Editor Engine | Best Used For | Supported Formatting |
| :--- | :--- | :--- |
| **MyAds Markdown** (Default) | Technical discussions, code snippets, keyboard shortcuts | Markdown, GFM tables, code fences, blockquotes |
| **Quill.js Rich Text** | General users, rich formatting, inline images | WYSIWYG, bold/italic, colors, lists, hyperlinks |
| **SCEditor BBCode** | Classic bulletin board users | BBCode tags (`[b]`, `[quote]`, `[code]`, `[url]`) |

Users can select their preferred editor in **Profile Settings** or switch on the fly within the composer drawer.

---

## 4. Discussion Scrubber & Reading Navigation

For threads with dozens or hundreds of replies, Forum 2.0 includes a sticky timeline scrubber:

* **Sticky Scrubber Bar:** Anchored to the right side of the screen on desktop viewports.
* **Jump to Date / Post Number:** Dragging the scrubber indicator smoothly scrolls the viewport to that exact position without pagination reloads.
* **Back to Top / Jump to Reply:** One-click shortcuts to jump straight to the original post or down to the reply drawer.

---

## 5. Security, Anti-Spam & Moderation Permissions

Forum 2.0 is secured by the central MyAds Security Shield:

* **Link Censorship (`ContentFormatter`):** Automatically checks all posted URLs against the platform's blocked domains list in `/admin/security`. Blocked links are stripped of their hyperlink tags.
* **Flood & Rate Limiting:** Prevents bot comment flooding by enforcing configurable cooldown intervals between consecutive posts.
* **Report Escalation:** Community flags submitted via the Report button are routed straight to `/admin/community/reports` with direct moderator triage actions (Dismiss, Warn User, Delete Content).
* **Moderator Permissions:** Delegated via the ACL system (`SiteAdmin` with `community` domain privileges).

---

*Original Knowledge Base Source: [دليل إدارة المنتديات والمحتوى في MyAds (الإصدار v4.3.4)](https://www.adstn.ovh/kb/myads:%D8%AF%D9%84%D9%8A%D9%84%20%D8%A5%D8%AF%D8%A7%D8%B1%D8%A9%20%D8%A7%D9%84%D9%85%D9%86%D8%AA%D8%AF%D9%8A%D8%A7%D8%AA%20%D9%88%D8%A7%D9%84%D9%85%D8%AD%D8%AA%D9%88%D9%89%20%D9%81%D9%8A%20MyAds%20%28%D8%A7%D9%84%D8%A5%D8%B5%D8%AF%D8%A7%D8%B1%20v4.3.4%29)*
