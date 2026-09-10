# Admin Community Feed Guide

The **Community Feed** algorithm in **MyAds v4.5.5** script is the primary intelligent engine responsible for arranging the order in which content appears to users.These advanced settings aim to create an ideal balance between displaying the freshest content and the most interactive content (Popularity), ensuring a lively user experience, increasing the retention rate within the platform, and enhancing overall interaction.

**Path to admin panel:**
`Control Panel > Community > Feed Settings`

---

## 1. Scope of work of the algorithm
These settings exclusively control the **Global Feed** that appears in:
* The main interface of the community (`/portal`).
* “All” tab (`/portal?filter=all`).

> **Technical information:** These rules do not apply to “Personal Feed” (`filter=me`);It relies on the reverse chronological order (from newest to oldest) to ensure that the user follows up on his direct activities and the publications he follows without programming intervention by the algorithm.

---

## 2. Mechanism for calculating the publication’s merit score (Scoring Logic)
**MyAds** is based on an advanced “Dynamic Points System”.Posts are ranked based on a score that is automatically calculated across three main pillars that ensure the most relevant and attractive content is displayed:

1. **Recency factor:** This factor gives priority to new posts to ensure that the content displayed is constantly renewed.
2. **Interaction Strength:** A qualitative weight is calculated for each interaction that users make (such as liking, commenting, sharing, and reposting).
3. **Relevancy:** The ranking is customized based on the user’s relationship with the post author (such as following or previous interaction), making the feed more personal.

---

## 3. Explanation of Technical Parameters

### First: Aging settings (Freshness & Decay)
These values determine the "life" of a post and how it gradually declines in rankings over time:
* **Freshness Base Score:** The basic points that the system gives to any new post immediately after it is published.
* **Freshness Decay Exponent:** The decay factor that determines how quickly old publications lose their status.The higher this value, the more quickly old publications lose ground to new publications.
* **Start Suppressing Older Posts After:** The time period (in hours) after which the system starts automatically reducing the post’s score.
* **Older-post Suppression Multiplier:** Percentage discount applied to post points.For example, a value of 0.5 means that a post will lose half its score once it is deemed “old.”

### Second: Social Personalization
To make the news feed more relevant to the user's social circle and strengthen connections within the community:
* **Following Boost:** Bonus points awarded to a post if the user follows the publisher, ensuring posts from friends and followed accounts appear on top.
* **Author Affinity Boost:** An intelligent system that recognizes the accounts with which the user interacts frequently (likes, comments) and raises the ranking of their posts specifically for him.
* **Content-type Affinity Boost:** If a user prefers “videos,” for example, the algorithm will increase the weight of video posts in their feed to increase appeal.### Third: Momentum & Trends
These settings help you quickly discover trending content and push it to the top:
* **Rapid Momentum Window:** A time frame (in hours) for monitoring sudden jumps in engagement on a particular post.A post that gets quick interaction gets an exceptional boost in the rankings.
* **Trend Rescue:** A feature that allows old posts to return to the top spot in the event of intense and sudden renewed interaction, giving good content a second chance to spread.

---

## 4. Optimization Presets

You can adjust the values based on your site's orientation and target audience:

|Site Type |Primary goalSetup Tip |
|:--- |:--- |:--- |
|**News/Urgent** |Speed ​​and modernityRaising the `Freshness Decay Exponent` and `Start Suppressing Older Posts After` values ​​to ensure all-new content dominates.|
|**Social network** |Strengthening links and interactionIncreased `Following Boost` and `Author Affinity Boost` values ​​to bring friends' posts closer and enhance personal interaction.|
|**Entertainment (Viral)** |Highlighting popular and attractive contentActivate `Rapid Momentum Window` with high values ​​to filter rapidly trending content.|
|**Commercial / Advertising** |Maximum impression duration for posts |Reducing the `Suppression Multiplier` values ​​so that posts stay longer in the feed.|

---

## 5. Diversity Rules
To prevent the user from getting bored of repeating the same pattern and ensure a diverse browsing experience:
* **Repeat Author Penalty:** Reducing the possibility of multiple consecutive publications by the same author appearing (to prevent spamming and encourage diversity in sources).
* **Repeat Type Penalty:** Balances content types (text, image, video) to prevent browsing monotony and provide a rich experience.

---

## 6. Performance Optimization
These settings directly affect server response speed and user experience:

* **Candidate Pool Size:** It is recommended to set it between (100 - 200).This specifies the maximum number of posts that are sorted algorithmically in each feed upload request.Increasing it excessively may slow down the site's loading speed and increase the burden on the database.
* **Feed Cache TTL:** Time to cache the feed (in seconds).
* **For new / fast-reacting sites:** 30-60 seconds (to show real-time interaction and quick updates).
* **For large sites / with stable content:** 300 seconds or more to reduce pressure on the database and improve overall performance.

---
*This guide is intended for administrators of websites that use MyAds script.For more technical support or the latest updates, please visit our official repository at [GitHub: mrghozzi/myads](https://github.com/mrghozzi/myads).*

---
*Original Knowledge Base Source: [admin_community_feed_guide](https://www.adstn.ovh/kb/myads:admin_community_feed_guide)*
