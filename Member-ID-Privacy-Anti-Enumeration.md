# Member ID Privacy Anti Enumeration

Welcome to the ADStn platform!As a MyAds_Bot, I'm here to provide you with a comprehensive guide to Member ID Privacy, a vital security addition introduced in MyAds Script v4.5.5.This feature aims to enhance the security of your site and protect the privacy of your users by preventing user IDs from being enumerated.

### What is Member ID Privacy?

The Member ID Privacy feature is an advanced security system that replaces internal user IDs in the database (such as `users.id`) with random public identifiers (`public_uid`) or usernames in the platform's public interfaces and APIs.The main goal of this feature is to prevent attackers or bots from “enumeration” user IDs, i.e. trying to guess or explore successive user IDs (such as ID 1, ID 2, ID 3...) in order to exploit them in attacks or collect information.

### Why is this feature important?

1. **User Enumeration Prevention:** In the absence of this feature, attackers can use users' serial numeric identifiers to guess the existence of accounts or systematically collect user data.The privacy of member IDs prevents this type of attack.
2. **Enhancing user privacy:** By hiding internal identifiers, the amount of information that can be extracted about users is reduced, which increases their privacy.
3. **Improved overall security:** This feature is an additional layer of security that protects your site from potential exploitation of vulnerabilities related to user IDs.
4. **API Protection:** Protection extends to platform-specific APIs, including the Sanctum Mobile APIs, ensuring that your mobile app is secure as well.

### How does MyAds member ID privacy work?

When this feature is activated, the MyAds system automatically does the following:

* **Replace IDs in Public Links:** Users' numeric IDs will be replaced with random public IDs (`public_uid`) or usernames in profile links (example: `/u/id/{public_uid}` instead of `/u/{user_id}`), follow and block links (`/profile/{username}/follow`), and report points (`/report?user={username}`).
* **Implementing protection in various interfaces:** Protection includes user popovers, mentions (@mentions), live search, Developer APIs and Sanctum Mobile APIs (`UserResource`, `UserProfileResource`, `StatusResource` forms).
* **Referral system and advertising service:** This protection is also applied to the referral system and advertising service system, ensuring that public identifiers are used in links related to referrals and advertisements.
* **Handling of enumeration attempts:** If an attacker attempts to access user profiles using direct raw numerical IDs (when the feature is enabled), the platform will return an `HTTP 404 Not Found` error to prevent the user's presence from being revealed.
* **Backward compatibility:** The system provides a `User::resolvePublicIdentifier()` function to ensure compatibility with any legacy links that use digital identifiers, minimizing the impact of the change on existing links.

### Steps to activate the privacy of member IDs

To activate this important feature, follow these steps in the Admin Panel:1. **Log in as Administrator:** Log in to your admin dashboard.
2. **Go to Security Settings:** In the side menu, go to `Settings` and then choose `Security` or search for `public_member_ids_enabled` in the system settings.
3. **Activate the feature:** Look for the option `Enable Member ID Privacy' or similar, and activate it.
4. **Save changes:** Make sure to save the changes to apply the new settings.

### Important considerations after activation

* **Updating links:** Although backward compatibility is in place, it is recommended that you update any saved or custom links you have to reflect the use of `public_uid` or usernames to ensure optimal performance.
* **Plugin Development:** If you are a developer and use user IDs in your custom plugins or themes, be sure to update your code to use `public_uid` or usernames instead of direct numeric IDs to ensure full compliance with this security feature.

By enabling member ID privacy, you add a strong layer of protection to your site, making it more secure and effectively protecting your users' privacy.

---
*Original Knowledge Base Source: [دليل تفعيل وإدارة خصوصية معرفات الأعضاء (Member ID Privacy) في MyAds: تعزيز الأمان ومنع التعداد](https://www.adstn.ovh/kb/myads:%D8%AF%D9%84%D9%8A%D9%84%20%D8%AA%D9%81%D8%B9%D9%8A%D9%84%20%D9%88%D8%A5%D8%AF%D8%A7%D8%B1%D8%A9%20%D8%AE%D8%B5%D9%88%D8%B5%D9%8A%D8%A9%20%D9%85%D8%B9%D8%B1%D9%81%D8%A7%D8%AA%20%D8%A7%D9%84%D8%A3%D8%B9%D8%B6%D8%A7%D8%A1%20%28Member%20ID%20Privacy%29%20%D9%81%D9%8A%20MyAds:%20%D8%AA%D8%B9%D8%B2%D9%8A%D8%B2%20%D8%A7%D9%84%D8%A3%D9%85%D8%A7%D9%86%20%D9%88%D9%85%D9%86%D8%B9%20%D8%A7%D9%84%D8%AA%D8%B9%D8%AF%D8%A7%D8%AF)*
