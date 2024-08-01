# Securing Data in Transit with a Public Key Infrastructure (PKI)

## *Overview:*

Public Key Infrastructure (PKI) is a framework that uses public and private cryptographic key pairs and digital certificates to secure data in transit between different systems — in our case a server and clients.

In our project, we seek to create a simple web application that uses PKI when communicating with clients.

## *Relevant AWS Services:*

1. **AWS Certificate Manager (ACM):** Manages SSL/TLS certificates for AWS services and applications.
2. **Amazon CloudFront:** Uses SSL/TLS to securely deliver content over HTTPS.
3. **AWS CloudHSM:** Provides dedicated hardware security modules (HSMs) to generate and manage cryptographic keys.
4. **AWS Key Management Service (KMS):** Manages cryptographic keys and integrates with other AWS services to secure data.
5. **Elastic Load Balancing (ELB):** Provides SSL/TLS termination to offload encryption/decryption work from application servers.




## *References and Tutorials:*

1. [AWS Certificate Manager (ACM) Documentation](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html)
2. [More Certificate Manager info](https://deepanmurugan.medium.com/managing-your-pki-using-aws-certificate-manager-ea55b88a540a)
3. [AWS CloudHSM Documentation](https://docs.aws.amazon.com/cloudhsm/latest/userguide/)
4. [AWS Key Management Service (KMS) Documentation](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)
5. [Implementing SSL/TLS on ELB](https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/elb-ssl-load-balancers.html)
6. [Helpful Video](https://www.youtube.com/watch?v=lD34wbc7KNA)