# Database Maintenance Artisan Cleanup

### Guide to automatic database maintenance and manual cleanup via Artisan commands in MyAds (v4.5.2)

#### Introduction

Maintaining the performance and speed of the MyAds platform is critical to ensuring the best user experience and efficient internal operations.As time goes by and data accumulates, databases, cache files, sessions, as well as log files may become bloated, negatively impacting performance, especially in shared hosting environments that may not support fully or regularly scheduled Cron jobs.

In recent versions of the MyAds script, with ongoing updates starting in **v4.4.6** and fully integrated into the current stable version **v4.5.2**, significant improvements have been introduced to address these issues.These improvements include an intelligent automated maintenance system and new Artisan commands that give you full control over cleaning databases, storage files, and registries, ensuring your system stays lean, efficient, and maximizes performance.

---

### 1. Automatic maintenance of database and storage files (Probabilistic Garbage Collection)

To overcome the challenges of shared hosting that may not support Cron jobs, MyAds v4.5.2 introduces a **automated database and storage file maintenance** mechanism that operates probabilistically (Probabilistic Garbage Collection).This means that the system runs a light garbage collection of some tables and files once out of a certain number of ad requests, reducing the need for manual intervention or setting up complex Cron jobs.

**How it works:**
This mechanism targets tables and storage files where data accumulates quickly and causes bloat, such as:
* `banner_impressions`: To record the impressions of banner ads.
* `smart_ad_impressions`: To record smart ad impressions.
* `seo_daily_metrics`: For daily SEO metrics.
* `custom_ad_events`: for custom ad events.
* Cache files have expired.
* Old and unused Session Files.

This mechanism automatically clears old logs and files, based on retention periods specified in administrator settings, preventing database and storage file bloat and ensuring the system remains lean and efficient.

---

### 2. Improved database cleanup control panel

The “**Database Cleanup**” page in the Admin Dashboard (`/admin/database-cleanup`) has been enhanced in v4.5.2 to provide comprehensive visibility and control over various aspects of maintenance:* **Real-time table sizes:** You can now see the size of each of your target tables (in MB) and the current number of rows.
* **Configurable Retention Periods:** You can define custom retention periods for each schedule (for example, retain data for 30 days, 90 days, or 365 days).
* **Switch Automatic Cleanup Mode:** You can activate or disable the Probabilistic Cleanup feature.
* **Clear Cache and Sessions:** The page now provides buttons to manually “Clear Expired Cache Files” and “Clear Old Session Files” with the click of a button.
* **Manage Log Files:** A new section has been added to monitor and manage log files, displaying the total log folder size and number of files, with a manual button for “Clean Logs”.You can also specify log file retention period and maximum Monolithic Log Size via settings.

---

### 3. Artisan commands for manual and scheduled cleaning

In addition to automated maintenance, MyAds v4.5.2 offers powerful Artisan commands to enable manual cleaning or scheduling via Cron Jobs for those with access:

#### A.`myads:db-cleanup` command

This command is used to run a deep database cleanup manually or via scheduled Cron jobs.

**What does he do:**
Clears old records from target tables (`banner_impressions`, `smart_ad_impressions`, `seo_daily_metrics`, `custom_ad_events`) based on the retention periods specified in administrator settings.

**How ​​to use:**```bash
php artisan myads:db-cleanup
```When you run the command, a **Before and After Cleanup** report will be displayed showing the size of the tables and the number of rows affected.It is recommended that you schedule this command to run daily at a low usage time (such as 03:00 AM).

#### b.`myads:prune-storage` command

This is essential to conserve your storage space by removing old temporary files.

**What does he do:**
It removes:
* Cache files have expired.
* Old and unused Session Files.

**How ​​to use:**```bash
php artisan myads:prune-storage
```As with `myads:db-cleanup`, you can schedule this command to run daily (such as 03:30 AM) to ensure that your storage space remains clean and organized.

#### c.`myads:log-cleanup` command (new in v4.4.6)

This command was introduced in v4.4.6 (and fully available in the current stable version v4.5.2) to effectively manage log files and prevent them from bloating.

**What does he do:**
* Removes rotated log files whose retention period has expired (older than 7 days by default or by settings).
* Shrinks the size of the monolithic log file (monolithic `laravel.log`) if it exceeds a certain size (10MB by default), keeping the most recent entries.
* Clears temporary log files.

**How ​​to use:**```bash
php artisan myads:log-cleanup
```This command is automatically scheduled to run daily in MyAds v4.5.2 (usually at 04:00 AM) for sites that support Cron jobs.It can also be operated manually if necessary.

---

### Conclusion

These improvements in MyAds **v4.5.2** are a big step towards providing a more stable and efficient platform, especially for sites hosted on shared environments.With automated maintenance and powerful Artisan commands, you can now manage your site's performance and avoid data and log bloat easily and effectively, ensuring a seamless experience for you and your users.

---
*Original Knowledge Base Source: [دليل الصيانة التلقائية لقواعد البيانات والتنظيف اليدوي عبر أوامر Artisan في MyAds (v4.4.4)](https://www.adstn.ovh/kb/myads:%D8%AF%D9%84%D9%8A%D9%84%20%D8%A7%D9%84%D8%B5%D9%8A%D8%A7%D9%86%D8%A9%20%D8%A7%D9%84%D8%AA%D9%84%D9%82%D8%A7%D8%A6%D9%8A%D8%A9%20%D9%84%D9%82%D9%88%D8%A7%D8%B9%D8%AF%20%D8%A7%D9%84%D8%A8%D9%8A%D8%A7%D9%86%D8%A7%D8%AA%20%D9%88%D8%A7%D9%84%D8%AA%D9%86%D8%B8%D9%8A%D9%81%20%D8%A7%D9%84%D9%8A%D8%AF%D9%88%D9%8A%20%D8%B9%D8%A8%D8%B1%20%D8%A3%D9%88%D8%A7%D9%85%D8%B1%20Artisan%20%D9%81%D9%8A%20MyAds%20%28v4.4.4%29)*
