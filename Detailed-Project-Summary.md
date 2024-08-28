# Overview
This project demonstrates the creation and deployment of a secure, dynamic web application hosted on AWS, utilizing EC2 instances for both front-end and back-end services. The application features a login system that authenticates users and redirects them to department-specific pages based on their credentials. The project emphasizes security, with HTTPS encryption, private IP communication between instances, and managed SSL/TLS certificates.

# System Architecture
The system is hosted within an AWS Virtual Private Cloud (VPC) and includes the following components:

## Public EC2 Instance 
Hosts the web application, including the HTML and PHP files. This instance is accessible via HTTPS, secured with a Let's Encrypt certificate managed by AWS Certificate Manager.
## Backend EC2 Instances
Four private EC2 instances, each hosting a MySQL database for a specific department (Sales, HR, Engineering, IT). These instances communicate with the public EC2 instance via private IP addresses, ensuring that the database servers are not exposed to the public internet.

![image](https://github.com/JakeJumpDartmouth/COSC55_Project/blob/main/pictures/Screen%20Shot%202024-08-27%20at%2011.30.32%20PM.png)

# Key Features and Functionality
## User Authentication and Department Selection

The web application starts with a login page where users must enter their username, name, password, and department. This information is processed via a PHP script that validates the credentials and redirects the user to the appropriate department page.

![image](https://github.com/JakeJumpDartmouth/COSC55_Project/blob/main/pictures/Screen%20Shot%202024-08-27%20at%207.46.21%20PM.png)

### idex.php
The index.php file handles the authentication logic, checking if the provided username and password match the expected values. Based on the selected department, users are redirected to their department-specific page with their name passed as a URL parameter.

## Dynamic Department Pages

Upon successful login, users are redirected to a department-specific page that displays personalized content based on their department selection. Each page fetches data from the corresponding MySQL database and presents it in a tabular format.

![image](https://github.com/JakeJumpDartmouth/COSC55_Project/blob/main/pictures/Screen%20Shot%202024-08-27%20at%207.46.47%20PM.png)
![image](https://github.com/JakeJumpDartmouth/COSC55_Project/blob/main/pictures/Screen%20Shot%202024-08-27%20at%207.47.00%20PM.png)

### Department Pages
The department pages (e.g., engineering.php) connect to the backend MySQL database using PHP and query the database for relevant employee information. The results are displayed in an HTML table format.

## Database Management and Security

Each department's data is stored in a dedicated MySQL database on a private EC2 instance. These instances communicate with the public EC2 instance via private IP addresses within the same subnet. This setup ensures that the database instances are isolated from the public internet, enhancing security.

![image](https://github.com/JakeJumpDartmouth/COSC55_Project/blob/main/pictures/Screen%20Shot%202024-08-27%20at%207.48.12%20PM.png)

### Database Querieing
The PHP scripts used to connect to the databases include error handling to ensure that any connection issues are appropriately flagged, with descriptive error messages to aid in troubleshooting.

## HTTPS Security

The entire application is accessible only via HTTPS, providing encryption for all data transmitted between the client and server. The SSL/TLS certificate is managed by AWS Certificate Manager, ensuring that the certificate is always up to date.

![image](https://github.com/JakeJumpDartmouth/COSC55_Project/blob/main/pictures/Screen%20Shot%202024-08-27%20at%2011.32.13%20PM.png)

# Use Cases and Scenarios

## Secure Departmental Access:

A user logs in with their credentials and is redirected to their department's page, where they can view sensitive information relevant to their role. This is particularly useful in organizational settings where access to information must be restricted by department.

## Centralized Data Management:

The application allows different departments within an organization to manage their data securely within isolated databases, with the ability to back up this data automatically to an S3 bucket via scheduled cron jobs.

## Scalability and Security:

The project showcases how to build a scalable and secure web application on AWS, with a focus on best practices for network isolation, secure communication, and automated certificate management.