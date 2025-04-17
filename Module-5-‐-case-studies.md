### The process of migrating to the cloud

Adopting the cloud is a progressive journey involving several steps.

3 technological steps:
* **IaaS**: this is the basic cloud offering, and refers to the hardware: i.e. EC2 instances + S3. you manage them virtually but everything else is managed as before.
* **PaaS**: next level of abstraction: it refers to the hardware, plus the OS and the tech stack that you need to do support the applications that your company needs to operate, i.e. a Linux machine with Python, a web server installed such as nginx, etc.
* **SaaS**: final level of abstraction, i.e. the end user accesses the application from a browser, and doesn't even need to know where it's running, i.e. Salesforce

Most new products are being priced as a service, i.e. Photoshop, or robots as a service, you pay only when they work in your warehouse.

In terms of **change management**, there is no fixed path to move to the cloud; however, most organizations go through 4 typical stages:
1. **Project**: you start with one project that makes sense, is not too risky, and allows you to gain some knowledge. you give time for some education is needed. you start grounding all the buzz around the cloud, and build your own knowledge on it.
2. **Foundation (building blocks)**: more projects start in the cloud or migrate to it, and management starts asking which capabilities must be built to move more rapidly to the cloud. Maybe 3 FTE dedicated to it, especially to provide building blocks that support i.e. with Security and Identity management. These building blocks greatly reduce the pain of migrating, and gradually, business units can move to the cloud more easily and comfortably, as more and more support processes are in place. 
3. **Migration**: now that most of the organization is convinced, that some business units are fully on the cloud, and you have cost and ROI figures based on concrete business cases, you start moving most of your infrastructure to the cloud.  
  
    Here you have several approaches:  
    - **Rehost**: use the hardware in the cloud and keep everything else the same. Most common first step  
    - **Replatform**: rehost + maybe change one or 2 tools, i.e. replace the database with one offered in the cloud  
    - **Repurchase (drop and shop)**: change your tools with available options in the cloud; like replatform, multiple times, still easy and gives some more modern stack  
    - **Refactor / Rearchitect**: the most difficult, done by Netflix, who i.e. made the ERP into pieces and replaced it with a more granular architecture  
    - **Retire**: retire portions of the code, buy something new  
    - **Retain**: keep some portions on-prem because they’re not easy to migrate  

4. **Re-invention**: initially you might simply migrate your existing technology to the cloud as-is, but once you are in the cloud, you start enjoying much more flexibility to experiment with new architectures and to innovate. Netflix re-wrote many business processes to become cloud native, because the cloud has different rules and you partially need to adapt to those. This is the phase where the company starts going toward **cloud-native**, which means it changes the architecture to take more advantage of the cloud.

Some companies act more centralized, others (typically younger companies) de-centralized and loosely coupled; some plan more in advance, others proceed organically.
Netflix moved very aggressively to the cloud but it took them [7 years](https://about.netflix.com/en/news/completing-the-netflix-cloud-migration) to become cloud-first. And while Netflix today is 100% on the cloud, that must not be the goal, i.e. some commpanies might need 70-80% or less. i.e. a hospital might always keep patient info on premise and put other data in the cloud, or a company with stable and predictable high-cpu, high data workflows, can run them maybe cheaper on-premises.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/31dad3c2-222d-4290-b0ed-8d8a490708f1" />



### Business cases

**VS Code moving to the left**

<img width="643" alt="image" src="https://github.com/user-attachments/assets/bde170c8-ca99-4422-9cc7-34edf499bb12" />

When Microsoft moved to the cloud, they gradually started changing the way they worked, i.e. the way they were doing testing at VS code.
The cloud typically helps you transition from monolithic to loosely coupled. In this case, it allowed to increase the number of unit tests and reduce the number of functional tests.
Previously, when someone changed the main branch, the suite of tests would take 12 hours. So the feedback loop took very long and there were many errors, so took very long to intruduce a change.
Decision was to "shift left", which means increase unit tests and reduce integration tests, and make test usable universally, not as manual, private checks by the developer, but as part of the official code, and these unit tests also run in production.


**General Electric**
Ge invested 4 billions on an internal software that failed to deliver their transition to devops, causing a drop of company revenue from 124 billion to 12 billion in 2 years.

**Netflix**
Netflix made their ERP system into pieces, and replaced it with 20-30 pipelines. Theit teams delivered, and this allowed them to change and innovate much faster. [more from their blog](https://netflixtechblog.com/5-lessons-weve-learned-using-aws-1f2a28588e4c)


### Data Architecture

Architecting is the art of simplification.

<img width="454" alt="image" src="https://github.com/user-attachments/assets/047e271a-4445-4323-995d-2ff8aa1a842f" />

As steve Jobs said, when you start looking at a problem and it looks very simple, you don't really understand the complexity of the problem.   
Then, you get into the problem and you see that it's really complicated, and you start giving convoluted solutions. That's where most people stop. If you try hard enough, you will eventually find the key, the underlying principles of the problem, and come up with an elegant, beautiful solution that works.

We tried to build monoliths and failed; now we with the cloud, we are building loosely coupled architectures.
The goal is to decompose and structure complexity, so we can deal with it, modify and test it. 
Brian Kernighan, one of the creators of Unix, said "debugging is twice as difficult as writing code, so if we try to write the code as cleverly as possible, we are by definition not smart enough to debug it".  

![image](https://github.com/user-attachments/assets/6609e461-d3fe-4a78-8933-637afa47d844)

Pillars of well-architected software:
- tests are built-in
- security is built-in
- Reliability: we need to be able to recover from errors and failures
- Performance efficiency
- Cost optimization
- Operational excellence: DevOps + deploy MVP

<img width="437" alt="image" src="https://github.com/user-attachments/assets/20ed6a27-579b-44ca-8b04-7ae7c5ad1801" />

In the book above, Roger sessions categorizes different layers of the company architecture, based on how fast the clock ticks in each:
1. IT, where the clock ticks very fast
2. Enterprise architechture
3. Business structure, where the clock ticks very slow

The architecture should follow this 3 layers.
Each layer should be made of components that are loosely coupled with each other
However, across layers, there should be as little coupling as possible 

<img width="517" alt="image" src="https://github.com/user-attachments/assets/b1baad22-3e6d-4a88-b9b9-e028403eea8e" />
<img width="449" alt="image" src="https://github.com/user-attachments/assets/adc188aa-bb86-4be2-b276-291e72b83ddb" />
<img width="442" alt="image" src="https://github.com/user-attachments/assets/eff92f09-c506-47e5-904f-55958dd943a5" />
<img width="774" alt="image" src="https://github.com/user-attachments/assets/ef2bd892-fa18-4504-bcc9-d7308577ed41" />


**Not how enterprise architecture is the in-between space where business and technology can speak a common language.**

### John Boyd and the OODA Loop
Contrary to what many might think, the Toyota production system and the japanese total quality management was inspired by an American statistician, William Edwards Deming.  
Deming introduced the concept of Plan-Do-Check-Act which is the foundational iteration process that makes the Kaizen, continuous improvement, happen.
This cycle was inspired by the OODA loop from US military pilot John Boyd. He studied performance of the F86 compared to the MIG in the Korean was, and concluded that despite the MIG being a much better fighter jet, the kill ratio was 10x better for the F86, mainly because the F86 had hydraulic steering and better visibility, and those 2 factors allowed the pilot to get feedback faster.








