# Chronological Feed Mode Performance

## A guide to activating and managing the Simple Chronological Feed Mode in MyAds to boost performance

The Community Feed is the heartbeat of the MyAds platform, where users interact with posts, news, and various types of content.To enhance performance and optimize resource consumption, the MyAds platform introduced the Simple Chronological Feed Mode feature in v4.4.4, which is fully available and improved in later versions, including the current and stable version **v4.5.4**.

### 1. Introduction to simple time summary mode

By default, MyAds relies on the Smart Ranked Algorithm to display posts in the feed.This algorithm, powered by `FeedService`, takes into account multiple factors such as engagement, follows, affinity between users, and latest posts to deliver relevant and engaging content to each user.While this algorithm provides a rich, personalized user experience, it requires larger processing and database resources, which may impact performance in resource-constrained hosting environments.

Simple Timeline Mode comes as a direct replacement for this complex algorithm.When enabled, all posts in the feed will be displayed in purely chronological order: most recent first, without any smart ordering or additional analysis, ensuring that the content is displayed directly and effectively.

### 2. Why should I use simple time summary mode?

This mode is a strategic solution to improve your platform's performance, especially in resource-constrained hosting environments, and provides the following benefits:

* **Resource Consumption Optimization:** This mode significantly reduces CPU, RAM, and MySQL resource consumption by more than 90% in some cases.This avoids the complex `JOIN` operations and computationally heavy queries used by the intelligent sorting algorithm, allowing your server to focus on other core tasks.
* **Higher page loading speed:** You will notice significantly faster and clearer loading of community feed pages, enhancing the overall user experience and reducing wait time.
* **Perfect for Shared Hosting:** This mode is an excellent solution for sites hosted on shared hosting plans or resource-constrained VPS, where resource provisioning is crucial to maintaining platform stability.
* **Simplicity and transparency:** Some administrators and users prefer to see content in a straightforward, clear chronological order, which this mode effectively provides.

### 3. How to activate simple time summary mode

To activate this important feature and improve the performance of your platform, follow these steps in the Admin Panel:1. **Log in as an administrator:** Log in to the MyAds platform admin control panel.
2. **Go to System Settings:** From the side menu in the control panel, go to the `Settings` section.
3. **Access Performance Settings:** Under the Unified Settings page, find the tab or section dedicated to Performance Settings.
4. **Locate the Resource-Heavy Features section:** Within Performance Settings, find the section titled “Resource-Heavy Features”.
5. **Activate Simple Chronological Feed Mode:** You will find an option called “Simple Chronological Feed Mode”.Activate this option via the button designated for it.(Technical value in database: `simple_feed_mode_enabled`).
6. **Save Changes:** After activating the option, make sure to click the `Save Changes` button to apply the new settings immediately.

### 4. The impact of activation on users and the platform

Once you activate Simple Timeline Mode, you will notice the following changes:

* Posts will appear in the main feed page (`/portal` or `home/portal`) for all users in purely chronological order, with the most recent uniformly displayed first.
* The complex `FeedService` logic that does intelligent sorting and ordering of posts will be bypassed, replaced with straightforward, simplified queries.
* Users may notice a change in the order in which content appears compared to before, but they will directly benefit from a faster loading speed and better responsiveness of the platform, enhancing their overall experience.

### 5. Technical notes for developers

When this mode is activated, the system relies on simpler database queries for the `Status` table, which significantly reduces complex `JOIN` operations and logical analysis.Developers interested in customizing the behavior of this mode or extending its functionality can take advantage of the `Hooks/Filters` system similar to WordPress, and look for anchors related to feed management services such as `FeedService` to modify or add custom behaviors if necessary.

### 6. Conclusion

MyAds' Simple Timeline Feed Mode is a powerful and essential tool to radically improve your platform's performance, especially if you're facing challenges with hosting resources.It provides an excellent balance between providing a smooth and efficient user experience, and optimal consumption of server resources, ensuring the continuity and stability of your platform.

---
*Original Knowledge Base Source: [دليل تفعيل وإدارة وضع الخلاصة الزمنية البسيطة (Simple Chronological Feed Mode) في MyAds لتعزيز الأداء](https://www.adstn.ovh/kb/myads:%D8%AF%D9%84%D9%8A%D9%84%20%D8%AA%D9%81%D8%B9%D9%8A%D9%84%20%D9%88%D8%A5%D8%AF%D8%A7%D8%B1%D8%A9%20%D9%88%D8%B6%D8%B9%20%D8%A7%D9%84%D8%AE%D9%84%D8%A7%D8%B5%D8%A9%20%D8%A7%D9%84%D8%B2%D9%85%D9%86%D9%8A%D8%A9%20%D8%A7%D9%84%D8%A8%D8%B3%D9%8A%D8%B7%D8%A9%20%28Simple%20Chronological%20Feed%20Mode%29%20%D9%81%D9%8A%20MyAds%20%D9%84%D8%AA%D8%B9%D8%B2%D9%8A%D8%B2%20%D8%A7%D9%84%D8%A3%D8%AF%D8%A7%D8%A1)*
