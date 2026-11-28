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








