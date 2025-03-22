
Before devops started, in 2009, developers used to throw their software "over-the-wall" to testers; testers would do the same with software operations.  
Dev and Ops used to have opposite goals:  

<img width="500" alt="image" src="https://github.com/user-attachments/assets/c6fc130f-186a-4152-b2ae-8b8f331cf0b7" />

Today these roles are disappearing: now there are just **software engineers who design, test and deploy their own software**, normally using CI/CD tools.  
At the same time, devops embraces the MVP mentality of Lean and Agile, bringing the product to the customer asap and iterating multiple times. This is the concept of **small batch sizes**.
 
The spirit is that 
1. we don't know what the customer wants
2. the requirements will change
3. so we stip it down to the minimum possible
4. this simpler product is easier to mantain and update

This is the [video](https://www.youtube.com/watch?v=LdOe18KhtT4) where devops was introduced by 2 engineers at Flickr.  
Reference books:  
<img width="500" alt="image" src="https://github.com/user-attachments/assets/09d049e3-7100-4a6a-b692-1a72d3bb8f9b" />  
  
DevOps goals:  
<img width="300" alt="image" src="https://github.com/user-attachments/assets/a7134e95-a109-4e1f-8dc5-f77ae5a7b77c" />  


DevOps typically involves the adoption of Cloud computing (i.e. to provision infrastructure, test or easily monitor a software), but it also involves organizational restructuring, software architecting changes (loosely coupled microservices), recognizing testing (for functionality and security) and the **test code as part of the product**, and building in self-monitoring capabilities.
A lot has to do with the company culture, where management needs to push decisions down and that can be difficult to accept and to trust.
Here a famous [deck](https://www.eosworldwide.com/blog/103242-eos-netflix-culture-deck) of Netflix on company culture

<img width="500" alt="image" src="https://github.com/user-attachments/assets/45787892-79e9-44ba-94e6-201e54b22fb5" />

DevOps has its roots:
- manufacturing methodologies of Toyota Production System
- Theory of Constraints and Lean Engineering
- software methodologies of Agile
- John Boyd's OODA Loop

Toyota, lean, constraints:    
<img width="600" alt="image" src="https://github.com/user-attachments/assets/c526678b-4578-49cc-88b2-a0c901aa5e54" />
James Womack invented lean at MIT for the aerospace industry.


Lean is all about constraints:  
<img width="500" alt="image" src="https://github.com/user-attachments/assets/35ff47db-f8d8-404d-8b46-a034ca54101f" />

Key concepts of the key DevOps book:  
<img width="191" alt="image" src="https://github.com/user-attachments/assets/d518604b-05d3-4b06-8dbd-8c0a701a37c5" />
<img width="500" alt="image" src="https://github.com/user-attachments/assets/3e907bf1-1e2c-4222-b59a-bb7ed934888f" />


### How do you implement DevOps?

The implementation of DevOps is an attempt to promote collaboration between two worlds— development and operations—that have traditionally been "siloed" from each other. The introduction of DevOps brings with it a **significant change in the culture and mindset of a company**.  

There are 4 main practices that you can introduce to your team, in order to move to DevOps:
1. **Continuous integration**: developers can merge their code updates frequently (i.e. more times a day) into a central repository for subsequent testing. The goal is according to [AWS](https://aws.amazon.com/devops/continuous-integration/) are to "find and address bugs quicker, improve software quality, and reduce the time it takes to validate and release new software updates." --> Git merge should be taken in frequent, small doses.
2. **Continuous delivery**: code changes are automatically prepared for a release to production. it's a set of automated tests (and other steps?) that essentially deploy the just-integrated code into a TEST or PROD environment. So once you have merged your code, it gets deployed automatically or with minimal intervention, same-day.
3. **Infrastructure as a code**: this is a key component for CI/CD, maybe the most important: you need to instantiate/edit the test and prod environments through coded instructions, in a way that can be reproduced exactly the same, to avoid the tipical problems that test and prod environment are not the same. You don't need the cloud, even if it helps a lot: you can do IaC on containers, with Virtual Machines, or even using other tools. The key apps that allow IaC are Terraform, Pulumi, Ansible, AWS Config and others.
4. **Monitoring**: collecting and interpreting data helps to improve the entire process—the main goal of DevOps philosophy. Since changes are continuous, monitoring becomes key to maintaining an awareness of the needs of the services and the constant status of deliveries. Key metrics are:
- Delivery lead time: requirement --> delivery
- Time to restore service: issue identification --> resolution
- Deployment frequency: i.e. deployments per day, week 
- Change fail rate: % failed deployments

Factors that don't matter when looking at a team's performance:
- Having legacy systems, old technology
- Whether dev or ops deploys
- Whether or not approvals are needed for deployment in production

Metrics that don't matter when monitoring:
- Lines of code
- Story points (i.e. how big requirements are)
- team utilization: teams must have slack to perform better, i.e. not be utilized 100%

**These factors are not important in producing great results!**
Until you follow the 4 points above, i.e. you have consistent environments, i.e. a test environment with real data, you can wait for approval, and all the rest.

How DevOps can support product development:   
<img width="600" alt="image" src="https://github.com/user-attachments/assets/c360c881-bce2-4fef-bab6-91258cb2891e" />









