# Dedicated Support Forum & Technical Support Tickets System (v4.7.0)

### Introduction

In **MYADS v4.7.0**, an enterprise-grade customer service architecture was introduced: the **Dedicated Support Forum** (`/support`) and the **Technical Support Tickets System** (`/tickets`).

Prior to v4.6.4, support discussions were mixed with general community threads in `/forum` or handled via direct peer-to-peer chat (`/messages`). The v4.6.4 release decouples customer assistance completely into an autonomous support ecosystem with structured categories, verified staff resolutions, official solution badges, direct-to-staff ticketing, collision-free reference codes, and multi-department workflows.

```mermaid
graph TD
    User([Platform Member / Customer]) --> HelpCenter["Help Center (/help)"]
    HelpCenter -->|Public Question| SupportForum["Dedicated Support Forum (/support)"]
    HelpCenter -->|Private Inquiry| TicketSystem["Technical Tickets (/tickets)"]

    SupportForum -->|Community & Staff| SolutionCheck["Official Solution Marking (is_solution)"]
    TicketSystem -->|Direct Staff Routing| AdminConsole["Admin Support Hub (/admin/tickets)"]

    AdminConsole --> StaffReply["Staff Responses & Attachments"]
    AdminConsole --> DeptRoute["Department Routing (Technical / Billing / Account / General)"]
```

---

## 🚀 Key Highlights in v4.6.4

* **Autonomous Support Forum (`/support`):** Independent schema (`support_categories`, `support_topics`, `support_replies`) separated from general forum topics (`status`).
* **Official Solution Resolution (`is_solution`):** 1-click solution marking by topic authors and staff with emerald solution badges and gamification achievements.
* **Direct Private Technical Tickets (`/tickets`):** Secure private ticketing engine with collision-free reference codes (`TKT-YYYYMMDD-XXXX`).
* **4 Specialized Departments:** Technical Support (`technical`), Billing & Accounting (`billing`), Account Services (`account`), and General Inquiries (`general`).
* **4 Urgency Priority Levels:** Low (`low`), Medium (`medium`), High (`high`), and Urgent (`urgent`).
* **Secure File Attachments:** Protected file uploads up to 5MB (JPG, PNG, PDF, ZIP) stored in `storage/app/public/support_attachments/`.
* **Complete Administrative Suite (`/admin/tickets`, `/admin/support/*`):** Supervision KPI strip, multi-criteria filtering, department dispatch, official staff replies, and forum category/topic moderation.
* **Real-Time Notification Integration:** Automated triggers via `NotificationService` for new tickets, staff replies, status transitions, and solution awards.
* **14-Language Parity (`lang/*/support.php`):** 100% synchronized key translation across all 14 platform languages (`ar`, `en`, `de`, `es`, `fa`, `fr`, `it`, `ja`, `pt`, `ru`, `sr`, `tr`, `zh_CN`, `zh_TW`).

---

## 1. Dedicated Support Forum (`/support`)

The Support Forum provides an open, collaborative troubleshooting space where members can ask questions, find existing answers, and learn from staff and fellow community members.

### 1.1 Pre-Seeded Support Categories

The system initializes with 5 core categories, each tailored with FontAwesome icons and distinct brand colors:

| Category Slug | Name | Icon | Theme Color | Target Inquiries |
|:---|:---|:---:|:---:|:---|
| `account-registration` | Account & Registration | `fa-user-shield` | `#615dfa` | Verification, 2FA, password recovery, profile settings |
| `ads-campaigns` | Ads & Promotion Campaigns | `fa-bullhorn` | `#23d2e2` | Banners, text ads, smart ads, surf-to-earn, video campaigns |
| `billing-payments` | Billing, Payments & Withdrawals | `fa-credit-card` | `#00c07f` | Points wallet, payment gateway deposits, payout requests |
| `technical-issues` | Technical Issues & Bug Reports | `fa-screwdriver-wrench` | `#ff7360` | Bug reports, performance issues, platform errors |
| `suggestions` | Suggestions & Feedback | `fa-lightbulb` | `#ffbc00` | Feature requests, UI suggestions, community proposals |

### 1.2 Forum Features & Navigation

* **Homepage (`/support`):** Displays platform support statistics (total questions, solved ratio, category count), category showcase cards, live filter tabs (`All`, `Solved`, `Unsolved`), debounced real-time keyword search, and responsive topic stream.
* **Category Feed (`/support/category/{slug}`):** Dedicated listing showing topics belonging to a specific category with status filters and pagination.
* **Ask Question Flow (`/support/ask`):** Dynamic question composer with category selection, title, Markdown body, and a dynamic guidance sidebar reminding members of forum etiquette.
* **Question Thread (`/support/topic/{id}/{slug}`):** Complete discussion thread displaying verified staff badges (`is_staff`), official solution badge (`is_solution`), and an interactive 1-click **"Mark as Solution"** button.

---

## 2. Technical Support Ticket System (`/tickets`)

For confidential matters (such as billing issues, account recovery, or security disclosures), members can open private support tickets.

```
┌─────────────────────────────────────────────────────────────────┐
│                 SUPPORT TICKET LIFECYCLE                        │
├───────────────────────┬─────────────────────────────────────────┤
│ Status                │ Meaning                                 │
├───────────────────────┼─────────────────────────────────────────┤
│ Open (`open`)         │ Newly submitted by member, awaiting staff│
│ In Progress (`in_progress`) │ Assigned to staff, active diagnosis │
│ Answered (`answered`) │ Staff has replied, awaiting member check│
│ Closed (`closed`)     │ Successfully resolved or archived       │
└───────────────────────┴─────────────────────────────────────────┘
```

### 2.1 Ticket Reference Code Architecture

Each ticket receives an auto-generated, collision-free tracking code:
```
TKT - YYYYMMDD - XXXX
  │        │        └─ 4-character random uppercase alphanumeric seed
  │        └────────── Year, Month, Day of creation
  └─────────────────── Standard Support Ticket Prefix
```
Example: `TKT-20261027-A9F2`. This code is displayed in dashboards, emails, and admin logs.

### 2.2 Member Tickets Portal (`/tickets`)

* **Status Dashboard:** 4 KPI cards (Total Tickets, Open & In Progress, Answered, Closed & Resolved).
* **Create Ticket Flow (`/tickets/create`):** Form with Subject, Department selection, Priority selection, Message body, and File Upload (JPG, PNG, PDF, ZIP up to 5MB).
* **Ticket Conversation View (`/tickets/{ticketNumber}`):** Sequential message timeline showing author avatars, staff distinction badges, timestamp, attachment download links, reply composer, and self-service **"Close Ticket"** action.

---

## 3. Administrative Support & Moderation Suite

Super administrators and support moderators have access to dedicated management consoles under the **Support & Tickets** navigation dropdown in the Duralux Admin sidebar (`admin.blade.php`).

### 3.1 Ticket Management Hub (`/admin/tickets`)

* **Supervision Dashboard:** Live counts of Open, In Progress, Answered, and Closed tickets.
* **Multi-Criteria Filtering:** Filter instantly by Department (`technical`, `billing`, `account`, `general`), Priority (`low`, `medium`, `high`, `urgent`), or Status.
* **Ticket Inspection & Reply Console (`/admin/tickets/{id}`):**
  * View member dossier (member join date, active points, verification status).
  * Direct staff reply composer with attachment support.
  * 1-click Status switcher (`open` &rarr; `in_progress` &rarr; `answered` &rarr; `closed`).
  * 1-click Priority adjustment.

### 3.2 Support Forum Category Manager (`/admin/support/categories`)

* Create, edit, reorder, and delete categories.
* Custom color picker and FontAwesome icon selector.
* Modals hoisted cleanly into `@section('modals')` at layout level to prevent Bootstrap 5 backdrop stacking issues.

### 3.3 Support Forum Topic Moderation (`/admin/support/topics`)

* Overview of all community support questions.
* 1-click **Pin/Unpin** sticky status.
* 1-click **Lock/Unlock** topic to prevent further replies.
* Soft or permanent topic deletion.

---

## 4. Real-Time Notification Integration

The support system connects directly to `App\Services\NotificationService` to deliver instant updates via web notifications and Server-Sent Events (SSE):

| Trigger Event | Recipient | Notification Content | Target Action URL |
|:---|:---|:---|:---|
| **New Ticket Opened** | Administrators | Alert that a new ticket has been submitted with reference code | `/admin/tickets/{id}` |
| **Staff Reply Posted** | Ticket Author | Notice that support staff answered their ticket | `/tickets/{ticketNumber}` |
| **Ticket Status Changed** | Ticket Author | Update on ticket state (e.g., In Progress, Closed) | `/tickets/{ticketNumber}` |
| **Forum Reply Posted** | Topic Author | Community/staff replied to their support question | `/support/topic/{id}/{slug}` |
| **Solution Marked** | Reply Author | Congratulates user for providing the accepted solution | `/support/topic/{id}/{slug}` |

---

## 5. Help Center (`/help`) Cross-Linking

The Help Center (`/help`) seamlessly routes members based on their intent:
* In tutorials, the **"Ask in Support Forum"** callout links directly to `/support` instead of the general social forum.
* The **"Contact Technical Support"** callout links directly to `/tickets/create`, bypassing unstructured private messaging.

---

## 6. Multi-Language Parity (14 Locales)

All UI strings, departments, priorities, form hints, and email templates are defined in `lang/{locale}/support.php`:

```php
// Sample from lang/en/support.php
return [
    'support_center' => 'Support Center',
    'search_placeholder' => 'Search support questions, tutorials, and topics...',
    'ask_question' => 'Ask a Question',
    'solved' => 'Solved',
    'unsolved' => 'Unsolved',
    'departments' => [
        'technical' => 'Technical Support',
        'billing' => 'Billing & Accounting',
        'account' => 'Account Services',
        'general' => 'General Inquiries',
    ],
    'priorities' => [
        'low' => 'Low',
        'medium' => 'Medium',
        'high' => 'High',
        'urgent' => 'Urgent',
    ],
];
```

Supported locales: `ar`, `en`, `de`, `es`, `fa`, `fr`, `it`, `ja`, `pt`, `ru`, `sr`, `tr`, `zh_CN`, `zh_TW`.
