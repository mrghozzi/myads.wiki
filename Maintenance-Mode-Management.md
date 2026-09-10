# Maintenance Mode Management

This guide provides a detailed explanation of how to set up and manage Maintenance Mode in the MyAds platform.Maintenance mode is an essential tool for maintaining the stability of your site and protecting users' experience while performing updates, regular maintenance, or implementing major changes to the system.

---

### What is maintenance mode?

Maintenance mode is a special state of the site in which public access is temporarily suspended, and an informational page is displayed instead of the usual content.This ensures that users do not encounter errors or issues due to changes going on in the background, maintaining your site's credibility and user experience.

### When to use maintenance mode?

* **Script updates:** When you upgrade your MyAds script to a newer version (eg upgrading from v4.5.0 to v4.5.1).
* **Database maintenance:** Performing improvements or repairs to the database.
* **Design or template changes:** Applying a new template or major modifications to the interface.
* **Critical Bug Fixing:** When an error is detected that requires temporarily closing the site to fix it.
* **Installing plugins or extensions:** When adding new components or modifying existing components.

### How to activate maintenance mode in MyAds

To activate maintenance mode, follow these steps:

1. **Access the Administrator Dashboard:** Log in to your MyAds Administrator Dashboard.The path is usually `/admin`.
2. **Go to System Settings:** From the side menu, search for “**Settings**” or “**System Settings**”.
3. **Select maintenance mode:** You will find a dedicated option to manage maintenance mode.It's usually under the "General Settings" or "Performance" section.
* **Direct path (for developers):** You can access these settings directly via `/admin/settings/maintenance`.
4. **Activate Mode:** Toggle the button or select the option to activate maintenance mode.
* **Technical Note:** This action is handled by `AdminController::maintenanceModeAction()` which updates the `maintenance_mode` option in the database.
5. **Save changes:** Make sure to save changes to apply maintenance mode immediately.

Once activated, a maintenance page will be displayed to users trying to access your site, while admins will still have access to the control panel to work on the site.

### How to deactivate maintenance mode

When you have finished the maintenance work and made sure that everything is working properly, you can deactivate the maintenance mode:

1. **Access the Administrator Control Panel:** Log in to the Administrator Control Panel.
2. **Go to system settings:** Go to the same section from which you activated the mode (`/admin/settings/maintenance`).
3. **Deactivate the mode:** Toggle the button or deselect the option for maintenance mode.
4. **Save changes:** Save the changes to make your site publicly available again.

### Best practices when using maintenance mode

* **Advance notification:** Inform users in advance of the expected maintenance period to avoid frustration.
* **Backup:** Always make a full backup of your site and database before starting any maintenance or update.
* **Clear Cache:** After completing updates and deactivating maintenance mode, it is very important to clear the system cache to ensure that the latest changes are loaded correctly for users.You can do this from the Administrator Control Panel, Performance or System Settings section, or using `AdminController::clearCache()`.
* **Exhaustive testing:** Before deactivating maintenance mode, test all major functions of the site to make sure everything is working as expected.

---
*Original Knowledge Base Source: [دليل إعداد وإدارة وضع الصيانة في MyAds: الحفاظ على موقعك أثناء التحديثات](https://www.adstn.ovh/kb/myads:%D8%AF%D9%84%D9%8A%D9%84%20%D8%A5%D8%B9%D8%AF%D8%A7%D8%AF%20%D9%88%D8%A5%D8%AF%D8%A7%D8%B1%D8%A9%20%D9%88%D8%B6%D8%B9%20%D8%A7%D9%84%D8%B5%D9%8A%D8%A7%D9%86%D8%A9%20%D9%81%D9%8A%20MyAds:%20%D8%A7%D9%84%D8%AD%D9%81%D8%A7%D8%B8%20%D8%B9%D9%84%D9%89%20%D9%85%D9%88%D9%82%D8%B9%D9%83%20%D8%A3%D8%AB%D9%86%D8%A7%D8%A1%20%D8%A7%D9%84%D8%AA%D8%AD%D8%AF%D9%8A%D8%AB%D8%A7%D8%AA)*
