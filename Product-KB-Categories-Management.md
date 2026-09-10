# Product KB Categories Management

The **Product Knowledge Base Categories** feature, introduced in MyAds Script v4.3.6, is an essential tool for efficiently and effectively organizing support articles and documentation for your store's products on the ADStn platform.

### Introduction to knowledge base classifications
The Knowledgebase is a vital component of your MyAds product store, providing a valuable source of information and support to users of your products.As your number of articles grows, organizing them becomes key.Here comes the role of “Knowledge Base Categories” to enable you to:
1. **Improved organization:** Grouping related articles under clear and logical categories.
2. **Facilitate browsing:** Help visitors and users find the information they need quickly and easily.
3. **Improve user experience:** Provide an organized and professional interface to the knowledge base, which reflects the quality of your content.

### Access the Knowledge Base Categories Management page
To manage knowledge base categories for your products, follow these steps in the Admin Panel:
1. Log in to your admin dashboard.
2. From the side menu, go to the **Store** section.
3. Click on the **KB Categories** option.

You'll be presented with a dedicated page containing a list of all current categories, as well as the number of articles associated with each category.

### Create a new category for the knowledge base
To add a new category and better organize your content:
1. On the Manage Knowledge Base Categories page, click the **Add New Category** button.
2. A pop-up window (Modal) will appear for you to enter the required details:
* **Category Name:** Enter a clear, expressive name for the category (example: “Quick Start Guide,” “Troubleshooting,” “Frequently Asked Questions”).
* **Description:** (Optional) You can add a brief description that helps clarify the purpose of the classification.
* **Sort Order:** Specify a number for the order in which this category appears in lists.The lower the number, the higher priority it appears.
3. Click on the **Save button**.The new taxonomy will be created, and a unique `slug` will be automatically generated for use in URL paths.

### Edit an existing category
To update the details of an existing category:
1. On the Manage Knowledge Base Categories page, find the category you want to edit.
2. Click on the **Edit icon** (usually a pencil icon) next to the category.
3. You will be presented with a pop-up window (Modal) similar to the one used to create a new category, where you can modify the name, description, and sort order.
4. After making changes, click the **Save Changes** button.

### Delete a category
To delete a label you no longer need:
1. On the Manage Knowledge Base Categories page, find the category you want to delete.
2. Click on the **Delete icon** (usually the trash can icon) next to the category.
3. The system will ask you to confirm the deletion.
4. **Important note:** When you delete a category, the articles that were linked to it **will not be deleted**.Instead, its `kb_category_id` field will be set to `NULL` in the database.This means that these articles will become "Uncategorized" and you can later manually recategorize them into another category or create a new category for them.### Link articles to categories
After you set up your categories, you can easily link knowledge base articles to them when you create or edit articles:
1. When adding or modifying an article in the knowledge base (through the **Manage Knowledge Base** page in the admin control panel, or from the front end for authorized users).
2. You will find the **KB Category** option in the add/edit form.
3. Choose the appropriate category from the drop-down list.
4. Save the changes to the article.

### How categories appear to visitors
The knowledge base categories will be prominently displayed to visitors on the general knowledge base index page for each product.Visitors can use **Filter Bars** shaped like “pill-style links” buttons to select a specific category and view only articles related to it, providing them with an organized and efficient search experience.A colored **Category Badge** will also be displayed on each article card to indicate that the article belongs to a specific category.Articles are displayed in order based on the date they were last modified (`updated_at DESC`) to ensure that the most recent content is displayed first, with full pagination support of 15 articles per page.

With this powerful feature, you can turn your product knowledge base into an organized resource and easy-to-access content, strengthening your support for users and improving their experience on the MyAds platform.

---
*Original Knowledge Base Source: [دليل إدارة تصنيفات قاعدة المعرفة للمنتجات في MyAds](https://www.adstn.ovh/kb/myads:%D8%AF%D9%84%D9%8A%D9%84%20%D8%A5%D8%AF%D8%A7%D8%B1%D8%A9%20%D8%AA%D8%B5%D9%86%D9%8A%D9%81%D8%A7%D8%AA%20%D9%82%D8%A7%D8%B9%D8%AF%D8%A9%20%D8%A7%D9%84%D9%85%D8%B9%D8%B1%D9%81%D8%A9%20%D9%84%D9%84%D9%85%D9%86%D8%AA%D8%AC%D8%A7%D8%AA%20%D9%81%D9%8A%20MyAds)*
