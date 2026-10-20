# Web Directory Management (Directory 2.0)

### Introduction

Welcome to the official guide for the MyAds **Web Directory 2.0**, completely revamped in version **v4.6.3**. 

Directory 2.0 transforms the legacy link directory into a modern, **Product Hunt-grade discovery hub** designed to connect innovative web platforms, SaaS tools, blogs, and online services with targeted audiences while driving domain authority and high-reputation backlinks.

---

## 🚀 Key Innovations in Directory 2.0 (v4.6.3)

* **Atomic Upvoting Engine:** Real-time upvoting (`POST /directory/{id}/upvote`) with instant micro-animations, dynamic counter updates, and per-user vote state management.
* **Embeddable Dynamic SVG Badges:** Site owners can display a live, dynamically generated SVG badge (`/directory/{id}/badge`) on their websites showcasing real-time upvotes and ranking on MyAds.
* **Domain Ownership Claim Verification:** Automated meta-tag verification (`<meta name="myads-verification" content="...">`) allowing creators to prove ownership and unlock verified badges.
* **Faceted Pricing & Platform Filters:** Filter listings effortlessly by pricing model: **Free**, **Freemium**, **Paid**, **Subscription**, or **Open Source**.
* **Modern Discover Control Bar:** Clean single-row filter bar supporting multi-criteria sorting: **Trending**, **Most Upvoted**, **Newest**, and interactive category chips.
* **Rich Snippets & SEO Engine:** Full Schema.org `SoftwareApplication` and `WebSite` JSON-LD markup, dynamic Open Graph cards, and clean canonical slugs (`/directory/view/{slug}`).

---

## 1. Technical Architecture & Routing

Directory 2.0 is powered by optimized Eloquent models and clean RESTful routes:

```
┌─────────────────────────────────────────────────────────────┐
│                 DIRECTORY 2.0 ARCHITECTURE                  │
├───────────────────────┬───────────────────┬─────────────────┤
│ Route Path            │ Controller Action │ Purpose         │
├───────────────────────┼───────────────────┼─────────────────┤
│ /directory            │ DirectoryController@index   │ Discovery & Filters│
│ /directory/view/{slug}│ DirectoryController@show    │ Detail & Upvotes   │
│ /directory/create     │ DirectoryController@create  │ Submit New Website │
│ /directory/{id}/upvote│ DirectoryController@upvote  │ Atomic AJAX Upvote │
│ /directory/{id}/badge │ DirectoryController@badge   │ Dynamic SVG Badge  │
│ /directory/{id}/claim │ DirectoryController@claim   │ Meta Tag Verify    │
│ /admin/directory      │ AdminController@directory   │ Admin Moderation   │
└───────────────────────┴───────────────────┴─────────────────┘
```

* **Core Models:** `Directory` (listings, upvote counts, verification status), `DirectoryCategory` (hierarchical categories), `DirectoryUpvote` (user vote tracking), and `DirectoryClaim` (ownership audit trail).
* **SEO Engine:** Deeply integrated with `SeoManager` for automatic title/description rendering, Open Graph meta tags, and structured data.

---

## 2. Browsing & Community Discovery

Users can explore curated web applications and platforms using modern discovery ergonomics:

1. **Discover Control Bar:**
   * **Sort Options:** Toggle between **Trending** (recent upvote velocity), **Most Upvoted** (all-time popularity), and **Newest** (recently approved listings).
   * **Category Pills:** Horizontal scrollable category badges for instant filtering without full page reloads.
   * **Pricing Facets:** Filter immediately by pricing tiers (**Free**, **Freemium**, **Paid**, **Open Source**).
2. **Community Upvoting:**
   * Any authenticated member can click the Upvote chevron on listing cards or detail pages.
   * The button animates dynamically, increments the counter immediately via AJAX (`POST /directory/{id}/upvote`), and stores the vote state. Clicking again toggles/retracts the vote.
3. **Responsive Cards:**
   * Visual website screenshots, category tags, pricing badges, verified owner badges, and direct external visit buttons.

---

## 3. Submitting a Website (For Creators)

Listing a website or digital product in Directory 2.0 gives creators valuable exposure and high-quality backlinks:

1. **Access Submission Form:** Navigate to `/directory/create` (or click **+ Submit Website** in the directory header).
2. **Enter Website Details:**
   * **Website URL:** Full canonical URL (e.g., `https://myawesomeapp.com`).
   * **Title & Tagline:** A concise, punchy title and 1-line hook.
   * **Description:** Comprehensive markdown or plain text description highlighting key features and value propositions.
   * **Category:** Primary directory classification (e.g., Technology, E-Commerce, Developer Tools, Marketing).
   * **Pricing Model:** Choose from Free, Freemium, Paid, Subscription, or Open Source.
   * **Keywords / Tags:** Comma-separated search terms for enhanced indexability.
   * **Logo / Banner Image:** Upload a clear logo or promotional screenshot.
3. **Submission & Moderation:**
   * New listings are submitted in `Pending` status.
   * Platform administrators review submissions to ensure high quality and safety before publishing them as `Approved`.

---

## 4. Domain Ownership Claim & Verification

Creators can claim their listing to earn a prestigious **Verified Owner** green badge on Directory 2.0:

```mermaid
sequenceDiagram
    autonumber
    actor Owner as Website Owner
    participant Dir as MyAds Directory (/directory/{id}/claim)
    participant External as Creator's Website (HTML Head)
    participant Bot as MyAds Verification Checker

    Owner->>Dir: Request ownership verification token
    Dir-->>Owner: Generates unique token: MYADS-VERIFY-XXXX
    Owner->>External: Inserts <meta name="myads-verification" content="MYADS-VERIFY-XXXX">
    Owner->>Dir: Clicks "Verify Ownership Now"
    Dir->>Bot: Dispatches HTTP request to Creator's homepage
    Bot->>External: Fetches <head> and parses meta tags
    alt Meta Tag Matches Token
        Dir->>Dir: Set is_verified = true, link user_id as owner
        Dir-->>Owner: Success! "Verified Creator" badge activated
    else Meta Tag Not Found
        Dir-->>Owner: Error: Verification tag missing or incorrect
    end
```

---

## 5. Embeddable Dynamic SVG Badges

Website owners can celebrate their ranking and encourage their visitors to support them on MyAds by embedding live SVG badges:

### SVG Badge Endpoint
```http
GET /directory/{id}/badge?theme=dark
```

### Supported Embed Snippets
Creators can copy these snippets directly from their listing's share drawer:

* **Markdown (For GitHub READMEs & Docs):**
  ```markdown
  [![Featured on MyAds Directory](https://yourdomain.com/directory/42/badge)](https://yourdomain.com/directory/view/my-app)
  ```
* **HTML (For Websites & Landing Pages):**
  ```html
  <a href="https://yourdomain.com/directory/view/my-app" target="_blank" rel="noopener">
    <img src="https://yourdomain.com/directory/42/badge?theme=dark" alt="Featured on MyAds Directory" width="220" height="54">
  </a>
  ```

The badge dynamically renders SVG vectors displaying the official MyAds logo, the total upvote count, and the platform ranking.

---

## 6. Administration & Directory Moderation

Platform administrators manage Directory 2.0 via `/admin/directory`:

1. **Pending Approvals Queue:**
   * Review submitted website URLs, descriptions, and categories.
   * One-click **Approve** (publishes listing and notifies creator) or **Reject** (with optional feedback reason).
2. **Category Management (`/admin/directory/categories`):**
   * Create, edit, reorder, or delete directory categories and icon classes (FontAwesome 6).
3. **Ownership Verification Audits:**
   * Monitor claimed websites, manually grant/revoke verified status, or re-verify broken sites.
4. **Link Health Checker:**
   * Regularly prune broken links (404/500 HTTP responses) to maintain domain reputation and superior SEO authority.

---

*Original Knowledge Base Source: [دليل استخدام وإدارة دليل المواقع (Web Directory) في MyAds](https://www.adstn.ovh/kb/myads:%D8%AF%D9%84%D9%8A%D9%84%20%D8%A7%D8%B3%D8%AA%D8%AE%D8%AF%D8%A7%D9%85%20%D9%88%D8%A5%D8%AF%D8%A7%D8%B1%D8%A9%20%D8%AF%D9%84%D9%8A%D9%84%20%D8%A7%D9%84%D9%85%D9%88%D8%A7%D9%82%D8%B9%20%28Web%20Directory%29%20%D9%81%D9%8A%20MyAds)*
