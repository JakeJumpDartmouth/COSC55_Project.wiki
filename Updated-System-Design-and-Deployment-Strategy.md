![image](https://github.com/JakeJumpDartmouth/COSC55_Project/blob/main/pictures/Screen%20Shot%202024-08-27%20at%2011.30.32%20PM.png)

# Networking Configuration
## *Virtual Private Cloud (VPC):*

### Single VPC Setup:
The application will be deployed within a single VPC containing a single public subnet.

## *Subnets:*

### Public Subnet:
Hosts the EC2 instance running the web server (Apache) with HTTPS enabled.
Also hosts the backend EC2 instances with SQL databases.
Traffic to this subnet is routed through an Internet Gateway, allowing public access to the web application.

# Security Group Configuration
## *Create Security Groups:*

### Web Server Security Group:

Allow HTTPS (port 443) inbound from any IP.
Restrict SSH (port 22) access to specific IP addresses for administrative purposes.

### Database Security Group:

Allow MySQL (port 3306) traffic only from the Web Server Security Group.
Deny all other inbound traffic to ensure the database instances remain secure.

# EC2 Instances and AMI Templates

## *Web Server (EC2 Instance in Public Subnet):*

### Amazon Linux 2 Instance:

Launch an EC2 instance using the Amazon Linux 2 AMI.
Install and configure Apache web server with PHP and MySQL modules.
Secure the server with a Let's Encrypt SSL/TLS certificate for HTTPS traffic.

## *Database Servers (EC2 Instances in Private Subnet):*

### Amazon Linux 2 or Red Hat AMI:

Launch multiple EC2 instances, one for each department's MySQL database.
Configure the database instances to communicate only with the web server via private IPs.

# AWS Certificate Manager (ACM) and SSL/TLS Configuration
## *Request and Manage Certificates:*

### SSL/TLS Certificate:
Use AWS Certificate Manager to obtain and manage the SSL/TLS certificate for the web server.
The certificate is used to secure HTTPS traffic between users and the web application.

# S3 Bucket Configuration (Optional)

## *Create S3 Bucket for Backups:*

### Automated Backups:
Create an S3 bucket to store automated backups of the MySQL databases.
Secure the bucket with encryption and configure lifecycle rules for automated deletion of old backups.

# Deployment Execution
## *Manual Deployment with Automation Options:*

### CloudFormation (Optional):
For a more automated setup, create a CloudFormation template to manage the creation of VPC, subnets, security groups, and EC2 instances.
Alternatively, manually deploy the infrastructure using the AWS Management Console for granular control.