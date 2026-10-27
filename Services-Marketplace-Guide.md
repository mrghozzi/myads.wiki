# Services Marketplace Guide (v4.6.4)

### Introduction

The **Services Marketplace** (`/orders`) is MYADS's integrated peer-to-peer freelance and digital services exchange. It connects members who need specialized digital services (service requesters or buyers) with skilled community professionals (service providers or sellers) specializing in web development, graphic design, SEO optimization, copywriting, script customization, and social media campaigns.

Operating under a structured bulletin architecture, the marketplace streamlines the complete project lifecycle—from public request publishing and competitive bidding to contract awarding, milestone delivery, revision tracking, mutual 5-star ratings, and admin oversight.

```mermaid
sequenceDiagram
    autonumber
    actor Buyer as Service Requester (Buyer)
    participant Platform as MYADS Marketplace (/orders)
    actor Provider as Service Provider (Seller)
    actor Admin as Admin Console (/admin/orders)

    Buyer->>Platform: Publishes Service Request (/orders/create)
    Provider->>Platform: Submits Proposal Bid (/orders/{id}/offers)
    Buyer->>Platform: Reviews Offers & Awards Contract (/orders/{id}/award)
    Provider->>Platform: Commences Work & Submits Deliverable (/orders/{id}/deliver)
    alt Revisions Requested
        Buyer->>Platform: Requests Adjustments (/orders/{id}/revision)
        Provider->>Platform: Updates Deliverable
    end
    Buyer->>Platform: Accepts Work & Marks Completed (/orders/{id}/complete)
    Buyer->>Platform: Submits 5-Star Rating & Review (/orders/{id}/rate)
    Admin->>Platform: Monitors Lifecycle & Resolves Disputes
```

---

## 🚀 Key Highlights & Capabilities

* **Dedicated Tender Marketplace (`/orders`):** Public discovery stream with search filters by category, budget range, and publication recency.
* **Structured Request Composer (`/orders/create`):** Define clear requirements, expected delivery timeframe (in days), PTS budget, and attach specification files (PDF, ZIP, DOCX, PNG up to 10MB).
* **Competitive Provider Bidding (`/orders/{id}/offers`):** Service providers submit tailored proposals, delivery commitments, custom pricing, and portfolio links.
* **5-Stage Contract Lifecycle:** Clear milestone tracking (`open` &rarr; `in_progress` &rarr; `delivered` &rarr; `revision` &rarr; `completed` / `cancelled`).
* **Interactive Deliverable Handoff:** Dedicated deliverable upload and download endpoints (`/orders/{id}/deliver`, `/orders/{id}/deliverable`).
* **Two-Sided 5-Star Rating Engine:** Authentic reviews and feedback left by both parties upon completion to build community reputation.
* **Admin Supervision Suite (`/admin/orders`):** Full administrative dashboard for order tracking, admin internal notes, CSV export, and dispute closure.
* **Bulletin Model Non-Escrow Policy:** Clear legal terms governing peer-to-peer agreement terms.

---

## 1. Publishing a Service Request (For Buyers)

If you need professional work completed:

1. **Access the Request Composer:**
   - Navigate to `/orders` and click **+ Post Service Request** (or visit `/orders/create`).
2. **Provide Project Details:**
   - **Title:** A concise, descriptive summary of what you need (e.g., *"Design 4 Animated HTML5 Ad Banners 300x250"*).
   - **Category:** Select the target service category (Web Development, Graphic Design, SEO & Marketing, Video Editing, Writing & Translation).
   - **Budget:** Specify your allocated budget in Points (`PTS`) or fiat currency equivalent.
   - **Delivery Time:** Expected completion window in days.
   - **Detailed Description:** Outline exact requirements, deliverables, technical specifications, and milestones.
   - **Attachments:** Upload wireframes, brand assets, or project documents.
3. **Publishing:**
   - Once submitted, your request is published to the open marketplace stream and becomes visible to qualified providers.
   - You can view and manage all your active requests under **My Requests** (`/orders/mine`).

---

## 2. Reviewing Bids & Awarding the Contract

As service providers discover your request, they submit competitive proposals:

1. **Notification:** You receive instant in-app alerts and notifications whenever a provider bids on your request.
2. **Comparing Proposals:**
   - Open your order details page (`/orders/{id}`).
   - Review each bidder's proposed price, turnaround time, cover letter, and attached portfolio samples.
   - Click on the provider's username to inspect their public profile, verification badges, and previous client reviews.
3. **Awarding the Project:**
   - Once you select the ideal candidate, click **Award Contract** (`POST /orders/{id}/award`).
   - The order status automatically transitions from `open` to `in_progress`.
   - Other pending bids are archived, and a direct contract collaboration space is activated between you and the awarded provider.

---

## 3. The 5-Stage Contract Execution Lifecycle

```
┌─────────────────────────────────────────────────────────────────┐
│               SERVICES MARKETPLACE LIFECYCLE                    │
├───────────────────────┬─────────────────────────────────────────┤
│ Status                │ Description                             │
├───────────────────────┼─────────────────────────────────────────┤
│ Open (`open`)         │ Published, accepting proposals from sellers│
│ In Progress (`in_progress`) │ Awarded to provider; work underway │
│ Delivered (`delivered`) │ Provider uploaded final deliverable files │
│ Revision (`revision`) │ Buyer requested specific modifications  │
│ Completed (`completed`) │ Final work approved; mutual reviews submitted │
│ Cancelled (`cancelled`) │ Contract voided by mutual agreement or admin │
└───────────────────────┴─────────────────────────────────────────┘
```

### Stage 1: Work In Progress (`in_progress`)
The awarded provider starts implementation (`POST /orders/{id}/start`). Both parties communicate directly via the contract timeline or internal messages to clarify requirements and share progress updates.

### Stage 2: Deliverable Submission (`delivered`)
When the work is finished, the provider uploads the final deliverable files (e.g., code archive, vector designs, video render) via the **Deliver Work** form (`POST /orders/{id}/deliver`).

### Stage 3: Review & Revision Workflow (`revision`)
The buyer inspects the delivered files (`GET /orders/{id}/deliverable`).
- If adjustments are required, the buyer clicks **Request Revision** (`POST /orders/{id}/revision`), specifying the required changes.
- The status returns to `revision`, allowing the provider to modify the deliverable and resubmit.

### Stage 4: Approval & Completion (`completed`)
When the buyer is satisfied with the deliverable, they click **Accept & Mark Complete** (`POST /orders/{id}/complete`). The contract is officially finalized.

### Stage 5: Mutual Rating & Reviews (`POST /orders/{id}/rate`)
Both the buyer and provider submit 5-star ratings and written reviews reflecting their experience. These ratings calculate overall seller satisfaction scores and build verified credibility across the platform.

---

## 4. Administrative Oversight & Dispute Resolution (`/admin/orders`)

Platform administrators have full oversight of all marketplace transactions:

* **Orders Hub (`/admin/orders`):** Filter orders by status (`open`, `in_progress`, `delivered`, `completed`, `cancelled`), category, or search keywords.
* **Order Inspection (`/admin/orders/{id}`):** View the complete audit trail, submitted proposals, deliverable download links, and chat records.
* **Admin Notes (`POST /admin/orders/{id}/admin-notes`):** Add internal administrative notes for compliance and dispute records.
* **Dispute Handling:** Admins can mediate disagreements, enforce revisions, cancel problematic orders (`POST /admin/orders/{id}/cancel`), or close completed contracts (`POST /admin/orders/{id}/close`).
* **CSV Export (`/admin/orders/export`):** Export marketplace activity, budgets, and completion metrics for accounting and audit compliance.

---

## 5. Bulletin Model Non-Escrow Policy

Under the platform's Terms of Service:
* MYADS provides the software infrastructure, discovery engine, and communication tools for peer-to-peer services.
* The platform functions as an open discovery bulletin and does not act as an escrow agent or financial guarantor for external third-party payments.
* Members are encouraged to communicate clearly, establish milestone expectations, and utilize verified profiles.

---

## 6. Related Documentation

* For service providers and freelancers looking to submit bids: see [Service Providers Guide](Service-Providers-Guide).
* For detailed contract timeline management: see [Active Service Contracts Guide](Active-Service-Contracts-Guide).
