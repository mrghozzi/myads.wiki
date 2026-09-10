# Static Pages Management

Welcome to the ADStn platform!This comprehensive guide shows you how to manage static and custom pages on MyAds Script (version **v4.5.4**).These pages are a cornerstone of any professional website, as they enable you to display vital information such as the privacy policy, terms of use, or even design custom landing pages for your marketing campaigns.MyAds script provides you with powerful and flexible tools that guarantee you complete control over your static site content with high efficiency and professionalism.

### 1. Introduction to custom pages

Custom static pages are a vital and indispensable component of any digital platform.These pages allow you to provide permanent content that does not require frequent updates, such as:
* **Privacy Policy**: To comply with legal standards and ensure the transparency of the use of user data.
* **Terms and Conditions of Use (Terms of Service)**: To clarify the mutual rules and responsibilities between you and the users of your platform.
* **About Us**: To introduce visitors to your platform, its values, and vision, and build trust.
* **Contact Us**: To facilitate direct communication channels with your audience and help them.
* **Landing Pages**: Pages designed specifically for your advertising campaigns with the goal of converting visitors to specific actions (such as registration or purchase).

Using the MyAds dashboard, you can easily create these pages, have full control over their content, and define their SEO settings to ensure the best visibility and attraction to visitors.

### 2. Access the custom pages control panel

To get started managing your custom pages, follow these straightforward steps:
1. Log in to your Admin Panel.
2. From the side menu in the control panel, go to **"Settings"** and then choose **"Custom Pages"**.
* (These pages are technically managed via `AdminPageController` and their data is stored in the `Page` Model).

In this interface you'll find a list of all existing pages, as well as a clear option to **"Add New Page"** (Add New Page).

### 3. Create a new custom page

To create a new page, click the **“Add New Page”** button and fill out the following fields carefully to ensure best performance and clarity:* **Page Title**: Enter the main and descriptive title of your page.This title should clearly reflect the content of the page to improve your chances of appearing in search engines.
* **Slug**: This is the unique part of your page's URL (example: `yourdomain.com/page/your-slug`).It's automatically generated based on the title, but you can edit it to make it shorter, more meaningful, and easy to remember.Make sure the permalink is unique and non-duplicate to avoid link issues, and preferably includes keywords to boost SEO.
* **Page Content**: Write your page content here.MyAds script provides a Rich Text Editor that supports multiple formats such as subheadings, lists, links, insert images, etc., giving you great flexibility in formatting content easily and effectively.You can choose your preferred editor (be it the default Quill.js, SCEditor, or any other editor enabled via the editor plugin system such as `myads-tinymce-editor`) from the Control Panel settings under the `AdminController::settings()` section.
* **Publication Status**:
* **Published**: To make the page immediately visible to the public on your site.
* **Draft**: To save the page and work on it later without it being visible to the public.
* **Meta Keywords**: Add relevant keywords that describe the page content to help search engines better understand and categorize it.(This field is optional, but highly recommended for SEO optimization and routing of the `AdminSeoController` engine.)
* **Meta Description**: Write a short, attractive description that appears below the title in search engine results.This description is vital to improve SEO and increase click-through rate (CTR) by encouraging users to visit your page.

After completing all fields, click the **Save button to create your page.

### 4. Edit an existing page

To modify content or settings of a previously created page:
1. From the Custom Pages control panel, select the page you wish to modify from the list.
2. Click on the **Edit button next to the page name.
3. You will be taken to the editing form where you can make required changes to the title, permalink, content, post status, or SEO settings.
4. Don't forget to click the **Save button to apply all modifications immediately.

### 5. Customize links and add them to lists

After creating your custom pages, it is necessary to make them available to your site visitors for easy access.You can achieve this by adding them to your site's navigation menus.Use the menu management system in the Control Panel (usually located under the **"Settings"** or **"Appearance"** section).Choose the appropriate menu (such as the top or bottom menu) and add a link to your custom page using the slug you selected.(These menus are managed using the `Menu` Model).

### 6. Professional tips to improve SEO for custom pagesTo boost the visibility of your custom pages in search engine results (SEO) and ensure maximum benefit from them, follow these effective guidelines provided by MyAds script:
* **Research and use of keywords**: Conduct careful research on the keywords used by your target audience and integrate them naturally and intelligently into the page title, content, and meta description.
* **Create an attractive meta description**: Create a concise and attractive meta description that does not exceed 160 characters.This text is your page's calling card in search results and greatly influences users' decision to click on the link.
* **Structuring content clearly**: Use subheadings (H2, H3), bulleted lists, and bold text to break up the content and make it easy to read.This not only benefits visitors but also helps search engines understand the structure and topic of the page.
* **Strategic Internal Linking**: Link your custom pages to other relevant pages within your site (Internal Linking).This not only improves the flow of link juice within your site, but also reduces bounce rate and increases the time users stay on your site.
* **Clear and Optimized Permalinks**: Keep the permalink short, descriptive, and make sure it includes the main keyword of the page as much as possible.

---
*Original Knowledge Base Source: [دليل إدارة الصفحات الثابتة المخصصة في MyAds: إنشاء، تحرير، وتخصيص](https://www.adstn.ovh/kb/myads:%D8%AF%D9%84%D9%8A%D9%84%20%D8%A5%D8%AF%D8%A7%D8%B1%D8%A9%20%D8%A7%D9%84%D8%B5%D9%81%D8%AD%D8%A7%D8%AA%20%D8%A7%D9%84%D8%AB%D8%A7%D8%A8%D8%AA%D8%A9%20%D8%A7%D9%84%D9%85%D8%AE%D8%B5%D8%B5%D8%A9%20%D9%81%D9%8A%20MyAds:%20%D8%A5%D9%86%D8%B4%D8%A7%D8%A1%D8%8C%20%D8%AA%D8%AD%D8%B1%D9%8A%D8%B1%D8%8C%20%D9%88%D8%AA%D8%AE%D8%B5%D9%8A%D8%B5)*
