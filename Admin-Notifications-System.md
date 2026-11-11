# Admin Notifications System

MyAds Admin Notifications is a centralized and intelligent tool for managing and monitoring your platform.Relying on the dedicated `AdminNotificationService`, this system provides centralized and comprehensive alerts about critical events and tasks, ensuring that you stay informed and making it easier for you to take the necessary actions to ensure the stability and safety of the platform.

## What are admin notifications?

Admin notifications are grouped alerts that appear directly in the Admin Panel.These alerts are designed to provide a quick, comprehensive view of the status of your MyAds system, alerting you to pending tasks, potential issues, and important updates related to billing, reporting, and system updates and extensions.

## Where notifications appear

Administrator notifications appear in the upper right of the Admin Panel interface.You'll usually find it as a bell icon that displays the number of new or unread alerts, making it easy to notice and access once you're logged in.

## Main admin notification types

The MyAds system collects alerts and automatically classifies them into the following categories, to ensure comprehensive coverage of various management aspects:

1. **Billing Alerts:**
* Notifications of new subscription requests that require manual review (such as bank transfers or pending payments).
* Alerts about failed payments, canceled subscriptions, or pending purchase orders in the subscription store.
* **Relevant administrative path:** `/admin/billing`

2. **Reports Alerts:**
* New reports from users about content that violates the rules or any abuse on the platform (such as posts, comments, ads).
* **Relevant administrative path:** `/admin/reports`

3. **System & Extension Updates alerts:**
* Notification of the availability of new and stable versions of MyAds script (such as the current version `v4.5.5` or the upcoming `v4.5.6`).
* Alerts for critical security updates that require immediate implementation.
* Notifications of the availability of updated versions of installed plugins, which are managed via `MarketplaceExtensionFeedController`.
* **Relevant administrative path:** `/admin/updates` (where all system updates and add-ons are displayed together).

## How to make notifications and specify permissions

MyAds' notification system is based on a custom `AdminNotificationService`, which collects pending administrative tasks (such as billing, reports, and system updates) and filters them based on Permission-Based Visibility.This ensures that each administrator only sees alerts that are directly related to their tasks and responsibilities:

* **Filter by permissions:** If an administrator account has access to a specific administrative section (such as `billing`, `reports`, or `updates`), it will only receive notifications related to that section.This ensures focus and reduces unnecessary alerts.
* **Smart Grouping:** The system groups similar notifications and presents them in a concise, clear view, reducing clutter and helping you focus on more important tasks.
* **Automatic and Instant Update:** Notifications are dynamically updated to reflect the latest system status, with support for instant updates via the built-in Server-Sent Events (SSE) Engine (RT-04), ensuring you always receive accurate and up-to-date information in real time without the need to manually refresh the page.

## Mobile App Push Notifications Management (`/admin/settings/mobile`)

Starting in **v4.7.0**, MYADS features a dedicated **Mobile Push Notification Engine** powered by Google Firebase Cloud Messaging (FCM). Platform administrators can configure and monitor mobile push delivery directly from `/admin/settings/mobile`:

### 1. Dual Protocol Support
* **FCM HTTP v1 (OAuth2 — Recommended):** Modern, high-security protocol using Google Cloud Service Account credentials with short-lived access tokens signed via RS256 JWTs.
* **Legacy HTTP Protocol:** Backward-compatible protocol utilizing a static Server Key.

### 2. Configuration Steps
1. Navigate to **Admin Panel -> Settings -> Mobile Settings** (`/admin/settings/mobile`).
2. Select your preferred dispatch mode (**FCM HTTP v1** or **Legacy Protocol**).
3. If using **HTTP v1**:
   - Provide your **Firebase Project ID** (e.g. `myads-platform`).
   - Upload your Google Cloud Service Account JSON file (or specify an absolute filesystem path). The system securely stores it in `storage/app/firebase/service-account.json`.
4. If using **Legacy Protocol**:
   - Enter your Firebase **Cloud Messaging Server Key**.
5. Save settings.

### 3. Monitoring & Testing
* **Registered Device Counter:** Displays the live number of active mobile devices registered across all platform members.
* **Live Test Push Dispatcher:** Administrators can click **Send Test Push Notification** to launch a modal, select a registered device or supply a custom token, define a custom title and body, and trigger an instant test push. The system provides real-time HTTP response status and error diagnostics.

## Manage notifications effectively

To get the most out of the admin notifications system, follow these steps:

1. **Quick Access:** Click on the notifications icon in the control panel bar to instantly access the list of pending alerts.
2. **Processing tasks:** Click on any notification to go directly to the relevant page in the administrative control panel, where you can take the necessary actions.
3. **Mark as read:** After reviewing notifications or completing related tasks, you can mark them as read to remove them from the list of active notifications to keep your to-do list clear.

By making effective use of the admin notification system, you can enhance the efficiency of managing your MyAds platform, reduce response time to issues, and increase the productivity of your management team.

---
*Original Knowledge Base Source: [دليل إشعارات المسؤول في MyAds: مراقبة نظامك بكفاءة](https://www.adstn.ovh/kb/myads:%D8%AF%D9%84%D9%8A%D9%84%20%D8%A5%D8%B4%D8%B9%D8%A7%D8%B1%D8%A7%D8%AA%20%D8%A7%D9%84%D9%85%D8%B3%D8%A4%D9%88%D9%84%20%D9%81%D9%8A%20MyAds:%20%D9%85%D8%B1%D8%A7%D9%82%D8%A8%D8%A9%20%D9%86%D8%B8%D8%A7%D9%85%D9%83%20%D8%A8%D9%83%D9%81%D8%A7%D8%A1%D8%A9)*
