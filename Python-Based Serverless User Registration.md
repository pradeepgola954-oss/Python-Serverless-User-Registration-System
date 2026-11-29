## 12. Amazon SNS Topic and Email Subscription Configuration

<img width="1917" height="908" alt="40 SNS" src="https://github.com/user-attachments/assets/a7fb966d-0158-4511-bf73-150e4e144c99" />

<img width="1917" height="907" alt="41 SNS" src="https://github.com/user-attachments/assets/5fe370ae-d41f-4027-9cf9-b798ad5f8aae" />

<img width="1917" height="692" alt="42 SNS Email" src="https://github.com/user-attachments/assets/c82c7091-4c5a-4ea6-adc1-50e366e4b7ec" />

<img width="1917" height="916" alt="43 SNS" src="https://github.com/user-attachments/assets/3f62805d-e110-4c5e-930b-e7e2fb56710e" />

- Created a Standard SNS topic named ProjectX-Registration-Notifications with display name UserRegistration-Alert and 256 KiB max message size in Mumbai (ap-south-1).
- Created an Email subscription for pradeepgola954@gmail.com under topic ARN arn:aws:sns:ap-south-1:368810794813:ProjectX-Registration-Notifications.
- Received the AWS subscription confirmation email in Gmail and clicked Confirm subscription.
- Verified the subscription status as Confirmed in the Amazon SNS console.

## 13. AWS Lambda Function Configuration

<img width="1917" height="910" alt="44 AWS Lambda" src="https://github.com/user-attachments/assets/eac8791d-b00c-4a18-b4e7-9fe4251db75a" />

<img width="1917" height="920" alt="45 Lambda to VPC  Connect" src="https://github.com/user-attachments/assets/6c9a1b67-0683-4255-aec8-fdba8552f2b2" />

<img width="1911" height="911" alt="46 Lambda" src="https://github.com/user-attachments/assets/78b0f51b-6d68-4bc7-955c-7bc6d5fe5ba6" />

<img width="1917" height="906" alt="49 Lambda Test" src="https://github.com/user-attachments/assets/69179009-6be1-4658-96b4-b47476c11831" />

- Created an AWS Lambda function named Project4-AWS-Lambda using the Python 3.15 runtime in the Mumbai (ap-south-1) region.
- Configured VPC connectivity by connecting the Lambda function to a custom VPC (192.168.0.0/24).
- Selected two private subnets across Availability Zones (ap-south-1a and ap-south-1b) for secure network connectivity.
- Attached the Lambda Security Group to manage network traffic and enable secure communication with AWS resources.
- Added Python code using PyMySQL, Base64, UUID, and OS libraries and configured Amazon S3 bucket and Amazon SNS Topic ARN for user registration, image uploads, database connectivity, and email notifications.

## 14. AWS Secrets Manager

<img width="1917" height="906" alt="47 Secrets Manager" src="https://github.com/user-attachments/assets/7fc1e01f-5e48-4182-979f-075fea16c109" />

<img width="1917" height="907" alt="48 Secrets-Manager" src="https://github.com/user-attachments/assets/31b56e4e-5dd1-4159-b9a9-709e8153d7fe" />

- Selected Credentials for Amazon RDS database in AWS Secrets Manager in the Mumbai (ap-south-1) region and entered the MySQL database credentials (admin username and password).
- Configured encryption using the default AWS KMS key (aws/secretsmanager) for securing the stored credentials.
- Created the secret named AWS-Secrets-Manager with the description Project4 RDS MySQL Database Credentials.
- Verified the created secret details and ARN (arn:aws:secretsmanager:ap-south-1:368810794813:secret:AWS-Secrets-Manager-x52ZC4) in the Secrets Manager console.

## 15. Amazon API Gateway Configuration

<img width="1917" height="912" alt="50 APIs" src="https://github.com/user-attachments/assets/45a71809-9665-4de8-96ee-e29de1ac9cb5" />

<img width="1917" height="911" alt="51 APIs" src="https://github.com/user-attachments/assets/55f0d1ec-4a9e-4ddc-882a-8611e0d934bc" />

<img width="1917" height="915" alt="52 API" src="https://github.com/user-attachments/assets/43e7cdfe-79a5-4ab3-85e8-318bac6afef4" />

- Create REST API: Created a Regional REST API named Project4-Registration-API (ID: uni5ede66l) in the Mumbai (ap-south-1) region for the serverless user registration system.
- Create Resource Path: Added the /register resource path (Resource ID: ix70b4) under the API root (/).
- Configure HTTP Methods: Set up POST with Lambda integration and OPTIONS with Mock integration (with authorization set to None and API key not required) to support registration requests and CORS preflight calls.
- Verify Method Execution & ARN: Checked the /register POST method execution flow and confirmed the execution ARN the API Gateway console

## 16. Amazon S3 Frontend Hosting & Bucket Policy

<img width="1917" height="913" alt="53 S3 Static Website Hosting" src="https://github.com/user-attachments/assets/9d425af2-a323-48f3-a732-b51b1bdb81b8" />

<img width="1917" height="915" alt="54 S3 Static Website Hosting" src="https://github.com/user-attachments/assets/6ea6552a-0b59-4c7f-88bc-09130df41b1e" />

<img width="1917" height="913" alt="55 S3 bucket policy" src="https://github.com/user-attachments/assets/010f8604-30c3-437c-8194-35d3691deabe" />

- Select Destination Bucket: Opened the upload wizard for the S3 bucket cloudapp-project4-website-files-2026 in the Mumbai (ap-south-1) region.
- Upload Frontend Files: Uploaded 3 frontend files (index.html, script.js, and style.css, totaling 18.4 KB) under the Project -4-Frontend/ folder and verified that all uploads succeeded.
- Configure Public Read Policy: Added a JSON bucket policy (PublicReadForWebsite) allowing s3:GetObject access ("Principal": "*") on the bucket objects to serve the hosted website files publicly.

## 17. Final Application Testing & Verification

<img width="1920" height="1080" alt="56 Final-Test" src="https://github.com/user-attachments/assets/c29b42c5-8b28-4279-b00c-ad833e9b66ad" />

<img width="1913" height="960" alt="57 Final-Test" src="https://github.com/user-attachments/assets/8f313023-fa34-4da9-b43a-48d8b9e51378" />

<img width="1917" height="958" alt="58 Final-Test" src="https://github.com/user-attachments/assets/faa62ffe-d1eb-47cd-8643-445ce8ddb14e" />

- **Access Hosted Frontend:** Opened the **Project4 — Python-Based Serverless Registration System** web interface hosted on Amazon S3 (`ap-south-1`).
- **Fill Registration Form & Upload Image:** Entered test user details (`Prince Kumar` and `pradeep.test2026@gmail.com`), selected a profile picture (`photo.jpeg`), checked the confirmation box,   and clicked **Create Account**.
- **Verify End-to-End Submission:** Confirmed successful registration (**Registration Successful! User ID: 5**) and form reset, validating the full workflow across **API Gateway, Lambda, S3, RDS    MySQL, and SNS**.

# 18. Result
## Amazon SNS Email Notification Verification

<img width="1917" height="908" alt="59 Final-Test" src="https://github.com/user-attachments/assets/e4ca2db5-11fc-41f4-a893-6df630b5f0bc" />

- **Receive Registration Alert:** Received the automated email notification with the subject **PROJECT4 - New User Registration** from Amazon SNS in Gmail.
- 2. **Verify Notification Details:** Confirmed that the email body displayed the registered user's name (**Prince Kumar**), email address (**pradeep.test2026@gmail.com**), and generated User ID (**5**).
- **Confirm End-to-End Alert Delivery:** Validated that the AWS Lambda function successfully published the registration event to the **SNS topic** upon form submission.

  ## 19. Amazon RDS MySQL Database Verification
  
  <img width="1902" height="1008" alt="60 Final-Test" src="https://github.com/user-attachments/assets/8de7579a-45e0-47eb-89eb-c042ed260dc4" />

  - **Connect to RDS Instance:** Connected to the Amazon RDS MySQL database (**CloudApp_PROJECT4_DB1**) via the EC2 bastion host.
  - **Query Users Table:** Executed the `SELECT * FROM users;` SQL query to inspect the stored registration records.
  -  **Verify Stored Record & S3 Path:** Confirmed that the user record (**ID: 5**, **Name: Prince Kumar**, **Email: pradeep.test2026@gmail.com**), S3 profile image path (`s3://cloudapp-project4-profile-images-2026/profiles/...`), and timestamp (`created_at`) were accurately saved.
 
# Results and Discussion

### 🚀 Performance Improvements
The serverless architecture efficiently processes registration requests using API Gateway and Lambda. S3 and RDS provide reliable image and data storage, while SNS sends automated email notifications.

### 💰 Cost Optimization
AWS serverless services reduce infrastructure costs by eliminating the need for continuously running servers. Lambda charges are based on actual usage.

### 🎯 Overall Results
Successfully implemented an end-to-end serverless registration system with image uploads, database storage, and automated email notifications using AWS services.


 


















