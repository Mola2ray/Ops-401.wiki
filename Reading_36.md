# **Automated AppSec with ZAP**

+ **Getting Started with Zed Attack Proxy**
    + 

## []()

+  **What are the three common stages of the Penetration Testing process and what tasks are performed at each one?**
    + ****
 + Pre-engagement:
Scope definition: The penetration tester and the client establish the scope and objectives of the test. This involves defining the systems, networks, applications, or specific assets to be tested and any limitations or exclusions.

Reconnaissance: The tester gathers information about the target environment through passive means, such as publicly available information, domain and IP address enumeration, or open-source intelligence (OSINT) techniques. This helps to understand the target, identify potential entry points, and develop an attack plan.

Threat modeling: The tester analyzes the gathered information to identify potential vulnerabilities and threats relevant to the target environment. This step helps in prioritizing the areas of focus during the engagement.

Engagement:
Vulnerability scanning: The tester utilizes automated tools to perform a vulnerability scan of the target systems. This helps to identify common security weaknesses, such as outdated software, misconfigurations, or known vulnerabilities.

Exploitation: Using the identified vulnerabilities, the tester attempts to exploit them to gain unauthorized access or perform specific actions within the target environment. This step involves manual testing and the use of specialized tools to launch attacks and assess the level of security controls.

Privilege escalation: If initial access is gained, the tester may attempt to escalate privileges to gain higher levels of access within the target system or network. This involves identifying and exploiting vulnerabilities or weaknesses that allow for elevation of privileges.

Lateral movement: In some cases, the tester may attempt to move laterally within the target environment, simulating an attacker's behavior. This involves exploring the network, pivoting through compromised systems, and searching for additional entry points or sensitive information.

Post-engagement:
Reporting: The tester compiles the findings, including identified vulnerabilities, successful exploits, and potential impact. A comprehensive report is prepared, documenting the testing methodology, results, and recommended remediation steps. This report is shared with the client.

Debriefing and discussion: The tester meets with the client to discuss the results, clarify any questions, and provide further explanation of the findings. This helps the client understand the vulnerabilities and prioritize remediation efforts.

Remediation guidance: Based on the identified vulnerabilities, the tester may provide guidance and recommendations on how to address the weaknesses discovered during the engagement. This can include patching systems, reconfiguring security controls, or implementing additional security measures.
        + 
    + ***
    **Explain a “man-in-the-middle proxy” in non-technical terms**  
    + *+**
 + In non-technical terms, a "man-in-the-middle (MITM) proxy" is a concept that involves a third party secretly intercepting and observing communication between two other parties without their knowledge or consent.

Imagine you want to send a message to your friend, but you want it to remain private. Normally, you would send the message directly to your friend, and no one else would be able to read or modify it. However, in a man-in-the-middle scenario, there is an additional person who comes in between you and your friend, acting as a middleman.

The man-in-the-middle proxy intercepts your message before it reaches your friend. It then has the ability to read the message, modify it, or even replace it with a completely different message. Once the proxy has done whatever it wants with the message, it sends it to your friend as if nothing has happened.

Your friend receives the message and thinks it came directly from you, unaware that a third party had manipulated it along the way. This proxy can act as an invisible observer, silently eavesdropping on your private conversation without you or your friend realizing it.

The purpose of such a man-in-the-middle proxy can vary. It could be used for surveillance, where the proxy collects information about your communication for monitoring or data gathering purposes. Alternatively, it could be used for malicious intent, such as modifying the message to deceive you or your friend.
        
     + ****
+  **What are the 2 spiders available for use in ZAP?**
+ Traditional Spider: The Traditional Spider in ZAP is a basic spidering functionality that navigates through a web application by automatically following links and submitting forms. It crawls the target website, identifying new pages and endpoints to be scanned for vulnerabilities. The Traditional Spider is suitable for most web applications and provides a comprehensive coverage of the application's structure.

Ajax Spider: The Ajax Spider in ZAP is specifically designed to handle modern web applications that make heavy use of JavaScript and AJAX (Asynchronous JavaScript and XML) technologies. It simulates user interactions, such as clicking buttons, making requests, and parsing dynamically loaded content, to crawl and understand the application's functionality. The Ajax Spider is more capable of exploring complex and dynamic web applications that heavily rely on client-side scripting.
     + ****
+  **What situations are they best suited for?**
+ Traditional Spider:
The Traditional Spider in ZAP is best suited for:
Standard web applications: It works well for traditional web applications that primarily use HTML and server-side rendering. The Traditional Spider can effectively crawl through the pages, follow links, and submit forms to identify various endpoints and potential vulnerabilities.

Static content: If the target application consists mainly of static content with minimal JavaScript or dynamic elements, the Traditional Spider can provide comprehensive coverage by exploring the website's structure and finding hidden or less-accessible pages.

Limited JavaScript interactions: While the Traditional Spider can handle some JavaScript, it may not fully execute complex JavaScript functionalities or handle dynamic content loading like the Ajax Spider. Thus, it is more suitable for applications where JavaScript interactions are minimal or have less impact on the application's functionality.

Ajax Spider:
The Ajax Spider in ZAP is best suited for:
Modern web applications: It is specifically designed to handle web applications that heavily rely on JavaScript and AJAX technologies. The Ajax Spider is capable of executing JavaScript, simulating user interactions, and handling dynamically loaded content, which is common in modern Single-Page Applications (SPAs) and other AJAX-based applications.

Dynamic content and Single-Page Applications: If the target application extensively uses AJAX requests to dynamically load content, interact with the server, or update the page without reloading, the Ajax Spider is better equipped to understand and crawl these interactions. It can explore the application's functionality more effectively by simulating user actions and capturing the resulting changes.

JavaScript-heavy applications: The Ajax Spider is capable of parsing and executing JavaScript code, which allows it to handle complex JavaScript interactions, such as clicking buttons, filling forms, and making AJAX requests. This makes it suitable for applications that heavily rely on client-side scripting and require a deeper understanding of their JavaScript logic.

It's worth noting that the choice between the spiders depends on the specific characteristics of the target application. In some cases, a combination of both spiders may be necessary to achieve comprehensive coverage and identify vulnerabilities in different parts of the web application.

    
## **Things I want to know more about**
+ 