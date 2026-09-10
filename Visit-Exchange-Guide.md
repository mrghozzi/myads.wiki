# Visit Exchange Guide

Welcome to the comprehensive guide to the Visit Exchange system on the ADStn platform, the powerful MyAds tool to increase your site visits and earn points (PTS) safely and reliably.With **current version v4.4.6**, this system has been enhanced with advanced security technologies and an enhanced user experience to ensure a fair and transparent environment for everyone.

The traffic exchange system enables website owners to exchange visits with other users on the ADStn platform.You can earn PTS points by browsing websites promoted by others, then use these points to create your own campaigns and bring visitors to your site effectively.

### 1. What is the Visit Exchange system?

MyAds' traffic exchange system is designed to be fair and efficient, with strong fraud protection.It aims to reward users who genuinely interact with other sites, and protect advertisers from invalid traffic.

**Main components of the system:**

* **Advertisers:** Website owners who add links to their sites, create traffic campaigns, and pay PTS points for each valid visit.
* **Publishers:** Users who browse advertisers' websites and earn PTS points as a reward, which they can later use to fund their own campaigns.
* **Token-Based Verification:** This advanced security mechanism ensures that points are awarded only after the user sends **a unique encrypted token (Token)** via a secure AJAX request to the verification endpoint (`POST /visits/verify`).The system verifies the authenticity of this code, the duration of the visit, and prevents its reuse, in addition to multiple security layers to ensure genuine and fraud-free visits.

### 2. For publishers: Earn PTS points safely by browsing websites

As a publisher, you can easily earn PTS points by viewing other websites, which are necessary to fund your advertising campaigns or use them for other features within MyAds.

**Steps for browsing websites and earning points:**

1. **Accessing Visit Exchange:** From your control panel, go to the “Visit Exchange” section.
2. **Choose a site to browse:** A list of sites available for browsing will appear.For each site, you'll find out how long you need to watch and how many PTS points you'll earn.
3. **Start browsing:** Click on the “Browse Now” button.The target site will open in a new window or tab.
4. **Stay on Page:** **You must remain on the active site page until the timer on your screen expires.** Do not close the window or move to another tab before the specified time has expired.
* **Progress Indicator:** You'll see a progress bar and a status indicator (from “Watching” to “Checking”) to help you track time.
* **Focus Detection:** The timer stops automatically if you leave the tab or browser window, preventing points from being earned illegally and ensuring focused visits.
5. **Token Verification:** After the timer expires, a unique encrypted token (Token) will be automatically sent from your browser via an AJAX request to the secure verification endpoint (`POST /visits/verify`).At this stage, the enhanced system checks several factors to ensure the authenticity of the visit.
6. **Receiving Points:** Once successfully verified, the accrued PTS Points will be added to your balance via `PointLedgerService::award()`, ensuring they are recorded in your Points Book.**Security and user experience improvements for publishers (7-layer fraud protection system):**

MyAds offers a multi-layered protection system (7 layers) in Visit Exchange, designed to prevent fraud and provide a fair and reliable experience for both publishers and advertisers:

1. **Maximum daily visits:** One user cannot make more than a maximum of 50 visits per day, which ensures a fair distribution of visits.
2. **Maximum frequency per site:** It is not possible to revisit the same site within one hour, to ensure the diversity of visitors on the announced sites.
3. **JavaScript Math Challenge:** The browser must solve a simple math challenge (example: `challenge * 7 + 3`), preventing headless automation and bots from gaming the system.
4. **Token Expiry:** Encrypted tokens expire after 300 seconds (5 minutes) to ensure the freshness of the visit and prevent tampering.
5. **Replay Prevention:** Each encrypted code can only be used once, which prevents completed visits from being tampered with.
6. **Verifying the advertiser’s balance:** It is ensured that the advertiser’s points balance is sufficient before deducting the points and awarding them to the publisher, to ensure the continuity of the campaigns.
7. **IP Consistency Monitoring:** The IP address is recorded when the code is generated and compared when verifying to ensure that there is no suspicious change in the user's identity during the visit.

In addition, the system supports:

* **Focus Detection:** The timer stops if the user leaves the tab or browsing window, preventing background earning of points and requiring actual focus.
* **Daily Limit Reached Page:** A clear, personalized page appears when the maximum daily visits are reached, with seamless user guidance.

**Important Notice:** Attempting to bypass the timer system, use automatic browsing programs, or manipulate in any way will result in verification failure, you will not obtain points, and may expose your account to permanent ban.MyAds aims to provide a fair and secure system for everyone.

### 3. For advertisers: Create a traffic exchange campaign for your site

If you want to increase your site traffic safely and reliably, you can create a traffic exchange campaign on MyAds using the PTS points you have collected or purchased.

**Steps to add a new website to the traffic exchange campaign:**

1. **Access the Advertisers Control Panel:** From the main control panel, choose the “Advertisers” section and then “Traffic Exchange”.
2. **Create a new campaign:** Click “Add new location” or “Create campaign”.
3. **Enter your location data:**
* **URL:** Enter the full link to your site (example: `https://www.example.com`).The link must start with `http://` or `https://`.
* **Campaign Title:** A descriptive name for the campaign that is visible to publishers.
* **Description:** A short and attractive description of your site.
4. **Specify campaign settings:**
* **Required visit duration:** Choose how long the visitor must spend on your site (in seconds).The longer the duration, the more points you'll pay per visit.
* **Daily/Total Budget:** Specify the maximum number of visits you would like to receive per day, or the total budget in points for the campaign.
* **Visit price (in points):** It will be automatically calculated based on the duration of the visit you have chosen.
5. **Activate the campaign:** Once you have completed the settings and allocated the budget, activate the campaign.Points will be deducted from your balance automatically with every valid, verified visit.**Note for Administrators:** General Traffic Exchange settings (e.g. maximum daily visits, point rewards) can be modified from the admin dashboard via the Ad Settings page (`/admin/ads/settings`).

**Tips for creating an effective campaign:**

* **Choose a reasonable duration:** Do not make the visit duration too long to avoid exhausting publishers, but enough to display your basic content.
* **Attractive title and description:** Attract publishers to visit your site with a clear and interesting description.
* **Monitor the performance of your campaigns:** Use the advertiser dashboard to monitor the number of visits and points spent to continually improve your campaigns.

### 4. Manage your traffic exchange campaigns

MyAds provides an easy-to-use dashboard to manage your traffic campaigns.

**From the Advertisers Control Panel, you can:**

* **Performance Monitoring:** View detailed statistics for all your campaigns, including the number of visits received, points consumed, and the current status of the campaign.
* **Pause/Restart Campaigns:** You can pause or restart any campaign at any time.
* **Modify Budget:** Increase the budget or modify campaign settings to suit your needs.
* **Delete Campaigns:** Remove campaigns that you no longer need.

### 5. Best practices to get the most out of it

To get the most out of the MyAds traffic exchange, follow these practices:

* **Maintain your points balance (PTS):** Whether you earn them by browsing or purchasing, always make sure you have enough balance to support your active campaigns.
* **Quality of content first:** To attract real and potential visitors to continue on your site after the end of their browsing time, make sure that your site offers valuable and attractive content.
* **Continuous Improvement:** Regularly monitor the performance of your campaigns and adjust duration and budget to achieve the best results and return on your investment in points.
* **Adhere to the rules:** Always adhere to the MyAds rules to ensure a positive and safe experience for you and all users.

MyAds Traffic Exchange is a powerful tool to increase awareness of your site and earn valuable points.With continuous security and functionality improvements in each release, the system in **v4.4.6** is more reliable than ever.With this guide, you can now start promoting your site and earning points safely and confidently.

---

---
*Original Knowledge Base Source: [دليل تبادل الزيارات (Visit Exchange) في MyAds: كيف تكسب النقاط وتروج لموقعك بأمان](https://www.adstn.ovh/kb/myads:%D8%AF%D9%84%D9%8A%D9%84%20%D8%AA%D8%A8%D8%A7%D8%AF%D9%84%20%D8%A7%D9%84%D8%B2%D9%8A%D8%A7%D8%B1%D8%A7%D8%AA%20%28Visit%20Exchange%29%20%D9%81%D9%8A%20MyAds:%20%D9%83%D9%8A%D9%81%20%D8%AA%D9%83%D8%B3%D8%A8%20%D8%A7%D9%84%D9%86%D9%82%D8%A7%D8%B7%20%D9%88%D8%AA%D8%B1%D9%88%D8%AC%20%D9%84%D9%85%D9%88%D9%82%D8%B9%D9%83%20%D8%A8%D8%A3%D9%85%D8%A7%D9%86)*
