Information is giving any company a competitive advantage to outperform the competition.  
It can be seen in agriculture, in automotive, and in many devices that are sold today, they all send data back to the company about the device and the way it is used by the users. This allow to build better products, predict failures, etc.  
One key element of the cloud is the physical separation of storage and compute: it means that storage is typically separated from the machine, and the connection happens via network cables, today in 2025 normally 100 Gbit/sec. Typically, you rent some storage and this gets mounted on the machine, meaning that some disk space is now dedicated to you for this EC2 instance, for example.  

3 important concepts in the cloud are:
- Microservices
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

Another issue is the cloud formation templates, needed to configure the structure that we want in the cloud. these are JSON or YAML documents that easily grow to 10.000+ lines of code and are difficult to read.  
Thankfully, there are tools that simplify this process, such as **AWS CDK**, that requires 20 lines of code to generate 5.000 lines of JSON.

 
 