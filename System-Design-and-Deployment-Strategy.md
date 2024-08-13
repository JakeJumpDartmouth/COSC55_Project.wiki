# Diagram

[Link to diagram](https://hackmd.io/@Ollie26/SJG3AV_5A)

# Deployment Strategy

## Networking Config
1. Create a VPC:
- Set up a VPC with two subnets:
  A Public Subnet for the Elastic Load Balancer (ELB) and Web Server (EC2 instance).
  A Private Subnet for the Application Server (EC2 instance) and RDS (Relational Database Service) instance.
2. Set Up Route Tables:
- Public Subnet: Route traffic through an Internet Gateway.
- Private Subnet: Internal routing only, no direct internet access.

## Security Group Config
1. Create Security Groups:
- Web Server Security Group:
  Allow HTTPS (port 443) from the ELB.
  Restrict SSH (port 22) to specific IPs.
- Application Server Security Group:
  Allow traffic from the Web Server.
  Deny all other inbound traffic.
- RDS Security Group:
  Allow connections from the Application Server.

## EC2 Instances and AMI Templates
1. Web Server:
- Launch an EC2 instance in the Public Subnet using a standard Amazon Linux 2 or Ubuntu AMI.
- Install and configure a web server (Apache/Nginx) to use SSL/TLS.
2. Application Server:
- Launch an EC2 instance in the Private Subnet using a standard Amazon Linux 2 or Ubuntu AMI.
- Integrate the server with AWS CloudHSM for secure key management.

## AWS Certificate Manager (ACM) and SSL/TLS Config
1. Request and Attach Certificates:
- Use AWS Certificate Manager to obtain SSL/TLS certificates.
- Attach the certificates to the ELB and Web Server to secure traffic.

## RDS (Relational Database Service) Deployment
1. Deploy RDS:
- Set up an RDS instance in the Private Subnet with encryption enabled.
- Configure secure connections between the Application Server and RDS.

## Elastic Load Balancer (ELB) Deployment
1. Deploy ELB:
- Launch an ELB in the Public Subnet.
- Configure it with the SSL/TLS certificate to handle secure web traffic.

## S3 Bucket Config
1. Create S3 Bucket:
- Set up an S3 bucket for storing certificates and logs with encryption enabled.

## Deployment Execution
1. Use CloudFormation:
- Develop a simple CloudFormation template to automate the creation of VPC, subnets, security groups, EC2 instances, ELB, and RDS.