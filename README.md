# aws-s3-static-website
## Overview
This is a static website hosted on AWS S3.

## S3 Bucket Details
- **Bucket Name:** sushma-static-website-2025
- **Region:** <your-region>
- **Static Website Hosting:** Enabled
  - Index document: `index.html`
  - Error document: `error.html`

## Bucket Policy
Allows public read access to all objects in the bucket:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::sushma-static-website-2025/*"
    }
  ]
}

