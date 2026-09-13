# Developer Platform OAuth 2.0

The MyAds developer platform offers extensive opportunities to build innovative apps and services that seamlessly integrate with user data and rich content on our platform.Using the leading security standard **OAuth 2.0**, this guide aims to walk you through the essential steps to build and manage your own applications and make the most of our ecosystem.

### 1. What is the MyAds developer platform?

The developer platform is an integrated environment specifically designed to empower external developers.The platform allows you to register your applications, obtain API Keys such as **Client ID** and **Client Secret**, and request specific permissions for secure and authorized access to user data.Whether you're planning to develop a mobile app, web plugin, or advanced analytics service, our developer platform provides you with the necessary tools to effectively integrate your services with MyAds and scale them within our ecosystem.

### 2. Access the developer platform and register a new application

To access the developer platform, you can visit the dedicated link on the MyAds website, which is usually `/developer`.To create a new application, you will need to provide the following information:

* **Application Name:** The name users will see when they grant permissions to your app.
* **Application Description:** A brief explanation of the function and purpose of your application.
* **Homepage URL:** The link to your app's website or information page.
* **Redirect URIs:** This field is one of the most important fields.These addresses should be the links that MyAds will take the user back to after granting permissions to your app.It must be completely accurate and match the links you use in the authentication process.You can add more than one link (such as `https://your-app.com/callback` or `http://localhost:3000/auth`), emphasizing the importance of using **HTTPS** in production environments to ensure security.

After you provide this information, your app will be created and may undergo a review process (Review Workflow) if necessary.After approval, you will get:

* **Client ID:** A unique public identifier for your application used to identify it in authentication requests.
* **Client Secret:** A secret key that must be kept completely secure and not shared publicly. It is used for authentication between your application server and the MyAds platform.Treat it as a very sensitive password.

### 3. Understanding OAuth 2.0 and permissions (Scopes)

MyAds relies on the world-leading **OAuth 2.0** protocol to provide secure and controlled access to user data.This protocol allows applications to act on behalf of the user after obtaining their explicit consent, rather than sharing their credentials directly, which greatly enhances security and privacy levels.**How the authentication flow works (**Authorization Code Grant**):**
1. Your app directs the user to the MyAds authentication page, along with their client ID (**Client ID**), redirect URIs (**Redirect URI**), and required permissions (**Scopes**).
2. MyAds shows the user a list of permissions requested by your app, and asks them to agree.
3. If the user agrees, MyAds redirects the user to the **Redirect URI** of your app, attaching a temporary “Authorization Code**.”
4. Your application (server-side **Backend**) uses this token and the Client Secret** to request an Access Token from MyAds.
5. This access token is what your app uses to make requests to the **Developer API** on behalf of the user, has a limited validity (usually 1 hour) and can be refreshed using a Refresh Token if allowed within permissions.

**Permissions (Scopes):**
**Scopes** define the type of data or actions your application can access or perform.MyAds offers an extensive catalog of **27 scopes** distributed across **7 main categories**, giving you fine-grained permission control:

* **Identity & Profile:** To access the user's basic profile information.
* **Content & Interactions:** To manage posts, comments, and interactions.
* **Messages & Notifications:** To access private messages and notifications.
* **Wallet & Rewards:** To access **PTS** points and user balance.
* **Community & Media:** To manage social and multimedia links.
* **Store & Advertising:** To access store data and advertisements.
* **App Owner Integrations:** Special permissions for deeper operations that require broad permissions.

You should always request only the minimum permissions (**Scopes**) that your app needs to ensure your users' privacy and security, and avoid requesting unnecessary permissions.

### 4. Manage your applications

With the MyAds developer dashboard (available from `/developer/apps`), you can effectively manage your apps:

* **View Apps:** View a list of all your registered apps and their status (draft, active, rejected).
* **Edit details:** Update app name, description, **URLs**, or add/delete **Redirect URIs**.
* **Delete apps:** If you no longer need an app (whether it's draft, active, or rejected), you can delete it.When an application is deleted, all user permissions, access tokens and update tokens associated with it are automatically and securely revoked from the database, ensuring complete security and data privacy.

### 5. Use Developer API v1

Once you have successfully obtained the **Access Token**, you can start using the **Developer API v1** (available via `/api/developer/v1/*`) to programmatically interact with the MyAds platform.The resources and actions your app can access or perform depend entirely on the permissions (**Scopes**) the user has agreed to.For comprehensive details on all available endpoints and usage methods, please review the detailed **API** documentation available in the Developer section.**Important tips for developers:**
* **Client Secret Protection:** Do not include the client secret in your application's frontend code or share it publicly.Only use it in your backend server (**Backend**) or secure environments.
* **Verifying Redirect URIs:** Always ensure that your application's **Redirect URIs** are accurate and up-to-date to avoid potential security issues such as **Open Redirect** attacks.
* **Request only necessary permissions:** To maintain users' trust and reduce security risks, only request the permissions your app needs to perform its core function.
* **Error Handling:** Implement robust error handling mechanisms in your application, especially those related to authentication and **API requests**.
* **Monitoring system logs:** Monitor the system logs of your application to identify any security issues or integration errors.

### 6. Universal Bearer Authorization & Server Compatibility (v4.5.6)

In **MyAds v4.5.6**, the Developer Platform API was substantially hardened to guarantee seamless authorization across diverse web servers, reverse proxies, and FastCGI environments:

* **Multi-Tier Token Extraction (Eliminating 401 Errors):**
  Certain hosting environments (such as Apache with FastCGI or NGINX reverse proxies) strip or rename the standard HTTP `Authorization` header. `DeveloperApiController::validateToken()` now resolves tokens across multiple fallbacks:
  1. Standard `Authorization: Bearer <token>` header.
  2. `HTTP_AUTHORIZATION` server superglobal.
  3. `REDIRECT_HTTP_AUTHORIZATION` (rewritten by Apache `mod_rewrite`).
  4. `REDIRECT_REDIRECT_HTTP_AUTHORIZATION` (nested rewrites).
  5. Native `apache_request_headers()` resolution.
  6. Query parameter fallback: `?access_token=<token>` (GET requests).
  7. Form payload fallback: `access_token` (POST/PUT requests).

* **Case-Insensitive & Whitespace-Resilient Matching:**
  The token scheme matching uses regex `^Bearer\s+(\S+)$/i`, gracefully handling mixed casing (`bearer`, `Bearer`) or multiple spaces.

* **Dynamic Scope Auto-Granting & Alias Normalization:**
  Developers can use industry-standard scope aliases seamlessly. Aliases such as `content.write`, `posts.write`, `publish_posts`, `posts.create`, and `content.create` are transparently normalized to the canonical scope required by endpoints.

* **Forum-Topic-First Status Creation (`/api/developer/v1/me/content`):**
  When external apps publish content to the community feed via the API, the system automatically creates an underlying `ForumTopic` record before creating the `Status` record. This guarantees database relational consistency and prevents orphaned feed items.

The MyAds developer platform is designed to enable you to innovate and deliver unique, integrated experiences for our users. We invite you to start exploring its limitless possibilities today and contribute to enriching our growing ecosystem!

---
*Original Knowledge Base Source: [دليل منصة المطورين ونظام OAuth 2.0 في MyAds: بناء تطبيقاتك الخاصة](https://www.adstn.ovh/kb/myads:%D8%AF%D9%84%D9%8A%D9%84%20%D9%85%D9%86%D8%B5%D8%A9%20%D8%A7%D9%84%D9%85%D8%B7%D9%88%D8%B1%D9%8A%D9%86%20%D9%88%D9%86%D8%B8%D8%A7%D9%85%20OAuth%202.0%20%D9%81%D9%8A%20MyAds:%20%D8%A8%D9%86%D8%A7%D8%A1%20%D8%AA%D8%B7%D8%A8%D9%8A%D9%82%D8%A7%D8%AA%D9%83%20%D8%A7%D9%84%D8%AE%D8%A7%D8%B5%D8%A9)*
