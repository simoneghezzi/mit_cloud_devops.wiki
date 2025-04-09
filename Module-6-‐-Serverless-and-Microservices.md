### Serverless

- In the beginning, it was big computers on premises running a monolothic application.  
- Then came virtual machines, still monolithic but more portable.  
- Then came microservices: the steps can run on separate machines, typically containers, and talk via API with one another.  
- Serverless is one more step forward, to the point of a single function per machine. A machine that you don't have to manage. It kind of solves the problem of "can my code run on your machine" by moving even that code to the cloud. i.e. you can take your python code and make it available to the world via API.  

The Cloud provider runs the server for you and dynamically manages the allocation of machine resources, i.e. scaling up or down, patching, etc. The code is typically run inside **stateless containers**; These containers are in charge of HTTP requests, database events, monitoring, updating, etc. We normally talk about the serverless model as 'Functions as a Service" or **FaaS**. This is because the code that is sent to the Cloud provider, pending execution, is sent in the form of a function.

Serverless allows you to focus on the logic. Pay per use, no charges when the function is not triggered. This is an incredible pricing, which was thought to make profit for Amazon omnly when you scale, so you can build prototypes incredibly fast, almost for free. You literally don't see the server.    
The recommendation from Adrian Cockcroft, Netflix CTO, is to go serverless first, and then re-build in containers whatever doesn't work well in serverlessm typically applications that require persistent memory and CPU intense applications.  

Examples of serverless applications are storage (i.e. S3 to serve a statis website is a serverless application), chatbots, natural language processing, image recognition, databases (i.e. Google Firebase), API gateways, IAM services, messaging services and (Lambda) functions.
Note how a server can be a database server, too.
Stateless means that the function has no memory of past events, it's like running and taking all the inputs that it needs in that moment, and then forgets until the next event.

Pros:
no need for dev, test, prod environments


Limitations:  
❌ serverless is for simple functions with few dependencies; if they need several pieces to work, serverless does not work as you should have to pack all these applications into the same container, you cannot set up a network of containers like normally
❌ Cold starts can be an issue for latency-sensitive services. Essentially, every time you run the function, a container is brought up, and then kept some time alive in case of new triggers. After a while, it is shut down and you'll have a new cold start.
❌ Timeout limits (e.g., AWS Lambda max 15 minutes, others 5 minutes).  
❌ Stateful logic or heavy-duty computing may not be a good fit.   
❌ Lock in: make sure you run stuff on docker and kubernetes, and that you are well encapsulated, to avoind being locked in  

<img width="500" alt="image" src="https://github.com/user-attachments/assets/b4b38289-1e43-453b-8b66-4418ba1c95ca" />


### Microservices

Microservices are an architectural style and not a specification, so the definition is not too strict.
The monolithic systems such as SAP or Oracle require dozens or hundreds of people to make changes, migrate, update.
What happened around 2010 is that companies started to break down those systems into pieces and bring them into the cloud, with services and serverless functions bringing traffic through those services.

The important thing to understand them, is that **microservices mimic the internet: small pieces loosely joint**. it's a very successful, de-centralized system.
The key question is: can you make changes, version, update, patch your service without impacting those relying on it? this is a great test to see if you have the right contruction or not. If you have to update multiple services together, they are not loosely coupled.  
Another important point is that each microservice is a separate machine and has a separate database. if one service goes down, the others should survive, like the internet, the spirit that if a line goes down during war, the message can be routed through other lines.
Share nothing, keep the microservices independent.
Deploy not in VMs but in containers, ideally on separate machines in the cloud, otherwise fine on the same machine, you have a single point of failure but still manage the services independently.
If you manage to be stateless, this allows you to auto-scale up and down easily.  

There is a debate around which of the 2 architectures is better. We've seen some pros and cons of each, I guess I would have to try both to know. But either should be a good choice if implemented cleverly.  








