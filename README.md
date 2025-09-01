# 🌐 AWS EC2 & S3 Complete Practice Guide

Welcome to the ultimate hands-on AWS practice guide! This guide will take you step-by-step through EC2, S3, and connecting them, with commands, best practices, tips, and interactive examples. Perfect for beginners or anyone wanting a cloud lab experience.

* * *

## 📖 Table of Contents

1.  [Introduction]()
    
2.  [Step 1: Launch an EC2 Instance]()
    
3.  [Step 2: Configure EC2 & Install Web Server]()
    
4.  [Step 3: Upload Files to S3]()
    
5.  [Step 4: Connect EC2 and S3]()
    
6.  [Step 5: Advanced Practice & Extras]()
    
7.  [Step 6: Security & Best Practices]()
    
8.  [Step 7: Cleaning Up Resources]()
    
9.  [Appendix: Commands & Tips]()
    

* * *

## 📝 Introduction

AWS provides flexible cloud resources for learning, hosting, and deploying web apps. Practicing EC2 (compute) and S3 (storage) helps you understand:

*   How to deploy virtual servers
    
*   How to host web pages and static content
    
*   How to manage cloud storage and permissions
    
*   How to integrate AWS services
    

* * *

## 🚀 Step 1: Launch an EC2 Instance

1.  Sign in to AWS Console  
    🔑 Navigate to [AWS Console](https://aws.amazon.com/console/?utm_source=chatgpt.com).
    
2.  Go to EC2  
    Services → Compute → EC2 → Launch Instance.
    
3.  Choose an Amazon Machine Image (AMI)
    
    *   Select Amazon Linux 2 (free tier eligible).
        
4.  Choose an Instance Type
    
    *   `t2.micro` is free-tier eligible (1 vCPU, 1GB RAM).
        
5.  Configure Instance Settings
    
    *   Network: default VPC
        
    *   Subnet: default (or select region)
        
    *   Leave defaults for practice
        
6.  Add Storage
    
    *   8GB default is enough for labs.
        
7.  Configure Security Group  
    Add inbound rules:
    
    *   SSH (22) → My IP
        
    *   HTTP (80) → Anywhere 🌍
        
    *   Optional: HTTPS (443) → Anywhere
        
8.  Launch Instance
    
    *   Select Create a new key pair → Download `.pem` file 🔐
        
9.  Connect via SSH
    
    ```bash
    
    `chmod 400 MyKey.pem ssh -i "MyKey.pem" ec2-user@<EC2-PUBLIC-IP>`
    ```

* * *

## 🌐 Step 2: Configure EC2 & Install Web Server

1.  Update OS Packages:
    

    ```bash
    `sudo yum update -y`
    ```
    
3.  Install Apache Web Server:
    
    ```bash
    `sudo yum install httpd -y`
    ```
    
4.  Start Apache and enable at boot:

    ```bash    
    `sudo systemctl start httpd sudo systemctl enable httpd sudo systemctl status httpd`
    ```
    
5.  Deploy Your First Web Page:
    
    ```bash
    `echo "<h1>Welcome to AWS EC2! 🌟</h1>" | sudo tee /var/www/html/index.html`
    ```
    
6.  Test Web Page  
    Open browser → `http://<EC2-PUBLIC-IP>`  
    ✅ You should see your web page.
    

* * *

## 🪣 Step 3: Upload Files to S3

1.  Create a Bucket
    
    *   AWS Console → S3 → Create bucket
        
    *   Name: `my-practice-bucket-123`
        
    *   Region: Same as EC2
        
2.  Upload Files
    
    *   HTML, CSS, images → Upload
        
3.  Set Public Access
    
    *   Permissions → Bucket Policy → Add:
        
      ```bash
        
        {   "Version":"2012-10-17",   "Statement":[     {       "Sid":"PublicReadGetObject",       "Effect":"Allow",       "Principal": "*",       "Action":["s3:GetObject"],       "Resource":["arn:aws:s3:::my-practice-bucket-123/*"]     }   ] }
      ```
        
4.  Enable Static Website Hosting
    
    *   Properties → Static website hosting → Enable
        
    *   Save the Endpoint URL
        

* * *

## 🔗 Step 4: Connect EC2 and S3

1.  Install AWS CLI:

    ```bash
    sudo yum install aws-cli -y aws --version
    ```
    
3.  Configure AWS CLI:
    ```bash
    aws configure
    
    Enter: Access Key, Secret Key, region, output format
    ```
    
4.  Download S3 Content to EC2:
    
      ```bash 
    aws s3 cp s3://my-practice-bucket-123/index.html /var/www/html/index.html
      ```
5.  Verify EC2 Web Page  
    Refresh browser → Page now loads from S3 content. 🎉
    

* * *

## ⚡ Step 5: Advanced Practice & Extras

*   Deploy multiple HTML pages and link them.
    
*   Host images and videos in S3 and serve via EC2.
    
*   Practice IAM roles for EC2 → S3 access without keys.
    
*   Experiment with CloudWatch monitoring for EC2.
    
*   Test HTTPS using Amazon Certificate Manager (ACM).
    

* * *

## 🔐 Step 6: Security & Best Practices

*   Keep `.pem` files safe; never share.
    
*   Use security groups wisely—only open necessary ports.
    
*   Use IAM roles instead of embedding AWS keys in EC2.
    
*   Delete unused resources to avoid charges.
    
*   Monitor usage with CloudWatch and billing dashboard.
    

* * *

## 🧹 Step 7: Cleaning Up Resources

To avoid unnecessary costs:

1.  Terminate EC2 Instance:
       ```bash
       EC2 → Instances → Select → Terminate
       ```
2.  Delete S3 Bucket:
       ```bash
       S3 → Bucket → Delete
       ```
        
3.  Remove IAM users or keys if created
    

* * *

## 📌 Appendix: Useful Commands & Tips

| Action | Command |
| --- | --- |
| Update EC2 | sudo yum update -y |
| Start Apache | sudo systemctl start httpd |
| Enable Apache at boot | sudo systemctl enable httpd |
| Install AWS CLI | sudo yum install aws-cli -y |
| Configure AWS CLI | aws configure |
| Copy from S3 | aws s3 cp s3://bucket-name/file /local/path |

* * *

## 🎉 Congratulations!

By completing this guide, you have:

*   Launched EC2 instances
    
*   Deployed web pages
    
*   Practiced S3 storage and static hosting
    
*   Linked EC2 and S3 for dynamic content
    
*   Learned basic AWS security and best practices
    

You are now ready to experiment with more AWS services like RDS, Lambda, and CloudFront! 🚀

    
*   Linked EC2 and S3 for dynamic content
    
*   Learned basic AWS security and best practices
    

You are now ready to experiment with more AWS services like RDS, Lambda, and CloudFront! 🚀
