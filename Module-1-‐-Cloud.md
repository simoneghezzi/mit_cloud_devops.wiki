The cloud operates a data center much better that your company can do on its own.  
This is not only because you rent the hardware; the cloud has also a layer of software, a bunch of tools that consolidate best practices and facilitate reaching your company's goals faster and cheaper.

**Agility and speed are what makes the cloud attractive to companies, they can change tools and architecture more easily, becoming more competitive as well as achieving 30% cost savings, according to MIT.**

Before the cloud, there was on-premises; then came the private cloud: you rent servers from a company that does the maintenance for you.
AWS started this way, but then introduced a layer between the user and the machines, and abstracted part of the details.
For example, when you rent an EC2 T2.micro, you are actually allocated, through a virtual machine, a portion of a bigger server.


Information is giving any company a competitive advantage to outperform the competition.  
It can be seen in agriculture, in automotive, and in many devices that are sold today, they all send data back to the company about the device and the way it is used by the users. This allow to build better products, predict failures, etc.  
One key element of the cloud is the physical separation of storage and compute: it means that storage is typically separated from the machine, and the connection happens via network cables, today in 2025 normally 100 Gbit/sec. Typically, you rent some storage and this gets mounted on the machine, meaning that some disk space is now dedicated to you for this EC2 instance, for example.  

3 important concepts in the cloud are:
- Microservices ([introduced by this article](https://martinfowler.com/articles/enterpriseREST.html)) and [Amazon's CTO interview](https://queue.acm.org/detail.cfm?id=1142065) 
- Serverless
- Lambda functions

**Microservices** is an architecture, which is the opposite of the traditional, monolithic architecture.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/df8aac22-ea16-4dbb-b380-68e2176ca1ad" />

This architecture can be implemented in many ways; one of the ways is **serverless**: the cloud provider takes care of adding or subtracting  servers for you. You pay for what you use.
Serverless services include:

<img width="300" alt="image" src="https://github.com/user-attachments/assets/d2b80bbf-5f60-4bdb-a396-44b0bc22594c" />

A kind of serverless are **lambda functions**, small applications triggered by some event

<img width="600" alt="image" src="https://github.com/user-attachments/assets/5faa5d1e-a122-4b86-8d57-eef363f30cf1" />

Typically, something difficult with the cloud is that we have to provision machines with the software we need.  
We will use Docker containers as the easiest way.  

Another issue is the use of **AWS CloudFormation templates**, which are required to define the infrastructure we want to deploy in the cloud. These templates are written in **JSON or YAML** and can easily grow to over **10,000 lines**, making them difficult to read, maintain, and version.

Thankfully, there are tools that simplify this process — such as the **AWS Cloud Development Kit (CDK)** — which allows you to define infrastructure using **familiar programming languages** like TypeScript, Python, Java, C#, or Go.

With just **20 lines of code**, the AWS CDK can generate CloudFormation templates that would otherwise require **thousands of lines in raw JSON**:
- It lets you write infrastructure as code using TypeScript, Python, Java, C#, or Go.
- It synthesizes your code into CloudFormation templates under the hood.  
  
**History: from Internet to the Cloud**
The web came in the early 90's, and this made huge amounts of data available to people as well as to machines, through AI, that can now  learn the world. 
Accenture's CEO said that half of the Fortune 500 companies in 2000 went either bankrupt or got acquired, and the main reason was their inability to become digital. **Today's companies must have at least one technologist in their boards, someone who understands cloud or blockchain**.  

Being the first to have access to some type of knowledge can give a competitive advantage; i.e. this visual is not standard yet, but imagine a team that can access these stats, for each opponent, each team member, etc.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/3c5ecc35-c108-4b43-a46b-b3f72ca5ccbe" />


The cloud is condensating many best practices and making it simpler to manage IT and data operations. It provides not only the machines, but also layers of software. Building a web server takes 5 minutes in the cloud, vs. weeks on premises. As of today, it makes little sense to build a data center for your company.  


 