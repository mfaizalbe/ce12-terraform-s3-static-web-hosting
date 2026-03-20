# Terraform AWS S3 Static Website

This repository hosts a **static website on AWS S3** using **Terraform**, with a **Route 53 DNS record** pointing to the site.

**Resources provisioned:**
- S3 bucket for website hosting  
- Public access settings & bucket policy  
- Static website configuration (`index.html`)  
- Route 53 A record for the bucket

**Sample Website:** The website content was taken from [CloudAcademy Static Website Example](https://github.com/cloudacademy/static-website-example).

**Purpose:** Learn and demonstrate **Terraform IaC** for hosting small static websites on AWS.  

**Usage:** Run `terraform init` and `terraform apply` with AWS credentials to deploy.
