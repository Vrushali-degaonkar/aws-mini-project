# AWS Cloud-Based Web Application Deployment and Monitoring

## Project Overview
This project demonstrates how to deploy a simple web application on AWS using Amazon EC2 and Nginx. It also uses Amazon S3 for file backup and Amazon CloudWatch for monitoring EC2 performance.

## AWS Services Used
- Amazon VPC:Created a custom Virtual Private Cloud.
- Subnets: Created 2 public and 2 private subnets.
- Internet Gateway: Enabled internet connectivity for the public subnet.
- Route Tables: Configured public and private routing.
- Amazon EC2: Launched an EC2 instance using Amazon Linux 2023.
- Nginx: Installed and configured a web server.
- Amazon S3: Uploaded the HTML file for backup.
- Amazon CloudWatch: Monitored EC2 CPU utilization.

## Project Implementation
1. Created a custom VPC with CIDR `10.0.0.0/16`.
2. Created two public and two private subnets.
3. Attached an Internet Gateway to the VPC.
4. Configured public and private route tables.
5. Launched an EC2 instance.
6. Installed and configured Nginx.
7. Hosted a custom HTML web page.
8. Uploaded the HTML file to a private S3 bucket.
9. Monitored EC2 CPU utilization using CloudWatch.

## Project Architecture
Internet → Internet Gateway → Public Subnet → EC2 Instance → Nginx Web Server

## Learning Outcomes
- Understanding AWS networking and VPC components.
- Deploying a web application on EC2.
- Configuring a Linux-based web server.
- Using S3 for file backup.
- Monitoring EC2 metrics with CloudWatch.

## Region
Asia Pacific (Mumbai) – `ap-south-1`
