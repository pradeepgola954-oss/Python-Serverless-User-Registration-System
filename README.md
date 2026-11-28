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

  







  















