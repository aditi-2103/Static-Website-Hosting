# Static-Website-Hosting
Static Website Hosting on AWS S3 with AWS CLI &amp; IAM

Project Overview:

This project demonstrates how to host a fully functional static website on Amazon S3, and configure secure access using IAM, Bucket Policies, and AWS CLI.


Features:

* Static website hosting using Amazon S3

* Secure and least-privilege access using IAM

* Public read access managed through Bucket Policy

* Website deployment via AWS CLI

* End-to-end hosting of HTML, CSS files

* Versioned & repeatable deployment workflow

* Global accessibility via S3 Website Endpoint.


AWS Services Used:

* Amazon S3

* IAM (User, Policy, Access Keys)

* AWS CLI

* CloudFront (optional enhancement)

* Route 53 (optional for custom domain).


Project Architecture:

Local System
     |
     |  (AWS CLI Upload)
     v
+-----------------------+
|        S3 Bucket      |
|  - HTML/CSS/JS files  |
|  - Bucket Policy      |
+-----------------------+
           |
           | (Public Website Endpoint)
           v
   Static Website Accessed Globally



🔧 Step-by-Step Implementation:

1️⃣ Create an S3 Bucket

Bucket name must be unique globally.

Example: aditi-static-website-bucket

Disable Block Public Access.

2️⃣ Enable Static Website Hosting

Inside Properties → Static Website Hosting

*Enable

*Set

 *Index document: index.html

 *Error document: error.html (optional)

 3️⃣ Upload Website Files

Upload:

index.html

error.html (optional)

or any other static assets.


4️⃣ Configure Bucket Policy for Public Access

A sample policy (replace with your bucket name):

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::aditi-static-website-bucket/*"
    }
  ]
}


5️⃣ Create IAM User for CLI Uploads

* Assign Programmatic Access

* Attach policy:

   *AmazonS3FullAccess (for project learning)

*  Save Access Key ID and Secret Key

6️⃣ Configure AWS CLI

aws configure

Enter:

*Access Key

*Secret Key

*Region

*Output format

7️⃣ Upload Files via AWS CLI

aws s3 cp ./website s3://aditi-static-website-bucket --recursive

8️⃣ Access Your Website

http://aditi-static-website-bucket.s3-website-<region>.amazonaws.com


📚 Learning Outcomes:

* Hosting static content using AWS S3

* Writing IAM policies & bucket policies

* Using AWS CLI for deployments

* Understanding website endpoints

* Implementing cloud security best practices.
