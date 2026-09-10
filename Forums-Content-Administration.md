# Forums Content Administration

This guide aims to provide MyAds platform administrators (version **v4.5.2**) with the knowledge necessary to manage forums and content effectively, to ensure a safe and organized environment that promotes constructive interaction between users and contributes to the growth of the ADStn community.

---

### 1. Overview of the forums system in MyAds

MyAds' forum system is an essential foundation for building an interactive community, allowing ADStn members to exchange ideas and experiences in a structured and supportive environment.The system provides the following features:
* **Creating and discussing topics:** Topics are managed within organized categories, represented by models (**`ForumTopic`** Model) and (**`ForumCategory`** Model).
* **Interaction via comments and posts:** The **`ForumComment`** Model is used to manage all comments and replies within topics, with drastic performance improvements to eliminate N+1 queries in comments, ensuring faster browsing.
* **Supporting discussions with attached files:** Organized via the form (**`ForumAttachment`** Model).All attachments are also managed centrally via **Media Manager** in the control panel, providing comprehensive control over uploaded files.
* **Content Formatting:** Full support for **Markdown** formatting of topics using **`ContentFormatter`**, as well as a security improvement for BBCode links (`[url=...]`) to ensure users are not directed to malicious sites via blocked links.
* **Improved statistics and interaction:** Provides dynamic forum statistics, a “Contributions” (replies) column in category lists, and an accurate display of thread view counters.

While the forum front-end handles general user interactions (with **`ForumController`** and **`theme::`** templates), the comprehensive administration control panel (which uses the **`admin::`** views) enables you to have full control over the forum's structure and content.These permissions ensure quality discussion and adherence to MyAds Community Standards.Most forum management is managed through **`AdminController`** in the control panel.

---

### 2. Forum Categories Management

Forum categories are the backbone for organizing topics.You can easily manage it from the administration dashboard.

#### Access to category management:
1. Log in to the administration control panel.
2. From the side menu, go to the **Community** section.
3. Choose **Forums**, then click on **Categories** option.You will be shown a list of all current categories in the forum.#### Create a new category:
1. From the Manage Categories page, click on the **Add New Category** button.
2. Fill in the required fields:
* **Name:** The display name of the category (example: "General Discussions", "MyAds Scripts Technical Support").
* **Description:** A brief description explaining the purpose of the category.
* **Order:** A numeric value that specifies the order in which a category appears in the forum list.
* **Visibility:** Specify who can see this category.This setting is stored in the `visibility` field of the form **`ForumCategory`**, and has the following values:
* **Public (Public / value `0`):** Visible to all site visitors, including unregistered ones.
* **Registered Only / value `1`):** Visible to registered members who are logged in.
* **Moderators Only (value `2`):** Visible only to designated forum moderators.
3. Click **Save** button to add the category.

#### Edit and delete categories:
From the list of categories, you can click on the **Edit button** to change the data of any existing category.To delete a category, click the **Delete] button.
**Important Note:** Deleting a category will permanently delete all topics, comments, and attached files associated with it.Therefore, please be very careful when taking this action.

---

### 3. Forum Topics Management

Topics represent the core user-generated content within each category across the front-end of the platform.Moderators can moderate these topics to ensure they adhere to community standards.

#### Show topics:
* Users can browse and view topics from the forum front-end, which is managed by **`ForumController`** and displayed via the **`theme::forum.topics`** template.
* As a moderator, you can also review a list of topics from the admin dashboard by going to **Community** > **Forums** > **Topics**.This section provides a quick overview of active threads and their status. This interface is primarily managed by **`AdminController`**.

#### Pinning Topics:
Pinning a topic makes it appear at the top of the list of topics within its category, making it perfect for important announcements or instructions that everyone should see.The pin status is stored in a custom field (`is_pinned`) inside the form **`ForumTopic`**.
1. From the admin dashboard, find the theme you want to install.
2. Click on the **Pin” button** next to the topic to activate or deactivate it.

#### Locking Topics:
Locking a topic prevents users from adding new comments to it.This feature is useful for topics on which discussion has ended, or those that require temporary closure.The lock state is stored in a custom field (`is_locked`) inside the form **`ForumTopic`**.
1. From the admin dashboard, find the topic you wish to lock.
2. Click on the **Lock button** next to the topic to activate or deactivate it.

#### Delete topics:
You can delete any topic deemed offensive or inappropriate from the administration control panel.
1. From the admin dashboard, find the topic you want to delete.
2. Click on the **Delete] button next to the topic.

---

### 4. Supervising content and appointing moderators

Effective moderation is the cornerstone of building a healthy and engaging forum environment.#### Dealing with comments and posts:
*You can review individual comments and posts from the forum front-end.
* If there is content that violates the forum rules, you can use the **Delete” option available next to the violating comments and posts directly from the topic interface or the administration control panel.
* MyAds relies on a reporting system (**`Report`** Model) to enable users to report violating content.You can review these reports from your administration dashboard via **Community** > **Reports**, and take appropriate action based on the nature of the violation.

#### Assigning moderator roles (Forum Moderators):
You can designate specific members to be forum moderators, which helps distribute moderation tasks.Administrator roles and permissions are managed via MyAds' access control system (ACL), which uses the **`SiteAdmin`** template to specify permissions.These permissions are managed by **`AdminAdminsController`**, with access verified via **`AdminAccessService`**.
1. From the administration control panel, go to the **Security** menu.
2. Choose **Admins**.Here, you can add new users as administrators and define the scope of their permissions.
3. To enable a user to moderate forums, he or she must be granted access to the **Community** domain within the ACL settings in the system.
4. Moderators who are granted access to the `community` domain ACL will be able to pin and lock topics, as well as delete comments and topics directly from the forum interface or admin dashboard.

---

### 5. Best practices for managing forums

* **Set Clear and Accessible Rules:** Clearly define your forum rules in a pinned thread, or by creating a dedicated page (using **`PageController`**) that is easily accessible, to ensure all users understand what is and is not acceptable behavior.
* **Be active and interactive:** Regularly participate in discussions, answer user inquiries, and encourage active participation to build a vibrant community.
* **Ongoing Moderation:** Monitor the forum on a regular basis to quickly and effectively deal with any violating content or inappropriate behavior.
* **Take advantage of visibility features:** Use the “Loggers Only” or “Admins Only” options for categories that require a higher level of control or privacy, or that target specific categories of users.
* **Welcoming new users:** Encourage new members to introduce themselves and contribute to the community, and provide them with the necessary support to begin their interactions.
* **Category and Topic SEO Optimization:** Use clear, relevant category names and topic titles containing keywords to improve the visibility of your forums in search engine results, leveraging MyAds' central SEO engine (**`SeoManager`**) whose settings are managed via **`AdminSeoController`**.

By following this guide and recommended practices, you'll be able to manage your MyAds communities efficiently and effectively, building a strong, supportive community for your platform.

---

---
*Original Knowledge Base Source: [دليل إدارة المنتديات والمحتوى في MyAds (الإصدار v4.3.4)](https://www.adstn.ovh/kb/myads:%D8%AF%D9%84%D9%8A%D9%84%20%D8%A5%D8%AF%D8%A7%D8%B1%D8%A9%20%D8%A7%D9%84%D9%85%D9%86%D8%AA%D8%AF%D9%8A%D8%A7%D8%AA%20%D9%88%D8%A7%D9%84%D9%85%D8%AD%D8%AA%D9%88%D9%89%20%D9%81%D9%8A%20MyAds%20%28%D8%A7%D9%84%D8%A5%D8%B5%D8%AF%D8%A7%D8%B1%20v4.3.4%29)*
