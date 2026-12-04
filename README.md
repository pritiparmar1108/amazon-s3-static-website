# amazon-s3-static-website
Static website hosting using Amazon S3

# Static Website Hosting Using Amazon S3

## Project Overview
This project demonstrates how to host a static website using Amazon S3. The website is created using HTML and made accessible through an Amazon S3 website endpoint.

## Project Objectives
- Understand Amazon S3 bucket configuration.
- Learn static website hosting.
- Configure public access and bucket permissions.
- Upload and host an HTML webpage.

## AWS Services and Technologies
- Amazon S3
- AWS Management Console
- HTML
- S3 Bucket Policy (JSON)

## Implementation Steps
1. Created a separate S3 bucket for website hosting.
2. Enabled static website hosting.
3. Created an HTML webpage using `index.html`.
4. Uploaded the HTML file to the S3 bucket.
5. Configured Block Public Access settings for the website bucket.
6. Created a bucket policy with `s3:GetObject` permission.
7. Accessed the website through the S3 website endpoint.

## Troubleshooting
Encountered a 404 NoSuchKey error because the `index.html` file was missing from the bucket. Resolved the issue by uploading the missing HTML file and testing the endpoint again.

## Project Outcome
Successfully hosted and accessed a static website using Amazon S3.

## Skills Learned
- S3 bucket creation and configuration
- Static website hosting
- JSON bucket policies
- Public access management
- Basic AWS troubleshooting
## Project Screenshots

### 1. Static Website Hosting Enabled
![Static Website Hosting](01-static-website-hosting.png)

### 2. index.html Uploaded to S3
![index.html Uploaded](02-index-file-uploaded.png)

### 3. S3 Bucket Policy
![S3 Bucket Policy](03-bucket-policy.png)

### 4. Live Website
![Live Website](04-live-website.png)
