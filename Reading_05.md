# **Data file encryption**

+ **Applying The CIA Triad To Your Enterprise File Transfer**
    + 

## []()

+  **You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?**
    + ****
        + As the person responsible for the company's file server, my primary objective would be to ensure the confidentiality, integrity, and availability of the data stored on the server. This can be achieved by implementing appropriate security measures that preserve the three elements of the CIA triad:

Confidentiality: To preserve confidentiality, I would implement access control mechanisms such as user authentication and authorization. Only authorized users should be able to access sensitive data stored on the file server. I would also encrypt the data both at rest and in transit to prevent unauthorized access.

Integrity: To preserve data integrity, I would implement measures to prevent unauthorized modification of data stored on the server. This includes implementing strong authentication mechanisms to ensure that only authorized users can modify data, and implementing backup and recovery mechanisms to restore data in case of data loss or corruption.

Availability: To preserve availability, I would implement measures to ensure that the file server is always available to authorized users. This includes implementing redundancy and failover mechanisms to ensure that the server remains available even in the event of hardware or software failures. I would also implement measures to protect against denial of service attacks and other threats that could disrupt server availability.

Overall, by implementing appropriate security measures, I can help preserve the confidentiality, integrity, and availability of the data stored on the company's file server, ensuring that it remains a reliable and secure resource for the organization.
        + 
    + ****
+  **Explain how hashing verifies data integrity using non-technical terms.**
        + Hashing is a process of taking a piece of data and turning it into a unique digital fingerprint, which is called a hash. This fingerprint is a fixed length and cannot be reversed back to the original data.

When data is hashed, any changes to the original data will result in a completely different hash. This is because the slightest change in the original data will completely change the hash. For example, changing just one letter or number in a document would result in a completely different hash.

So, to verify the integrity of the data, we can hash the original data and compare the resulting hash to the hash of the data that we have received. If the two hashes are the same, we can be sure that the data has not been altered in any way during transmission. If the hashes are different, we know that the data has been changed in some way and we can no longer trust it.

In essence, hashing acts like a digital seal that ensures that the data has not been tampered with or altered in any way during transmission. It provides a simple and effective way to verify the integrity of data without having to compare the entire data set.
        
     + ****
        +  
        + 
     + ****
+  **How is hashing and encryption different?**

    +Hashing and encryption are two distinct processes used to protect data, but they have different purposes and characteristics.

Hashing is a one-way process of converting a piece of data into a fixed-length digital fingerprint, called a hash. The hash is unique to the input data and cannot be reversed to recover the original data. The primary purpose of hashing is to provide data integrity by verifying that the original data has not been tampered with or altered in any way. Hashing algorithms are commonly used in digital signatures, password storage, and other applications where data integrity is critical.

Encryption, on the other hand, is a process of transforming plaintext into ciphertext, which can only be decrypted back to plaintext with a secret key. The primary purpose of encryption is to provide confidentiality by preventing unauthorized access to sensitive data. Encryption algorithms are commonly used in applications such as online transactions, communication, and file storage to protect the confidentiality of data.

In summary, hashing is a one-way process that produces a unique digital fingerprint of data to verify its integrity, while encryption is a two-way process that transforms plaintext into ciphertext to protect its confidentiality. While both hashing and encryption involve complex algorithms and mathematical functions, they serve different purposes and are used in different contexts.

## **Things I want to know more about**
+ 