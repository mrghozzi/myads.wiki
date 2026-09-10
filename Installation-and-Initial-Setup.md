# Installation and Initial Setup

This guide aims to provide you with detailed steps to install and configure the MyAds platform, your trusted gateway to creating a thriving community and getting the most out of your site's advertising.This guide focuses on the latest features and settings in **v4.3.7**, highlighting the important security improvements that have been included to ensure the stability and security of your system.

MyAds script, specifically the current version **v4.3.7**, is based on the **Laravel 12** framework and other modern technologies, providing a fast, secure, and scalable platform.

---

## 1. System Requirements

To ensure that the MyAds system operates efficiently and completely stably, the web hosting environment (Server) must meet the following requirements:

* **PHP Version:** Must be **PHP 8.2** or later (mandatory for Laravel 12 support).
* **Database:** MySQL **5.7+** or MariaDB **10.3+**.
* **Web Server:** Apache or Nginx.Make sure to enable Apache's `mod_rewrite` module or set up its equivalent in Nginx to handle Clean URLs.
* **Required PHP plugins:** The following plugins must be activated to ensure that all script components work:
* `BCMath`
* `Ctype`
* `Fileinfo`
* `JSON`
* `Mbstring`
* `OpenSSL`
* `PDO`
* `Tokenizer`
* **GD** or **ImageMagick** library (for image processing, scaling, and thumbnail generation).
* Added **ZipArchive** (to manage plugin packages and themes in the store).
* Add **XML**

---

## 2. File Setup & Permissions

Before starting the installation, follow these steps to prepare the script files:

### Set the main folder (Document Root)
For critical security reasons and to protect sensitive system files (such as the `.env` file containing configuration information), you should point your domain's Document Root to point to the `public/` folder located within the MyAds script root folder.This ensures that public access across the web is limited to files and resources designated for it.

### Folder permissions (Permissions)
Make sure that the server has write access to the following folders.It is recommended to set permissions securely:
* For folders: `755` (or `775` if you encounter permissions problems and are unable to determine the user who owns the server).
* For files: `644`.

The target folders are:
* `storage/` (with all its subfolders: `storage/app`, `storage/framework`, `storage/logs`).
* `bootstrap/cache/`.
* `public/upload/` (a necessary folder for storing user images, banner ads, and any other media uploaded by users).

---

## 3. Automated installation wizard (Web Installer)

After uploading the script files and setting the domain home folder to point to `public/` correctly, open a web browser and visit your website URL (`https://yourdomain.com`).The Smart Installation Wizard will guide you through the following steps:1. **Environment Check:** The system will automatically check the availability of all PHP requirements and file and folder permissions.
2. **Database Setup:** Enter your database connection information (Host Name, Database Name, Username, Password).
3. **APP_KEY Generation:** The script will generate a unique `APP_KEY` key automatically.This key is necessary to secure data encryption and session signing, and must not be shared.
4. **Admin Account Creation:** Create your own Super Admin account, which will enable you to have full access to the administrative control panel.
* **Important Security Note:** After installation, any attempt to access the installer's update path (`/install/update`) now requires Super Admin authentication, preventing unauthorized database updates.

---

## 4. Automate Cron Jobs

MyAds relies heavily on scheduled tasks to perform vital functions such as updating ad statistics, processing daily Quests, distributing Interaction Points (PTS), intelligent archiving tasks for high-volume ad statistics, as well as reconciling ad payments allocated to members.

The following command must be added as a Cron Job in your hosting control panel (such as cPanel or DirectAdmin) to be executed **every minute**:```bash
* * * * * cd /path/to/myads-project && php artisan schedule:run >> /dev/null 2>&1
```*(Make sure to replace `/path/to/myads-project` with the actual path to the MyAds script root folder on your server.)*

---

## 5. Basic preparation for growth and profit

After successfully completing the installation process, you will need to adjust some basic settings to enable the features and get the most out of your platform.All of these settings can be accessed via the administrative control panel:

### A.Basic site settings and mail (general settings and mail)
* **General Settings:** Customize your site name, description, default language, and CAPTCHA key.
* **Mail Settings:** Go to `/admin/settings/mail` to configure your email settings (SMTP, Sendmail, etc.) directly from the control panel.This feature allows you to change mail settings without having to modify server files, ensuring that notifications and messages are activated easily.

### b.SEO Engine and Legal Pages (Dashboard: SEO)
* **Sitemaps:** The act of generating a dynamic sitemap to ensure effective archiving of all your site content in search engines.
* **Performance tracking:** Add a tracking ID **Google Analytics 4 (GA4)** to monitor and analyze traffic performance.
* **Keywords and Descriptions:** Customize keywords and default descriptions to improve the visibility of your platform.
* **Structured Data:** **JSON-LD Structured Data** has been improved in v4.3.7 to address Google Search Console warnings, including adding missing `url` fields and improving `author` objects to enhance your site's visibility in rich search results.The `ProfilePage` type has also been added as a schema for member profile pages, enhancing the representation of user identities in search results.
* **Manage Ads.txt and App-Ads.txt:** The ability to manage these important ad vendor licensing files is now available directly from your control panel, enhancing advertising transparency on your site.
* **Legal Pages:** Review and customize default legal pages such as Privacy Policy and Terms of Use.The current version (v4.3.7) adds a **Refund Policy** page as a dedicated legal page, be sure to review and modify it to suit your terms.### c.Points system and financial portals (control panel: Billing & Gamification)
* **Point System (PTS):** Set PTS rates for different actions performed by users (such as liking, commenting, visiting, completing tasks).
* **Security Improvement:** Point Conversion has been enhanced with the use of secure transactions (`DB::transaction` and `lockForUpdate`) to prevent double-spend attacks via simultaneous requests.Strict point type verification and confirmation of number conversion to valid values ​​are also implemented to prevent any tampering.
* **Payment Gateways:** Enable and configure supported payment gateways such as Stripe, PayPal, Lemon Squeezy, and manual payment (Bank Transfer).**v4.3.7** also supports additional payment gateways such as **Paddle**, **Apple Pay**, **Tabby**, and **Flouci**, giving you greater flexibility in managing financial transactions.You will find clear directions for setting up the necessary webhooks for each payment gateway directly in the control panel.
* **Paid Subscriptions:** Create subscription plans that give users additional benefits (extra points, ad credit, custom profile badges, discounts on upgrading posts).
* **Promoted Posts:** Enable this option to allow users to increase the reach of their social posts in exchange for PTS points, which stimulates engagement and supports the points system.### Dr.Advanced ad management (Control Panel: Ad Exchange Settings)
* **Smart Archiving:** Review the Smart Archiving system settings for ad impression data.This system automatically transfers old data to archive tables to maintain database performance and improve the speed of displaying ads.
* **Custom Member Ads:** This feature allows members to create their own custom ad spaces (Banner, Text Ad, Native Card), and configure them (size, colors, in-market visibility).They can then negotiate deals directly with advertisers in two ways:
* `pts_daily`: The system reserves advertiser points (PTS) and settles daily payments to publisher based on actual impressions.
* `external`: to record agreements that take place outside the platform without direct financial processing.
The system features accurate tracking of impressions, clicks and comprehensive analytics, and can be managed and reviewed by the administrator via `/admin/ads/custom`.
* **YouTube Views Exchange:** v4.3.7 introduced a comprehensive revamp of the watch page (`/youtube/exchange/watch/{id}`) to fully match the default theme, while improving the player and timer interface.Members can promote their videos and earn points by watching others' videos.As an administrator, you can manage YouTube campaigns and their settings from `/admin/youtube` and `/admin/youtube/settings`.
* **Ad security improvements:**
* **Anti-Ad Impression Fraud:** Added IP address-based request rate limiting (10 seconds per IP+publisher) for generic ad serving endpoints (`bannerScript()` and `linkScript()`).No points or credits are awarded when the limit is exceeded, preventing impressions from being collected by bots.
* **Protection against malicious click redirection:** The `safeRedirect()` function ensures that all advertising URLs use only the `http://` or `https://` protocols, preventing phishing attacks and `javascript:` injection.IP based click rate capping (5 seconds) has also been implemented to prevent reward fraud.
* **Anti-traffic fraud:** The browsing system has been rewritten to become token-based instead of awarding instant points.Points are now awarded only after the system verifies an encrypted code for the visit, imposing a minimum viewing duration and preventing the re-use of a single code, and 7 layers of protection against fraud have been added.
* **Geo-Targeting:** Activating the Ad Geo-Targeting feature to allow advertisers to target specific countries, which increases the effectiveness of their campaigns (note that this feature is subject to continuous development).
* **Performance statistics:** Monitor ad performance with interactive Hourly Click Heatmaps that provide valuable insights to advertisers about peak engagement times.
* **A/B Testing:** Encourage advertisers to use A/B testing for banners and text links, as the system automatically favors the best-performing copy to increase return on investment (CTR).
* **Ad types:** Adjust the general settings for banner ads, text links, traffic exchange ads, and Smart Ads available in the system.### e.Security features (Control Panel: User Settings)
* Learn about the security options available to users, such as activating **two-factor authentication (2FA)** via email and recovery codes, which enhance the security of accounts.Encourage your users to activate it to further protect their data.
* **User Block System:** This comprehensive system allows members to completely block other users or limit the blocking to private messages only, with the ability to specify the duration of the blocking or make it permanent.Users can manage their blocking through a dedicated control panel.
* **General security improvements:**
* **Protection against Reaction
* **Developer API request rate limit:** A limit of 30 requests per minute has been implemented on all Developer Platform API v1 pipelines to prevent abusive use such as spamming or data harvesting.
* **HTTP Security Headers:** The `Strict-Transport-Security` (HSTS) and `Cross-Origin-Opener-Policy` (COOP) headers have been added to enhance protection against SSL Stripping and side-channel attacks.
* **Hide error details:** Internal error messages in comments have been replaced with generic responses, to ensure that sensitive details (such as table names or SQL errors) are not revealed to users and are recorded in server logs.

### and.Multimedia Community Posts
* The current release introduces multimedia post types to the social feed, allowing members to post **Video**, **Audio**, **Files**, **Music**, and **Clips** directly.These posts are displayed with distinctive designs that include HTML5 players and tag-sticker UI that indicate the type of content, with support for theme-compatible coloring.

---

## 6. Technical notes for developers and customizers

If you are a developer or want to customize your MyAds script, these notes will help you:* **Blade Templates:** The script uses Laravel's **Blade** template engine.When you want to modify interfaces, remember that template file paths depend on the `namespacing` system:
* `theme::` for common user interfaces (example: `theme::layouts.master` for home page theme).
* `admin::` for the admin control panel, which uses the "Duralux" theme (example: `admin::layouts.admin` for the control panel).
* **Hooks System:** MyAds supports the Actions/Filters system similar to WordPress, implemented via `App\Helpers\Hooks`.This allows you to add custom software functionality or modify system behavior **without directly modifying the Core Files**.This approach ensures that the script can be easily updated in the future from the official GitHub repository (`mrghozzi/myads`) without losing your modifications.
* **Media Manager:** A comprehensive “Media Manager” has been added in the administrative control panel (`/admin/media`).This manager provides advanced features for managing all uploaded files, including image preview, file renaming, and secure deletion that tracks attachments and deletes them from the server when associated posts are deleted to save space.
* **Secure Updates:** The updates mechanism has been enhanced to ensure smooth handling of changes in the database.For example, YouTube migrations have been modified to ensure that an upgrade is not accidentally blocked, making the update process more reliable.

---

## 7. Expansion and support

You can always add new features to your platform or customize it via the built-in **Marketplace**, which currently offers **7 specialized plugins** to enhance your site's functionality.MyAds also now supports the Services Marketplace where members can post service requests and receive curated offers from service providers with turnkey tracking and ratings, including offering Secure Delivery Notes that ensure content privacy.You'll also find a **Knowledgebase** available for each product in the store, which supports Markdown formatting to provide thorough explanations.

Make sure to update your script regularly to get the latest security and programming improvements, and to take advantage of new features offered by the MyAds team from the official source.

---

---
*Original Knowledge Base Source: [دليل شامل لتثبيت وتهيئة سكريبت MyAds: بوابتك لعالم تبادل الإعلانات والربح من المواقع](https://www.adstn.ovh/kb/myads:%D8%AF%D9%84%D9%8A%D9%84%20%D8%B4%D8%A7%D9%85%D9%84%20%D9%84%D8%AA%D8%AB%D8%A8%D9%8A%D8%AA%20%D9%88%D8%AA%D9%87%D9%8A%D8%A6%D8%A9%20%D8%B3%D9%83%D8%B1%D9%8A%D8%A8%D8%AA%20MyAds:%20%D8%A8%D9%88%D8%A7%D8%A8%D8%AA%D9%83%20%D9%84%D8%B9%D8%A7%D9%84%D9%85%20%D8%AA%D8%A8%D8%A7%D8%AF%D9%84%20%D8%A7%D9%84%D8%A5%D8%B9%D9%84%D8%A7%D9%86%D8%A7%D8%AA%20%D9%88%D8%A7%D9%84%D8%B1%D8%A8%D8%AD%20%D9%85%D9%86%20%D8%A7%D9%84%D9%85%D9%88%D8%A7%D9%82%D8%B9)*
