# **Cloud Identity and Access Management (IAM) with AWS **

+ **Lessons Learned from the Capital One Data Breach (PDF)**
    + 

## []()

+  **What were the three commands used for the attack?**
    + Thompson used the following three commands to carry out the attack:

+ aws s3 cp s3://[bucket-name] [local-directory]: This command is used to copy data from an Amazon S3 bucket to a local directory. Thompson used this command to copy the sensitive customer data from Capital One's S3 bucket to her local machine.

+ grep -Rl "string" [directory]: This command is used to search for a specified string within a directory and its subdirectories. Thompson used this command to search for and locate sensitive customer data within the copied data.

+ aws s3 cp [local-file] s3://[bucket-name]: This command is used to copy data from a local file to an Amazon S3 bucket. Thompson used this command to copy the sensitive customer data from her local machine to another S3 bucket that she controlled.
        + 
        + 
    + ****
+  **What misconfiguration of AWS components allowed the attacker to access sensitive data?**
        + The misconfiguration involved a firewall rule that was not properly configured to restrict access to the S3 bucket. As a result, the attacker was able to gain unauthorized access to the sensitive customer data stored in the S3 bucket by exploiting this misconfigured firewall rule.
        
     + ****
+  **What are two of the AWS Governance practices that could have prevented such attack?**
    + Proper Access Control: Implementing proper access control is crucial for protecting sensitive data stored in the cloud. This can be achieved by using AWS Identity and Access Management (IAM) to control who has access to specific AWS resources and what actions they can perform. For example, IAM policies can be used to restrict access to sensitive S3 buckets to only authorized users and services.

Network Configuration: Implementing proper network configuration is important for ensuring that sensitive data is protected from unauthorized access. This can be achieved by using Amazon Virtual Private Cloud (VPC) to create a logically isolated section of the AWS Cloud where sensitive data can be stored. Additionally, firewall rules can be used to restrict access to sensitive data stored in VPCs, ensuring that only authorized users and services can access the data.
     + 
        + 

    
## **Things I want to know more about**
+ 
+ 