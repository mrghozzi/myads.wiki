# Product Knowledgebase Management

### Introduction

The ADStn platform within the MyAds store provides a powerful, built-in **Product Knowledgebase** engine designed to help sellers and publishers deliver rich documentation, user manuals, FAQs, and developer guides for their digital products and software.

Operating under **v4.6.3**, the Knowledgebase features an integrated **StackEdit** Markdown editor with live preview, automated iframe header offset adjustment, compact code snippet toolbars, and Font Awesome 6 Brands support.

---

## 🚀 Key Features & Enhancements (v4.6.3)

* **Integrated StackEdit Markdown Editor:** Full-featured GitHub-flavored Markdown editing with simultaneous split-screen live preview.
* **Dynamic Header Offset Adjustment (`adjustIframe()`):** Automatically recalibrates the StackEdit iframe positioning to eliminate toolbar clipping underneath fixed platform navigation bars.
* **Compact Single-Row Snippet Toolbars:** Streamlined, non-wrapping toolbars for inserting code fences, diagrams (Mermaid, PlantUML), alert callouts, and tables with one click.
* **Font Awesome 6 Brands Compatibility:** Native support for all technology and brand icons (`fab fa-github`, `fab fa-markdown`, `fab fa-docker`, etc.) throughout article templates.
* **Hierarchical KB Categories:** Organize guides into logical modules (e.g., *Installation*, *Configuration*, *Troubleshooting*, *API Reference*).
* **Automated SEO & Searchability:** Public knowledgebase articles are indexed by search engines and benefit from structured technical article schema.

---

## 1. What is the Product Knowledgebase?

The knowledge base is an independent, dedicated documentation hub **for each individual product** in your store:

```mermaid
graph TD
    Store[MyAds Store Product]
    KB[Product Knowledgebase Hub]
    Cat1[Category: Getting Started]
    Cat2[Category: Advanced Configuration]
    Cat3[Category: FAQs & Troubleshooting]

    Store --> KB
    KB --> Cat1
    KB --> Cat2
    KB --> Cat3
    Cat1 --> Art1[Article: Quick Installation Guide]
    Cat1 --> Art2[Article: System Requirements]
    Cat2 --> Art3[Article: Setting Up Cron Jobs]
```

### Why Maintain a Product Knowledgebase?
1. **Reduce Support Tickets:** Immediate self-service solutions prevent repetitive basic inquiries.
2. **Increase Conversion Rates:** Prospective buyers can examine setup complexity and product capabilities before purchasing.
3. **Establish Authority:** Well-structured documentation conveys reliability and professional engineering standards.

---

## 2. Managing Knowledgebase Articles

Publishers can author and manage articles directly from their seller portal:

### Accessing the Knowledgebase
1. Log in to your MyAds account.
2. Go to **Dashboard** > **Store** > **My Products**.
3. Locate your product and click **Manage** or the Edit icon.
4. Select the **Knowledgebase** tab in the product navigation menu.

### Creating a New Article
1. Click **+ Add New Article**.
2. **Title:** Enter a descriptive, searchable title (e.g., *How to configure SMTP mail delivery*).
3. **Category:** Assign the article to an existing category or create a new one.
4. **Markdown Content:** Author your guide using the embedded StackEdit editor.
5. **Publish:** Save as *Draft* or publish immediately as *Public*.

---

## 3. The StackEdit Markdown Editor Suite

The v4.6.3 editor includes specialized enhancements for writing clear technical documentation:

### A. Dynamic Viewport Offset (`adjustIframe()`)
The editor dynamically calculates viewport constraints and accounts for fixed sticky headers (such as the 80px admin navbar), ensuring all formatting toolbars, dropdowns, and preview panes remain fully visible and clickable without manual page scrolling.

### B. Single-Row Quick Insert Toolbars
Above the editor, quick-insert buttons allow one-click insertion of complex markdown syntax:
* **Code Fences:** Pre-configured code blocks with syntax highlighting (`php`, `javascript`, `bash`, `json`, `sql`).
* **Alert Callouts:** GitHub-style callouts (`> [!NOTE]`, `> [!TIP]`, `> [!WARNING]`).
* **Tables:** Pre-structured markdown tables.
* **Diagrams:** Mermaid diagram blocks.

### C. Markdown Syntax Quick Reference

* **Headers:**
  ```markdown
  # Main Title (H1)
  ## Section Header (H2)
  ### Sub-topic (H3)
  ```
* **Alert Boxes:**
  ```markdown
  > [!TIP]
  > Always back up your database before running schema migrations.
  ```
* **Code Blocks with Syntax Highlighting:**
  ````markdown
  ```bash
  composer install --no-dev --optimize-autoloader
  php artisan migrate --force
  ```
  ````
* **Lists and Tasks:**
  ```markdown
  - [x] Verify PHP 8.2+ installed
  - [x] Configure MySQL database credentials
  - [ ] Start queue worker daemon
  ```

---

## 4. Organizing with KB Categories

Articles can be organized into categories managed under `/admin/store/kb-categories` or directly within the product management screen:

* **Logical Ordering:** Group articles by progression (*Beginner* → *Intermediate* → *Advanced*).
* **Icon Badges:** Assign FontAwesome 6 icons to each category to assist visual scanning.
* **Quick Search & Filter:** The public knowledgebase interface provides an instant filter bar allowing buyers to search by keywords or browse by category without page reloads.

---

## 5. Knowledgebase Best Practices

1. **Keep Articles Focused:** Each article should answer a single question or explain a specific process.
2. **Use Clear Visuals:** Upload screenshots and architecture diagrams using the **Media Manager** to ensure permanent, reliable image URLs.
3. **Regular Updates:** Review and update guides when publishing product updates or releasing new patch versions.
4. **Leverage SEO Keywords:** Include common technical search queries naturally within article headings to boost organic discovery.

---

*Original Knowledge Base Source: [دليل إدارة قاعدة المعرفة للمنتجات في متجر MyAds](https://www.adstn.ovh/kb/myads:%D8%AF%D9%84%D9%8A%D9%84%20%D8%A5%D8%AF%D8%A7%D8%B1%D8%A9%20%D9%82%D8%A7%D8%B9%D8%AF%D8%A9%20%D8%A7%D9%84%D9%85%D8%B9%D8%B1%D9%81%D8%A9%20%D9%84%D9%84%D9%85%D9%86%D8%AA%D8%AC%D8%A7%D8%AA%20%D9%81%D9%8A%20%D9%85%D8%AA%D8%AC%D8%B1%20MyAds)*
