---
title: "Frontend Deployment (Amazon S3)"
date: 2026-07-28
weight: 3
chapter: false
pre: " <b> 5.3 </b> "
---

# Deploying the Web Interface to Amazon S3

In this hands-on section, we will push the entire static frontend source code (HTML, CSS, JS) of **HCMUT Cinema** to the cloud using **Amazon S3**.

Amazon S3 has a powerful feature called **Static Website Hosting**, which transforms a regular storage bucket into a static web server at an extremely low cost and with near-unlimited scalability — all without any server configuration required.

Below is the flow diagram for the static Frontend hosted on S3:

![S3 Frontend Diagram](diagram_s3.png)

---

### Step-by-Step Instructions

**Step 1:** Navigate to the Amazon S3 Console. On the main screen, click the **Create bucket** button.

![Step 1](5.3.1.png)

**Step 2:** Enter a name for your bucket. Note that the bucket name must be **globally unique** across all of AWS. You can choose any region, but in this case we use `us-east-1` for consistency.

![Step 2](5.3.2.jpg)

**Step 3:** Under **Block Public Access settings for this bucket**, **uncheck** the "Block all public access" option. This allows anyone on the Internet to access and view your website. Then check the "I acknowledge that the current settings might result in this bucket and the objects within becoming public." to confirm you understand the implication.

![Step 3](5.3.3.jpg)

**Step 4:** Scroll to the bottom of the page and click **Create bucket** to finalize the setup.

![Step 4](5.3.4.jpg)

**Step 5:** After the bucket is created, click on its name. Navigate to the **Properties** tab and scroll to the very bottom to find **Static website hosting**. Click **Edit**.

![Step 5](5.3.5.jpg)

![Step 5](5.3.6.jpg)

**Step 6:** Enable **Static website hosting**. In the **Index document** field, enter `index.html` (this is the default homepage that loads when users visit the website URL). Click Save changes.

![Step 6](5.3.7.jpg)

**Step 7:** Go to the **Permissions** tab. Scroll down to **Bucket policy** and click Edit. Paste the JSON policy granting `s3:GetObject` permission to everyone (`"Principal": "*"`). This makes your code files publicly readable as web pages. Then click Save change.
> **Note:** Replace `YOUR-BUCKET-NAME` with the actual name of your bucket.

-
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
        }
    ]
}
-

![Step 7](5.3.8.jpg)

**Step 8:** Finally, go back to the **Objects** tab, click **Upload**, and upload all frontend files (HTML, CSS, JS, Images) from the `s3_frontend` folder. Once uploaded, return to the Properties tab, copy the website endpoint URL from the Static website hosting section, and paste it into your browser to see the result!

![Step 8](5.3.9.jpg)

---
> **💡 Tip:** Whenever you update the source code (e.g., changing the API IP in `app.js`), simply upload the updated file to the S3 Bucket Objects tab and the website will be updated instantly!

# IAM Set up

In order for the backend application to interact with AWS services (such as uploading files to S3 or using other AWS resources), we need to create an IAM user and generate Access Keys.

**Step 9:** Navigate to the **IAM** Console → click **IAM Users** on the left panel → **Create user**.

![Step 9](5.3.10.jpg)

![Step 9](5.3.11.jpg)

**Step 10:** Enter a username (for example: `hcmut-cinema-backend`).  
Select **Provide user access to the AWS Management Console** if needed, but for programmatic access we mainly need Access Keys. Click **Next**.

![Step 10](5.3.12.jpg)

**Step 11:** In the **Set permissions** step, choose **Attach policies directly**.  
Search and select the policy **`AmazonS3FullAccess`** (or a more restricted custom policy if preferred). Click **Next** → **Create user**.

![Step 11](5.3.13.jpg)

![Step 11](5.3.14.jpg)

**Step 12:** After the user is created, click on the username to open it → go to the **Security credentials** tab → scroll down to the **Access keys** section → click **Create access key**.

- Choose **Application running on an AWS compute service**.
- Tick the confirmation.
- Click **Next**.
- (Optional) Add a description tag if needed.
- Click **Create access key**.

![Step 12](5.3.15.jpg)

**Step 13:** Copy the **Access Key ID** and **Secret Access Key**, or download the .csv file.
These value will become in handy later.

Important:
Save the Secret Access Key immediately. You will not be able to view it again.
Never commit the Access Key or Secret Key to GitHub.

![Step 13](5.3.16.jpg)
```
