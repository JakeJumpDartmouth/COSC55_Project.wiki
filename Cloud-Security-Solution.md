# Main Ideas

## Overview of Security Solutions
### HTTPS Configuration:
The website is secured with HTTPS using a certificate from Let's Encrypt. This ensures that all data transmitted between the server and the client is encrypted, protecting it from interception and tampering during transit. This measure is critical for preventing Man-in-the-Middle (MitM) attacks and ensuring data confidentiality.

### Domain and Certificate Management:
A valid domain was configured, and a certificate was obtained from a recognized Certificate Authority (CA), Let's Encrypt. The certificate was imported into AWS Certificate Manager to ensure it is properly managed and applied across the website. This enhances trust in the website, reducing the risk of phishing and domain spoofing.

### Backend Infrastructure Isolation:
The website's SQL databases are hosted on backend EC2 instances within the same subnet. These instances communicate through private IP addresses, keeping them isolated from the public internet. This reduces the attack surface, protecting the databases from unauthorized access and direct attacks.

### Security Verification:
The SSL/TLS configuration was verified using the SSL report from Qualys. This step ensured that the website adheres to industry best practices for encryption, including the use of strong cipher suites and the avoidance of outdated or vulnerable protocols. This verification helps prevent protocol downgrades and other encryption-related vulnerabilities.

## Issues these Solution Address
### Data Encryption in Transit: 
Configuring HTTPS with a certificate from Let's Encrypt ensures that data transmitted between the client and server is encrypted. This measure protects sensitive information from being intercepted or tampered with during transmission, thereby mitigating the risk of Man-in-the-Middle (MitM) attacks.

### Domain Validation:
Utilizing a proper domain and obtaining a certificate from a recognized Certificate Authority (CA) like Let's Encrypt enhances trustworthiness. This reduces the potential for attackers to set up spoofed sites that could deceive users, addressing issues related to phishing and domain spoofing.

### Backend Isolation:
The SQL databases are hosted on backend EC2 instances within the same subnet, communicating through private IPs. This configuration minimizes exposure of critical components to the public internet, thereby reducing the attack surface and mitigating the risk of unauthorized access to backend databases.

### Certificate Management:
Importing the SSL certificate into AWS Certificate Manager ensures proper management, reducing the likelihood of misconfigurations that could lead to expired certificates or insecure connections.

### SSL/TLS Best Practices:
Verification through the SSL report from Qualys confirms that the SSL/TLS configuration adheres to best practices, such as using strong cipher suites and avoiding known vulnerabilities like SSLv2/3, addressing issues related to protocol downgrades and weak encryption.

# Detailed Project Summary
[click here for detailed project summary](https://github.com/JakeJumpDartmouth/COSC55_Project/wiki/Detailed-Project-Summary)

# Our Process
[click here for outline of our process](https://github.com/JakeJumpDartmouth/COSC55_Project/wiki/Our-Process)

# Security Solution Implementation and Documentation
[click here for implementation specs of the security solution](https://github.com/JakeJumpDartmouth/COSC55_Project/wiki/Security-Solution-Implementation)

[click here for documentation of the final project](https://github.com/JakeJumpDartmouth/COSC55_Project/wiki/Project-Documentation)


# Reflection
[click here for our reflection on the project](https://github.com/JakeJumpDartmouth/COSC55_Project/wiki/Project-Reflection)

# References
[click here for our references page](https://github.com/JakeJumpDartmouth/COSC55_Project/wiki/References)
