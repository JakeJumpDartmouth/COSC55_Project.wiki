# Networking Configuration
## Virtual Private Cloud (VPC):

1. VPC Creation:

- Create a VPC with a CIDR block suitable for your needs.
- Example CIDR: 10.0.0.0/16
- Tenancy: Default.

2. Subnets:

- Create a subnet within the VPC.
- Example CIDR: 10.0.1.0/24
- This subnet will host the web server (EC2 instance) and backend databases (Also EC2 instances).

## Internet Gateway:

1. Create and Attach:

- Create an Internet Gateway in the VPC dashboard.
- Attach the Internet Gateway to the VPC to allow internet access for instances in the public subnet.

## Route Tables:

1. Public Subnet Route Table:

- Create a route table for the public subnet.
- Add a route to direct all internet-bound traffic (0.0.0.0/0) through the Internet Gateway.
- Associate this route table with the public subnet.

# Security Group Configuration

## Security Groups:

1. Web Server Security Group:

Inbound Rules:

- Allow HTTPS (port 443) from any IP (0.0.0.0/0).
- Restrict SSH (port 22) to specific IP addresses for secure access.


2. Database Security Group:

Inbound Rules:

- Allow MySQL (port 3306) traffic only from the Web Server's private IP.
- Restrict SSH (port 22) to specific IP addresses for secure access.

# EC2 Instances and AMI Templates

## Launch Server:

1. Web Server:

- Use an Amazon Linux 2 AMI to launch an EC2 instance in the public subnet.
- Install Apache, PHP, and MySQL modules.
- Configure the server with a Let's Encrypt SSL/TLS certificate for HTTPS traffic.

2. Database Servers:

- Use Amazon Linux 2 or Red Hat AMI to launch multiple EC2 instances in the public subnet.
- Configure each instance to run a MySQL database specific to each department (Sales, HR, Engineering, IT).
- Ensure that the databases are only accessible via private IPs from the web server.

![image](https://github.com/JakeJumpDartmouth/COSC55_Project/blob/main/pictures/Screen%20Shot%202024-08-27%20at%2011.54.06%20PM.png)
![image](https://github.com/JakeJumpDartmouth/COSC55_Project/blob/main/pictures/Screen%20Shot%202024-08-27%20at%2011.54.22%20PM.png)

# AWS Certificate Manager (ACM) and SSL/TLS Configuration

## SSL/TLS Certificate Management:

1. Request Certificate:
- Get a Certificate through Let's Encrypt and import it into AWS
- Attach the certificate to the web server to enable HTTPS.

# Deployment Diagram

## System Architecture:

The system architecture is depicted in the attached diagram. It shows the flow of internet access through the Internet Gateway to the web server in the public subnet, and private IP communication between the web server and the database instances in the private subnet.

![image](https://github.com/JakeJumpDartmouth/COSC55_Project/blob/main/pictures/Screen%20Shot%202024-08-27%20at%2011.30.32%20PM.png)

# Testing
Your AWS console should look like this:

![image](https://github.com/JakeJumpDartmouth/COSC55_Project/blob/main/pictures/Screen%20Shot%202024-08-27%20at%2011.53.54%20PM.png)

Make sure you can properly SSH into all of the EC2 instances and that only intended users can access them.

Done!
