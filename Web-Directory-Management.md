# Web Directory Management

This comprehensive official guide introduces the Web Directory feature in MyAds Script (v4.5.4).This guide aims to explain how to efficiently use this feature to boost website visibility, attract targeted visitors, and enable users to discover new and useful web content within organized, search engine-optimized categories.

---

### 1. MyAds Web Directory overview

The MyAds website directory is a pivotal tool that connects website owners with their target audience and enhances their digital presence.It allows users to easily explore valuable websites and new content, while giving site owners an excellent opportunity to increase visibility, obtain valuable and reliable backlinks from a reputable platform, and attract targeted visitors to their content, which directly contributes to improving their SEO ranking and increasing their domain authority.

Your system administrator can enable paid options (using PTS points or through paid subscription plans) to further boost your site's visibility within the directory, to increase interest and return on investment.

**Basic technical architecture of MyAds (v4.5.4):**

* **Controllers:** General directory functions are managed by `DirectoryController`, while `AdminController` functions are used to manage the supervisory aspect via the control panel.
* **Models:** Data for listed locations is stored in the `Directory` model, and categories are managed via the `DirectoryCategory` model.
* **Listed site URL path:** The URL of the listed site follows an organized path within the system (example: `/directory/view/{slug}` or `/directory/{id}/edit`), providing clean, SEO-friendly URLs.
* **SEO Engine:** Directory pages take advantage of MyAds' central SEO engine (`SeoManager`) to optimize meta titles and descriptions and incorporate structured data, which increases their chances of appearing in search results.

**The main objectives of the website directory:**

* **For users:** Providing a reliable and organized source for discovering new sites related to their interests, with ease of searching and browsing.
* **For website owners:** Giving them a platform to present their sites, obtain valuable backlinks, increase targeted visits to their content, and thus improve their ranking in search engines (SEO).

---

### 2. For website owners: Add a new website to the directory

If you own a site and want to add it to the MyAds site directory to increase its visibility and boost its SEO, follow these steps:

1. **Access to the Add Site page:**
* After logging in, you can access the Add a New Site page via the user's main menu or by going directly to the link: `/directory/create`.

2. **Fill out the required site data accurately:*** **Website URL:** Enter the complete and accurate link to your site (example: `https://www.yourdomain.com`).Make sure the link is correct to ensure proper access for visitors and to avoid broken links that harm the SEO rating of your site and the platform.
* **Website Title:** Write an attractive and concise name that clearly expresses the content of your site.The title should be accurate and relevant to the content to enhance user experience and SEO effectiveness.
* **Website Description:** Provide a clear and detailed description of the content of your site and the value it provides.Make sure that the description is unique, not copied, written professionally, and attractive to potential visitors.**Use relevant keywords naturally and thoughtfully in your description to enhance your site's discoverability in the directory and to effectively contribute to improving your site's search engine ranking (SEO) by providing rich context for your backlink.**
* **Category:** Choose the most appropriate category for your site from the available list (such as: “Technology,” “Health,” “News”).Choosing the right category helps users find your site easily and increases the effectiveness of listing your site in the right context for more targeted and powerful backlinks.
* **Keywords:** Enter main keywords that accurately describe your site, separated by a comma (example: `programming, web development, Laravel`).These words help users find your site through the search function in the directory, **and enhance search engines’ understanding of the content of your site page within the directory, which improves its appearance in search results.**

3. **Submit request and review:**
* After reviewing all the data and ensuring that it is correct, click the “**Submit**” or “**Add**” button.
* The status of the site will initially be set to `Pending` in the `Directory` form.Your site will be reviewed by MyAds administrators.Once approved, its status will be updated to `approved' and published in the directory to be visible to the public.This process may take some time.

**Tips to increase the chance of your site being accepted:**

* Make sure that your site is effective, working properly, and is not under construction or containing inappropriate content or violating the platform’s policies.
* Provide a unique, professionally written, SEO-optimized description, and avoid copying and pasting from other sources.
* Accurately choose the most appropriate category for your site's content to ensure its correct placement and effectiveness of backlinks.

---

### 3. For users: Browse the site directory and discover what's new

You can use the MyAds site directory to discover new and useful sites easily and effectively:

1. **Access the guide:**
* Go to the main site directory page via the link: `/directory`.

2. **Browse by categories:**
* On the Site Directory page, you will find an organized list of different categories.
* Click on the category of interest to view all sites listed under it.

3. **Search for sites:**
* Use the search bar available on the directory page to search for specific sites using keywords or part of the site address.

4. **View site details and visit it:**
* Click on the title of any site in the list to view its full details, including a description and site link.
*You can then click on the link to visit the site directly.

---

### 4. For administrators: Manage and control the site directoryAs a MyAds system administrator, you have full authority to manage the site directory to ensure its quality and effectiveness.This feature is controlled primarily via `AdminController`, and uses the `Directory` and `DirectoryCategory` data models to store information.You can access these features through the Admin Panel.

1. **Access to directory management:**
* Log in as administrator.
* Go to the Admin Panel and then to the “Directory” section.The direct path is: `/admin/directory`.

2. **Reviewing site requests:**
* You will find a list of pending sites (Status: `Pending`) that need review.
* Review each site carefully: make sure the site is working properly, that its content is appropriate and does not violate platform policies, and that its description is unique and not copied to ensure directory quality and improve SEO for the platform as a whole.
* **Approve:** If the site meets the conditions, click “**Agree**”.This will change the status of the site in the `Directory` form to `approved`, making it visible to the public in the directory.
* **Reject:** If the location is not suitable, click “**Reject**”.This will change the site status to `rejected`.We recommend providing a brief reason for rejection if the system supports user notifications, to increase transparency and improve the experience of website owners.

3. **Editing and deleting websites:**
*You may edit any published site to correct errors or update information, ensuring the accuracy of directory data.
* You can delete sites that are no longer working (Broken Links) or that violate site policies, keeping the directory clean and preventing the platform's SEO from deteriorating due to broken links or inappropriate content.

4. **Categories Management:**
* Go to the “**Categories**” section under Directory Management.The direct path is: `/admin/directory/categories`.It is controlled via the `DirectoryCategory` model.
* **Add a new category:** You can add new categories to better organize the directory and cover broader areas.
* **Edit Categories:** Update the category names or order to make browsing easier.
* **Delete Categories:** Delete unused or duplicate categories to maintain a clear and organized directory structure.

**The importance of active supervision:**

* Continuous supervision ensures the quality of the content in the guide and makes it a reliable and effective source for users.
* Helps maintain a positive user experience and encourages further interaction and contribution to the guide.
* It prevents broken links and inappropriate content, which enhances the SEO power of the platform as a whole, as broken links harm search engines’ assessment of the site’s reliability and negatively affect the user experience.

---

### 5. Optimization Tips

To get the most out of the MyAds site directory, here are some important tips:* **For website owners (presenters):**
* **An accurate, engaging, SEO-optimized description:** Write a unique description that highlights the value and benefits of your site, while naturally including relevant keywords to improve your site's discoverability within the directory and in search engines.This enhances the quality of the backlinks you get and their value to SEO.
* **Choose the correct category carefully:** This helps users find your site easily and enhances the credibility of the listing and the effectiveness of the backlinks your site receives, which reflects positively on your site’s ranking in search engines.
* **Update information regularly:** If the URL or description of your site changes, update it immediately in the directory to ensure the accuracy of the information and avoid broken links that harm your site’s reputation and user experience, and negatively affect SEO.

* **For officials (managers):**
* **Organizing and structuring categories:** Maintain a logical, straightforward, and uncomplicated category structure.Avoid excessive branching or overlapping categories that may confuse users and reduce browsing effectiveness.This supports easy content discovery and contributes to good SEO.
* **Periodic review of content:** Review active sites periodically to ensure that they are still working and that their content is appropriate.Remove broken links and inactive sites regularly to maintain the quality of the directory and improve its SEO, as broken links harm the search engine rating of the platform as a whole.
* **Encouraging interaction and contribution:** Encourage users to add their sites and share the site directory to increase its content and expand its scope, which benefits the platform and users in terms of diverse content and strong links.

---

### 6. Conclusion

The MyAds Site Directory is a powerful tool to increase site visibility and discover new and useful content.We hope this guide has helped you understand how to use it and manage it effectively to get the most out of this unique feature.

---
*Original Knowledge Base Source: [دليل استخدام وإدارة دليل المواقع (Web Directory) في MyAds](https://www.adstn.ovh/kb/myads:%D8%AF%D9%84%D9%8A%D9%84%20%D8%A7%D8%B3%D8%AA%D8%AE%D8%AF%D8%A7%D9%85%20%D9%88%D8%A5%D8%AF%D8%A7%D8%B1%D8%A9%20%D8%AF%D9%84%D9%8A%D9%84%20%D8%A7%D9%84%D9%85%D9%88%D8%A7%D9%82%D8%B9%20%28Web%20Directory%29%20%D9%81%D9%8A%20MyAds)*
