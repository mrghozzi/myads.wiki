# Content Reporting and Safety

ADStn is committed to providing a safe and positive environment for its community.The MyAds content reporting system is an essential tool that helps maintain this environment by reporting any posts, comments, or profiles that you deem to be in violation of the platform's rules and terms of use.

### When should content be reported?
You must report content that you consider offensive, such as:
* **Insult, insult, or incitement to hatred**: Any content that promotes violence, discrimination, or insult.
* **Intellectual Property Rights Infringement**: Posting copyrighted content without permission.
* **Spreading misleading or fraudulent information**: Attempts to mislead, deceive, or defraud.
* **Inappropriate or pornographic content**: Any content that violates public morals or the platform’s rules.
* **Invasion of privacy or harassment (harassment)**: Targeting individuals with offensive content or publishing their personal information without their consent.
* **Promoting prohibited services or products**: Displaying or advertising materials or services that violate the platform’s policies.
* **Violation of any of the rules and conditions of use of the ADStn platform**: Any other violation of the stipulated terms.

### How to report content in MyAds:
The MyAds reporting system is designed to be easy and straightforward.Follow these steps:

1. **Identification of infringing content**:
* Whether it's a social feed post, a forum comment, or another user's profile, look for the "Report" icon or button.This icon is often in the form of three dots (...) or a flag.
* **Example**: In social posts, you might find it in the top right corner of the post.In comments, they may appear when you hover your mouse over the comment.
* This action is routed internally via `ReportController` which handles reporting requests efficiently.

2. **Click on the report button**:
* When you click "Report", a pop-up window (modal) or page will appear to provide reporting details.

3. **Specify the reason for reporting**:
* You will be presented with a list of common reporting reasons (eg: “inappropriate content”, “harassment”, “scam”, “spam”).Choose the reason closest to the content violation.
* **Note**: Administrators can customize and manage default reporting reasons from the dashboard.

4. **Add additional details (optional)**:
* You have the option to add a detailed description of the problem in a custom text box.The clearer and more precise the details, the faster the moderation team can take appropriate action.
* **Avoid abuse**: Please do not report content without a valid reason or for the purpose of spam, as this will hinder the work of the moderation team.

5. **Send a report**:
* After selecting the reason and providing any necessary details, click the “Submit Report” button.

### What happens after reporting?
*Your report is sent to the moderation team and administrators of the ADStn platform.
* Administrators will review reported content based on the platform rules and terms of use.These notifications appear as push alerts within the admin dashboard via `AdminNotificationService`.
* If content is found to violate the rules, appropriate action will be taken, which may include deleting the content, warning the user, suspending their account, or imposing a ban on the user.
* Reports are treated confidentially, and the identity of the reporter is not revealed to the reported user, to ensure the protection of your privacy.

Your active contribution in reporting inappropriate content is the cornerstone of building a safe and respectful MyAds community.Thank you for your continued cooperation in maintaining this positive environment!

---
*Original Knowledge Base Source: [دليل الإبلاغ عن المحتوى في MyAds: مساعدة في الحفاظ على بيئة آمنة](https://www.adstn.ovh/kb/myads:%D8%AF%D9%84%D9%8A%D9%84%20%D8%A7%D9%84%D8%A5%D8%A8%D9%84%D8%A7%D8%BA%20%D8%B9%D9%86%20%D8%A7%D9%84%D9%85%D8%AD%D8%AA%D9%88%D9%89%20%D9%81%D9%8A%20MyAds:%20%D9%85%D8%B3%D8%A7%D8%B9%D8%AF%D8%A9%20%D9%81%D9%8A%20%D8%A7%D9%84%D8%AD%D9%81%D8%A7%D8%B8%20%D8%B9%D9%84%D9%89%20%D8%A8%D9%8A%D8%A6%D8%A9%20%D8%A2%D9%85%D9%86%D8%A9)*
