# Widgets Management and Customization Guide (v4.7.0)

### Introduction

Widgets are modular content blocks in **MYADS** that allow platform administrators to customize the layout, visual dynamics, advertising units, and community feeds across sidebars, footers, headers, and landing pages without editing Blade template code directly.

In **MYADS v4.7.0**, the widget system received a major architectural upgrade: the **Universal Widget Customizer Engine** (`/admin/widgets`), providing tailored, granular visual configuration controls across all 12 native widgets, alongside a fully customizable **Landing Footer Widget** featuring modern glassmorphism tokens, dark/light theme switching, and dynamic link management.

```mermaid
graph TD
    Admin([Admin at /admin/widgets]) --> WidgetManager[Widget Management Hub]
    WidgetManager --> Placement[Location Filters & Drag-and-Drop Reordering]
    WidgetManager --> CustomizerEngine[Universal Widget Customizer Engine]
    
    CustomizerEngine --> NativeWidgets[12 Native Widget Customizers]
    CustomizerEngine --> FooterWidget[Landing Footer Customizer]
    CustomizerEngine --> PluginWidgets[Plugin Hook registered_plugin_widgets]

    NativeWidgets --> JSONStorage[Normalized JSON Storage in o_valuer]
    FooterWidget --> JSONStorage
    JSONStorage --> FrontEnd[Dynamic Theme Rendering <x-widget-column>]
```

---

## 🚀 Key Highlights in v4.6.4

* **Universal Customizer Engine (`widget_generic_customizer.blade.php`):** Dedicated configuration forms dynamically rendered for every native widget type.
* **12 Fully Customizable Native Widgets:** Fine-tune item counts, sort orders, thresholds, visibility toggles, and call-to-action button labels.
* **Overhauled Landing Footer Widget (`widget_landing_footer`):** Modernized with glassmorphism tokens (`[data-theme="css_d"]`), social media icon bar, Help Center (`/help`) links, and dynamic brand title resolution.
* **Location Filter Chips & Reordering:** Filter widgets instantly by column position (`sidebar_right`, `sidebar_left`, `footer`, `header`) and rearrange display priority via intuitive drag-and-drop.
* **Interactive Empty Column Fallback (`<x-widget-column>`):** Visual prompt guiding administrators directly to `/admin/widgets?place={location}` when a theme widget area is unpopulated.
* **Plugin Extensibility:** Supports dynamic third-party widgets via the `registered_plugin_widgets` hook.

---

## 1. Accessing & Managing Widgets (`/admin/widgets`)

To configure widgets:
1. Log in to the Admin Dashboard.
2. From the sidebar, navigate to **Components Management &rarr; Manage Widgets** (or visit `/admin/widgets`).
3. **Filter by Placement:** Click any placement chip (e.g., `Right Sidebar`, `Left Sidebar`, `Footer`, `Landing Page`) to focus on widgets active in that area.
4. **Reorder via Drag-and-Drop:** Drag widget rows vertically to change their display sequence on the frontend. The new order is saved automatically via AJAX (`POST /admin/widgets/reorder`).
5. **Toggle Active Status:** Use the 1-click status switch to enable or disable any widget without deleting its configuration.

---

## 2. Universal Customizer Controls for All 12 Native Widgets

When creating or editing a widget in `/admin/widgets`, the system dynamically renders tailored configuration fields:

### 1. Suggest Members (`widget_members`)
* **Item Count:** Configurable from 3 to 20 members.
* **Sorting Criteria:** `Random`, `Popular` (by PTS balance), `Newest`, or `Active` (recently online).
* **Verified Only:** Filter strictly to verified community members (`is_verified = 1`).
* **Display Toggles:** Toggle display of stats counters and 1-click Follow button.

### 2. Online Members (`widget_online_members`)
* **Item Count:** Number of active members displayed (3–25).
* **Activity Time Window:** Active threshold selector (5, 10, 15, 30, or 60 minutes).
* **Direct Messaging:** Toggle direct message button on user cards.
* **Online Stats:** Toggle active count indicator badge.

### 3. Latest Forum Topics (`widget_forum_latest`)
* **Item Count:** Number of recent topics (3–15).
* **Category Filter:** Filter to specific forum categories or show all.
* **Metadata Toggles:** Toggle author avatar, category badge, and relative date timestamps.
* **Custom CTA:** Configurable "See All Discussions" button label and target URL.

### 4. Latest News (`widget_news_latest`)
* **Item Count:** Configurable article limit (3–10).
* **Timestamp Toggle:** Show or hide publication dates.
* **Custom CTA:** Customizable action button.

### 5. Recent Comments (`widget_recent_comments`)
* **Item Count:** Number of comments displayed (3–12).
* **Snippet Length:** Configurable preview character length (25–100 chars).
* **Commenter Avatar:** Toggle commenter avatar and relative timestamps.

### 6. Platform Stats Box (`widget_stats_box`)
* **Metrics Selector:** Multi-checkbox toggles for Banners, Text Links, Registered Members, Forum Topics, and Service Orders.
* **Display Mode:** Toggle between animated counter slider mode and static stat cards.

### 7. Points Leaderboard (`widget_points_leaderboard`)
* **Item Count:** Top members displayed (3–15).
* **Ranking Medals:** Toggle #1 Gold, #2 Silver, and #3 Bronze badges.
* **Points Balance:** Toggle visibility of points total.

### 8. Latest Store Products (`widget_store_latest`)
* **Item Count:** Number of products showcased (3–12).
* **Product Details:** Toggle display of PTS price, seller username, and ratings stars.

### 9. Latest Directory Sites (`widget_directory_latest`)
* **Item Count:** Number of directory submissions (3–10).
* **Category Filter:** Restrict to specific directory category.
* **Metadata Toggles:** Show or hide pricing badge, upvotes count, and submission date.

### 10. Latest Service Orders (`widget_orders_latest`)
* **Item Count:** Active freelance tenders displayed (3–10).
* **Order Toggles:** Show or hide budget in PTS, active bids count, and expiration date.

### 11. Badges Showcase (`widget_badges_showcase`)
* **Max Badges Count:** Display between 4 and 24 milestone badges.
* **Badge Icon Sizing:** Small (32px), Medium (40px), or Large (48px).
* **Action Links:** Toggle "Manage Badges" button and guest registration CTA.

### 12. Daily Quests (`widget_quests_daily`)
* **Quest Period Filter:** Show daily quests only or all active quests.
* **Visual Progress Bar:** Toggle quest completion percentage indicator.
* **Action Buttons:** Toggle footer "Claim Rewards" button.

---

## 3. Overhauled Landing Footer Widget (`widget_landing_footer`)

The **Landing Footer Widget** provides a complete, modern footer layout for landing and portal pages:

* **Glassmorphic Surface:** Adapts automatically to light and dark theme modes (`[data-theme="css_d"]`).
* **Dynamic Site Branding:** Automatically renders the current site name from system settings, current year (`:year`), and version (`:version`).
* **Custom Navigation Toggles:**
  * Toggle **Help Center** (`/help`)
  * Toggle **Sitemap** (`/sitemap.xml`)
  * Toggle **Developer Platform** (`/developer`)
  * Toggle **Privacy Policy** (`/privacy`)
  * Toggle **Terms of Service** (`/terms`)
  * Toggle **Refund Policy** (`/refund`)
* **Custom Extra Links:** Add multi-line arbitrary links using the simple `Label | URL` syntax.
* **Branded Social Icons:** Social icon bar supporting Facebook, X (Twitter), LinkedIn, Telegram, YouTube, and GitHub with ambient hover glows and lift micro-animations.
* **Layout Styles:** Choose between `Centered`, `Columns`, or `Compact` layout alignments.

---

## 4. Technical Architecture & Storage

All widget customizer values are serialized into the `o_valuer` JSON column in the database (`AdminController@formatWidgetConfig`):
* Booleans are strictly normalized to prevent false positives.
* Missing configuration keys fall back gracefully to default values, maintaining 100% backward compatibility with uncustomized widgets.
* Arabic and English translations are synchronized across all 43 widget customization labels and options in `lang/*/messages.php`.
