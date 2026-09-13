# Extension Hub & Automated Plugin Migrations

Introduced in **MyAds v4.5.6**, the **Extension Hub** represents a complete architectural modernization of plugin and theme management across the administrator control panel (`/admin/plugins` and `/admin/themes`).

It eliminates two major operational hurdles for site administrators and developers:
1. **No More Maintenance Panel Handoffs:** Activating a plugin containing database changes no longer requires administrators to manually navigate to `/admin/maintenance` or run Artisan commands in the terminal. Migrations execute automatically, safely, and idempotently upon activation.
2. **Zero-Reload AJAX Management:** Toggling extensions on and off, changing active themes, and filtering extensions now happens instantaneously without full-page reloads.

---

## 1. Zero-Reload AJAX Extension Operations

Both the **Plugins Management** (`/admin/plugins`) and **Themes Management** (`/admin/themes`) interfaces have been upgraded with seamless client-side AJAX form interception:

* **Instant State Swapping:** Clicking "Activate" or "Deactivate" executes an asynchronous `fetch()` POST request. The extension card dynamically swaps badges (`Active` 🟢 vs `Inactive` ⚪), updates action form attributes, and toggles delete permissions immediately.
* **Non-Blocking UI Spinners:** Action buttons display a smooth micro-spinner during request dispatching to prevent accidental double-clicks.
* **Glassmorphic Floating Toast Alerts:** Operation outcomes (success, warnings, or errors) are displayed via non-intrusive floating toasts that auto-dismiss after 4 seconds.
* **Multi-Format JSON Envelopes:** Backend controllers (`AdminController::activatePlugin`, `deactivatePlugin`, `activateTheme`) detect AJAX requests (`$request->expectsJson() || $request->ajax()`) and return structured JSON responses with localized messages.

---

## 2. Automated Migration Execution on Activation & Upgrades

In previous versions, if a plugin included custom database tables, administrators had to perform a two-step process: activate the plugin in `/admin/plugins`, then manually go to `/admin/maintenance` to execute pending migrations.

### How It Works in v4.5.6
When an administrator clicks **Activate** or **Upgrade** on a plugin:

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Site Administrator
    participant Hub as Extension Hub UI (/admin/plugins)
    participant PM as PluginManager Service
    participant Art as Artisan Migration Engine
    participant DB as MySQL Database

    Admin->>Hub: Click "Activate Plugin"
    Hub->>PM: POST /admin/plugins/activate (AJAX)
    PM->>PM: Verify plugin directory & metadata
    PM->>PM: Check for "database/migrations/" folder
    opt Migrations Exist
        PM->>Art: Artisan::call('migrate', ['--path' => path, '--force' => true])
        Art->>DB: Execute pending DDL / Schema changes
        DB-->>Art: Success
    end
    PM->>PM: Flush 'myads_active_plugin_dirs' Cache
    PM-->>Hub: JSON { success: true, message: "Activated & Migrated" }
    Hub-->>Admin: Instant Badge Update & Success Toast
```

1. **Automatic Directory Detection:** `PluginManager::runMigrations()` automatically inspects the plugin's folder for `database/migrations/`:
   ```php
   $migrationPath = "plugins/{$dirName}/database/migrations";
   if (is_dir(base_path($migrationPath))) {
       \Artisan::call('migrate', [
           '--path' => $migrationPath,
           '--force' => true,
       ]);
   }
   ```
2. **Idempotent Execution:** Migrations are tracked in the global `migrations` database table. If the migration has already run, Laravel safely skips it without producing duplicate table errors.
3. **Automatic Cache Invalidation:** `PluginManager` instantly busts the cached list of active plugin paths (`Cache::forget('myads_active_plugin_dirs')`), ensuring new plugin routes, views, and service providers load immediately on the next request.

---

## 3. Real-Time Category Filtering & Quick Search

To streamline administration on sites with dozens of extensions, the Extension Hub features interactive, zero-reload filter chips and real-time live search:

### Filter Chips with Dynamic Synchronized Badges
Administrators can filter extensions with a single click across 4 interactive categories:
* **All:** Displays the complete catalog of installed extensions.
* **Active:** Shows only currently running extensions.
* **Inactive:** Shows disabled extensions available for activation.
* **Updates Available:** Highlights extensions with pending version upgrades.

Each chip features a dynamic numeric badge counter that automatically increments or decrements in real-time as extensions are activated or deactivated on the page.

### Real-Time Live Search
An integrated search bar filters extension cards instantaneously as you type by matching plugin names, descriptions, or author tags. If no items match the current query, a contextual empty state card is displayed with an instant "Clear Search" button.

---

## 4. Developer Guidelines: Bundling Migrations in Plugins

Plugin developers should follow standard Laravel migration conventions when creating database structures for MyAds extensions:

### Directory Structure
```text
plugins/
└── your-plugin-slug/
    ├── plugin.json
    ├── routes.php
    └── database/
        └── migrations/
            ├── 2026_09_01_000001_create_plugin_custom_table.php
            └── 2026_09_01_000002_add_custom_column_to_users_table.php
```

### Best Practices for Plugin Migrations
1. **Always Check for Table & Column Existence:** Use `Schema::hasTable` and `Schema::hasColumn` to prevent conflicts with other extensions:
   ```php
   use Illuminate\Database\Migrations\Migration;
   use Illuminate\Database\Schema\Blueprint;
   use Illuminate\Support\Facades\Schema;

   return new class extends Migration {
       public function up(): void {
           if (!Schema::hasTable('plugin_custom_records')) {
               Schema::create('plugin_custom_records', function (Blueprint $table) {
                   $table->id();
                   $table->foreignId('user_id')->constrained()->cascadeOnDelete();
                   $table->string('title');
                   $table->timestamps();
               });
           }
       }

       public function down(): void {
           Schema::dropIfExists('plugin_custom_records');
       }
   };
   ```
2. **Never Drop Existing Core Columns:** Never remove or alter existing core MyAds database columns in plugin migrations. Use additive migrations with default values or nullable types.
3. **No Migration Rollbacks on Deactivation:** By default, deactivating a plugin does not drop database tables, preserving your users' valuable data. Tables are only pruned if the administrator explicitly chooses to delete the plugin files.
