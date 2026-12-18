# Secure Static Website Hosting Using Amazon S3 and CloudFront with Origin Access Control (OAC)

## Project Overview

This project demonstrates how to host a static website securely using Amazon S3 and Amazon CloudFront.

The S3 bucket is configured as private, and CloudFront uses Origin Access Control (OAC) to securely access website files. Visitors access the website through CloudFront over HTTPS without requiring public access to the S3 bucket.

## Architecture

Visitor → Amazon CloudFront → Origin Access Control (OAC) → Private Amazon S3 Bucket

## AWS Services Used

- Amazon S3
- Amazon CloudFront
- Origin Access Control (OAC)
- AWS IAM bucket policy
- HTTPS

## Project Files

- `index.html` – Website structure and content
- `style.css` – Website styling
- `script.js` – JavaScript functionality
- `docs/screenshots/` – Project screenshots

## Implementation Steps

1. Created a static website using HTML, CSS, and JavaScript.
2. Created an Amazon S3 bucket in the US East (N. Virginia) region.
3. Enabled Block Public Access to keep the bucket private.
4. Enabled bucket versioning and server-side encryption.
5. Uploaded the website files to the S3 bucket.
6. Created an Amazon CloudFront distribution.
7. Configured Origin Access Control (OAC) for secure access to the S3 origin.
8. Updated the S3 bucket policy to allow access only through the designated CloudFront distribution.
9. Configured CloudFront to redirect HTTP requests to HTTPS.
10. Set `index.html` as the default root object.
11. Tested the website using the CloudFront distribution domain name.

## Security Features

- S3 bucket remains private.
- Block Public Access is enabled.
- CloudFront uses Origin Access Control.
- Bucket policy restricts object access to the designated CloudFront distribution.
- HTTPS is enforced through CloudFront.

## Key Learnings

- Static website hosting with Amazon S3.
- Content delivery using Amazon CloudFront.
- Securing S3 origins with Origin Access Control.
- Configuring IAM-based bucket policies.
- Understanding HTTPS and secure content delivery.

## Cleanup

To avoid ongoing AWS charges after completing the project, disable and delete the CloudFront distribution, then empty and delete the S3 bucket when it is no longer needed.

## Author

AWS Cloud Engineer Portfolio Project