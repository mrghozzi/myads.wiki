# MYADS Upgrade & Migration Guide

This document outlines the standard, zero-downtime procedure for upgrading an existing MYADS deployment to **v4.6.4**.

---

## 1. Pre-Upgrade Preparation & Backups

> [!IMPORTANT]
> **Always back up before upgrading.** Never perform an upgrade without a verified database and file backup.

1. **Database Backup:** Create a full SQL dump:
   ```bash
   mysqldump -u myads_user -p myads_db > backup_$(date +%Y%m%d_%H%M%S).sql
   ```
2. **Files Backup:** Create an archive of your custom files and user uploads:
   ```bash
   tar -czf uploads_backup.tar.gz upload/ storage/ app/ .env
   ```

---

## 2. Safe CLI Upgrade Procedure

Follow these commands in sequence from your project root:

```bash
# 1. Pull the latest release code
git pull origin main

# 2. Update PHP dependencies with optimized class mapping
composer install --no-dev --optimize-autoloader

# 3. Update NPM dependencies and build production assets (Vite 8.3.5)
npm ci
npm run build

# 4. Run the automated preflight safety check
php artisan myads:update:preflight

# 5. Enable maintenance mode (Admins with allowed IP can still access)
php artisan down

# 6. Execute safe, additive database schema migrations
php artisan migrate --force

# 7. Flush stale cache and re-warm system configurations
php artisan optimize:clear

# 8. Bring the application back online
php artisan up
```

---

## 3. The `myads:update:preflight` Safety Engine

MYADS includes an automated preflight check command (`php artisan myads:update:preflight`) that verifies:
- **Database Connectivity:** Validates active PDO connection and database version.
- **Storage & Cache Permissions:** Ensures `/storage`, `/bootstrap/cache`, and `/upload` are writable.
- **Pending Migrations Analysis:** Checks for pending schema changes and scans for potentially destructive operations.
- **InnoDB Dynamic Row Format:** Ensures high-traffic tables are compatible with compound index migrations.

If the preflight check reports any warning or failure, address the flagged issue before running `php artisan migrate`.

---

## 4. High-Traffic Compound Indexes & MySQL Engine Hardening

Starting with v4.5.3+, MYADS introduces compound indexes on high-traffic tables (`status`, `smart_ads`, `banner`, `link`, `custom_ad_events`) for sub-millisecond query performance.

If your database previously used legacy `MyISAM` or `COMPACT` row formats, the migration automatically applies:
```sql
ALTER TABLE status ENGINE = InnoDB ROW_FORMAT = DYNAMIC;
ALTER TABLE smart_ads ENGINE = InnoDB ROW_FORMAT = DYNAMIC;
ALTER TABLE banner ENGINE = InnoDB ROW_FORMAT = DYNAMIC;
ALTER TABLE link ENGINE = InnoDB ROW_FORMAT = DYNAMIC;
ALTER TABLE custom_ad_events ENGINE = InnoDB ROW_FORMAT = DYNAMIC;
```
This guarantees full `utf8mb4` multibyte unicode support without encountering MySQL 1000-byte index key length errors.

---

## 5. v4.6.4 Schema Additions & Ecosystem Tables

When running `php artisan migrate --force` for v4.6.4, the migration pipeline introduces several key additive tables:
* **Developer Ecosystem Modernization (`2026_10_23_010000_modernize_developer_platform.php`):**
  * `developer_webhooks`: Webhook endpoints and event subscriptions.
  * `developer_webhook_deliveries`: Delivery audit logs, response codes, and execution latencies.
  * `developer_api_logs`: Request telemetry, IP, latency, and status tracking.
  * `developer_personal_tokens`: SHA-256 hashed personal access tokens (`pat_...`).
* **Dedicated Support Ecosystem (`2026_10_24_180000_create_support_tables.php`):**
  * `support_categories`, `support_topics`, `support_replies`: Independent support forum schema.
  * `support_tickets`, `support_ticket_messages`: Private technical ticketing schema with reference numbers.
* **Help Center Feedback Engine (`2026_10_24_190000_create_help_ratings_table.php`):**
  * `help_ratings`: Interactive article helpfulness votes.
* **Automatic Sitemap & Version Sync:**
  * Handled automatically via `CheckSystemVersion` middleware upon initial request.

---

## 6. Post-Upgrade Maintenance & Optimization

After bringing the application online:

1. **Orphaned Records Audit:**
   - Log in to the Admin Panel as Super Admin (`id=1`).
   - Navigate to `/admin/maintenance`.
   - Run the **Safe Orphan Records Audit** powered by `OrphanCleanupService` to clean dangling notification or reaction options safely.
2. **Live Theme Customizer Check:**
   - Visit `/admin/themes/customizer` to verify your custom variables and regenerate `custom_variables.css` if necessary.
3. **Real-Time Live Stream Test:**
   - Open the website in a browser to confirm the Server-Sent Events (SSE) stream connects cleanly without proxy buffering errors.

---

## 7. Admin Panel Web Updates & Superdesign Updater (`/admin/updates`)

In **MyAds v4.6.4**, the web-based update engine follows `.superdesign` (`body.admin-premium-shell`) with multi-stage AJAX execution and pre-update snapshot safety:

### Automated Safety Preflight Verification
Before initiating any upgrade, the system executes automated preflight checks:
* **Disk Space Capacity:** Confirms that the server has at least **50 MB** of free disk space.
* **PHP Runtime Compatibility:** Validates that the active PHP environment meets or exceeds requirements (PHP 8.2+).
* **Backup Acknowledgment Modal:** Requires explicit confirmation of database and file backups.

### Pre-Update Automated File Snapshots
Prior to extracting update files or overwriting existing code, `ReleaseUpdateService` creates an automated snapshot archive in:
```text
storage/app/myads_updates/snapshots/snapshot_pre_v4.6.4_YYYYMMDD_HHMMSS.zip
```
This guarantees an instant rollback point if an unforeseen server error occurs during file extraction.

### Interactive 7-Stage AJAX Progress Stepper
The updater provides real-time visual progress across 7 distinct stages:
1. Package Verification & SHA-256 Checksum Validation.
2. Maintenance Mode Activation (`down.lock`).
3. Pre-Update File Snapshot Archiving.
4. Safe File Extraction & Replacement.
5. Automated Database Schema Migrations (`migrate --force`).
6. Custom Migration Script Execution (`update.php`).
7. Multi-Tier Cache Purging & Explicit Bytecode Reset (`opcache_reset()`).

Once complete, the system exits maintenance mode and redirects the administrator directly to the "What's New in v4.6.4" about page.

---

## 8. Prohibited Production Commands

> [!CAUTION]
> **NEVER** run the following commands on a production database:
> - `php artisan migrate:fresh` (Drops all database tables and deletes all data)
> - `php artisan db:wipe` (Wipes the entire database schema)
> - `php artisan test` (May truncate tables during isolated test suite runs)
