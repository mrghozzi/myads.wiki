# Recommended Admin Plugins

The **MyAds** platform is an integrated system for managing ad exchange and social media networks for website managers.The system provides flexible options to expand the platform's functionality through the Plugins & Extensions Marketplace, allowing you to add new features and customize your experience to suit your site's needs.

This guide provides a comprehensive explanation of how to effectively explore and manage recommended extensions and plugins available for your platform through the admin dashboard in **MyAds v4.5.2**.

---

## 1. Access a summary of add-ons and software components

To browse recommended extensions and plugins available for your platform, follow these steps:
1. Log in to **Admin Panel**.
2. From the side menu, go to the **Plugins** or **Marketplace Extensions** section.
3. You'll see a dynamic list showing components available to install or update, with version and compatibility details, ensuring you're always up to date with the latest updates and additions compatible with your system.

---

## 2. Features of the extension system in MyAds v4.5.2

The extension system in MyAds v4.5.2 features a set of advanced features that make it easy to manage and provide great flexibility:* **Marketplace Discovery Feed:** The system displays official plugins and themes available directly from the main store.This system ensures secure updating and license verification for paid add-ons, making the discovery and installation process easier.
* **Manage updates and licenses (License Verification):** Paid add-ons are linked to a smart licensing system to ensure authenticity and continuous updates.You can track and renew your licenses directly from your control panel, ensuring you get full support and new features.
* **Admin Plugins & Hooks Inspector:** (New in v4.5.2) This section of the Control Panel (accessed at `/admin/plugins/inspector`) provides an interactive diagnostic panel for monitoring active action hooks and filters (`Hooks::getActions()`, `Hooks::getFilters()`), the number of active text editor plugins, and call signatures, as well asTo filter the direct search.This helps developers and managers understand how add-ons interact with the system and track any potential conflicts.
* **Plugin Dynamic Widgets:** (New in v4.5.2) The widget column structure (`<x-widget-column>`) has been enhanced to implement the `registered_plugin_widgets` filter hook.This allows external plugins under the `plugins/` folder to dynamically register custom Blade widgets in the site's active widget columns, increasing visual and functional customization possibilities.
* **Active Plugins Resource Footprint Diagnostic:** (New in v4.5.2) The System Monitoring section (`/admin/system-monitor`) includes a secure diagnostic engine that measures the storage footprint of active plugins, the number of registered hooks/filters, active components (such as Custom Routes, Migrations, External APIs), and an estimated performance rating (low, medium, high).This helps site managers identify add-ons that may affect performance and make informed decisions about them.
* **Extensible Rich Text Editor Plugin Integration:** (New in v4.5.2) The system allows integration of rich text editor plugins (such as `myads-tinymce-editor` which supports TinyMCE 7).Site administrators can switch between different editors from the control panel settings (`/admin/settings`), while providing the option to automatically return to the default editor (`quill`) if the extension is deactivated, ensuring flexibility in the content editing experience.
* **Full Control:** You can easily activate or disable add-ons, install them, or remove them from the control panel, giving you full control over the functions of your platform without the need for programming intervention.

---

## 3. The importance of additions and recommendations

Extensions are a vital part of the MyAds ecosystem, allowing you to expand your platform's capabilities beyond core functionality.By exploring our recommended extensions, you can:
* **Performance improvement:** Some plugins are designed to improve site speed or overall resource efficiency.
* **Adding new features:** such as additional payment systems, advanced SEO tools, visitor analysis tools, or integration with external services.
* **Customizing the experience:** Modifying the user interface, adding special interactive elements, or changing specific behavior in the platform.
* **Enhanced security:** Add-ons to protect against spam, enhance security measures, or add additional layers of protection.We always recommend reviewing add-on descriptions and ratings before installation, and verifying compatibility with your version of MyAds to ensure the best performance and stability.

</x-widget-column>

---
*Original Knowledge Base Source: [استكشاف الإضافات الموصى بها في لوحة تحكم المسؤول بـ MyAds v4.4.5](https://www.adstn.ovh/kb/myads:%D8%A7%D8%B3%D8%AA%D9%83%D8%B4%D8%A7%D9%81%20%D8%A7%D9%84%D8%A5%D8%B6%D8%A7%D9%81%D8%A7%D8%AA%20%D8%A7%D9%84%D9%85%D9%88%D8%B5%D9%89%20%D8%A8%D9%87%D8%A7%20%D9%81%D9%8A%20%D9%84%D9%88%D8%AD%D8%A9%20%D8%AA%D8%AD%D9%83%D9%85%20%D8%A7%D9%84%D9%85%D8%B3%D8%A4%D9%88%D9%84%20%D8%A8%D9%80%20MyAds%20v4.4.5)*
