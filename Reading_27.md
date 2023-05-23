# **Persistence**

+ **PowerShell Empire No Longer Maintained**
    + 

## []()

+  **What is one of the major advantages of PowerShell Empire?**
    + ****
        + One of the major advantages of PowerShell Empire is its ability to facilitate post-exploitation activities in Windows environments. PowerShell Empire is a post-exploitation framework that leverages the PowerShell scripting language, which is native to Windows systems. This framework provides a comprehensive set of tools and modules that enable penetration testers and security professionals to perform various post-exploitation tasks on compromised systems.
        + 
    + ****
+  **What are some of the APT groups that have been known to use PS Empire and into which step of the Cyber Kill Chain does the use of PS Empire fall?**
+ APT32 (OceanLotus): A threat group associated with Vietnam, APT32 has been known to use PowerShell Empire as part of their toolset for targeted cyber espionage campaigns.

APT34 (OilRig): A threat group believed to be associated with Iran, APT34 has used PowerShell Empire for reconnaissance, lateral movement, and data exfiltration during their operations.

APT41: This China-based APT group has been observed using PowerShell Empire for various stages of their campaigns, including initial access, lateral movement, and maintaining persistence.

APT37: Associated with North Korea, APT37 has been reported to use PowerShell Empire as one of the tools in their arsenal for conducting cyber espionage and targeting various sectors.
        
     + ****
+  **What are the four main components needed to pull off an attack using PS Empire?**
        + 
     + ****
        + Empire Server: The Empire Server is the central management component of PowerShell Empire. It is responsible for coordinating and controlling the agents deployed on compromised systems. The server provides the user interface, command and control infrastructure, and storage for collected data.

Agents: Agents are the payload components of PowerShell Empire. These are the malicious scripts or executables that are executed on compromised systems to establish a connection with the Empire Server. Agents can be generated using Empire's built-in capabilities or customized to suit specific requirements. Once deployed, agents maintain communication with the Empire Server and await further instructions.

Listener: A listener is the component responsible for receiving incoming connections from the agents deployed on compromised systems. Listeners in PowerShell Empire define the communication channel, such as HTTP(S), DNS, or TCP, and the specific settings for receiving and managing agent connections. Listeners can be configured to use various transport methods and encryption settings to evade detection.

Modules: Modules in PowerShell Empire are the individual scripts or tasks that operators can use to perform specific post-exploitation actions on compromised systems. These modules provide a wide range of functionalities, such as privilege escalation, lateral movement, data exfiltration, persistence mechanisms, reconnaissance, and more. Operators can choose and execute modules based on their objectives and the information gathered during the attack.

    
## **Things I want to know more about**
+ 