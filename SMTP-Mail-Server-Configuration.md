# SMTP Mail Server Configuration

MyAds **v4.5.5** email settings are the cornerstone of ensuring effective and reliable communication with your community members and running your system smoothly.With proper mail configuration, you can send registration notifications, password reset requests, important system alerts, and necessary security notifications.MyAds Script features an advanced system that allows you to configure mail settings directly from the administrative control panel, supported by the unique component `MailConfigServiceProvider`.This technology ensures that settings are updated and applied dynamically instantly, without the need to modify any core system files, providing high flexibility and security and facilitating efficient platform management.

### 1. Access email settings

To access the MyAds email settings section, follow these steps:
1. Log in to your **Admin Panel**.
2. From the side menu, go to the **"Settings" section**.
3. Then choose **Mail Settings**.You can directly access this page via the path `/admin/settings/mail`.

On this page you will find all available options for configuring the Mail Driver and server connection details.

### 2. Mail Driver Options

MyAds offers several mail launcher options to meet different server needs and environments:

* **SMTP (strongly recommended for production):** The most popular and reliable option for sending email via a dedicated external mail server (such as Gmail, Outlook, or another SMTP provider).This option gives you complete control over the sending process, and dramatically boosts message delivery rates to inboxes, ensuring your important notifications get through.
* **Sendmail:** The `sendmail` program installed on the local server is used to send emails.This option is suitable for servers that have `sendmail` settings ready and configured, but may be less reliable than SMTP in some modern environments or when fine-grained monitoring of mail delivery is needed.
* **Log:** In this mode, no real emails will be sent.Instead, all details of emails (content, sender, recipient) will be written to a Laravel log file, which you will usually find at `storage/logs/laravel.log`.This option is ideal for development and testing purposes, as you can review the content of the mail without actually sending it.
* **Array:** No emails will be sent and will not be logged.Emails are completely ignored, which is useful in testing environments where you don't want to track or send any mail at all to avoid any inconvenience or log accumulation.

### 3. Configure the SMTP server (the most common and reliable option)

If you choose `SMTP` as your mail trigger, you will need to enter the following details exactly:

1. **SMTP Protocol (SMTP Host):**
* Your email provider's SMTP server address.
* **Examples:** `smtp.gmail.com` (for Gmail), `smtp.office365.com` (for Outlook/Microsoft 365), or `mail.yourdomain.com` (for shared hosting or VPS).

2. **SMTP Port:**
* The port number used by your SMTP server.
* **Port `587`:** is the most common and usually used with `TLS` encryption (recommended).
* **Port `465`:** is another option often used with `SSL` encryption.3. **Username:**
* The full email address you will use to authenticate and send messages (example: `<a href="/cdn-cgi/l/email-protection" class="__cf_email__"data-cfemail="6c1503191e4109010d05002c1503191e0803010d0502420f0301">[email protected]</a>`).

4. **Password:**
* Your email account password.
* **Very Important:** If you use a service like Gmail or Outlook and enable Two-Factor Authentication, you may need to create an **App-Specific Password** to use here instead of your main account password to ensure the service works properly and your account is secure.
* **Security Note:** This password is stored fully encrypted in the database (`mail_settings` in MyAds) to ensure the highest levels of security.

5. **Encryption:**
* Choose the appropriate encryption method supported by your mail server to improve security.
* **TLS (recommended):** A secure encryption typically used with port `587`, providing a high level of security.
* **SSL:** Another secure encryption often used with port `465`.
* **None:** Not at all recommended in production environments, as all email data is sent without any encryption, which exposes it to security risks and may affect delivery reliability.

6. **Sending address (From Address):**
* The email address that will appear as the sender for messages originating from your site (example: `<a href="/cdn-cgi/l/email-protection" class="__cf_email__" data-cfemail="325c5d4057425e4b724b5d4740565d5f535b5c1c515d5f">[email protected]</a>`).Preferably, it should be an address belonging to the same domain as your site to increase delivery reliability and avoid sending messages to spam.

7. **Sender’s Name (From Name):**
* The name that will appear as the sender of outgoing messages (example: `MyAds Support` or `ADStn Platform`).

After entering all the details, make sure to click on the **Save Settings button** to apply the changes.

### 4. Test mail settings

After saving the settings, it is necessary to test them immediately to make sure they are working properly.The administrative control panel provides a button to send **Send Test Email**.Use this button to send a message to an email address you're testing (such as your personal email or another work email), and make sure the message arrives in your inbox without any delays or issues.This will help you validate the configuration before relying on it to communicate with users.

### 5. Troubleshooting tips

If you have problems sending email after configuring, follow these steps:* **Check credentials carefully:** Make sure that all data (username, password, server address, and port) are completely correct and free of spelling errors.As mentioned, if you use Gmail or Outlook with two-factor authentication, **App-Specific Password** is often the solution and you should be sure to use it.
* **Firewall:** Make sure that your hosting server's firewall is not blocking outgoing connections on ports `587` or `465`.You may need to contact your hosting provider to open these ports or check the applicable rules.
* **Server Logs:** Check the `Laravel` error logs in the `storage/logs/laravel.log` folder of your MyAds installation, as well as the web server logs (such as Apache or Nginx) and mail server logs (if available), for any specific error messages related to the mail sending process.These logs will help you pinpoint the problem.
* **Mail provider limits:** Some email services (especially free ones) may have limits on the number of messages you can send per day or per hour.Make sure you don't exceed these limits, and consider using a professional mail service if you have large mailing requirements.

By following these steps and guidelines, you can successfully set up and configure your MyAds email server, ensuring a smooth and efficient communication experience for your community.

---
*Original Knowledge Base Source: [إعداد خادم البريد (SMTP) في MyAds: دليل المسؤول الشامل](https://www.adstn.ovh/kb/myads:%D8%A5%D8%B9%D8%AF%D8%A7%D8%AF%20%D8%AE%D8%A7%D8%AF%D9%85%20%D8%A7%D9%84%D8%A8%D8%B1%D9%8A%D8%AF%20%28SMTP%29%20%D9%81%D9%8A%20MyAds:%20%D8%AF%D9%84%D9%8A%D9%84%20%D8%A7%D9%84%D9%85%D8%B3%D8%A4%D9%88%D9%84%20%D8%A7%D9%84%D8%B4%D8%A7%D9%85%D9%84)*
