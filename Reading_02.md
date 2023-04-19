# **Cloud Security Principles and Frameworks**

+ **Relevance**
    + 

## []()

+  **Explain the levels of abstraction in AWS to someone without a technical background.**
    + ****
        + AWS (Amazon Web Services) is a cloud computing platform that provides a range of services to help businesses and individuals host and manage their applications and data in the cloud.

At the highest level, there are three main categories of services in AWS:

Infrastructure services: These are the basic building blocks that AWS provides to help you create your computing environment. These services include things like virtual servers (known as EC2 instances), storage (known as S3 buckets), and databases (known as RDS instances).

Platform services: These are services that provide additional functionality on top of the infrastructure services. Platform services include things like machine learning (known as SageMaker), analytics (known as Redshift), and application development (known as Elastic Beanstalk).

Software services: These are pre-built applications that you can use without having to build them yourself. Software services include things like email (known as SES), content delivery (known as CloudFront), and database management (known as DynamoDB).

Each of these categories of services is made up of many individual services, each of which provides a different level of abstraction. At the lowest level, you have services like EC2 instances and S3 buckets, which give you complete control over your computing environment. At the highest level, you have services like DynamoDB and SES, which are pre-built applications that you can use without having to worry about the underlying infrastructure.

So, to summarize, the levels of abstraction in AWS refer to the different levels of control and complexity that AWS provides to its users. At the lowest level, you have complete control over the infrastructure, while at the highest level, you can use pre-built applications without worrying about the underlying details.
        + 
  # What are the control plane and data plane responsible for in container abstraction?
        +  + In container abstraction, the control plane and data plane are responsible for different aspects of container management and operation.

The control plane is responsible for managing the overall state of the container environment. It includes components like the container orchestrator and the API server, which coordinate and manage the deployment, scaling, and scheduling of containerized applications. The control plane is responsible for tasks like managing the container's lifecycle, creating and managing network connections, and ensuring the security and availability of the container environment.

On the other hand, the data plane is responsible for the actual operation and execution of the containerized applications. It includes components like the container runtime and the networking layer, which handle the actual processing and communication of data within the containers. The data plane is responsible for tasks like creating and managing containers, running and monitoring applications, and handling container networking.

To give a simple analogy, the control plane is like the conductor of an orchestra, directing the overall performance and ensuring that everything is in sync, while the data plane is like the individual musicians, responsible for playing their parts and producing the actual sound. In the same way, the control plane manages the overall container environment, while the data plane handles the actual execution of containerized applications.
        + 
        
# Where does AWS Lambda fall in the layers of abstraction and what makes it so special  
        +  
       
     + ****
        + AWS Lambda is a serverless computing service provided by AWS that falls in the category of software services in the levels of abstraction in AWS.

AWS Lambda is a special service because it allows users to run code without needing to provision or manage any servers. This means that users can simply upload their code and let AWS handle the rest, including scaling and availability. This is made possible by the underlying technology known as Function-as-a-Service (FaaS).

With AWS Lambda, users can write their code in several different programming languages, including Python, Java, and Node.js, and then upload the code to AWS Lambda. Once uploaded, AWS Lambda automatically scales the code to handle any number of requests and executes the code in response to events such as HTTP requests, file uploads, or database changes.

By using AWS Lambda, users can focus on writing code without having to worry about the underlying infrastructure. This makes it an ideal solution for running lightweight applications, event-driven workflows, and automating tasks.

To summarize, AWS Lambda falls in the software services layer of abstraction in AWS and is special because it provides a fully managed, serverless environment for running code, making it easy for users to focus on their code without worrying about the underlying infrastructure.

    
# Sources: chatGPT
