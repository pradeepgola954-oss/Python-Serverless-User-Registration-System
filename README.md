# Python-Based Serverless User Registration System with S3 Image Upload and RDS Data Storage

Secure and Scalable Serverless Web Application Deployment on AWS
AWS Serverless User Registration System with Image Upload and Email Notifications
Cloud-Based User Registration Application Using AWS Lambda and API Gateway
Serverless Web Application with AWS S3, RDS MySQL and SNS Integration

<img width="1536" height="1024" alt="AWS Serverless Project Architecture" src="https://github.com/user-attachments/assets/7db1a93d-bb4d-4613-988b-8ff62da5cb4d" />

# Serverless Architecture
To develop a Python-based serverless application using AWS Lambda and API Gateway. It processes user registration requests without requiring server management.

## Image Storage
To upload and store user profile pictures securely in Amazon S3. Each image is stored with a unique URL for easy access.

## Database Management
To store and manage user registration details, including name and email, in Amazon RDS MySQL. PyMySQL is used for database connectivity.

## Security
To protect database credentials using AWS Secrets Manager. IAM roles and Security Groups help secure access to AWS resources.

## Email Notifications
To integrate Amazon SNS for sending email notifications after successful user registration.

## Scalability
To build a scalable application using AWS managed services. Lambda automatically handles incoming requests based on application demand.

## Cost Efficiency
To reduce infrastructure management costs by using serverless AWS services. Resources are utilized based on actual application requirements.

# AWS Cloud Infrastructure and Technologies Utilized

## 1.VPC Creation

<img width="1902" height="906" alt="1 Project 4-VPC" src="https://github.com/user-attachments/assets/2373ae73-c6d3-416b-986f-77ebfcf36dee" />

<img width="1917" height="910" alt="2 Project 4-VPC" src="https://github.com/user-attachments/assets/12672df0-8a69-406d-ac3b-5a3393787829" />

- Created a Virtual Private Cloud (VPC) named Project4-VPC in the AWS Mumbai Region.
- Configured the IPv4 CIDR block as 192.168.0.0/24.
- Selected manual IPv4 CIDR configuration for network addressing.
- Disabled IPv6 CIDR block allocation.
- Kept the tenancy as Default and VPC encryption control as None.

  ## 2.Subnet Creation and Configuration
  
<img width="1917" height="916" alt="6 Private Subnet 2" src="https://github.com/user-attachments/assets/73795129-1a0e-4745-bd3d-f60e2a2b32d1" />

<img width="1917" height="920" alt="5 Private Subnet 1" src="https://github.com/user-attachments/assets/d8ca6656-aea5-46ad-8893-e5d2b1e50245" />

<img width="1917" height="917" alt="4  Public Subnet 2" src="https://github.com/user-attachments/assets/a80782e3-712c-4d1d-a039-94a6f32405ea" />

<img width="1916" height="911" alt="3  Public Subnet 1" src="https://github.com/user-attachments/assets/85a3939c-43be-46b4-bcca-4ffb7a7e9fa3" />

<img width="1917" height="916" alt="7 Final-Subnets" src="https://github.com/user-attachments/assets/dc1a3c88-8215-4718-b0ee-fce86670f2bb" />

- Created four subnets within the Project4-VPC using the IPv4 CIDR block 192.168.0.0/24.
- Configured two Public Subnets: Public Subnet 1 and Public Subnet 2.
- Configured two Private Subnets: Private Subnet 1 and Private Subnet 2.
- Distributed the subnets across two Availability Zones (ap-south-1a and ap-south-1b) for better availability.
- Successfully created and verified all four subnets with separate /26 CIDR blocks.

## 3. Internet Gateway Creation and Configuration

<img width="1916" height="913" alt="8 Internet Gateway" src="https://github.com/user-attachments/assets/3dd88973-ce85-4f54-9978-8a78acb7b831" />

<img width="1908" height="907" alt="10 Internet Gateway" src="https://github.com/user-attachments/assets/74182b37-bacd-458a-9d1d-87f3c7b88f23" />

- Created an Internet Gateway (IGW) named Internet Gateway in the AWS Mumbai Region.
- Selected the newly created Internet Gateway for the Project4-VPC.
- Configured the Internet Gateway to connect the VPC with the public internet.
- Selected Project4-VPC (VPC ID: vpc-04028e4111ee131a2) for attachment.

  ## 4. NAT Gateway Creation and Configuration
  
  <img width="1915" height="918" alt="11  NAT gateway" src="https://github.com/user-attachments/assets/e4645d57-ee23-4e62-9bc8-7f7ba74e8faf" />

  <img width="1917" height="913" alt="12 NAT gateway" src="https://github.com/user-attachments/assets/f8fd2efc-4a8a-466e-a3ff-d29bdd83c8e5" />

  - Created a NAT Gateway named NAT gateway within the Project4-VPC.
  - Selected Zonal Availability Mode and deployed the NAT Gateway in Public Subnet 1.
  - Allocated an Elastic IP address (35.154.59.133) for the NAT Gateway.
  -  Successfully created the NAT Gateway and verified its configuration in the AWS VPC Console.
 
    ## 5. Route Table Creation and Configuration

  <img width="1917" height="906" alt="13 Route tables-Public" src="https://github.com/user-attachments/assets/9765e7df-6733-4407-a201-db4c6d4db6ab" />

  <img width="1917" height="915" alt="14 Final Route- Table" src="https://github.com/user-attachments/assets/bd9338f2-64b4-4311-8ecf-cbebbd3ee2d4" />

  <img width="1917" height="916" alt="15 subnet associations" src="https://github.com/user-attachments/assets/3da755cf-b6d0-4397-bf2d-1b52bdc2728b" />

  <img width="1917" height="912" alt="16 subnet associations" src="https://github.com/user-attachments/assets/197c81b6-dc06-4353-a362-aea820957af3" />

  <img width="1917" height="911" alt="17 Edit routes" src="https://github.com/user-attachments/assets/76d55685-0d28-415d-bc87-c2d51df6bbfa" />

  <img width="1917" height="910" alt="18 Edit routes" src="https://github.com/user-attachments/assets/a89e172a-14f5-41ce-803e-0139a6e860f0" />

    - Created Route tables-Public inside Project4-VPC (vpc-04028e4111ee131a2) in the AWS Mumbai region.
    - Verified Route tables-Private (rtb-04943b3dda1b8c9c1) and Route tables-Public (rtb-033f2765b8292ae03) in the Route tables console.
    - Associated Private Subnet 1 and Private Subnet 2 with Route tables-Private.
    - Associated Public Subnet 1 and Public Subnet 2 with Route tables-Public.
    - Configured 0.0.0.0/0 to igw-023a1b59dc4e0641e in Route tables-Public and to nat-0f58e90c67954b46d in Route tables-Private.
 
      ## 6. Security Groups Creation and Configuration
      
      <img width="1917" height="921" alt="19 EC2 Security Group" src="https://github.com/user-attachments/assets/8f872966-c69c-46a7-a7d0-90621330a47b" />

      <img width="1917" height="921" alt="20 RDS Security Group" src="https://github.com/user-attachments/assets/5c5d45d8-4529-4017-93c0-aa3d7fa4ac4f" />

      <img width="1916" height="920" alt="21 Lambda Security Group" src="https://github.com/user-attachments/assets/3138d410-11a4-4f22-89a5-b97a138247d9" />

      <img width="1917" height="917" alt="22 Final-Security Groups" src="https://github.com/user-attachments/assets/834627f9-66ee-47db-8752-2b43cd41c837" />

  -  Created EC2 Security Group (Test-EC2 Security Group, ID sg-0be2b9d3928534b7a) in Project4-VPC (vpc-04028e4111ee131a2)
     with All traffic inbound allowed from 0.0.0.0/0 (Anywhere-IPv4).
  - Created RDS Security Group (Test-RDS Security Group, ID sg-018f68aab5fc65541) in Project4-VPC with All traffic inbound allowed from 0.0.0.0/0 (Anywhere-IPv4).
  - Created Lambda Security Group (Test-Lambda Security Group, ID sg-0d7d38ed95dae4dbf) in Project4-VPC with no initial inbound rules and All traffic outbound rule set to Custom.
  - Kept the default VPC security group (sg-0ada1583d4c9349c7) associated with Project4-VPC alongside the custom security groups.
  - Verified all four security groups in the AWS Mumbai (ap-south-1) VPC Security Groups console after successful creation.
 

## 7. RDS Subnet Group Creation

<img width="1917" height="917" alt="23   RDS Subnet Group" src="https://github.com/user-attachments/assets/a625cd60-a16d-47be-8441-bb6687aebd27" />

<img width="1916" height="920" alt="24 Subnet group details" src="https://github.com/user-attachments/assets/ed899eb1-9266-4e12-9a94-108509de7614" />

 - Created DB subnet group rds subnet group (Test- RDS Subnet Group) in Project4-VPC (vpc-04028e4111ee131a2) in Mumbai (ap-south-1).
 - Selected ap-south-1a and ap-south-1b Availability Zones.
 - Added Private Subnet 1 (192.168.0.128/26) and Private Subnet 2 (192.168.0.192/26).
 - Verified IPv4 subnet group details after creation.

  ## 8. RDS MySQL Database Creation

  <img width="1917" height="906" alt="25 RDS-MySQL-Databases" src="https://github.com/user-attachments/assets/82307b59-1762-42d2-a0d6-b260b6d53118" />

  <img width="1915" height="908" alt="26 RDS-MySQL-Databases" src="https://github.com/user-attachments/assets/17b9356f-9825-433e-99cd-cc99afcda13d" />

  <img width="1902" height="916" alt="27 Final RDS" src="https://github.com/user-attachments/assets/ee2edc5b-0781-4322-833e-9bc1b0e94daf" />

   - Selected MySQL as the database engine and chose Full configuration in Amazon RDS.
   - Named the DB instance identifier RDS-MySQL-Databases (rds-mysql-databases in lowercase).
   - Configured Self managed credentials with master username admin and a strong master password.
   - Launched the instance on db.m5.large (MySQL Community) in the Mumbai region (ap-south-1b) and
     checked the summary and connectivity status.

     ## 9. EC2 Instance Creation
     
     <img width="1917" height="917" alt="28 EC2 instance" src="https://github.com/user-attachments/assets/0ca139f4-9b79-48ba-bd58-3413a302e9ac" />

     <img width="1917" height="913" alt="29 EC2 instance" src="https://github.com/user-attachments/assets/749a8570-e74d-44cb-934c-640a673d3bda" />

       - Named the instance EC2 instance and selected Amazon Linux (ami-0593d733c2fc5bd2e) in the AWS Mumbai (ap-south-1) region.
       - Configured instance type t3.micro, EC2 Security Group, and 8 GiB root storage.
       - Launched the instance in ap-south-1a (i-0e229a1ac35aa1819) and reached Running state.
       - Verified Public IPv4 13.233.132.38 and Private IPv4 192.168.0.169 in the EC2 console.
    
         ## 10. RDS Database Connection and Schema Setup via EC2

         <img width="1917" height="1008" alt="30 Command" src="https://github.com/user-attachments/assets/5603dc9c-a263-476b-be21-c212e14c5564" />

         <img width="1917" height="1020" alt="31 Command" src="https://github.com/user-attachments/assets/ca61d112-29f9-4fe1-b104-f42fe6af9c09" />

         <img width="1917" height="1015" alt="35 Command" src="https://github.com/user-attachments/assets/a417a238-1369-49b1-acdc-539bdec4695d" />

         <img width="1917" height="1022" alt="36 Command" src="https://github.com/user-attachments/assets/bff1d342-a840-4830-8093-aa735aec21c7" />

        - Connected to the Amazon Linux 2023 EC2 instance via SSH using Key-Pair-Project.pem,
         updated packages with sudo dnf update -y, and installed mariadb105 (10.5.29-MariaDB).
        - Verified port 3306 reachability to the RDS endpoint (rds-mysql.c9yma44o4j4d.ap-south-1.rds.
          amazonaws.com) using nc -vz and logged in with the admin user
        - Created the PROJECT4_DB1 database, switched to it with USE PROJECT4_DB1;, and created the users table (id, name, email, image_url, created_at).
        - Verified the users table using SHOW TABLES;, inserted a test record (Prince, pradeep@example.com, test.jpg), and confirmed the row with SELECT * FROM users;.
    
          ## 11.S3 Buckets Creation

          <img width="1917" height="966" alt="32 S3 Bucket" src="https://github.com/user-attachments/assets/38c26a0c-edb4-4945-a9dc-91d8dd0d460b" />

          <img width="1917" height="907" alt="33 S3 Bucket" src="https://github.com/user-attachments/assets/4f729d42-68d7-4a6b-bc0b-fee76b82d052" />

          <img width="1917" height="967" alt="34 S3 Bucket" src="https://github.com/user-attachments/assets/dd6ba0a9-f6fa-421b-bf09-79a29ea8ca24" />

           - Created a General purpose S3 bucket named pradeep-project4-profile-images-2026 in the AWS Mumbai (ap-south-1) region using Global namespace.
           - Created a second General purpose S3 bucket named pradeep-project4-website-files-2026 in the ap-south-1 region using Global namespace.
           - Verified both buckets in the Amazon S3 console with creation timestamps on November 24, 2026.
         
          ##  12.IAM Role Creation and Configuration

          <img width="1917" height="912" alt="37 IAM Role" src="https://github.com/user-attachments/assets/3228fd5a-a930-4f24-8956-dccbfa61d451" />

          <img width="1917" height="906" alt="38 IAM Role" src="https://github.com/user-attachments/assets/eb27f385-3909-442d-8454-c430a6e7f90b" />

          <img width="1917" height="922" alt="39 IAM Role" src="https://github.com/user-attachments/assets/5c1fa644-7699-4ca7-a5ce-bc809d4ce424" />

          - Selected AWS service as the trusted entity type and Lambda as the use case in IAM.
          - Named the role Project-X-IAM-Role with description IAM Role for Serverless User Registration System and trust policy allowing lambda.amazonaws.com (sts:AssumeRole).
          - Attached **7 AWS managed policies** (`AmazonRDSFullAccess`, `AmazonS3FullAccess`, `AmazonSNSFullAccess`, `AmazonVPCFullAccess`, `AWSDeepLensLambdaFunctionAccessPolicy`, `AWSLambdaBasicExecutionRole`, and `SecretsManagerReadWrite`).
          - Verified the role (arn:aws:iam::368810794813:role/Project-X-IAM-Role) and its permissions in the IAM console.




          



          
          





  












  







  















