# Developer Platform, OAuth 2.1 & Ecosystem Guide (v4.6.4)

### Introduction

The **MYADS Developer Platform** (`/developer`) is an enterprise-grade integration ecosystem enabling external developers, partner platforms, and third-party applications to securely connect with user accounts, social interactions, community feeds, and advertising services.

In **MYADS v4.6.4**, the developer platform was completely modernized to adhere to modern internet standards: **OAuth 2.1 with Proof Key for Code Exchange (PKCE)**, RFC 7009 Token Revocation, Personal Access Tokens (PAT), an event-driven Webhooks Engine with cryptographic HMAC-SHA256 signatures, API Telemetry Analytics, an interactive in-browser API Playground, and machine-readable OpenAPI 3.1 specifications.

```mermaid
graph TD
    Dev([External Developer / Client]) --> DevPortal["Developer Portal (/developer)"]
    DevPortal --> AppReg["Application Registration (/developer/apps)"]
    DevPortal --> PAT["Personal Access Tokens (/developer/tokens)"]
    DevPortal --> Webhooks["Real-Time Webhooks (/developer/apps/{id}/webhooks)"]
    DevPortal --> Playground["API Playground (/developer/playground)"]
    DevPortal --> Analytics["API Telemetry & Logs (/developer/apps/{id}/analytics)"]
    
    AppReg --> OAuth["OAuth 2.1 Engine (PKCE S256 / RFC 7636)"]
    OAuth --> API["Developer REST API v1 (/api/developer/v1/*)"]
    PAT --> API
    
    API --> RateLimit["RFC Rate Limit Headers & Telemetry"]
    Webhooks --> HMAC["HMAC-SHA256 Dispatcher & Delivery Retries"]
```

---

## 🚀 Key Highlights in v4.6.4

* **OAuth 2.1 & PKCE Support (RFC 7636, RFC 6749):** Mandatory or optional Proof Key for Code Exchange supporting `S256` and `plain` code challenge methods across `/oauth/authorize` and `/oauth/token`.
* **Public Client Architecture (`app_type = 'public'`):** Single Page Applications (SPAs) and mobile apps can authenticate securely without exposing client secrets.
* **RFC 7009 Token Revocation (`POST /oauth/revoke`):** Standard endpoint for instant revocation of access tokens and refresh tokens.
* **Personal Access Tokens (PAT, `/developer/tokens`):** Generate scoped API tokens (`pat_...`) stored securely with SHA-256 hashing for direct script automation.
* **Real-Time Webhooks Engine & Dispatcher:** Event-driven architecture with cryptographic HMAC-SHA256 signatures (`X-MYADS-Signature-256`), delivery UUIDs (`X-MYADS-Delivery`), test pings, and delivery logs.
* **API Telemetry & Analytics Dashboard:** Standard rate limit headers (`X-RateLimit-*`), millisecond execution latency tracking, status code monitoring, and live request logs.
* **Interactive API Playground (`/developer/playground`):** Live in-browser testing console with auto-credential injection and formatted JSON responses.
* **OpenAPI 3.1.0 Specification (`GET /developer/openapi.json`):** Strictly-typed, machine-readable API contract.
* **Public App Directory (`/developer/directory`):** Discover verified community integrations categorized by use case.
* **Embed Widgets with Auto-Resizing:** Responsive HTML frame targets (`/embed/developer/{app}/*`) with zero-layout-shift `postMessage` protocol.

---

## 1. OAuth 2.1 & PKCE Authentication

MYADS implements modern OAuth 2.1 authorization flows to safeguard user credentials.

### 1.1 Client Types: Public vs. Confidential
* **Confidential Clients (`app_type = 'confidential'`):** Traditional server-side web applications capable of securely storing a `client_secret`.
* **Public Clients (`app_type = 'public'`):** Mobile applications (iOS, Android/Flutter) and Single Page Applications (Vue, React) that cannot keep secrets confidential. These clients use PKCE without client secrets.

### 1.2 The PKCE Authorization Flow (RFC 7636)

```mermaid
sequenceDiagram
    autonumber
    actor User as User
    participant App as Client Application (SPA / Mobile)
    participant Auth as MYADS OAuth (/oauth/authorize)
    participant Token as MYADS Token Endpoint (/oauth/token)

    App->>App: Generate code_verifier & calculate code_challenge (S256)
    App->>Auth: Redirect with client_id, redirect_uri, scope, code_challenge, code_challenge_method=S256
    Auth->>User: Prompts consent screen for requested scopes
    User->>Auth: Approves permissions
    Auth-->>App: Redirects with temporary authorization code
    App->>Token: POST /oauth/token with code, client_id, and original code_verifier
    Token->>Token: Verifies SHA256(code_verifier) == code_challenge
    Token-->>App: Returns access_token, expires_in, and refresh_token
```

#### Step 1: Redirect to Authorization Endpoint
```http
GET /oauth/authorize?
    client_id=9d8e7f6a...
    &redirect_uri=https%3A%2F%2Fmyapp.com%2Fcallback
    &response_type=code
    &scope=identity.read+content.read+content.write
    &state=xyz123
    &code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
    &code_challenge_method=S256
```

#### Step 2: Exchange Code for Access Token
```http
POST /oauth/token HTTP/1.1
Host: yourdomain.com
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&client_id=9d8e7f6a...
&client_secret=secret_if_confidential
&redirect_uri=https%3A%2F%2Fmyapp.com%2Fcallback
&code=AUTHORIZATION_CODE
&code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
```

**Token Response:**
```json
{
    "token_type": "Bearer",
    "expires_in": 3600,
    "access_token": "dev_acc_...",
    "refresh_token": "dev_ref_...",
    "scope": "identity.read content.read content.write"
}
```

---

## 2. RFC 7009 Token Revocation (`POST /oauth/revoke`)

Applications can programmatically revoke active access or refresh tokens when a user logs out:

```http
POST /oauth/revoke HTTP/1.1
Host: yourdomain.com
Content-Type: application/x-www-form-urlencoded

token=dev_acc_your_token_here
&token_type_hint=access_token
&client_id=9d8e7f6a...
&client_secret=your_secret_here
```

Returns HTTP `200 OK` on successful revocation.

---

## 3. Personal Access Tokens (PAT, `/developer/tokens`)

Developers and power users who wish to automate personal scripts, CLI tools, or Cron jobs can generate direct API tokens without creating an OAuth application or undergoing redirect flows:

1. Navigate to `/developer/tokens`.
2. Click **Generate New Token**.
3. Choose a token label, expiration duration (30 days, 90 days, 1 year, or Never), and assign granular scopes.
4. **Copy Plaintext Token:** The token (`pat_...`) is displayed **only once** upon generation and is hashed in the database with SHA-256 (`developer_personal_tokens`).
5. **Usage:** Pass the token in the standard HTTP header:
   ```http
   Authorization: Bearer pat_9f8e7d6c5b4a...
   ```

---

## 4. Real-Time Webhooks Engine & HMAC-SHA256 Signatures

The Webhooks Engine delivers asynchronous, event-driven HTTP push notifications to external endpoints when specific actions occur on MYADS.

### 4.1 Supported Lifecycle Events
* `user.created`: Fired when a new member registers and activates their account.
* `content.published`: Fired when a new status post, video reel, or article is published.
* `status.liked`: Fired when a member reacts to a post.
* `comment.created`: Fired when a new reply or comment is posted.
* `order.created`: Fired when a new freelance service tender is posted.
* `order.awarded`: Fired when a buyer awards a contract to a provider.
* `forum.topic_created`: Fired when a new discussion topic is initiated.
* `ping`: Test event dispatched when clicking **Ping Test Endpoint** in the developer console.

### 4.2 Webhook Request Headers
Every webhook dispatch includes cryptographic signature headers:
```http
POST /your-webhook-handler HTTP/1.1
Host: external-app.com
Content-Type: application/json
X-MYADS-Delivery: 8f6b47c2-9e12-4d2a-8742-fa32d6589e1a
X-MYADS-Event: content.published
X-MYADS-Timestamp: 1729998120
X-MYADS-Signature-256: sha256=4f2a7e9b8c1d3e5f...
```

### 4.3 Verifying Signatures in Your Application (PHP Example)
```php
$payload = file_get_contents('php://input');
$signatureHeader = $_SERVER['HTTP_X_MYADS_SIGNATURE_256'] ?? '';
$webhookSecret = 'whsec_your_configured_secret';

$expectedSignature = 'sha256=' . hash_hmac('sha256', $payload, $webhookSecret);

if (!hash_equals($expectedSignature, $signatureHeader)) {
    http_response_code(401);
    exit('Invalid signature.');
}

// Process valid webhook payload
$event = json_decode($payload, true);
```

---

## 5. API Telemetry, Rate Limits & Analytics Dashboard

All developer API requests are monitored and logged to provide full visibility into traffic and performance:

* **Standard RFC Rate Limit Headers:**
  * `X-RateLimit-Limit`: Maximum requests permitted per sliding window (default: 60/min).
  * `X-RateLimit-Remaining`: Remaining request quota.
  * `X-RateLimit-Reset`: Unix timestamp when the quota resets.
* **Live Analytics (`/developer/apps/{id}/analytics`):**
  * 4 KPI cards: Total Requests (30d), Average Latency (ms), Error Rate (%), Success Rate (%).
  * Interactive 7-day request volume breakdown chart.
* **Request Inspector (`/developer/apps/{id}/logs`):**
  * Real-time inspection log displaying HTTP method, endpoint path, status code, latency, client IP, and User-Agent.

---

## 6. Interactive API Playground & OpenAPI 3.1 Spec

* **In-Browser Playground (`/developer/playground`):** Test any Developer API endpoint directly from the browser. Supports automatic credential injection from your active apps or custom Personal Access Tokens, payload JSON editors, and syntax-highlighted JSON responses.
* **OpenAPI 3.1 Specification (`GET /developer/openapi.json`):** Fully typed, machine-readable specification compliant with Swagger, Postman, and automated SDK code generators.

---

## 7. Granular Permissions Catalog (27 Scopes)

Scopes are distributed across 7 logical categories:

| Category | Canonical Scope | Description |
|:---|:---|:---|
| **Identity & Profile** | `identity.read` | View basic profile, username, avatar, join date |
| | `identity.email` | Access verified email address |
| **Content & Timeline** | `content.read` | Read published feed updates, statuses, clips |
| | `content.write` | Publish new posts, videos, or forum topics on user's behalf |
| | `content.delete` | Delete posts published by this app |
| **Interactions** | `interactions.like` | Submit likes, hearts, and emoji reactions |
| | `interactions.comment`| Post comments and replies |
| **Messages & Alerts** | `messages.read` | View private chat conversations |
| | `messages.send` | Send direct messages |
| | `notifications.read` | Access unread notifications |
| **PTS Wallet** | `wallet.balance` | View PTS points balance and ledger |
| | `wallet.transfer` | Transfer points between members |
| **Store & Marketplace**| `store.read` | Access purchased downloads and licenses |
| | `orders.read` | View freelance tenders and proposals |
| | `orders.bid` | Submit proposals on active orders |
| **Advertising** | `ads.read` | View campaign statistics and impressions |
| | `ads.manage` | Create, pause, and edit banner/text ads |

---

## 8. Embed Widgets & Auto-Resizing Protocol

MYADS provides embeddable interactive HTML frames for third-party websites:
* **Follow Button:** `/embed/developer/{app}/follow`
* **Profile Card:** `/embed/developer/{app}/profile`
* **Content Card:** `/embed/developer/{app}/content`

These widgets automatically communicate their rendered height to the host page using `window.postMessage`, completely eliminating iframe scrollbars and layout shifts:
```javascript
window.addEventListener('message', function(event) {
    if (event.data && event.data.type === 'myads:widget:resize') {
        var frame = document.getElementById(event.data.widget);
        if (frame) {
            frame.style.height = event.data.height + 'px';
        }
    }
});
```
