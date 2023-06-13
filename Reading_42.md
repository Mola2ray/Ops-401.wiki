# ** Pass the Hash with Mimikatz**

+ **What is Mimikatz?**
    + 

## []()

+  **Name the six credential-gathering techniques which Mimikatz is able to perform and explain how two of them work.**
    + ****
+ Pass-the-Hash (PtH): This technique allows Mimikatz to retrieve the hashed passwords stored in the Windows Security Account Manager (SAM) database. Instead of cracking the password hashes, Mimikatz can use the hashes directly to authenticate and gain access to systems.

Pass-the-Ticket (PtT): This technique leverages Kerberos tickets to impersonate users without needing their actual passwords. Mimikatz can extract Kerberos tickets from memory or the LSASS process, and then use those tickets to authenticate as the targeted user.

Over-pass the Hash (OPTH): This technique combines pass-the-hash with pass-the-ticket. It allows Mimikatz to extract both the NTLM hash and the Kerberos tickets of a user, giving an attacker the ability to access resources using either method.

Golden Ticket: With this technique, Mimikatz can create a forged Kerberos Ticket Granting Ticket (TGT) that grants full domain admin privileges. This enables an attacker to authenticate as any user and bypass authentication mechanisms within the Windows domain.

Silver Ticket: Similar to the golden ticket technique, a silver ticket allows Mimikatz to forge a Kerberos ticket for a specific service account. This enables attackers to impersonate that service account and gain unauthorized access to resources.

Pass-the-Cache (PtC): This technique is used to retrieve cached credentials from the Windows Credential Manager. Mimikatz can extract these cached credentials, which are stored for offline use, and use them to gain unauthorized access to systems and services.
        + 
    + ****
+  **What are four ways we can defend against Mimikatz attacks. Explain how two of the mitigations can stop Mimikatz.**
+ 
+ Strong Authentication Mechanisms: Implementing strong authentication mechanisms can help defend against Mimikatz attacks. This includes enforcing complex and unique passwords, multi-factor authentication (MFA), and implementing strong password policies. Strong authentication makes it harder for attackers to obtain valid credentials to use with tools like Mimikatz.

Credential Guard and Protected Processes: Credential Guard is a Windows security feature that helps protect against Mimikatz attacks. It isolates and protects sensitive credentials by storing them in a separate security container, preventing their exposure to processes running with higher privileges. Protected Processes, another security feature, further enhances the protection of critical system processes and their associated credentials. These features prevent Mimikatz from accessing and extracting sensitive credentials.

Regular Patching and Updates: Keeping systems and software up to date with the latest patches and security updates is crucial in defending against Mimikatz attacks. Many vulnerabilities exploited by Mimikatz are often patched by the software vendors. Regular patching ensures that these vulnerabilities are addressed, reducing the risk of successful Mimikatz attacks.

Least Privilege Principle and Segmentation: Implementing the least privilege principle and network segmentation can limit the impact of Mimikatz attacks. By granting users and processes only the privileges they require to perform their tasks, the attack surface is reduced. Network segmentation separates critical systems and resources, making it harder for an attacker to move laterally and access sensitive information even if they manage to compromise a system.
     + ****
        +  
        + 
     + ****
        + 

    
## **Things I want to know more about**
+ 