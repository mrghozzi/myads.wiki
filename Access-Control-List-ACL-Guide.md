# Access Control List ACL Guide

MyAds' Access Control List (ACL) management system is the cornerstone of ensuring the security and effectiveness of your platform.This flexible system provides fine-grained control over the tasks and powers granted to different administrators, ensuring that each individual has only the access necessary to perform their tasks and significantly reduces potential security risks.

### 1. Access the administrators control panel

To manage admin permissions in MyAds, follow these steps:
1. Log in to **Admin Panel**.
2. From the side menu, go to **“Settings”**, then choose **“Admins”**.
3. You will be taken to the `/admin/admins` page where you can see a list of all users who have administrative privileges on your platform.

### 2. Understand the types of officials

In MyAds, there are two main types of administrators, which are handled flexibly to ensure full control:
* **Super Admin**: The user with `id=1` (usually the platform owner).This user has full and unlimited powers over all aspects of the system and his access cannot be restricted or deleted.
* **Regular Admin**: Any other user who is granted administrative powers.Their powers can be customized based on the units defined in the system, allowing you to clearly divide tasks.

### 3. Add a new administrator

To add a user as a new administrator and grant him permissions:
1. On the **Admins** page, click the **“Add New Admin”** button.
2. A pop-up window will appear asking you to specify the username of the user to whom you wish to grant administrator powers.You can search for the user by his username.
3. After selecting the user, confirm their selection.
4. The newly added user will appear in the administrators list with an option to modify his permissions immediately.

### 4. Assign and modify permissions

The permissions system in MyAds is based on the principle of modules, where you can grant or withdraw permissions to specific units in the system.These permissions are managed via the `SiteAdmin` model and are verified by `AdminAccessService` to ensure accurate compliance.To assign or modify the permissions of a specific administrator:
1. From the list of administrators, find the administrator whose permissions you want to modify.
2. Click on the **“Edit Permissions”** button next to its name.
3. You will be shown a list of available modules in the system, which you can select or deselect to grant or withdraw access to these modules:
* **Users**: Manage user accounts, block them, modify their personal information, review their activities, in addition to controlling their privacy and security settings.
* **Ads**: Manage all types of ads (banner, text, smart, custom links), visit exchange, and YouTube ads, in addition to the referral system.
* **Forum**: Manage forum sections, topics, comments, appoint moderators, and control visibility settings for each section.
* **Store**: Managing digital products (scripts and add-ons), licenses, product knowledge base, discount coupons, and setting sales prices and offers.
* **Billing and Subscriptions**: Manage paid plans, subscriptions, orders, financial transactions, and payment gateways.
* **SEO**: Control comprehensive SEO settings (SEO Dashboard), dynamic sitemaps, Robots.txt, custom rules management, and GA4 integration, plus manage the free SEO checker.
* **Community**: Managing social posts (Feed), interactions, and reviewing reports submitted by users, in addition to supervising Marketplace requests and blocked users.
* **Media**: Manage and control uploaded files via Media Manager, including photos, videos, and other files.
* **System**: Access general platform settings, manage updates, enable/disable maintenance mode, monitor system performance including database health and resource consumption, and FFmpeg settings for video processing.
* **Gamification**: Manage Points (PTS), Badges, Daily Quests, and review transaction logs.
5. After selecting the required modules, save the changes to apply the new permissions immediately.

### 5. Remove administrator

To remove administrator privileges from a user:
1. On the **Admins** page, find the administrator whose permissions you want to remove.
2. Click on the **Delete button** next to its name.
3. The platform will ask you to confirm the deletion.After confirmation, the user will be removed from the list of administrators and will lose his administrative rights.

### 6. Best practices for managing permissions

To maintain the security and efficiency of the MyAds platform, we recommend following these best practices:
* **Principle of Least Privilege**: Grant each administrator only the minimum permissions required to perform their job.Avoid granting full privileges unless absolutely necessary.
* **Periodic review**: Review administrators’ powers periodically and regularly, especially when roles change within the team or when employees leave, to ensure they are constantly updated.
* **Account Security**: Ensure that all administrator accounts use strong, unique passwords.We highly recommend enabling two-factor authentication (2FA) to enhance security and protect access to your control panel.By effectively managing administrator privileges, you can keep your MyAds platform secure and ensure efficient workflow.

---
*Original Knowledge Base Source: [دليل إدارة صلاحيات المسؤولين (ACL) في MyAds: توزيع الأدوار بكفاءة وأمان](https://www.adstn.ovh/kb/myads:%D8%AF%D9%84%D9%8A%D9%84%20%D8%A5%D8%AF%D8%A7%D8%B1%D8%A9%20%D8%B5%D9%84%D8%A7%D8%AD%D9%8A%D8%A7%D8%AA%20%D8%A7%D9%84%D9%85%D8%B3%D8%A4%D9%88%D9%84%D9%8A%D9%86%20%28ACL%29%20%D9%81%D9%8A%20MyAds:%20%D8%AA%D9%88%D8%B2%D9%8A%D8%B9%20%D8%A7%D9%84%D8%A3%D8%AF%D9%88%D8%A7%D8%B1%20%D8%A8%D9%83%D9%81%D8%A7%D8%A1%D8%A9%20%D9%88%D8%A3%D9%85%D8%A7%D9%86)*
