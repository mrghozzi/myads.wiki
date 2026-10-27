# Cloud Storage Integration Guide (v4.6.4)

### Introduction

**MYADS v4.6.4** provides an enterprise cloud storage layer built on **Laravel 12**'s file system abstraction (`Flysystem`). It allows platform administrators to offload user uploads, rich media, video reels, avatars, and digital store deliverables to high-durability, cost-effective object storage providers.

Whether your deployment serves thousands of daily banner impressions or hosts gigabytes of 9:16 short video clips, configuring external cloud storage prevents local disk bloat, accelerates global delivery via CDNs, and simplifies server backups.

```mermaid
graph LR
    Client([User / Browser]) --> WebApp[MYADS Web Application]
    WebApp -->|File Upload| StorageEngine[Filesystem Abstraction Engine]
    
    StorageEngine -->|FILESYSTEM_DISK=local| LocalDisk[Local Storage /upload & /storage]
    StorageEngine -->|FILESYSTEM_DISK=s3| CloudBucket[(S3-Compatible Object Storage)]
    
    CloudBucket --> CloudflareR2[Cloudflare R2]
    CloudBucket --> AmazonS3[Amazon S3]
    CloudBucket --> Wasabi[Wasabi Hot Storage]
    CloudBucket --> DOSpaces[DigitalOcean Spaces]
    CloudBucket --> MinIO[Self-Hosted MinIO]
    
    CloudBucket --> CDN[Global CDN / Custom Domain]
    CDN --> Client
```

---

## 🚀 Key Highlights & Supported Providers

* **Standard S3-Compatible Driver:** Out-of-the-box support for any object storage offering an S3-compliant REST API.
* **Supported Cloud Storage Providers:**
  * **Amazon Web Services (AWS S3):** Industry benchmark for high durability and granular IAM access policies.
  * **Cloudflare R2:** Zero-egress fee object storage with native integration into Cloudflare CDN edge caching.
  * **Wasabi Hot Cloud Storage:** High-performance storage with predictable pricing and no API request fees.
  * **DigitalOcean Spaces:** Simple, predictable pricing with built-in CDN edge acceleration.
  * **Backblaze B2:** Highly cost-effective cold and hot archival storage.
  * **MinIO:** Self-hosted, high-performance object storage for on-premise or private cloud architectures.
* **Storage Symlink Setup:** Native `php artisan storage:link` mapping for seamless local-to-public visibility.
* **Protected Deliverables vs. Public Media:** Distinguishes between public media (avatars, banners, clips) and private assets (support ticket attachments, paid store source code).

---

## 1. Storage Architecture in `config/filesystems.php`

MYADS defines storage disks in `config/filesystems.php`. The primary cloud disk configuration is `s3`:

```php
'disks' => [
    'local' => [
        'driver' => 'local',
        'root' => storage_path('app/private'),
        'serve' => true,
        'throw' => false,
    ],

    'public' => [
        'driver' => 'local',
        'root' => storage_path('app/public'),
        'url' => rtrim(env('APP_URL', 'http://localhost'), '/').'/storage',
        'visibility' => 'public',
        'throw' => false,
    ],

    's3' => [
        'driver' => 's3',
        'key' => env('AWS_ACCESS_KEY_ID'),
        'secret' => env('AWS_SECRET_ACCESS_KEY'),
        'region' => env('AWS_DEFAULT_REGION'),
        'bucket' => env('AWS_BUCKET'),
        'url' => env('AWS_URL'),
        'endpoint' => env('AWS_ENDPOINT'),
        'use_path_style_endpoint' => env('AWS_USE_PATH_STYLE_ENDPOINT', false),
        'throw' => false,
    ],
],
```

---

## 2. Environment Variables Configuration (`.env`)

To switch the primary storage disk from local to cloud, update your platform `.env` file:

```env
# Change default filesystem disk
FILESYSTEM_DISK=s3

# S3-Compatible Credentials
AWS_ACCESS_KEY_ID=your_access_key_here
AWS_SECRET_ACCESS_KEY=your_secret_key_here
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=myads-media-bucket
AWS_URL=https://cdn.yourdomain.com
AWS_ENDPOINT=
AWS_USE_PATH_STYLE_ENDPOINT=false
```

---

## 3. Provider Configuration Examples

### A. Cloudflare R2 (Recommended for Zero Egress Fees)
Cloudflare R2 provides S3 API compatibility with zero bandwidth egress charges:
```env
FILESYSTEM_DISK=s3
AWS_ACCESS_KEY_ID=r2_token_access_key_id
AWS_SECRET_ACCESS_KEY=r2_token_secret_access_key
AWS_DEFAULT_REGION=auto
AWS_BUCKET=myads-media
AWS_ENDPOINT=https://<account_id>.r2.cloudflarestorage.com
AWS_URL=https://media.yourdomain.com
AWS_USE_PATH_STYLE_ENDPOINT=false
```

### B. Amazon Web Services (AWS S3)
```env
FILESYSTEM_DISK=s3
AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE
AWS_SECRET_ACCESS_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
AWS_DEFAULT_REGION=eu-central-1
AWS_BUCKET=myads-production-bucket
AWS_URL=https://myads-production-bucket.s3.eu-central-1.amazonaws.com
AWS_ENDPOINT=
AWS_USE_PATH_STYLE_ENDPOINT=false
```

### C. Wasabi Hot Cloud Storage
```env
FILESYSTEM_DISK=s3
AWS_ACCESS_KEY_ID=wasabi_access_key
AWS_SECRET_ACCESS_KEY=wasabi_secret_key
AWS_DEFAULT_REGION=eu-central-1
AWS_BUCKET=myads-wasabi-bucket
AWS_ENDPOINT=https://s3.eu-central-1.wasabisys.com
AWS_URL=https://s3.eu-central-1.wasabisys.com/myads-wasabi-bucket
AWS_USE_PATH_STYLE_ENDPOINT=true
```

### D. DigitalOcean Spaces
```env
FILESYSTEM_DISK=s3
AWS_ACCESS_KEY_ID=spaces_key
AWS_SECRET_ACCESS_KEY=spaces_secret
AWS_DEFAULT_REGION=ams3
AWS_BUCKET=myads-spaces
AWS_ENDPOINT=https://ams3.digitaloceanspaces.com
AWS_URL=https://myads-spaces.ams3.cdn.digitaloceanspaces.com
AWS_USE_PATH_STYLE_ENDPOINT=false
```

### E. Self-Hosted MinIO
```env
FILESYSTEM_DISK=s3
AWS_ACCESS_KEY_ID=minioadmin
AWS_SECRET_ACCESS_KEY=minioadminpassword
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=myads
AWS_ENDPOINT=http://minio.internal:9000
AWS_URL=http://minio.internal:9000/myads
AWS_USE_PATH_STYLE_ENDPOINT=true
```

---

## 4. Symbolic Storage Links Setup

When running in hybrid mode or utilizing local fallback storage, always verify that public symbolic links are established:

```bash
php artisan storage:link
```

This creates standard filesystem links:
- `public/storage` &rarr; `storage/app/public`
- `public/upload` &rarr; `upload/`

On shared hosting environments where symlink creation is restricted via CLI, MYADS includes auto-setup logic in the front controller (`index.php`) and preflight diagnostics (`php artisan myads:update:preflight`) to maintain accessibility.

---

## 5. Media Upload Workflows & Directories

MYADS organizes uploaded files systematically:

| Directory | Content Type | Visibility | Optimization |
|:---|:---|:---:|:---|
| `upload/avatars/` | User Profile Avatars | Public | Cropped & WebP converted |
| `upload/covers/` | Profile & Group Banners | Public | Scaled (1920px max) |
| `upload/status/` | Timeline & Forum Images | Public | WebP compression |
| `upload/clips/` | Short Vertical Video Reels (9:16) | Public | MP4 H.264 / WebM |
| `upload/banners/` | Commercial Ad Banners | Public | Direct serve |
| `storage/app/public/support_attachments/` | Support Tickets Attachments | Authenticated | Scanned for safe MIME |
| `storage/app/private/store_products/` | Paid Store Source Code & Zip Archives | Protected | Pre-signed download tokens |

---

## 6. Bucket Permissions, CORS & Security

To ensure smooth direct browser uploads and cross-origin video playback, apply standard CORS rules to your storage bucket:

```json
[
    {
        "AllowedHeaders": ["*"],
        "AllowedMethods": ["GET", "HEAD"],
        "AllowedOrigins": ["https://yourdomain.com", "https://*.yourdomain.com"],
        "ExposeHeaders": ["ETag", "Content-Length", "Content-Type"],
        "MaxAgeSeconds": 3600
    }
]
```

---

## 7. Migrating Existing Media to Cloud Storage

If upgrading an existing deployment from local disk to S3, you can migrate legacy assets using the AWS CLI or `rclone`:

```bash
# Using AWS CLI to sync upload folder to S3 bucket:
aws s3 sync ./upload/ s3://myads-media-bucket/upload/ --acl public-read

# Verify file counts:
aws s3 ls s3://myads-media-bucket/upload/ --recursive --summarize
```

Once synchronization is complete and `.env` has been updated with `FILESYSTEM_DISK=s3`, clear cached configuration:

```bash
php artisan config:clear
php artisan cache:clear
```
