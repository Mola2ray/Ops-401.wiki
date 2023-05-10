# **Cloud Detective Controls**

+ **What is Amazon GuardDuty?**
    + 
Amazon GuardDuty is a threat detection service provided by Amazon Web Services (AWS) that monitors your AWS resources for potential security threats and generates security findings. GuardDuty uses machine learning algorithms and behavioral analysis techniques to identify potential security threats, including unauthorized access, data exfiltration, and malicious activity.

## []()

+  **What are some of the IoCs that GuardDuty can detect?**
    + ****
        + Malicious IP Addresses: GuardDuty can detect traffic to and from known malicious IP addresses, including those associated with botnets, malware, and phishing attacks. GuardDuty can also detect traffic to IP addresses that are known to be part of a command-and-control infrastructure used by attackers.

Malware and Trojans: GuardDuty can detect the presence of known malware and Trojans in your AWS resources, including those associated with remote access tools, backdoors, and keyloggers. GuardDuty can also detect attempts to download or execute malicious software from external sources.

Unauthorized Access: GuardDuty can detect unauthorized access attempts to your AWS resources, including attempts to login with compromised credentials or brute force attacks. GuardDuty can also detect attempts to exploit vulnerabilities in your applications or systems.

Data Exfiltration: GuardDuty can detect attempts to exfiltrate data from your AWS resources, including attempts to transfer data to external IP addresses or domains, or attempts to encrypt or compress data for exfiltration.

Suspicious User Behavior: GuardDuty can detect suspicious user behavior, such as unusual login patterns, attempts to escalate privileges, or unusual data access patterns.
        + 
    + ****
+  **What are some of the data sources which GuardDuty can use?**
+ AWS CloudTrail Logs: GuardDuty can analyze CloudTrail logs to monitor API activity across your AWS resources, including who is making API calls, what resources are being accessed, and when.

VPC Flow Logs: GuardDuty can analyze VPC Flow Logs to monitor network traffic in and out of your VPC, including traffic to and from external IP addresses and domains.

DNS Logs: GuardDuty can analyze DNS logs to monitor DNS queries and responses, including attempts to resolve malicious domains or subdomains.

AWS CloudFormation Logs: GuardDuty can analyze CloudFormation logs to monitor for changes to your AWS infrastructure, including the creation and deletion of resources.

Threat Intelligence Feeds: GuardDuty can integrate with threat intelligence feeds to enhance its threat detection capabilities, including feeds of known malicious IP addresses, domains, and URLs.
        
     + ****
+  **How does GuardDuty use access behavior to spot potential malicious activity?**
+ GuardDuty uses machine learning algorithms and behavioral analysis techniques to identify anomalous access patterns that may indicate potential security threats. Here are some examples of the access behavior that GuardDuty looks for:

Unusual Login Patterns: GuardDuty looks for unusual login patterns, such as logins from new or unexpected locations, logins outside of normal business hours, or multiple failed login attempts.

Privilege Escalation: GuardDuty looks for attempts to escalate privileges, such as changes to user roles, group memberships, or permissions.

Data Access Patterns: GuardDuty looks for unusual data access patterns, such as access to sensitive data by unauthorized users or unusual data transfer volumes or destinations.

API Calls: GuardDuty looks for unusual API activity, such as a high volume of API calls, unusual API call patterns, or API calls to known malicious domains or IP addresses.
     + ****
        + 

    
## **Things I want to know more about**
+ How can it be exploited 