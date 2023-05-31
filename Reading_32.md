# **Malware Traffic Analysis with Wireshark**

+ **What is Malware Analysis?**
    + 

## []()

+  **You just started a new job as a Malware Analyst. Explain your job responsibilities to a family member.**
    + ****
+ As a Malware Analyst, my job responsibilities involve investigating and analyzing malicious software or malware to understand its behavior, impact, and potential threats it poses to computer systems and networks. Let me break it down in simpler terms for you:

Identify and Analyze Malicious Software: I examine suspicious software or files, known as malware, that are designed to harm computer systems. I investigate how they work, what they do, and how they spread.

Understand Malware Behavior: I study the behavior of malware to determine its intent and potential impact. This involves analyzing its code, actions, and interactions with the system or network.

Threat Detection and Response: I develop and implement techniques to detect and identify new types of malware. This helps in creating defenses and improving security measures to prevent future attacks. I also respond to ongoing incidents by containing, analyzing, and mitigating the impact of malware infections.

Malware Research and Tracking: I keep up with the latest trends and developments in the world of malware. This involves staying updated on new attack techniques, malware families, and emerging threats. I collaborate with other analysts and security professionals to share knowledge and contribute to the industry's understanding of malware.

Reporting and Documentation: I document my findings and observations in reports that explain the nature of the malware, its potential impact, and recommendations for mitigating risks. These reports are shared with stakeholders, such as management, IT teams, or law enforcement agencies, to support decision-making and further investigations.

Collaboration and Information Sharing: I actively engage with other security professionals, both internally and externally, to share information, insights, and best practices. This collaboration helps strengthen the overall cybersecurity community and improve our collective defenses against malware.

Security Tools and Techniques: I utilize specialized tools and techniques to analyze and dissect malware samples safely. This includes sandboxing environments, virtual machines, and advanced software analysis tools to understand the inner workings of malware without risking harm to actual systems.

Overall, my role as a Malware Analyst revolves around investigating, understanding, and combating malicious software to protect computer systems, networks, and sensitive information from cyber threats
        + 
    + ****
  +  **What are the six steps of the Malware Analysis process? What’s a good mnemonic you can use to remember it?**
+ Identification: This step involves identifying and obtaining the malware sample for analysis. It can be through various sources such as infected files, network captures, or suspicious URLs.

Preservation: The malware sample needs to be preserved in a secure and isolated environment to prevent it from causing further harm. This typically involves creating backups, using sandbox environments, or virtual machines.

Examination: In this step, the malware is analyzed to understand its behavior, functionality, and structure. This involves static analysis (examining the code and characteristics) and dynamic analysis (observing the malware's execution in a controlled environment).

Analysis: The collected information from the examination phase is further analyzed to gain insights into the malware's purpose, potential impact, and any indicators of compromise (IOCs). This step helps in understanding the severity of the threat and potential countermeasures.

Documentation: A comprehensive report is generated to document the findings from the analysis. This includes details about the malware, its behavior, IOCs, and recommendations for mitigation or response. Proper documentation ensures knowledge sharing, future reference, and support for incident response.

Mitigation and Prevention: Based on the analysis, appropriate measures are taken to mitigate the impact of the malware and prevent similar incidents in the future. This may involve implementing security controls, updating defenses, or improving security awareness and training.

To remember these steps, a good mnemonic to use is "IPEDAM," which stands for:

I - Identification
P - Preservation
E - Examination
D - Analysis
A - Documentation
M - Mitigation and Prevention

Using this mnemonic, you can easily recall the six steps of the Malware Analysis process.
        
     + ****
+  **You are tasked with analyzing a new malware sample. Which type of malware analysis would you conduct first and why?**
+ 
     + the first type of malware analysis to conduct would typically be dynamic analysis. Dynamic analysis involves executing the malware in a controlled environment to observe its behavior and interactions with the system. Here's why dynamic analysis is usually conducted first:

Behavior Observation: Dynamic analysis allows for the observation of the malware's actual behavior, including its actions, network communications, file modifications, registry changes, and potential interaction with other processes or components. By executing the malware, analysts can gather valuable insights into its capabilities, functionality, and potential impact.

Code Unpacking or Decryption: Many malware samples employ packing or encryption techniques to obfuscate their code and evade detection. Dynamic analysis can help in the unpacking or decryption of the malicious payload, revealing the actual code and enabling a deeper understanding of its functionality.

Environment Interaction: Dynamic analysis allows analysts to monitor the malware's interactions with the underlying operating system, network, and other system components. This helps in identifying any malicious activities, vulnerabilities exploited, or potential system weaknesses targeted by the malware.

Evasion Techniques: Some malware samples are designed to detect and evade analysis environments, such as virtual machines or sandboxes. By conducting dynamic analysis in a controlled environment, analysts can study the malware's behavior when it encounters such evasion techniques. This can provide insights into the sophistication and evasion mechanisms employed by the malware.

Indicators of Compromise (IOCs): Dynamic analysis can help identify new IOCs or behaviors exhibited by the malware during execution. These IOCs can be critical in developing detection signatures, updating security measures, or preventing further infections.

Quick Assessment: Dynamic analysis allows for a relatively quick initial assessment of the malware's behavior and impact. This can be particularly useful in time-sensitive situations or when immediate actions are required to mitigate the threat.

Once the initial dynamic analysis is conducted and relevant behavior is observed, further analysis techniques such as static analysis (examining the malware without executing it) or code analysis (deep inspection of the malware's code) can be employed to gain additional insights and understand the internal workings of the malware.






        + 

    
## **Things I want to know more about**
+ 