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

## VPC Creation

<img width="1902" height="906" alt="1 Project 4-VPC" src="https://github.com/user-attachments/assets/2373ae73-c6d3-416b-986f-77ebfcf36dee" />

<img width="1917" height="910" alt="2 Project 4-VPC" src="https://github.com/user-attachments/assets/12672df0-8a69-406d-ac3b-5a3393787829" />

- Created a Virtual Private Cloud (VPC) named Project4-VPC in the AWS Mumbai Region.
- Configured the IPv4 CIDR block as 192.168.0.0/24.
- Selected manual IPv4 CIDR configuration for network addressing.
- Disabled IPv6 CIDR block allocation.
- Kept the tenancy as Default and VPC encryption control as None.

  ## Subnet Creation and Configuration
  
  <img width="1917" height="916" alt="7 Final-Subnets" src="https://github.com/user-attachments/assets/87adaf40-d000-4d7e-8785-1d3f0bf8239c" />
  
<img width="1917" height="916" alt="6 Private Subnet 2" src="https://github.com/user-attachments/assets/fc725f34-0bed-40e1-89d5-757abf7478d4" />

<img width="1917" height="920" alt="5 Private Subnet 1" src="https://github.com/user-attachments/assets/5727f459-d402-4014-9722-9d87bbc5642c" />

<img width="1917" height="917" alt="4  Public Subnet 2" src="https://github.com/user-attachments/assets/c6b121a9-2d1b-4804-8f1e-a6b6f30c4833" />

<img width="1916" height="911" alt="3  Public Subnet 1" src="https://github.com/user-attachments/assets/08ff4034-d009-4401-b58f-2729326f6e9a" />









