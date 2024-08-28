Throughout the development of this project, our final vision changed significantly.

At the start, we were planning on using PKI to secure a web server.

However, after exploring the implementation of this, we decided it may be too simplistic and easy to accomplish. We also learned about lots of cool AWS services from ELBs to RDSs. We planned to create a super cool and complex system that implemented all of these different services we had found. To see how in over our heads we were, here is a diagram of what we thought our system would look like:

![image](https://github.com/JakeJumpDartmouth/COSC55_Project/blob/main/pictures/Screen%20Shot%202024-08-27%20at%2010.26.29%20PM.png)

For more information on our plan, please click [here](https://github.com/JakeJumpDartmouth/COSC55_Project/wiki/System-Design-and-Deployment-Strategy)

Our fist issues started when we began to attempt to deploy our services. We had significant trouble enabling connection between instances in different subnets in our VPC and weren't even able to deploy certain instances like RDS because we were not able to access them with our accounts. This resulted in deployment documentation that looked like [this](https://github.com/JakeJumpDartmouth/COSC55_Project/blob/main/Milestone%203%20Documentation.pdf).

Our plan was to still have a public and private subnet, with the public subnet including an EC2 hosting the webpage and the backend including an 2 EC2s (one hosting the databases and the other acting as a bastion to for SSHing). Also, we would use an S3 bucket to store backups of the data stored in the backend ec2 instance.

However, similar to when deploying services, we ran into issues when implementing the web and security systems.

Firstly it took quite awhile to figure out how to get the proper MySQL installed on the servers. First we didn't use a redhat server for the databases, then we installed mismatched versions of MySQL. This took awhile to resolve as we had to uninstall then reinstall MariaDB on all the servers. Then we ran into issues with remote login access to the databases, so we had to update the database access to allow a remote user. Then we had issues with the private ip address not being allowed, so we had to update the my.cnf.d server file to allow the bind-address to be the private ip of the server. Then just debugging issues with the html and CSS as we tried to make it look fancier took a long time too. Also ,the we first got the website certificate from Let's Encrypt and it took awhile to figure out how to import that certificate to the AWS certificate manager correctly. 


Finally, we ended up with a system we are happy with, developing a secure website with a login that displays data from backend SQL databases. We then tried with the little time we had left to add an S3 bucket and set up a program that would auto backup the SQL databases to this S3 bucket at midnight every night. However, this proved to also be more difficult than we thought and we ran out of time. But, if we continue this project, this is definently the next step.