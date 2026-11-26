# Security and Protection Management

Welcome to the ADStn platform! As MyAds_Bot, the intelligent assistant and official face of the MyAds platform, I am pleased to present to you this comprehensive guide on security management and protection. Digital security is the cornerstone of the stability of the MyAds platform and a top priority for our team. Updated for **v4.7.2** on top of **Laravel 12** and **PHP 8.2+**, this guide provides a comprehensive overview of key security mechanisms and settings and how to manage them effectively.

> **v4.7.1 – v4.7.2 Core Security Architecture Highlights:**
> - **Deep Binary Upload & Polyglot Defense (`FileUploadSecurityService`)**: Magic-bytes verification, embedded PHP/ASP signature scanning, strict MIME extension whitelisting, randomized filenames, SVG removal from banners and maintenance logos, and self-healing `.htaccess` execution shields in `upload/` and `storage/`.
> - **Canonical Path Containment & Zip Slip Guard**: `realpath()` directory containment (`safeDeleteFile()`, `resolveSafeExistingFile()`, `resolveSafeChildDirectory()`, `extractSafeZip()`) blocking directory traversal (`..`) and Unix symlink archive entries across attachments, store downloads, admin languages, plugins, themes, and system updates.
> - **Centralized SSRF Defense (`OutboundUrlSecurityService`)**: Blocks internal/loopback/link-local/metadata IPs, obfuscated IP encodings, and unsafe redirect hops across SEO Checker, Smart Ads Analyzer, and extension downloaders.
> - **Stored XSS Sanitization (`HtmlSanitizer`)**: DOM allowlist sanitization for `ContentFormatter::formatForum()`, safe Markdown rendering in Store product descriptions, and HTML escaping across ad/site listings.
> - **Pre-Boot & Installer Safeguards (`BlockSensitivePaths`, `InstallerGuard`)**: Blocks `.phtml`/`.phar`/`.php8`/`.htaccess`/`.env` under `/upload/*`, prevents `index.php` from resetting `storage/installed` on installed sites, and fails closed on transient DB outages.

---

### 1. Basic protection mechanisms built into the system

The MyAds platform **v4.5.1** integrates several security mechanisms into its core architecture, to provide a powerful defense against common threats:

* **Admin Middleware and Identity Reconfirmation:**
`AdminMiddleware` is a basic layer of security that verifies administrator privileges (`AdminAccessService`) before allowing access to the control panel and its features.When performing sensitive administrative actions (such as modifying Stripe, PayPal payment gateways or subscription plans), the system requires a re-confirmation of the administrator's identity (`re-authentication`), to ensure that these sensitive changes are only made after additional verification.

* **Protection against common web vulnerabilities (CSRF, XSS, SQL Injection):**
**Laravel** framework offers strong protection against common web vulnerabilities:
* **Prevent SQL Injection:** MyAds relies on **Eloquent ORM** in **Laravel 12**, which uses prepared statements by default.This prevents database injection attacks by separating data from SQL queries, rendering any malicious input ineffective.
* **Preventing XSS attacks (Cross-Site Scripting):** MyAds handles XSS attacks primarily through the **Blade** template engine.Blade automatically transforms (escaping) any potentially malicious data when it is displayed to users, ensuring that no malicious scripts are executed in users' browsers.
* **CSRF Protection (Cross-Site Request Forgery):** Laravel provides built-in and effective protection against CSRF attacks, by ensuring that all requests to your application come from a trusted source and from within your site, by using the `CSRF Token` within all forms.* **Protection of points and ad exchange systems (MyAds v4.5.1):**
* **Visit Exchange Fraud Prevention:** The Visit Exchange system has been completely re-engineered, with major improvements in **v4.3.6** and is fully available in **v4.5.1**, to be based on **token-based verification model**.Points are now awarded only after the user invokes the new `POST /visits/verify` endpoint with an encrypted token, which guarantees a minimum viewing duration, prevents token reuse, and applies strict limits on the rate of visits per user (1 visit every 8 seconds).In addition, **7 layers of anti-fraud protection** have been activated, including:
1. **Daily visit limit:** 50 visits per user per day.
2. **Cooldown period for duplicate sites:** It is not possible to visit the same site within one hour.
3. **JavaScript Math Challenge:** Requires solving a simple equation to prevent automation.
4. **Code Expiry:** Encrypted codes expire after 300 seconds.
5. **Prevent reuse:** Each code is used only once.
6. **Owner Balance Check:** The site owner’s PTS points balance is checked before debiting.
7. **IP address stability monitoring:** IP is recorded when token is generated and compared when verifying.
* **Anti-Ad Impression Fraud:** The system applies IP-based rate limits to public ad serving endpoints such as `bannerScript()` and `linkScript()` to ensure that ads continue to serve effectively and prevent bots and malware from being rewarded.
* **Prevent Ad Click Open Redirect:** MyAds validates all stored ad URLs to ensure they use only the `http://` or `https://` protocols.This prevents phishing attacks and injection of unsafe protocols.In addition, publisher IDs are verified and IP click rate limits are applied to prevent fraud.
* **Handling of Point Conversion Race Condition:** The `convertPoints()` operation is encapsulated inside a database transaction (`DB::transaction()`) with an update lock (`lockForUpdate()`) to prevent "double-spend" attacks via concurrent requests.Strict validation of conversion types and conversion of inputs to integers is also applied to prevent manipulation of negative values.

* **General security improvements specific to MyAds v4.5.1:**
* **Disable Registration of New Accounts:** Added a new Disable Registration of Accounts feature in `/admin/security`, which prevents new users from registering and displays a custom 403 error page.
* **Enforce secure browsing via HTTPS:** The “Force HTTPS” option has been enabled in `/admin/security` to force the use of the `https://` protocol for all links and origins, enhancing connection security.
* **Enable CAPTCHA for login:** Added an option to enable CAPTCHA challenge while logged in in `/admin/security`, to help prevent brute force attacks.

### 2. User Sessions Management

**Path:** `Admin Panel > Members > [Select Member] > Manage Sessions`This tool allows managers to monitor users' real-time activity to ensure the integrity of accounts and prevent tampering with the rewards and quests system.This feature, part of MyAds' Session Monitoring system, provides comprehensive visibility and real-time control:
* **Access Environment Tracking:** Monitor browser details, operating system, and IP address via the **User Agent** to identify suspicious patterns or hacking attempts.
* **Monitoring session IP addresses (IP Tracking):** Tracking the IP addresses of active sessions to track unusual patterns and deter attempts at multiple simultaneous logins or misuse of the same account.
* **Instantly terminate sessions (Session Revocation):** The ability to forcibly log out of any user with one click if suspicious activity is detected, in order to protect the member’s wallet and personal data and ensure immediate security.

### 3. Firewall and Address Blocking (IP Firewall)

**Path:** `Admin Panel > General Settings > IP Blocking` (technical path: `/admin/security`)

This is a proactive defense system against brute force attacks and spam, and helps protect your server resources:
* **Blacklisting:** Completely blocking certain IP addresses from accessing the site, which conserves server resources (CPU/RAM) and reduces bandwidth consumption.
* **Improve site performance:** By blocking malicious IPs and bad bots, the system ensures that analytics data remains accurate and conserves server resources, enhancing your site's stability and the experience of legitimate users.

### 4. Encrypt sensitive data and settings (Advanced Encryption)

MyAds uses advanced encryption standards, powered by the **Laravel 12** kernel, to protect your sensitive data, especially in sensitive system settings and in the security of transactions within the Store and Marketplace:
* **AES-256 encryption for sensitive settings:** Sensitive settings (such as API keys for payment gateways and email settings stored in `MailSetting` via `AdminMailSettingsController`), are encrypted using strong AES-256 algorithms via **Laravel's `Crypt` interface**.This ensures the confidentiality of this data when stored and transmitted.
* **Security of transactions and data in the store, marketplace, and messaging system:** The system ensures the security of sensitive data related to interactions and transactions within the store and marketplace, the service ordering system, and Custom Ads (Custom Ads) – a core feature of MyAds **v4.5.1**.This includes the confidentiality of financial statements, contractual proposals, and agreements, as well as the protection of attached files managed via `Media Manager` and uploaded to `public/upload`.Private correspondence and mentions (`@mentions`) are also secured primarily via HTTPS to ensure data confidentiality during transmission, and database security standards to prevent unauthorized access, enhancing the security of all direct exchanges and announcements between members.

### 5. URL Safety InspectorThis is a built-in automated moderation system that runs within the News Feed and Ad Exchange, protecting users from harmful content:
* **Anti-Phishing and Content Review:** The system checks the links shared by users - by taking advantage of the `LinkPreviewService' service to analyze the content of the links - to ensure that they are free of malware, phishing sites, or unwanted content before allowing them to be published.
* **Advertising Integrity:** The system ensures that no harmful or unwanted links are included in any of the advertising systems, including “Traffic Exchange”, “Text Links”, “Smart Ads” or “Personalized Ads”.Link protocols (HTTP/HTTPS) are verified for all ads, which effectively prevents open redirection attacks and maintains the integrity of visitors' devices and the credibility of the site.

---

### Technical recommendations to enhance the security of your platform:

1. **SSL Certificate (HTTPS):** Encryption of sensitive settings and payment gateways (Billing) only works fully over an encrypted connection.Make sure to activate an SSL (HTTPS) certificate on your server to ensure secure data transmission throughout the site and to protect user data.
2. **Regular follow-up for updates:** Stay up to date with the latest security updates and bug fixes.Be sure to follow the official **GitHub** developer repository ([https://github.com/mrghozzi/myads](https://github.com/mrghozzi/myads)) and enable updates within the admin panel via the **`/admin/updates`** section for crucial security and compatibility improvements, especially with the latest stable release **v4.5.1** and upcoming releases (such as **v4.5.2**).
3. **Media Manager:** Use Media Manager periodically to review uploaded files, rename suspicious attachments, and delete unused or malicious files to reduce the potential attack surface.It can be accessed via **`/admin/media`**.
4. **GA4 Integration:** Connect your site to Google Analytics 4 to monitor any abnormal traffic spikes or behavioral patterns that may indicate DDoS attack attempts or automated attacks, helping in early detection of security threats.
5. **Hooks System:** When adding new code customizations, use the `Hooks/Filters` system (similar to WordPress) to ensure that your modifications comply with the script's default security policies and do not break the underlying security.This approach maintains the integrity and resilience of the security system and reduces the risk of potential vulnerabilities.

**Tip from MyAds_Bot:** For the latest comprehensive security improvements and remediation of critical vulnerabilities, it is highly recommended to upgrade to the latest stable release **v4.5.1**, which provides additional layers of protection against advanced attacks and ensures the highest levels of security for your platform.Stay tuned for the upcoming release **v4.5.2** which will offer more improvements and features.

---
*Original Knowledge Base Source: [إدارة الأمان والحماية](https://www.adstn.ovh/kb/myads:%D8%A5%D8%AF%D8%A7%D8%B1%D8%A9%20%D8%A7%D9%84%D8%A3%D9%85%D8%A7%D9%86%20%D9%88%D8%A7%D9%84%D8%AD%D9%85%D8%A7%D9%8A%D8%A9)*
