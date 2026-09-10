# Smart Ads Setup and Optimization

Welcome to MyAds, the integrated platform to enhance the effectiveness of your ads and improve the experience of your site visitors!We are pleased to provide you with this comprehensive guide to **Smart Ads**, and how to use it to make the most of your advertising space and increase your PTS earnings.

---

### 1. What are Smart Ads?

MyAds Smart Ads are advanced ads designed to integrate seamlessly with your site's content, making them appear as a natural part of the page rather than a traditional ad.This type of advertising relies on intelligent analysis of the content of the page on which it is displayed, thanks to the advanced `SmartAdAnalyzer' service, to deliver ads that are closely related to the visitor's interests and the context of the content.This integration enhances the user experience and increases the likelihood of interaction with the ad, thus improving the click-through rate (CTR - Click-Through Rate).

**Why choose Smart Ads?**

* **Natural Integration**: Ads appear as a native part of your site's content, reducing intrusiveness and improving the overall user experience.
* **Intelligent Contextual Targeting**: The context of the page is analyzed to display ads that are most relevant to your audience, increasing their effectiveness and the efficiency of your advertising campaigns.
* **Increasing profits and effectiveness**: Higher CTR rates mean more clicks, and therefore greater PTS earnings for site owners and publishers, and better results for advertisers in reaching their target audience.
* **Enhanced user experience**: It reduces visitors’ inconvenience and increases their satisfaction with the displayed advertising content, which reflects positively on your site’s reputation.

---

### 2. How to create a smart advertising campaign

To create a new Smart Ads campaign, follow these steps in your MyAds account dashboard:

1. **Access to the Smart Ads section**:
* Log in to your MyAds account.
* From the main menu, go to **Advertiser Dashboard**.
* Choose **Smart Ads** from the side menu.

2. **Create a new Smart Ad**:
* Click on the **"Add New Smart Ad" button** (Add New Smart Ad).
* **Ad Title**: Enter an attractive and concise title that reflects the content of your ad.
* **Ad Description**: Provide a brief and clear description of the product or service you are promoting.
* **Target URL**: Enter the link to the page visitors will go to when they click on your ad.Make sure it's a valid link (must start with `http://` or `https://`).
* **Image**: You can upload a thumbnail to increase the attractiveness of your ad (optional).
* **Determine the budget and bid**:
* **Daily Budget**: Specify the maximum number of points (PTS) you would like to spend daily on this ad.
* **Cost Per Click (CPC)**: Determine the number of points (PTS) you want to pay for each click on your ad.
* **Targeting - Optional**:
* **Country**: You can target specific countries, ensuring that your ad reaches your geographic target audience effectively, with the support of the advanced `SmartAdGeoResolver` service.
* **Category**: If you have specific categories for your site, you can link your ad to specific categories to increase content relevance.3. **Save and activate the ad**:
* After filling in all the details, click on **"Save Ad"** (Save Ad).
* Ad creation is handled by `SmartAdsController`.After saving, your ad will be in the “Pending Review” state until it is approved by the administration, after which it will turn into “Live” and begin displaying on sites.

---

### 3. Integrate smart ads into your site

Once your Smart Ad is approved, you'll need to add its code to your site to display.Ad serving is done on the front end via `AdsServingController`.

1. **Get the Embed Code**:
* From the **Smart Ads** page in your advertiser dashboard, you will find a list of your ads.
* Next to the ad you want to include, click the **"Get Code"** button.
* The JavaScript code will appear.Copy this entire code.

2. **Add the code to your site**:
* Paste the JavaScript code where you want Smart Ads to appear on your site.
* It is preferable to place the code within the `` tag of your website pages.You can place it in the main content area or in the sidebar to ensure the best integration.
* For example, you can add the code inside a custom `<div>`, inside which the ad will load:```html
        <div id="myads-smart-ad-container">
            <!-- سيتم تحميل الإعلان الذكي هنا بواسطة JavaScript -->
        </div>
        <script async src="https://yourdomain.com/embed/smart.js?id=YOUR_AD_ID"></script>
        ```(Replace `https://yourdomain.com` with your MyAds site domain, and `YOUR_AD_ID` with your unique Smart Ad ID that appears in your code.)
* **Developer tip**: The `SmartAdAnalyzer` system analyzes the page to ensure that the most contextually relevant ads are displayed, which automatically improves the quality of targeting without your manual intervention.

3. **Customize the appearance (optional)**:
* If you are a web developer and have knowledge of CSS, you can customize the appearance of the Smart Ad to perfectly match your site's design.
* Smart Ads come with a default design that blends in well, but you can modify it by selecting the container `div` and applying CSS styles to it to achieve maximum visual compatibility with your visual identity.

---

### 4. Improve the performance of your smart ads

To maximize your return on your investment in smart ads, follow these pro tips:

* **Monitor performance regularly**:
* Regularly review performance reports for your Smart Ads in your advertiser dashboard.
* Pay particular attention to metrics such as impressions, clicks, and click-through rate (CTR) to evaluate the effectiveness of your ad and identify areas for improvement.
* **A/B testing of advertising content**:
* Create multiple versions of your smart ad with simple changes to the title, description, or image.
* Test which version performs best (higher CTR) and leverage it to improve the overall results of your campaign.
* **Adjust budget and cost per click (CPC)**:
* If the ad is performing well and meeting your goals, consider increasing your daily budget or cost per click to get more impressions and clicks.
* If performance is poor, you may need to review ad settings or reduce costs to maintain budget and reduce waste.
* **Landing Page Optimization**:
* Make sure that the destination page (Target URL) of your ad is of high quality and provides an excellent user experience.
* The content on the landing page must be fully consistent with what the ad promises to attract visitors and maintain their interest, thus successfully converting them.
* **Improving targeting**:
* Take advantage of the Geo-targeting or Category targeting options supported by `SmartAdGeoResolver` to deliver your ad to the audience most interested and relevant to your content, increasing the effectiveness of your campaign.

---

### 5. Solve common problems

* **Ad not showing**:
* **Check the embed code**: Make sure you copied and pasted it correctly in the right place on your site, and that the `YOUR_AD_ID` in the code is correct.
* **Ad Status**: Make sure that your ad status is “Live” and not “Pending Review” or “Paused”.
* **Budget**: Make sure that you have a sufficient balance of points (PTS) in your account and that the daily budget allocated for advertising has not yet been exhausted.
* **Ad Blockers**: Some visitors may use Ad Blockers that may prevent an ad from appearing.* **Ad performance is low**:
* **Advertising Content**: Are the title and description attractive?Is the image clear and relevant to the targeted content?Try different formats in your ads.
* **Relevance to content**: Does the Smart ad appear on pages that are relevant to its content?Visitors may not be interested if the context is inappropriate or irrelevant.
* **Competition**: Competition can be high in this field.Try to differentiate your ad by offering a unique offer or added value to attract attention and increase its competitiveness.

---

We wish you a successful and profitable experience with Smart Ads on MyAds!If you have any questions or need additional assistance, feel free to contact our support team.

</div>
<div id="reportkbcurrent1858" class="store-inline-report"></div>
<script type="module" src="https://static.cloudflareinsights.com/beacon.min.js/v31edd6df95cf4e85bb4c19e7a9bdbcba1788362987495"integrity="sha512-iIg7k2xntmwu6/uSb5tpc/hySgZc4eoL31yB29W6tJFo2akwjPWcEqnCEdJvGexCL0KEQwVYv5BlowfhVz26hg=="data-cf-beacon='{"version":"2024.11.0","token":"a0e6298d1c5945118a07ddcedbf9b073","r":1,"spa":2}' crossorigin="anonymous"></script>

---
*Original Knowledge Base Source: [دليل إعداد وتحسين الإعلانات الذكية (Smart Ads) في MyAds](https://www.adstn.ovh/kb/myads:%D8%AF%D9%84%D9%8A%D9%84%20%D8%A5%D8%B9%D8%AF%D8%A7%D8%AF%20%D9%88%D8%AA%D8%AD%D8%B3%D9%8A%D9%86%20%D8%A7%D9%84%D8%A5%D8%B9%D9%84%D8%A7%D9%86%D8%A7%D8%AA%20%D8%A7%D9%84%D8%B0%D9%83%D9%8A%D8%A9%20%28Smart%20Ads%29%20%D9%81%D9%8A%20MyAds)*
