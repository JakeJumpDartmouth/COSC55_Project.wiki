# Securing Data in Transit with a Public Key Infrastructure (PKI)

## *Overview:*

Public Key Infrastructure (PKI) is a framework that uses public and private cryptographic key pairs and digital certificates to secure data in transit between different systems — in our case a server and clients.

In our project, we seek to create a simple web application that uses PKI when communicating with clients.

## *Documentation:*
[Updated Deployment and Testing](https://github.com/JakeJumpDartmouth/COSC55_Project/wiki/Updated-Deployment-and-Testing)

[Updated System Design and Deployment Strategy](https://github.com/JakeJumpDartmouth/COSC55_Project/wiki/Updated-System-Design-and-Deployment-Strategy)

**[Cloud Security Solution](https://github.com/JakeJumpDartmouth/COSC55_Project/wiki/Cloud-Security-Solution)**

## *Relevant AWS Services:*

1. **AWS VPCs:** Use to create a virtual private cloud with a subnet inside.
2. **AWS EC2:** Instances can host web servers through apache or databases through MySQL.
3. **AWS Certificate Manager (ACM):** Manages SSL/TLS certificates for AWS services and applications.
4. **Amazon CloudFront:** Uses SSL/TLS to securely deliver content over HTTPS.
5. **AWS S3 buckets:** Stores data for backups.





## *References and Tutorials:*

1. [AWS Certificate Manager (ACM) Documentation](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html)
2. [More Certificate Manager info](https://deepanmurugan.medium.com/managing-your-pki-using-aws-certificate-manager-ea55b88a540a)
3. [AWS CloudHSM Documentation](https://docs.aws.amazon.com/cloudhsm/latest/userguide/)
4. [AWS Key Management Service (KMS) Documentation](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)
5. [Implementing SSL/TLS on ELB](https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/elb-ssl-load-balancers.html)
6. [Helpful Video](https://www.youtube.com/watch?v=lD34wbc7KNA)