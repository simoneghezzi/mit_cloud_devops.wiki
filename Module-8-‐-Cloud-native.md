_The cloud isn’t a place, it’s a way of doing it._
[Michael Dell]

Lifting and shifting all your hardware to the cloud is usually ther first step.  
However, being cloud native is a step forward, it means taking advantage of the cloud's characteristics, so to build systems that are:  
1. Built for fault tolerance: each server is expected to fail at some point  
2. Horizontally scalable  
3. Written in a manner that takes full advantage of what Cloud providers have to offer  
  
![image](https://github.com/user-attachments/assets/c1e9860b-9797-426b-8342-5c7b8e181ffe)
  
We've seen the ideas of loosely-coupled containers, deployed frequently.
In this module, we'll address a typical problem of coordinating containers at scale, thanks to Kubernetes.  
Kubernetes allows you to manage not just 2 or 3 containers, but hundreds of them, across multiple servers, multiple applications. It abstracts the multiple servers into on single K8s API, abstracting them from the user. You can give the minimum CPU, RAM and storage requirements, and Kubernetes will take care of the rest.  
Kubernetes allows you to track which image is running on which container. It deploys/scales containers as needed and recovers from failures. It optimizes containers based on the VMs you have available.
A Google project, open sourced in 2015 to the CNCF = Cloud Native Computing Foundation, part of the Linux Foundation, it has been recently standardized to be able to move containers across different cloud providers, to reach one of the goals of the foundation: enable cloud portability without vendor lock-in.    
       
Pet vs Cattle  
Cloud native allows to transform hardware from pet to cattle, i.e. easily replace, add or reduce machines, as failure (= death) is part of daily business, as opposed to having a pet that is difficult to replace.  
One typical example is the shopping cart (or user login) problem: the load balancer on premise sends the user to one server, which is stateful, and remembers your shopping cart, or thet you've logged it. if the server fails, you need to re-login, or you will lose the items in your cart. In  the cloud, the applications are stateless, or better they have shared stete, which means they are stateless but share a common database. this is a different architecture which allows to scale up and down and be fault tolerant, in case a machine goes down.  
  
The evolution of the cloud:
- Pet: on-premise servers
- 1st cloud: AWS, CGP, Azure, Terraform, Ansible --> IaC
- 2nd Cloud: Docker, Kubernetes: each application has its own environment - Immutable infrastructure: a component is never modifies, only replaced; more predictable infrastructure, no deltas between environments
- 3rd cloud: Kubernetes offered by all could providers, Apache Mesos to orchestrate big data
  
The [CNCF](www.cncf.io) is trying to build an ecosystem of cloud tools, including serverless, that have no lock-in.  
They have a roadmap where state-of-the-art is level 4.
They offer certifications on Kubernetes and other tools that you could try.  
  
![image](https://github.com/user-attachments/assets/a165a699-71fb-490f-bba7-dbdcb2653db6)
  


