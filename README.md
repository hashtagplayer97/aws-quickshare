# Quick-Share | Modern Link Generator

Quick-Share is a serverless, client-side web application that allows users to securely upload files directly to Amazon S3 and automatically generates a shortened, shareable TinyURL link.

## Features
- **Direct-to-S3 Upload**: Securely upload files from the browser directly to AWS S3 without needing a backend server.
- **Serverless Architecture**: Uses Amazon Cognito Identity Pools for temporary, limited-privilege credentials.
- **Automatic Link Shortening**: Integrates with the TinyURL API to provide a short, shareable link.
- **Modern UI**: Drag-and-drop interface with a responsive, modern design.

## AWS Setup Instructions

To make this application operational, you need to configure specific AWS resources.

### 1. Create an S3 Bucket
1. Open the [Amazon S3 Console](https://s3.console.aws.amazon.com/s3/).
2. Click **Create bucket**.
3. Provide a globally unique **Bucket name** and select your preferred **AWS Region**.
4. In the **Object Ownership** section, select **ACLs enabled** (or configure a bucket policy for public access).
5. In **Block Public Access settings**, uncheck **Block all public access** (acknowledge the warning).
6. Click **Create bucket**.

### 2. Configure S3 CORS (Cross-Origin Resource Sharing)
To allow your browser to upload files directly to S3:
1. Go to your newly created S3 bucket and click the **Permissions** tab.
2. Scroll down to **Cross-origin resource sharing (CORS)** and click **Edit**.
3. Paste the following JSON configuration and save:
```json
[
    {
        "AllowedHeaders": [
            "*"
        ],
        "AllowedMethods": [
            "PUT",
            "POST",
            "GET"
        ],
        "AllowedOrigins": [
            "*"
        ],
        "ExposeHeaders": []
    }
]
```
*(Note: For production, replace `"*"` in `AllowedOrigins` with your actual domain name).*

### 3. Create a Cognito Identity Pool
1. Open the [Amazon Cognito Console](https://console.aws.amazon.com/cognito/).
2. Click **Manage Identity Pools** and then **Create new identity pool**.
3. Provide an **Identity pool name**.
4. Check the box for **Enable access to unauthenticated identities**.
5. Click **Create Pool**.
6. You will be prompted to create new IAM roles. Click **Allow** to create default authenticated and unauthenticated roles.
7. Note down your **Identity pool ID** (e.g., `us-east-1:xxxx-xxxx-xxxx`).

### 4. Configure IAM Role Permissions
You need to grant the unauthenticated role permission to upload to your S3 bucket.
1. Open the [IAM Console](https://console.aws.amazon.com/iam/).
2. Click **Roles** and find the unauthenticated role created by Cognito (it usually ends with `Unauth_Role`).
3. Click the role, then click **Add permissions** -> **Create inline policy**.
4. Select the **JSON** tab and paste the following policy (replace `YOUR_BUCKET_NAME` with your actual bucket name):
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:PutObject"
            ],
            "Resource": [
                "arn:aws:s3:::YOUR_BUCKET_NAME/*"
            ]
        }
    ]
}
```
5. Give the policy a name and click **Create policy**.

## HTML File Configuration

Open the `AWS.html` file and update the following variables (around line 245) with your AWS details:

```javascript
// ==========================================
// --- UPDATE THESE THREE VARIABLES AGAIN ---
// ==========================================
const BUCKET_NAME = 'your-bucket-name';
const BUCKET_REGION = 'your-region'; // e.g., 'us-east-1'
const IDENTITY_POOL_ID = 'your-region:xxxx-xxxx-xxxx-xxxx'; 
// ==========================================
```

## Running the Application
Simply open `AWS.html` in your web browser. No local server is required for development, but for production, you can host it on GitHub Pages, Vercel, Netlify, or AWS S3 Static Website Hosting.

## License
MIT License. See `LICENSE` for details.
