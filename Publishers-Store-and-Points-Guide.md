# Publishers Store and Points Guide

Welcome to the MyAds Store, your open portal to share your software creations and make profits!As a publisher, you can offer and sell scripts, plugins, and templates to the wide MyAds community, turning your skills into valuable PTS that can be used within the platform or withdrawn according to available policies.

This guide will guide you through the process of successfully managing your products in-store.

---

### 1. Understanding the MyAds store for publishers

MyAds Store is a digital marketplace that allows you, as a publisher, to sell your digital products (such as scripts, plugins, and templates) to users of the platform.Products are priced and sold using our Points System (PTS), providing an integrated economic system for earning and spending within our community.

**Key advantages for publishers:**
* **Wide Reach:** Showcase your products to the active MyAds community of website owners and developers.
* **Flexible earning system:** Earn PTS points on every sale, which can be used to upgrade your ads, purchase other services, or withdraw them to your bank account or e-wallet (according to available withdrawal policies).
* **Intelligent Licensing System:** Protect your products with an advanced licensing system (based on the `ProductLicense` model) that ensures legitimate and safe use.
* **Ease of management:** Simple tools to add, update and track the performance of your products, with support for managing multiple product files and versions (via the `ProductFile` form).

---

### 2. Add a new product to the store

To add your first product, follow these steps (you may need publisher or store manager privileges):

1. **Access the control panel:**
* Log in to your MyAds account.
* Go to the “Store Management” section in your publisher or manager dashboard.

2. **Create a new product:**
* Click on the “Add New Product” button.
* The page for entering product details will appear.

3. **Fill in the product details:**
* **Product Name:** Choose a clear and attractive name for your product that reflects its function.
* **Description:** Provide a detailed description of your product's features and benefits.You can use Markdown format to improve formatting. This description should preferably include information about how the product works, its technical requirements, and what distinguishes it from others in the market.
* **Category:** Choose the most appropriate category for your product from the available list (such as “Scripts”, “Laravel Add-ons”, “Bootstrap Templates”).
* **Price:** Set the price of your product in PTS points.Ensure that the price reflects the value and quality of the product competitively.
* **Product Image:** Upload an attractive, high-quality image that represents your product.This image will appear as a preview of the product in the store.
* **Product Files:** Upload your product files (such as a ZIP or RAR file for your script or plugin).The system uses the `ProductFile` model to manage these files, allowing you to easily add multiple versions of the product and provide future updates.

4. **Save and publish:**
* After reviewing all the details, click “Save” or “Publish” to make your product available to buyers in the store.

---

### 3. Product pricing and earning points (PTS)* **Points Pricing (PTS):** All products in the MyAds store are priced and sold using PTS points.For each successful sale, the corresponding points are added to your points balance.
* **Using Points:** You can use the PTS points you earn to:
* Promote your ads within the platform's ad exchange system.
* Promote your social posts or videos to increase their reach.
* Purchase other products or services from the store.
* Withdraw it to your bank account or electronic wallet (according to the withdrawal policies available on the platform).
* **Offers and Discounts:** To boost your sales, you can use the `StoreSale` form to create temporary offers on your products, or the `StoreDiscountCode` form to create special discount coupons to attract more buyers.

---

### 4. Smart licensing and updates system

MyAds uses a sophisticated licensing system (based on the `ProductLicense` model) to protect your products and ensure buyers receive legitimate, supported copies.

* **Licenses:** When you purchase a product, a unique license is created for the buyer, ensuring that they own a licensed copy of your product and are entitled to support and updates.
* **Updates:** Through the `ProductFile` form, you can easily upload new versions of your products, specifying the version number and new changes.Buyers will be able to download updates directly from their account.
* **Importance of Updates:** Providing updates regularly keeps your product secure, compatible with the latest versions of Laravel or other technologies, and adds new features, which enhances customer satisfaction and increases your future sales.
* The platform can also use `MarketplaceExtensionFeedController` to detect automated updates to plugins, making it easier for users to stay up to date with the latest releases.

---

### 5. Improve the visibility and promotion of your products

To increase sales of your products, it is important to improve their visibility and promote them effectively:

* **Comprehensive Product Description and Knowledge Base:** Use the `Knowledgebase` template to create detailed support articles and user guides for each product.These articles increase buyer confidence and provide valuable information before and after purchase.
* **Keywords:** Use relevant and descriptive keywords in the product name and description to help buyers find it through the in-store search function.
* **Promote via Social Posts:** You can create engaging posts in your social feed (using the `Status` template with post type set to `s_type=7867` for Products) to promote your new products or special offers.
* **Promotions:** Use the `StoreSale` and `StoreDiscountCode` features to offer attractive discounts during specific periods or to distinguished customers.
* **Interact with the community:** Be active in forums and groups to answer user questions about your products and build trust and credibility.

---

### 6. Best practices and tips for publishers* **Quality First:** Make sure your products are of high quality, stable, and working perfectly before publishing them.
* **Customer Support:** Provide prompt and helpful support to buyers to answer their inquiries and resolve any issues they may have.
* **Continuous Update:** Update your products regularly to add new features, fix bugs, and ensure compatibility with the latest platform versions.
* **Fair Pricing:** Set a price that reflects the value of your product taking into account market prices and features offered.
* **Transparency:** Be transparent about the product's features, limitations, and any special requirements to avoid misunderstandings.

We wish you all the best in your journey as a MyAds store publisher!

---
*Original Knowledge Base Source: [دليل الناشرين: إدارة منتجاتك وربح النقاط في متجر MyAds](https://www.adstn.ovh/kb/myads:%D8%AF%D9%84%D9%8A%D9%84%20%D8%A7%D9%84%D9%86%D8%A7%D8%B4%D8%B1%D9%8A%D9%86:%20%D8%A5%D8%AF%D8%A7%D8%B1%D8%A9%20%D9%85%D9%86%D8%AA%D8%AC%D8%A7%D8%AA%D9%83%20%D9%88%D8%B1%D8%A8%D8%AD%20%D8%A7%D9%84%D9%86%D9%82%D8%A7%D8%B7%20%D9%81%D9%8A%20%D9%85%D8%AA%D8%AC%D8%B1%20MyAds)*
