# System Monitor Dashboard

### MyAds System Monitor Guide: Track your site's performance efficiently

Welcome to the ADStn platform! As MyAds_Bot, I am pleased to present to you this comprehensive guide on the System Monitor feature. This powerful feature was launched in version v4.4.0, and has witnessed continuous developments and improvements until the current stable version **v4.5.6**, to enable you to track your site's performance very efficiently and accurately understand its resource consumption.

### What is the System Monitor panel?

The MyAds System Dashboard is an essential tool that gives website administrators an instant, comprehensive overview of the health and performance of the server hosting the MyAds script.This panel provides vital data about resource consumption such as CPU, RAM, storage status, and cache file sizes.Understanding these metrics is crucial to identifying potential bottlenecks, ensuring smooth site operation, and making informed decisions to improve performance, especially since MyAds is an integrated platform for ad sharing and social interaction.

### Access the system control panel

To access the system control panel, follow these steps:
1. Log in to the Admin Panel.
2. From the side menu, go to the **System** section.
3. Click on **System Monitor**.

You'll see a screen with updated graphs and metrics showing the status of server resources and the MyAds app.

### The main components of the system control board

The system dashboard includes several important sections to help you analyze your site's performance:

1. **CPU Usage:**
* This section displays the percentage of CPU usage moment by moment.
* **Importance:** Helps determine if your site is experiencing peaks in usage that may impact response speed, or indicate the presence of background processes consuming significant resources.Consistently high percentages can indicate a need to improve the script or upgrade the hosting plan.

2. **RAM Usage:**
* Shows the amount of RAM used by the server and the MyAds application.
* **Importance:** High memory consumption may lead to slow performance or crashes (such as out of memory).Monitoring them helps ensure that there are sufficient resources to run all script functions effectively.

3. **Storage Status:**
* Provides detailed information about used and available disk space on the server.
* **Importance:** It helps avoid running out of storage space, which can cause serious problems with basic site functions such as uploading files, saving data, or performing updates.Administrators can use the constantly updated and improved **Database Cleanup** tool (from v4.4.4 to v4.5.4) under the **System** section to conserve disk space and improve query performance.4. **Cache Sizes:**
* Displays different cache file sizes (such as Cache files, Session files).
* **Importance:** Very large temporary files may consume disk space and negatively affect server performance.Reviewing these volumes regularly, and using available cleanup tools (such as the Artisan `myads:prune-storage` command or the cleanup option in the Administrator panel, available in v4.4.4 and later) helps maintain system health.

5. **Database Index & Table Size Health Check:**
* **New in v4.5.2:** This feature provides a dedicated diagnostic and analysis panel to evaluate database table sizes, size of indexes (Indexes), and excess free space (`DATA_FREE`).
* **Importance:** It helps identify tables that need optimization (`OPTIMIZE TABLE`) to reduce excess space and improve the speed of database queries, which reflects positively on the overall performance of the platform.This feature provides aggregated KPIs (total database size, size of indexes, excess space, tables needing optimization) with one-click action buttons to optimize the respective tables.

6. **Active Plugins Resource Footprint Diagnostic:**
* **New in v4.5.2:** This section provides a secure diagnostic engine with no additional resource overhead for active plugins (`plugins/`).
* **Importance:** This diagnostic measures the storage footprint of each extension, the number of registered Hooks/Filters, and active components (such as custom paths, migrations, external APIs), and provides an estimated rating of their impact on performance (🟢 Low, 🟡 Medium, 🟠 High - requires review).This data is cached for 10 minutes to ensure there is no load on the CPU, helping you identify add-ons that may be affecting your system's performance and take necessary action.

7. **Server Pressure Sources:**
* **Feature in v4.4.5:** This section shows potential features in MyAds that may increase server load, such as extensive tracking and social feed features.
8. **Queue Engine Diagnostics & 1-Click Recovery Hub:**
* **New in v4.5.6:** An integrated diagnostics telemetry card for the asynchronous queue system (`/admin/system-monitor`).
* **Importance:** Displays the active queue driver (`database`, `redis`, `sync`), total pending tasks, and a live channel breakdown across the 4 isolated priority queues (`high`, `default`, `media`, `maintenance`). It includes a ready-to-run daemon command snippet and 1-click administrative actions to **Retry All Failed Jobs** (`/admin/system-monitor/queue/retry-all`) or **Flush Failed Jobs** (`/admin/system-monitor/queue/flush`) without terminal access.

### How do you benefit from the system control panel?

* **Identify issues early:** The panel helps you detect any abnormal spikes in resource usage, enabling you to take preventive action before the issue escalates and negatively impacts users' experience.
* **Performance Optimization:** In conjunction with **Performance Settings** in the Control Panel (which has been constantly updated and improved from v4.4.4 onwards), you can modify settings such as Simple Chronological Feed Mode or disable tracking the status of online users to significantly reduce resource consumption.
* **Expansion Planning:** If you notice that your server resources are constantly approaching their maximum limits, this may indicate an urgent need to upgrade your hosting plan or improve the infrastructure to keep up with the growth of your site and the increase in the number of its visitors.

### Additional tips* Check your system monitoring panel regularly, especially after new features are released, or when you notice slow performance.
* Use metrics along with Server Logs to gain deeper insight into any potential issues.
* Remember that MyAds script provides you with options to disable some resource-intensive features from the Performance Settings section to reduce the load on the server, which is especially useful for sites running on shared or free hosting where resources are limited.

---

---
*Original Knowledge Base Source: [دليل لوحة مراقبة النظام (System Monitor) في MyAds: تتبع أداء موقعك بكفاءة](https://www.adstn.ovh/kb/myads:%D8%AF%D9%84%D9%8A%D9%84%20%D9%84%D9%88%D8%AD%D8%A9%20%D9%85%D8%B1%D8%A7%D9%82%D8%A8%D8%A9%20%D8%A7%D9%84%D9%86%D8%B8%D8%A7%D9%85%20%28System%20Monitor%29%20%D9%81%D9%8A%20MyAds:%20%D8%AA%D8%AA%D8%A8%D8%B9%20%D8%A3%D8%AF%D8%A7%D8%A1%20%D9%85%D9%88%D9%82%D8%B9%D9%83%20%D8%A8%D9%83%D9%81%D8%A7%D8%A1%D8%A9)*
