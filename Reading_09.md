# **Public Key Infrastructure (PKI)**

+ **What is Public Key Infrastructure (PKI)**


## []()



+  **Name the three main components which make up PKI.**
    + ****
        + The three main components which make up PKI (Public Key Infrastructure) are:

Certificate Authority (CA): The CA is responsible for issuing, managing, and revoking digital certificates that are used to verify the identities of users, devices, and systems in a PKI. The CA is also responsible for ensuring the integrity and authenticity of the digital certificates it issues.

Registration Authority (RA): The RA is responsible for verifying the identity of users and devices before digital certificates are issued by the CA. The RA acts as an intermediary between the user and the CA, and ensures that the information provided during the registration process is accurate and complete.

Certificate Store: The Certificate Store is a repository where digital certificates and their associated public keys are stored. It is used by clients to validate the digital certificates presented by other parties during secure communication. The Certificate Store also stores the private keys of users and devices, which are used for digital signing and decryption.


        + 
    + ****
+  **How would you explain, to a non-technical friend, the role PKI plays in protecting traffic between your browser and a web server**
+  Imagine that you want to send a secret message to your friend, but you don't want anyone else to be able to read it. You could use a special lock and key to keep the message secure. You put the message in a box, lock it with the key, and send it to your friend. When your friend receives the box, they use the key to unlock it and read the message.

Now imagine that you want to send a secret message to a website, like your bank's website, when you're logging in to check your account balance. You want to make sure that no one else can read the message, and that you're really communicating with your bank and not an imposter. This is where PKI comes in.

PKI is like a digital lock and key system for the internet. When you connect to your bank's website, your web browser and the website use a digital certificate to create a secure connection between your computer and the bank's server. The digital certificate is like a digital lock, and it ensures that your communication is private and secure.

The digital certificate is issued by a trusted organization called a Certificate Authority (CA), which verifies the identity of the website owner and ensures that the website is legitimate. When your browser receives the digital certificate, it uses a public key to unlock the digital lock and create a secure connection with the website. This is like using a key to unlock the box and read the secret message.

In this way, PKI helps protect your sensitive information, like your account login details or your credit card information, when you're using the internet. It ensures that your communication is private and secure, and that you're communicating with the website you intended to, rather than an imposter trying to steal your information.
        
     + ****
        +  
+  **What is the main weakness of the PKI architecture?**
     + ****
        + The main weakness of public PKI is that any certificate authority can sign a certificate for any person or computer. Certificate authorities exist in many countries, some of which have rather authoritarian or even potentially hostile governments. Sometimes certificate authorities create or are coerced to create certificates for parties they have no business vouching for.

Among other things, intelligence agencies can use fraudulent certificates for espionage, malware injection, and forging messages or evidency to disrupt or discredit adversaries. For this reason, only limited trust should be placed on certificates from public certificate authorities.

    
## **Things I want to know more about**
+ 