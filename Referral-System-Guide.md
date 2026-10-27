# Referral & Affiliate Engine Guide (v4.6.3)

### Introduction

Welcome to the comprehensive guide for the MyAds **Referral & Affiliate Engine**, completely modernized in **v4.6.3**. The referral system is an automated growth mechanism designed to reward active members with PTS points when introducing new users to the ADStn platform.

By combining persistent tracking, multi-identifier support, strict anti-fraud controls, two-sided welcome incentives, and gamified achievement milestone badges, the affiliate engine turns community members into brand ambassadors.

---

## 🚀 Key Innovations in v4.6.3

* **`CaptureReferral` Middleware:** Automatic 30-day cookie tracking (`myads_ref`) and session persistence across **any** landing page or deep link on the platform.
* **Flexible Multi-Identifier Resolution:** Referral links accept a member's **Username**, **Public UID**, or **Numeric ID** interchangeably.
* **Two-Sided Welcome Incentives:** Both the referrer and the newly registered member instantly receive **+10 PTS** upon successful account activation.
* **Anti-Fraud & Anti-Gaming Shield:** Built-in safeguards blocking self-referrals, IP collision farming, circular referrals, and session tampering.
* **4-Tier Milestone Achievement Badges:** Progressive gamification badges awarded at 5, 15, 50, and 100 referrals, prominently displayed on user profiles and `/badges`.
* **Real-Time Analytics Dashboard:** Modernized referral portal featuring one-click copy links, instant social sharing, and live conversion metrics.

---

## 1. How Referral Tracking Works (`CaptureReferral`)

Unlike legacy systems that required users to register directly on a specific signup link, MyAds v4.6.3 employs global referral capture via the `CaptureReferral` middleware:

```mermaid
sequenceDiagram
    autonumber
    actor Visitor as New Visitor
    participant App as MyAds Web App (CaptureReferral)
    participant Cookie as 30-Day Cookie (myads_ref)
    participant Reg as Registration Controller
    participant Ledger as PointLedgerService

    Visitor->>App: Clicks any link with ?ref=username
    App->>App: Resolve Username / Public UID / Numeric ID
    App->>Cookie: Set HTTP-Only Cookie (30 Days Expiry)
    Visitor->>App: Browses store, clips, articles over days
    Visitor->>Reg: Submits Account Registration
    Reg->>Cookie: Read referral cookie identifier
    Reg->>Reg: Validate Anti-Fraud (No self-referral, IP checks)
    Reg->>Ledger: Award +10 PTS to Referrer & +10 PTS to New User
    Reg->>Visitor: Registration Complete & Milestone Check
```

### Supported Link Formats
You can append `?ref=` to virtually any URL on the site:
* By Username: `https://yourdomain.com/?ref=johndoe`
* By Public UID: `https://yourdomain.com/store?ref=USR_9821`
* By Numeric ID: `https://yourdomain.com/register?ref=42`
* Direct Content Deep-Links: `https://yourdomain.com/clips?ref=johndoe`

The middleware transparently captures and stores the referrer without altering the user's destination or browsing experience.

---

## 2. Two-Sided Welcome Incentives

To maximize conversion rates and make invitation links appealing to newcomers, MyAds implements a balanced two-sided incentive structure:

| Beneficiary | Reward | Condition | Transaction Record |
| :--- | :--- | :--- | :--- |
| **Referrer** (Existing Member) | **+10 PTS** | Credited when referred user completes account email activation | `PointLedgerService::REF_BONUS` |
| **Referred User** (New Member) | **+10 PTS** | Credited instantly as a welcome starter balance | `PointLedgerService::WELCOME_BONUS` |

All point transactions are cryptographically signed and logged with audit trails in the central `PointLedgerService`, ensuring 100% financial accuracy and reconciliation.

---

## 3. Anti-Fraud & System Integrity Shield

To protect the platform ecosystem and advertisers against gaming and artificial point generation, the referral engine includes multi-layered verification:

1. **Self-Referral Prohibition:** Users cannot refer themselves using different sessions or incognito tabs.
2. **IP & Device Collision Detection:** Registrations sharing identical IP subnets and device fingerprints within short timeframes are flagged for administrative review.
3. **Circular Referral Blocking:** User A cannot be referred by User B if User B was originally referred by User A.
4. **Cookie Tamper Protection:** Cookie values are validated against existing database records; invalid, malformed, or inactive user IDs are silently discarded without throwing exceptions.
5. **Disposable Email Filter:** Registration prevents temporary disposable email domains from claiming referral bonuses.

---

## 4. Gamified Milestone Achievement Badges

In v4.6.3+, referral activity is linked directly to the platform's Gamification Engine. As members reach referral milestones, exclusive achievement badges are unlocked automatically and featured on their public profile and the `/badges` showcase:

```
┌────────────────────────────────────────────────────────────────────────┐
│                        REFERRAL MILESTONES                             │
├───────────────────────┬──────────────┬─────────────┬───────────────────┤
│ Badge Name (Key)      │ Referrals    │ Reward      │ Icon & Color      │
├───────────────────────┼──────────────┼─────────────┼───────────────────┤
│ Referral Pioneer      │ 1 Referral   │ +50 PTS     │ fa-user-plus (Blue)│
│ Community Builder     │ 5 Referrals  │ +150 PTS    │ fa-share-nodes (Teal)│
│ Super Promoter        │ 20 Referrals │ +500 PTS    │ fa-bullhorn (Purple)│
│ Referral Legend       │ 50 Referrals │ +1500 PTS   │ fa-crown (Gold)   │
└───────────────────────┴──────────────┴─────────────┴───────────────────┘
```

---

## 5. Member Referral Dashboard Features

Members can monitor their growth metrics from the dedicated **Referral Portal** (`/ads/referrals` or User Dashboard):

* **Unique Referral URL & One-Click Copy:** Instant clipboard copy with visual toast confirmation.
* **Dynamic QR Code:** Generates a high-resolution QR code ready to save or scan from mobile devices.
* **Instant Social Sharing:** One-click share buttons formatted with pre-populated captions for WhatsApp, Telegram, X (Twitter), LinkedIn, and Facebook.
* **Conversion Rate Indicator:** Live percentage calculation (`Successful Registrations / Total Link Clicks`).
* **Detailed Referral History:** Paginated table listing registered members (with privacy masking), join dates, and point reward statuses.

---

## 6. Tips for Maximizing Referral Success

1. **Share Authentic Content:** Share links to helpful blog posts, store products, or short clips with your referral parameter attached (e.g., `https://yourdomain.com/clips/trending?ref=yourusername`).
2. **Promote on Tech & Affiliate Forums:** Present MyAds as an all-in-one ad exchange and digital marketplace.
3. **Embed Banners:** Utilize official promotional banners from the dashboard on your personal websites or blogs.
4. **Highlight the Free +10 PTS:** Inform invitees that signing up through your link immediately awards them 10 free PTS to launch their first campaign.

---

*Original Knowledge Base Source: [دليل نظام الإحالة في MyAds: اربح النقاط بدعوة أصدقائك](https://www.adstn.ovh/kb/myads:%D8%AF%D9%84%D9%8A%D9%84%20%D9%86%D8%B8%D8%A7%D9%85%20%D8%A7%D9%84%D8%A5%D8%AD%D8%A7%D9%84%D8%A9%20%D9%81%D9%8A%20MyAds:%20%D8%A7%D8%B1%D8%A8%D8%AD%20%D8%A7%D9%84%D9%86%D9%82%D8%A7%D8%B7%20%D8%A8%D8%AF%D8%B9%D9%88%D8%A9%20%D8%A3%D8%B5%D8%AF%D9%82%D8%A7%D8%A6%D9%83)*
