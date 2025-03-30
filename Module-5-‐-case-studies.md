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
- Rehost: use the hardware in the cloud and keep everything else the same. most common first step
- Replatform: rehost + maybe change one or 2 tools, i.e. replace the database with one offered in the cloud
- Repurchase (drop and shop): change your tools with available options in the cloud; like replatform, multiple times, still easy and gives some more modern stack
- Refactor/ Rearchitect: the most difficult, done by Netflix, who i.e. made the ERP into pieces and replaced it with a more granular architecture.
- Retire: retire portions of the code, buy something new 
- Retain: keep some portions on prem because not easy to migrate

4. **Re-invention**: initially you might simply migrate your existing technology to the cloud as-is, but once you are in the cloud, you start enjoying much more flexibility to experiment with new architectures and to innovate. Netflix re-wrote many business processes to become cloud native, because the cloud has different rules and you partially need to adapt to those.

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






