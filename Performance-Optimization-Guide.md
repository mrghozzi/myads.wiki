# Performance Optimization Guide

Welcome to the Advanced Performance Settings Guide for MyAds! As a platform administrator running **MyAds v4.5.6** stable release, optimizing performance is crucial to ensuring a smooth user experience and reducing server resource consumption. In recent versions of MyAds (especially the groundbreaking **v4.5.6 Performance Overhaul**), major architectural enhancements have been introduced that drastically reduce Server Response Time (TTFB) and eliminate database query bottlenecks.

This guide aims to help you understand how to adjust these settings to achieve the optimal balance between loading speed, content freshness, and resource efficiency on your server.

### 1. Access performance settings

To access these settings, follow the following path in the Admin Panel:
`Administrator Control Panel -> Settings -> Performance`

Here you'll find a range of options that directly impact how MyAds handles data and requests.

### 2. Main performance settings

#### 2.1.Community Feed Optimization

The Community Feed is the centerpiece of MyAds engagement, and is designed to be dynamic and content-rich.However, large content volume and number of active users can affect performance.

* **Feed Algorithm:** MyAds relies on an advanced hybrid `FeedService` algorithm to deliver content, which takes into account factors such as post recency, follows, social interactions (likes and comments), etc., to ensure that the most relevant content appears.
* **Candidate query limit (`candidate_query_limit`):** This setting controls the number of potential posts that the system retrieves as “candidates” for processing by the feed algorithm.This setting affects the depth of the database search before filters and ordering are applied.
* **Default value:** Provides a good balance between versatility and performance.
* **Higher value:** May provide a more diverse and comprehensive feed but increases database and server memory (RAM) load, especially with a large number of users or posts.
* **Lower value:** Reduces overhead and speeds up loading, but may make the feed less diverse or up-to-date.
* **Tip:** Monitor server performance after each modification.If you have a large user base and a server with limited resources, you may need to reduce this value to improve responsiveness.
* **Simple Chronological Feed Mode:** (Introduced in `v4.4.4`)
*This mode provides an alternative to the Smart Feed algorithm.Instead of complex calculations, it displays posts in simple chronological order, dramatically reducing CPU and memory consumption (by over 90%) on shared or resource-constrained hosting environments.

#### 2.2.Caching & Temporary Files Management

Caching is a basic technology for improving performance by storing frequently accessed data.This reduces the need to re-fetch from the database each time, saving server resources and speeding up loading.* **Cache TTL:** You can set the lifetime of cached data for different components of the system (eg: feed data, widget data, some general data).This duration is specified in minutes.
* **Higher Cache TTL value:** means that data will remain cached longer, significantly reducing database queries and improving speed.But new updates may appear to users more slowly.
* **Lower Cache TTL value:** Ensures greater content freshness, but increases the number of database queries and thus increases the load on the server.
* **Tip:** For sites with constantly changing content and high engagement, use a lower Cache TTL to ensure content is fresh.For relatively static content, you can increase the value to improve performance.
* **Clear Cache:** The control panel provides an option to manually clear all cached data.This is recommended after any major system updates, when settings changes are made that do not appear immediately, or when you notice that certain content updates are not appearing.
* **Cache Warmup feature:** (Introduced in `v4.5.2`) The `CacheWarmupService` service has been added which automatically repopulates basic system settings and main menus immediately after clearing the cache, eliminating any temporary slowdown for users when clearing the cache.
* **Probabilistic Storage Cleanup:** (Introduced in `v4.4.4`)
* Temporary cache files and old session files are automatically cleaned with a probability of 1 in 200 ad requests, which prevents the growth of hard disk usage on shared hosting where Cron Job scheduling is not available.
* You can also use the Artisan command `php artisan myads:prune-storage` to perform this cleanup manually, or you can schedule it to run daily (usually at 03:30 AM depending on system settings).

#### 2.3.Ad System Optimizations

In MyAds, improvements have been added to ensure efficient ad serving, reduce server load, and improve the experience for advertisers and publishers:* **Smart Ads Memory Leak Fix:** (fixed in `v4.4.4`)
* A serious memory leak that occurred when serving Smart Ads on the `SmartAdsController::selectSmartAdCandidate` service point was addressed.The system was loading all `SmartAd` forms into the PHP memory.Now, ID plucking is used with a limit of 30 filters, which reduces RAM consumption by about 90% for sites with many smart ads.
* **Ad Serving Performance Fixes:** (Implemented in `v4.4.3`)
* Resolved significant CPU and RAM consumption issues in ad serving endpoints (`bn.php`, `link.php`, `smart.php`) by pushing complex targeting logic (countries and devices) directly into database queries and using `ID plucking`, eliminating the need to load tens of thousands of Eloquent forms into PHP memory on each ad request.
* **Ad Concurrency Prevention:** This system ensures that duplicate ads of the same ad type are not brought on the same page, even if there is more than one advertising widget.This reduces database queries and provides a better experience for advertisers.
* **Seen Ads Fallback:** If no new ads are available for a particular user (due to the specified recurrence window), the system will display old viewed ads instead of leaving the ad space empty.This keeps ads flowing and increases exposure, which benefits publishers and advertisers.
* **Link Ads Repeat Window:** You can now specify a time period (in minutes) before the same text or link ad is shown to the same visitor again.This enhances the efficiency of campaigns and prevents excessive exposure to the same user, improving the quality of impressions.
* **Rate Limiting for Ad State Logging:** (Introduced in `v4.4.4`)
* Logging duplicate ad instances of the same IP + type + ad within 10 seconds in `AdsServingController` and `AdsController` is now skipped, reducing database writes by approximately 70%.
* **Custom Ads Anti-Click-Farm & Ad Quality Index:** (Introduced in `v4.5.2`) A multi-layered protection system has been implemented in the `CustomAdServingService` to prevent fraudulent clicks, limiting click rate, checking minimum session dwell time, and flagging suspicious clicks.The system also calculates the advertising quality index to ensure the efficiency of campaigns.

#### 2.4.Database & Resource Management improvements

MyAds relies on Laravel's advanced programming techniques to enhance the performance of database queries and reduce the problem of `N+1 queries` that may lead to slow performance.These improvements include:* **Eager Loading:** To reduce the number of queries when fetching relationships between tables.This has been implemented extensively, for example in the `StatusActivityService` for the community feed and the `CommentController` for comments, which has significantly reduced the feed creation time.
* **GROUP BY and MAX(id_msg):** To improve retrieval of the most recent messages in private conversations within `MessageConversationService`, which significantly reduces memory consumption.
* **Automated Database Maintenance:** (Introduced in `v4.4.4`)
* An automated database maintenance service `DatabaseMaintenanceService` has been introduced that works probabilistically (1 out of every 100 ad requests).This self-cleaning mechanism prunes old records from the `state`, `banner_impressions`, `smart_ad_impressions`, `seo_daily_metrics`, and `custom_ad_events` tables — eliminating the root cause of database bloat on shared hosts where Cron scheduling is not available.
* You can also use the Artisan command `php artisan myads:db-cleanup` to perform this cleanup manually, or you can schedule it to run daily (usually at 03:00 AM depending on system settings).
* **Database Cleanup Tool:** (Introduced in `v4.4.2` and significantly improved in `v4.5.2`) The Control Panel provides the `Admin / Database Cleanup` tool (`/admin/database-cleanup`) that allows you to prune large analytics and tracking tables manually or by setting automatic retention periods, saving disk space and improving query performance.In `v4.5.2`, this tool has been updated to display table sizes, row counts, and free storage space in real-time, as well as dual configuration options for automatic retention policies for ad logs, events, and SEO metrics.
* **Admin Dashboard and Performance Engine:** (Introduced in `v4.5.2`) The Admin Dashboard has been completely redesigned to be more efficient, with over 95% fewer SQL queries to display statistics.It also includes a real-time system health bar and interactive 30-day analysis charts.It also provides a diagnostic and analysis panel for the database status (`/admin/system-monitor`) that displays table sizes, performance indicators, and free storage space, with the ability to optimize tables with one click.
* **Admin Maintenance Center:** (Introduced in `v4.5.2`) `/admin/maintenance` has been updated with `@.superdesign` design and full language support.Includes a whitelist of IP addresses allowed during maintenance mode, an emergency override code, and a field for an estimated return time.It also provides one-click optimization tools to prune old sessions and temporary files, clean error logs, repair database tables, and warm up application caches.
* **Control Resource-Heavy Features:** (Introduced in `v4.4.4`)
* A new section has been added in Performance Settings to manage features that consume large resources.Here you can activate the simple time summary mode.You can also disable tracking of User Online Status and disable tracking of SEO Daily Metrics, which significantly reduces `UPDATE` and `INSERT` queries in the database for high-traffic sites.
* **Rate Limiting for SEO Metrics:** (Introduced in `v4.4.4`)
* SEO metrics via `SeoMetricsService::record()` are now only recorded once per IP + domain per minute, preventing two or more database queries from being executed on each page visited.
* **Schema Query Caching:** (Introduced in `v4.4.4`)
* Added cross-request caching for `V420SchemaService::hasTable()` with a duration of 5 minutes.This query (which executes `SHOW TABLES LIKE '...'` to check the existence of tables) was called more than 35 times per request across various services, middleware, and controllers, and is now cached to reduce overhead.

#### 2.5. Platform-Wide TTFB Overhaul & N+1 Query Elimination (New in v4.5.6)

In **MyAds v4.5.6**, a complete performance overhaul was implemented across the entire application stack to resolve server response latency (TTFB) and heavy MySQL CPU pressure:

* **In-Memory Static Asset Memoization (`app/helpers.php` & `ThemeServiceProvider`):**
  Previously, every call to `theme_asset()` in Blade templates initiated two database queries (`information_schema.tables` and `SELECT * FROM setting LIMIT 1`). Across a typical page with 80+ asset calls (icons, styles, scripts, fonts), this triggered over 320 redundant database roundtrips. In v4.5.6, resolved theme slugs, admin assets, and site settings are memoized in static PHP memory per request, completely eliminating 100% of these redundant queries.

* **Bulk Batch Feed Preloading & N+1 Elimination (`StatusActivityService::decorateMany`):**
  Completely redesigned feed decoration to eliminate individual per-post queries. Grouped queries (`GROUP BY`) now fetch all reaction counts, grouped reaction emoji maps, comment counts, repost counts, authenticated visitor reactions, and site admin relations in bulk batches. This slashed database queries on `/portal` from **566 down to 68 (-88%)**.

* **Bootstrap Lifecycle & Service Provider Caching:**
  - **Available Languages:** File system directory scans are cached for 1 hour (`Cache::remember('myads_available_languages', 3600)`).
  - **Active Plugins Directory Cache:** Active plugin paths are cached in memory with automatic cache-busting on activation/deactivation.
  - **Mail Settings & IP Ban Checks:** Cached mail configuration rows and implemented a 5-minute cache on `BlockBannedIp` checks to eliminate repetitive table queries.
  - **Bypassed Redundant .env Reads:** Skipped disk `.env` regex parsing when the application is installed.

* **Frontend Render-Blocking & Bandwidth Optimization:**
  - **FOUC Delay Removed:** Eliminated legacy CSS rules that froze the page white for 1500ms, enabling instantaneous first paint.
  - **Lean Web Typography:** Replaced bloated 7-font family Google Fonts with a streamlined `Inter` + `Outfit` request, saving megabytes of download overhead.
  - **Deferred Scripts:** Added `defer` to non-critical media scripts (`plyr.js`).

* **Server-Level GZIP Compression & Browser Caching (`.htaccess` & `public/.htaccess`):**
  - Enabled Apache `mod_deflate` GZIP compression for HTML, CSS, JavaScript, JSON, SVG, and WOFF fonts.
  - Enabled Apache `mod_expires` with 1-year browser caching for static assets and 1-month caching for documents.

### Real-World Quantitative Benchmarks (v4.5.6)

| Route / Page | Previous Response Time (v4.5.5) | v4.5.6 Response Time | Query Count Reduction | DB Time |
| :--- | :--- | :--- | :--- | :--- |
| **Home (`/`)** | 2,182.70 ms | **18 - 41 ms** (50x faster) | Reduced to 18 queries | 6.64 ms |
| **Community Feed (`/portal`)** | 9,234.49 ms | **240 - 368 ms** (25x faster) | **566 → 68 (-88%)** | 24.83 ms |
| **Community Forum (`/forum`)** | 1,425.52 ms | **33 - 41 ms** (34x faster) | Reduced to 40 queries | 13.79 ms |
| **Video Hub (`/video`)** | 500 Error | **80 - 101 ms** (200 OK) | Eager loaded relations | 33.14 ms |
| **Directory (`/directory`)** | 1,016.55 ms | **156 - 175 ms** (6x faster) | Reduced to 35 queries | 16.41 ms |

The performance settings you adjust in Control Panel (particularly `candidate_query_limit` and `Cache TTL`) work **in conjunction** with these core software improvements to deliver a fast and efficient experience.

### 3. Best practices and recommendations

1. **Start with the defaults:** Before making any changes, make sure your site is running with the recommended default settings.
2. **Continuous Monitoring:** Use server monitoring tools (eg: `htop`, `top`, or dedicated web hosting tools) to monitor resource consumption (CPU, RAM, I/O) after each modification.This will help you understand the impact of your changes.
3. **Gradual Adjustment:** Change one setting at a time and monitor the effect before moving on to the next setting.Avoid making several changes at once to determine the source of any problem or improvement.
4. **Hosting quality:** No software improvement can compensate for weak hosting.Make sure your server meets the recommended requirements for MyAds (PHP 8.2+, MySQL 5.7+ or MariaDB 10.3+), while providing sufficient resources.
5. **Balance performance and user experience:** Remember that the goal is not only to make the site fast, but also to provide up-to-date content and a satisfactory user experience.You may need to sacrifice a little speed for content freshness or vice versa, depending on your site's priorities and the nature of the content you provide.

With these advanced settings, you can effectively control the performance of your MyAds platform and ensure that it continues to operate at high efficiency, which contributes to building an active community and an outstanding user experience.

---
*Original Knowledge Base Source: [تحسين أداء سكريبت MyAds: دليل إعدادات الأداء المتقدمة للمسؤولين](https://www.adstn.ovh/kb/myads:%D8%AA%D8%AD%D8%B3%D9%8A%D9%86%20%D8%A3%D8%AF%D8%A7%D8%A1%20%D8%B3%D9%83%D8%B1%D9%8A%D8%A8%D8%AA%20MyAds:%20%D8%AF%D9%84%D9%8A%D9%84%20%D8%A5%D8%B9%D8%AF%D8%A7%D8%AF%D8%A7%D8%AA%20%D8%A7%D9%84%D8%A3%D8%AF%D8%A7%D8%A1%20%D8%A7%D9%84%D9%85%D8%AA%D9%82%D8%AF%D9%85%D8%A9%20%D9%84%D9%84%D9%85%D8%B3%D8%A4%D9%88%D9%84%D9%8A%D9%86)*
