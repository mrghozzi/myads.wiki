# System Logs and Auto Cleanup

Managing System Logs is an essential element in ensuring server stability and maintaining efficient performance.In **MyAds v4.5.1**, drastic improvements have been made to prevent the consumption of hard disk space and avoid bloated log files, with a daily rotation system and built-in automatic cleaning, in addition to addressing previous errors and providing accurate reports.

---

## 1. The most prominent features and improvements in MyAds v4.5.1

The records management system has been enhanced in this release to include:

* **Daily Log Rotation:** The system automatically rotates log files daily, preventing a single log file from becoming bloated and maintaining a reasonable size for each file.
* **Built-in Automated Cleanup:** Managers can activate and configure an automatic cleanup system that deletes old log files based on a specified retention period (for example, keep logs for only 7 days).
* **Fix for 500 Error: The problem of HTTP 500 error appearing when trying to save automatic database cleanup settings has been resolved.Log retention and auto-clean settings are now saved correctly and reliably.
* **Improved Feedback messages:** When manually cleaning records, only a general success message will appear.Instead, the system will display accurate information about the space that has been freed, or will clearly explain why cleaning is not needed (for example, if the records are within the retention period or have not exceeded the maximum size).
* **Support for `messages.max_log_size` translation key:** This key has been added for all supported languages ​​(14 languages) to be compatible with the user interface.
* **Expanded Manual Cleanup Options:** The Manual Cleanup section of the dashboard has been expanded to include all ad event types (Smart Ad Impressions, Custom Ad Events, Banner Impressions, Ad Event Logs, SEO Metrics), with clear buttons to perform manual cleaning for each.

---

##2. How to manage system registries and automatic cleaning

To manage system logs and configure automatic cleaning settings, follow these steps:1. **Access the Administrator Control Panel:** Log in to the Administrator Control Panel.
2. **Go to Database Cleanup Settings:** From the side menu, go to **"Settings"** and then choose **"Database Cleanup"** (or a similar path such as `/admin/database-cleanup`).
3. **Configure automatic cleaning settings:**
* You will find a section dedicated to configuring the Retention Period.You can specify the number of days for which you want to keep system logs.
* Activate the “Automatic Cleanup” option if you want the system to delete old records automatically.
* You can also specify a Max Log File Size to ensure that individual files do not become bloated.
* After adjusting the settings, click the “Save” button to apply the changes.(Error 500 when saving has been resolved in this version).
4. **Manual cleaning of records:**
* On the same page, you will find the “Manual Cleanup” section.
* You can click the “Clean Logs” button to run the cleaning process manually.
* The system will then display the space that has been freed up or the reason why cleaning is not needed.
* This section has been expanded to include manual cleanup options for different types of system data, such as:
* Smart Ad Impressions records
* Custom Ad Events
* Banner Impressions
* Ad Event Logs
* SEO Metrics
* Use these options to manually clean up old data as needed.

---

## 3. The importance of records management

* **Conserve disk space:** Oversized registers prevent taking up too much hard drive space, ensuring space is available for essential content and data.
* **Improve server performance:** Large records reduce server performance when trying to read or process them.Effective management ensures faster response.
* **Ease of troubleshooting:** With organized and up-to-date logs, it becomes easier for managers and developers to identify and analyze problems and errors when they occur.
* **Security Compliance:** Logs help the organization track activities on the site, which is essential for security audits and identifying any suspicious activities.

---

With these improvements in MyAds v4.5.1, you have greater and more efficient control over system log management, contributing to a stable, fast-performing site.

---
*Original Knowledge Base Source: [دليل تحسين إدارة سجلات النظام (Logs) والتنظيف التلقائي في MyAds v4.4.6](https://www.adstn.ovh/kb/myads:%D8%AF%D9%84%D9%8A%D9%84%20%D8%AA%D8%AD%D8%B3%D9%8A%D9%86%20%D8%A5%D8%AF%D8%A7%D8%B1%D8%A9%20%D8%B3%D8%AC%D9%84%D8%A7%D8%AA%20%D8%A7%D9%84%D9%86%D8%B8%D8%A7%D9%85%20%28Logs%29%20%D9%88%D8%A7%D9%84%D8%AA%D9%86%D8%B8%D9%8A%D9%81%20%D8%A7%D9%84%D8%AA%D9%84%D9%82%D8%A7%D8%A6%D9%8A%20%D9%81%D9%8A%20MyAds%20v4.4.6)*
