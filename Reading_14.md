# **Intrusion Detection and Prevention Systems (IDS/IPS)
**

+ **The Pros and Cons of Network Intrusion Detection Systems**
    + 

## []()

+  **List 2 differences between firewalls and an IDS?**
    + ****
        + 
Firewalls and Intrusion Detection Systems (IDS) are two types of security technologies used to protect computer networks. Here are two main differences between them:

Function: Firewalls are primarily used for prevention, while IDS is used for detection. Firewalls are used to prevent unauthorized access to a network by blocking or allowing traffic based on predefined rules. IDS, on the other hand, is designed to detect malicious activity that has already entered the network, such as a virus or hacker, by analyzing network traffic or system events.

Focus: Firewalls focus on controlling network traffic, while IDS focuses on monitoring it. Firewalls are often used to control the flow of traffic into and out of a network, allowing only authorized traffic to pass through. IDS, on the other hand, is designed to monitor network traffic, looking for signs of suspicious activity that may indicate an ongoing attack.
        + 
    + ****
+  **Under what circumstances would you choose a network-based IDS over a host-based IDS?**
    + Choosing between a network-based Intrusion Detection System (IDS) and a host-based IDS depends on several factors, including the type of network environment, the level of security required, and the goals of the security team. Here are some circumstances where a network-based IDS may be preferred over a host-based IDS:

High-volume networks: Network-based IDS are better suited for monitoring high-volume networks where there is a lot of traffic to monitor. In contrast, host-based IDS can only monitor the traffic that occurs on a specific host.

Distributed network environments: If you have a distributed network environment with many different hosts to monitor, it may be more practical to deploy network-based IDS rather than deploying and managing multiple host-based IDS.

Protection against external threats: Network-based IDS can provide an additional layer of protection against external threats, such as hackers or malware that can enter the network through the internet. Network-based IDS can monitor traffic coming into and out of the network, while host-based IDS only monitor traffic on individual hosts.

Limited administrative access: In some cases, it may not be possible or practical to install and configure host-based IDS on every host in the network, especially if there is limited administrative access to those hosts. In these cases, network-based IDS can be used to provide a level of monitoring and protection across the entire network.

Overall, the decision to choose a network-based IDS over a host-based IDS should be based on the specific needs of the network and the security goals of the organization. It's also possible to use both types of IDS in combination to provide a layered defense against security threats.
        
     
      
+ 
     + ****
+  **Name 3 major drawbacks of a NIDS?**
+ Network-based Intrusion Detection Systems (NIDS) are used to monitor network traffic for signs of malicious activity, but they have some drawbacks that should be considered. Here are three major drawbacks of a NIDS:

False positives: NIDS can generate a large number of false positives, meaning alerts that indicate an intrusion where there isn't one. False positives can occur for a variety of reasons, including misconfiguration, network congestion, or benign traffic that appears malicious. Sorting through these alerts and identifying real threats can be time-consuming and may require significant resources.

Blind spots: NIDS are typically deployed at specific points in the network, which can create blind spots where malicious activity may occur but not be detected. Attackers can exploit these blind spots to infiltrate the network undetected, potentially causing significant damage before being discovered.

Limited visibility: NIDS can only monitor traffic that passes through the points in the network where they are deployed. If an attacker is able to bypass or evade the NIDS, they may be able to carry out malicious activity without being detected. Additionally, encrypted traffic can be difficult for NIDS to inspect, limiting the system's ability to detect certain types of threats.

# Source: chatGPT
    
## **Things I want to know more about**
+ How can it be penetrated..?