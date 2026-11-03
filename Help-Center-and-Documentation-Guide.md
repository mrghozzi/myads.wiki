# Help Center & Member Documentation Guide (v4.7.0)

### Introduction

Introduced in **MYADS v4.7.0**, the **Help & Documentation Center** (`/help`) provides a comprehensive, localized self-service knowledge base for platform members, advertisers, publishers, and developers.

Unlike product-specific software documentation (which is handled by `/kb` for digital store downloads), the Help Center serves as the central guidance portal for all platform capabilities—from registration and 2FA security to advertising campaigns, video shorts, freelance orders, directory listings, and developer APIs.

```mermaid
graph TD
    Member([Visitor / Member]) --> HelpHome["Help Center (/help)"]
    HelpHome --> Search["Real-Time Live Search (/help/search)"]
    HelpHome --> Categories["10 Core Knowledge Categories"]
    
    Categories --> Articles["27 Comprehensive Member Tutorials"]
    Articles --> InteractiveFeedback["Helpfulness Rating (POST /help/vote)"]
    Articles --> DirectRouting["Direct Action Routing"]
    
    DirectRouting -->|Ask Community| SupportForum["Dedicated Support Forum (/support)"]
    DirectRouting -->|Confidential Issue| Tickets["Technical Support Tickets (/tickets)"]
```

---

## 🚀 Key Highlights in v4.6.4

* **Centralized Knowledge Base (`/help`):** Dedicated route structure (`/help`, `/help/{category}`, `/help/{category}/{article}`, `/help/search`).
* **Dynamic Site Branding (`HelpContentService`):** Resolves site title dynamically from database settings (`Setting::value('titer')`), eliminating hardcoded "myads" references across all guides, summaries, steps, and pro-tips.
* **10 Categories, 27 Step-by-Step Guides:** Complete coverage of account security, advertising exchange, video hub, forums, store, freelance services, directory, referrals, billing, and APIs.
* **Interactive Helpfulness Rating Engine (`HelpRating`):** AJAX voting ("👍 Yes / 👎 No") with instant percentage recalculation, progress bar visual, and duplicate vote prevention.
* **Universal Search Engine:** Real-time debounced query matching across article titles, summaries, tags, and category names.
* **14-Language Parity & Full RTL/LTR Directionality:** 345 synchronized keys across all 14 platform locales (`lang/*/help.php`).
* **Integrated Navigation:** Highlighted in desktop and mobile sidebars, user drop-downs, and the modernized Landing Footer widget.

---

## 1. Knowledge Base Catalog (10 Categories, 27 Guides)

The Help Center is structured into 10 intuitive categories designed to answer common member questions:

### 1. Getting Started & Account
* **Account Registration & Verification:** Step-by-step account onboarding, email verification, and instant starter bonuses.
* **Two-Factor Authentication (2FA):** Google Authenticator / TOTP app configuration, backup recovery codes, and session protection.
* **Profile Customization & Privacy:** Avatar/banner customization, bio formatting, social links, and anti-enumeration privacy IDs.
* **PTS Economy & Member Transfers:** How Points (`PTS`) work, earning mechanisms, daily login rewards, and direct member-to-member point transfers.
* **Daily Quests & Badges:** Completing daily tasks, unlocking achievement badges, and showcasing badges on profiles.

### 2. Ad Exchange & Campaigns
* **Banner Advertising:** Setting up IAB-standard banner formats (728x90, 300x250, 160x600, 468x60), target URLs, and impressions budgets.
* **Custom Member Ads:** Creating direct user-to-user text and image campaigns with click conversion tracking.
* **Smart Ads & Contextual Targeting:** Contextual ad injection powered by `SmartAdAnalyzer`, demographic targeting, and A/B split testing.
* **Anti-Fraud Shield v2:** High-integrity click verification, minimum dwell times, and bot elimination.

### 3. Surf-to-Earn & Video Views
* **High-Speed Traffic Exchange:** Browsing member websites, countdown timers, and captcha verification for instant PTS rewards.
* **YouTube Views Exchange:** Submitting YouTube videos, setting minimum watch durations, and earning points by viewing creator content.

### 4. Video Hub & Short Clips
* **Cinema Video Hub:** Exploring 13 video genres, Spotlight Hero showcase, Theater Mode with ambient glow, and keyboard shortcuts.
* **Short Clips 2.0:** Vertical 9:16 reels, snap scrolling, Instagram-style double-tap to like, desktop hotkeys, and direct clip uploading.
* **Picture-in-Picture & Floating Audio:** Multi-tasking video player and floating audio player across all page routes.

### 5. Community & Modern Forums
* **Feed Updates & Rich Media:** Posting photos, link previews, code blocks, and markdown statuses on the main timeline.
* **Community Forums (`/forum`):** Topic creation, multi-editor suite (Markdown, Quill.js, SCEditor), best answers, and pinned comments.
* **Private Messaging:** Real-time end-to-end messaging with conversations, attachments, and unread counters.

### 6. Digital Store & Freelance
* **Digital Software Marketplace:** Browsing downloadable scripts, templates, licensing keys, and ratings.
* **Freelance Services Marketplace (`/orders`):** Posting service requests, reviewing proposals, awarding contracts, and the 5-stage delivery lifecycle.

### 7. Web & Tools Directory
* **Directory 2.0 (`/directory`):** Submitting web tools, Product Hunt-grade upvoting, and category discovery.
* **Dynamic SVG Badges:** Embedding live upvote badges on external websites (`/directory/{id}/badge`).
* **Domain Ownership Claim:** Verifying ownership via HTML `<meta>` tags to earn the Verified Owner green checkmark.

### 8. Referrals & Affiliate Growth
* **30-Day Cookie Engine:** Sharing referral links (`?ref=username`), cookie persistence across pages, and multi-format identifiers.
* **Two-Sided Welcome Bonus:** Both referrer and newcomer receive +10 PTS upon registration.
* **Referral Achievement Badges:** Unlocking 4 tiered badges (`referral_rookie`, `network_builder`, `super_promoter`, `referral_legend`).

### 9. Billing, Memberships & Payouts
* **VIP Subscription Tiers:** Unlocking enhanced ad allocations, VIP badges, and lower platform fees.
* **Payment Gateways:** Depositing funds and purchasing points via Stripe, PayPal, Paddle, Tabby, Apple Pay, or Bank Wire.
* **Withdrawals & Payouts:** Submitting withdrawal requests for earned points balance to PayPal or bank accounts.

### 10. Developer Platform & REST API
* **OAuth 2.1 & PKCE Authentication:** Building third-party apps, requesting granular scopes, and secure PKCE flows.
* **Personal Access Tokens (PAT):** Generating API tokens (`pat_...`) for automated scripting without redirect flows.
* **Webhooks Engine:** Subscribing to platform events (`user.created`, `order.created`, etc.) with HMAC-SHA256 signatures.

---

## 2. Interactive Helpfulness Rating Engine

Every article in the Help Center features an asynchronous AJAX feedback widget:

```
┌─────────────────────────────────────────────────────────────┐
│               WAS THIS ARTICLE HELPFUL?                     │
│                                                             │
│   [ 👍 Yes (94%) ]                   [ 👎 No (6%) ]         │
│   ═══════════════════════════════════════════░░░░░░░░       │
│                  248 members found this helpful             │
└─────────────────────────────────────────────────────────────┘
```

### Technical Workflow:
1. **Endpoint:** `POST /help/vote`
2. **Payload:** `{"article_id": 14, "vote": "up" | "down"}`
3. **Database Layer:** Stored in `help_ratings` table (`article_slug`, `user_id`, `ip_address`, `vote`).
4. **Duplicate Prevention:** Authenticated users are prevented from voting multiple times on the same article; guests are deduplicated via encrypted session and IP hashing.
5. **Real-Time UI Update:** The client receives updated percentages and animates the progress bar with a confirmation toast.

---

## 3. Help Center Search Capabilities

Members can locate answers instantly using the real-time search engine:
* **Debounced Autocomplete:** Input queries on `/help` or `/help/search` trigger debounced AJAX queries after 250ms of typing.
* **Multi-Attribute Matching:** Matches query tokens across article titles, concise summaries, descriptive bodies, and associated search tags.
* **Highlighted Results:** Returns formatted results grouped by category with direct deep links.

---

## 4. Multi-Language Parity & Dynamic Localization

All 27 articles, category titles, summaries, steps, and interface strings are synchronized across all 14 platform languages in `lang/{locale}/help.php`:

```php
// Sample from lang/en/help.php
return [
    'help_center' => 'Help Center',
    'search_placeholder' => 'What can we help you with today?',
    'categories_count' => '10 Categories',
    'articles_count' => '27 In-Depth Guides',
    'was_this_helpful' => 'Was this article helpful?',
    'yes' => 'Yes',
    'no' => 'No',
    'still_need_help' => 'Still need help?',
    'ask_community' => 'Ask in Support Forum',
    'contact_support' => 'Contact Technical Support',
];
```

The layout automatically adapts to RTL for Arabic (`ar`) and Persian (`fa`), adjusting icon positions, chevron arrows, and navigation bars.
