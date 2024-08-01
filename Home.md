Welcome to the COSC55_Project wiki!

# Securing Data in Transit with a Public Key Infrastructure (PKI)

*Overview:*

Public Key Infrastructure (PKI) is a framework that uses public and private cryptographic key pairs and digital certificates to secure data in transit between different systems — in our case a server and clients.

*Relevant AWS Services:*

1. **AWS Certificate Manager (ACM):** Manages SSL/TLS certificates for AWS services and applications.
2. **AWS CloudHSM:** Provides dedicated hardware security modules (HSMs) to generate and manage cryptographic keys.
3. **AWS Key Management Service (KMS):** Manages cryptographic keys and integrates with other AWS services to secure data.
4. **Elastic Load Balancing (ELB):** Provides SSL/TLS termination to offload encryption/decryption work from application servers.
5. **Amazon CloudFront:** Uses SSL/TLS to securely deliver content over HTTPS.



*References and Tutorials:*

1. [AWS Certificate Manager (ACM) Documentation](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html)
2. [AWS CloudHSM Documentation](https://docs.aws.amazon.com/cloudhsm/latest/userguide/)
3. [AWS Key Management Service (KMS) Documentation](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)
4. [SSL/TLS Best Practices with AWS](https://aws.amazon.com/blogs/security/how-to-use-aws-certificate-manager-with-aws-cloudfront/)
5. [Implementing SSL/TLS on ELB](https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/elb-ssl-load-balancers.html)