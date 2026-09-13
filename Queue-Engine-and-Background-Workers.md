# Asynchronous Queue Engine & Background Workers Guide

Welcome to the comprehensive guide on the **Asynchronous Queue Engine & Priority Channels Architecture**, introduced as a flagship core platform feature in **MyAds v4.5.6**.

Prior to v4.5.6, certain time-consuming operations (such as sending transactional SMTP emails, dispatching community notifications, or generating media derivatives) were handled synchronously during HTTP request execution or relied on browser-terminating hooks. The modern Asynchronous Queue Engine decouples time-critical user interactions from heavy backend processing, providing instantaneous page responses, zero latency spikes, and robust retry capabilities.

---

## 1. Architectural Overview & Priority Channels

MyAds configures Laravel's Queue System (`config/queue.php`) with **4 isolated priority channels**. This design ensures that high-priority user-facing security operations (such as Two-Factor Authentication codes) are never delayed behind bulk notifications or media processing jobs.

```mermaid
flowchart TD
    User([User Action / HTTP Request]) --> Dispatcher{Job Dispatcher}
    
    Dispatcher -->|2FA Code / OTP / Password Reset| ChHigh[Channel: high]
    Dispatcher -->|Social Notifications / Reactions / Welcome Email| ChDef[Channel: default]
    Dispatcher -->|Image Optimization / WebP / Thumbnails| ChMedia[Channel: media]
    Dispatcher -->|DB Cleanup / Sitemaps / Pruning| ChMaint[Channel: maintenance]
    
    Worker([Queue Worker Process]) -->|Processes with Priority Order| ChHigh
    Worker --> ChDef
    Worker --> ChMedia
    Worker --> ChMaint
```

### Channel Hierarchy & Resource Mapping

| Channel | Queue Name | Workload Characteristics | Retry Policy & Timeout |
| :--- | :--- | :--- | :--- |
| **`high`** | `high` | Time-sensitive security operations: Two-Factor Authentication (2FA) verification emails, password resets, OTP security codes. | Immediate dispatch, 3 retries, exponential backoff `[5, 15, 30]`. |
| **`default`** | `default` | User engagement & social activity: New post notifications, follower alerts, quote reposts, comment replies, user reactions, welcome emails. | Queued asynchronously, 3 retries, exponential backoff `[10, 30, 60]`. |
| **`media`** | `media` | Heavy multimedia processing: Image re-compression, WebP conversion, video thumbnail extraction, attachment watermarking. | Deferred processing, 3 retries, extended 120s timeout. |
| **`maintenance`** | `maintenance` | Periodic administrative house-keeping: Database table optimization, log file rotation, expired session cleanup, search index re-indexing. | Low priority, background idle execution. |

---

## 2. Standardized Job Architectures

### 2.1. Standardized Transactional Email Job (`SendTransactionalEmailJob`)
Location: `app/Jobs/SendTransactionalEmailJob.php`

The platform implements a unified, fail-safe queue job for all transactional emails. It supports both dedicated Laravel `Mailable` classes and flexible raw mail payloads:

* **Exponential Backoff:** Configured with `public $backoff = [10, 30, 60];` to withstand transient SMTP gateway timeouts without flooding mail servers.
* **Max Attempts:** Hard-capped at 3 tries (`public $tries = 3;`).
* **Execution Timeout:** 30 seconds per attempt (`public $timeout = 30;`).
* **Defensive Exception Logging:** Automatically logs detailed failure forensics to `storage/logs/laravel.log` before passing to the dead-letter queue.

```php
// Example: Dispatching a high-priority 2FA email asynchronously
SendTransactionalEmailJob::forRaw(
    to: $user->email,
    subject: __('auth.two_factor_code_subject'),
    body: $emailContent,
    channel: 'high'
)->dispatch();
```

### 2.2. Non-Blocking Community Notifications (`NotificationService`)
Location: `app/Services/NotificationService.php`

When users interact in the community (e.g., reacting to posts, commenting, or quoting posts), `NotificationService::send()` now queues email notifications asynchronously via `Mail::to()->queue()` with automatic fallback to `SendTransactionalEmailJob`.

This completely eliminates the legacy `app()->terminating` HTTP-only workaround, making notification dispatching non-blocking and fully operational across all contexts: Web HTTP requests, REST APIs, Artisan commands, and CLI cron jobs.

---

## 3. Running Queue Workers in Production

To process background queue jobs continuously, you need to run a queue worker process on your server.

### 3.1. Development & Testing (CLI)
You can start a worker directly from your terminal using:

```bash
# Process jobs according to priority order
php artisan queue:work --queue=high,default,media,maintenance --sleep=3 --tries=3
```

> [!TIP]
> Always list `high` first in the `--queue` parameter so that high-priority authentication codes are processed before any queued community notifications.

### 3.2. Production: Supervisor Daemon Configuration (Recommended)
On Linux servers (Ubuntu/Debian/CentOS), [Supervisor](http://supervisord.org/) is the industry standard for keeping queue worker processes running continuously and automatically restarting them if they crash or exceed memory limits.

1. Install Supervisor:
   ```bash
   sudo apt-get update && sudo apt-get install supervisor
   ```

2. Create a new configuration file `/etc/supervisor/conf.d/myads-worker.conf`:
   ```ini
   [program:myads-worker]
   process_name=%(program_name)s_%(process_num)02d
   command=php /var/www/myads/artisan queue:work --queue=high,default,media,maintenance --sleep=3 --tries=3 --max-time=3600 --max-jobs=1000
   autostart=true
   autorestart=true
   stopasgroup=true
   killasgroup=true
   user=www-data
   numprocs=2
   redirect_stderr=true
   stdout_logfile=/var/www/myads/storage/logs/worker.log
   stopwaitsecs=3600
   ```

3. Start the Supervisor worker:
   ```bash
   sudo supervisorctl reread
   sudo supervisorctl update
   sudo supervisorctl start myads-worker:*
   ```

### 3.3. Shared Hosting Workaround: Cron Daemon Execution
If your hosting environment does not allow background daemons like Supervisor, you can schedule the worker to run via crontab every minute using `--stop-when-empty`:

```bash
* * * * * cd /path/to/myads && php artisan queue:work --queue=high,default,media,maintenance --stop-when-empty --tries=3 >> /dev/null 2>&1
```

---

## 4. System Monitor Diagnostics & 1-Click Recovery Hub

MyAds v4.5.6 equips administrators with a real-time **Queue Engine Diagnostics** panel embedded directly inside the **System Monitor** (`/admin/system-monitor`).

### Real-Time Metrics & Channel Telemetry
The panel displays:
* **Active Driver Badge:** Highlights whether your system is using `database`, `redis`, or synchronous `sync`.
* **Total Pending Jobs:** Live count of pending tasks awaiting processing.
* **Per-Channel Counters:** Independent counters for `high`, `default`, `media`, and `maintenance` queues.
* **Worker Daemon Command Snippet:** Pre-formatted, ready-to-copy command with optimal priority ordering.

### 1-Click Administrative Recovery Actions
If an external service failure occurs (such as an SMTP provider downtime), failed jobs are safely recorded in the `failed_jobs` table. Administrators can manage them directly from the web interface without touching the terminal:

1. **Retry All Failed Jobs:**
   - Endpoint: `POST /admin/system-monitor/queue/retry-all`
   - Action: Pushes all failed jobs back into their respective queue channels for automatic re-execution.
2. **Flush Failed Jobs:**
   - Endpoint: `POST /admin/system-monitor/queue/flush`
   - Action: Safely purges resolved or obsolete failed job records from the database.

Both actions provide immediate user feedback with localized confirmation toasts (`lang/ar/messages.php` & `lang/en/messages.php`) and flush diagnostic caches instantly.
