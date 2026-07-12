# AWS S3 Static Website Hosting

Deploying a global website does not require complex server configuration or high infrastructure fees. This guide provides a clear walkthrough to host your website using Amazon S3, providing robust durability and zero server maintenance.

## Architecture Overview
 <img width="1536" height="1024" alt="ChatGPT Image Jul 6, 2026, 09_19_51 AM" src="https://github.com/user-attachments/assets/b9e6e608-255b-47b3-a63c-d589638cbde6" />

Instead of running a traditional server that demands ongoing security patches and operating system updates, this setup uses cloud object storage.

* **No Server Maintenance**: Removes operating system management completely.
* **High Durability**: Files replicate automatically across multiple data centers within the region.
* **Cost Efficiency**: Ideal for simple websites running on a minimal budget.

---

## Repository Structure

Before uploading your files, arrange your local directory to match this layout:

```text
├── Jsfiles/          # Script files
├── assets/           # Images, icons, and media files
├── cssfile/          # Stylesheets
├── pages/            # Subpages
├── index.html        # Main entry page (Required)
└── 404.html          # Custom error page (Required)

```

---

## Deployment Playbook

### Step 1: Create the S3 Bucket

1. Open the **AWS Management Console** and head to the **S3** dashboard.
2. Click **Create bucket**.
3. Enter a **Bucket name**.

> Note: S3 bucket names must be globally unique across all AWS accounts.

4. Select the AWS Region closest to your primary audience.

### Step 2: Configure Public Access

Your website needs to be visible to internet visitors, so you must adjust the default security settings:

1. Open your bucket and select the **Permissions** tab.
2. Find the **Block public access (bucket settings)** section and click **Edit**.
3. **Uncheck** "Block *all* public access" and click **Save changes** (type `confirm` to verify).

### Step 3: Add a Bucket Policy

Allowing public access gives you the ability to share files, but you still need a explicit policy to let visitors read them.

1. Scroll down to the **Bucket policy** section and click **Edit**.
2. Paste this JSON policy into the editor, replacing `your-unique-bucket-name` with your actual bucket name:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::your-unique-bucket-name/*"
        }
    ]
}

```

3. Click **Save changes**.

### Step 4: Enable Static Website Hosting

1. Click the **Properties** tab at the top of your bucket.
2. Scroll to the bottom, locate **Static website hosting**, and click **Edit**.
3. Choose **Enable**.
4. Set the hosting type to **Host a static website**.
5. Configure your site entry points:
* **Index document**: `index.html`
* **Error document**: `404.html`


6. Click **Save changes**.

### Step 5: Upload Your Files

1. Navigate back to the **Objects** tab of your bucket.
2. Click **Upload**.
3. Drag and drop your files and folders directly into the upload screen.

> Important: Do not upload the main project folder itself. Upload the contents inside it so that `index.html` sits directly at the root level of your bucket.

4. Click **Upload** at the bottom of the page.

---

## Verification

1. Go to the **Properties** tab.
2. Scroll down to the **Static website hosting** section.
3. Click the **Bucket website endpoint** link. Your website should load immediately.
