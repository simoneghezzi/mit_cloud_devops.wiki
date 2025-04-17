### Serverless

- In the beginning, it was big computers on premises running a monolothic application.  
- Then came virtual machines, still monolithic but more portable.  
- Then came microservices: the steps can run on separate machines, typically containers, and talk via API with one another.  
- Serverless is one more step forward, to the point of a single function per machine. A machine that you don't have to manage. It kind of solves the problem of "can my code run on your machine" by moving even that code to the cloud. i.e. you can take your python code and make it available to the world via API.  

The Cloud provider runs the server for you and dynamically manages the allocation of machine resources, i.e. scaling up or down, patching, etc. The code is typically run inside **stateless containers**; These containers are in charge of HTTP requests, database events, monitoring, updating, etc. We normally talk about the serverless model as 'Functions as a Service" or **FaaS**. This is because the code that is sent to the Cloud provider, pending execution, is sent in the form of a function.

Serverless allows you to focus on the logic. Pay per use, no charges when the function is not triggered. This is an incredible pricing, which was thought to make profit for Amazon only when you scale, so you can build prototypes incredibly fast, almost for free. You literally don't see the server.    
  
Examples of serverless applications are storage (i.e. S3 to serve a statis website), chatbots, natural language processing, image recognition, databases (i.e. Dynamo DB, Google Firebase), API gateways, IAM services, messaging services (Kinesis) and (Lambda) functions.
Note how a server can be a database server, too.
Stateless means that the function has no memory of past events, it's like running and taking all the inputs that it needs in that moment, and then forgets until the next event.

Pros:
no need for dev, test, prod environments
  
Limitations:  
❌ serverless is for simple functions with few dependencies; if they need several pieces to work, serverless does not work as you should have to pack all these applications into the same container, you cannot set up a network of containers like normally  
❌ Cold starts can be an issue for latency-sensitive services. Essentially, every time you run the function, a container is brought up, and then kept some time alive in case of new triggers. After a while, it is shut down and you'll have a new cold start.  
❌ Timeout limits (e.g., AWS Lambda max 15 minutes, others 5 minutes).   
❌ Stateful logic or heavy-duty computing may not be a good fit.       
❌ **Lock in**: make sure you run stuff on docker and kubernetes, and that you are well encapsulated, to avoind being locked in. Also, remember the total cost of building it when calculating lock-in: if you have saved 90% of the time vs containers, you can invest that time to migrate it later. So it's like borrowing time, a sort of technical debt.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/b4b38289-1e43-453b-8b66-4418ba1c95ca" />


### Microservices
  
Microservices are an architectural style and not a specification, so the definition is not too strict.
The monolithic systems such as SAP or Oracle require dozens or hundreds of people to make changes, migrate, update.
What happened around 2010 is that companies started to break down those systems into pieces and bring them into the cloud, with services and serverless functions bringing traffic through those services.

The goal of microservices is **to split a monolyth** that has become too complex to replace, to understand, to manage.
Monolith first is still a frequent recommendation: build it first, and then split.
So **the goal is not to make it as granular as possible, but to make it into pieces that are small enough to be easily understood**.
Every of such pieces tends to grow in size over time, so it's a bit like gardening, or like managing eBay's category structure: as they become to big, you split, while if pieces become smaller, you aggregate.
The reason is that communication across services also has a cost of complexity, so you don't want too many hops.
The goal is to **balance speed and security**: have more speed while not having more failures in production.
This balance varies a lot between a streaming service and a hospital, so the 2 companies will make very different choices implementing microservices.
Another goal of microservices is to **minimize the deployment of code that hasn't changed**.
So you build the pieces (= the services) following the domain driven design, and the size depends on the complexity of each service.
  
The important thing to understand them, is that **microservices mimic the internet: small pieces loosely joint**. it's a very successful, de-centralized system.
The key question is: can you make changes, version, update, patch your service without impacting those relying on it? this is a great test to see if you have the right contruction or not. If you have to update multiple services together, they are not loosely coupled.  
Another important point is that each microservice is a separate machine and has a separate database. if one service goes down, the others should survive, like the internet, the spirit that if a line goes down during war, the message can be routed through other lines.
Share nothing, keep the microservices independent.
Deploy not in VMs but in containers, ideally on separate machines in the cloud, otherwise fine on the same machine, you have a single point of failure but still manage the services independently.
If you manage to be stateless, this allows you to auto-scale up and down easily.  
However, stateless services (serverless or microservices) still need some sort of memory, in which case it is typical that more services share a database. here the key is to have replicas of the database, so that if it fails, doesn't cancel the memory of a bunch of services relying on it.

There is a debate around which of the 2 architectures is better.  
The recommendation from Adrian Cockcroft, Netflix CTO, is to **go serverless first, and re-build in containers what doesn't work well in serverless**, typically applications that require persistent memory and CPU intense applications.   
  
Here are the key reads on the topic:
- domain driven design is about Conway's law, align software architecture to business architecture
- the elevator is about communicating at different levels
- team topologies is also about how to organize teams devops way
- the last one is about wardley mapping, which allows you see your company's maturity on each component of IT stack
  
<img width="882" alt="image" src="https://github.com/user-attachments/assets/c5df65b6-1cf1-452d-8d30-9409ee58fe20" />
  
...and a map from the last of these books:
  
<img width="836" alt="image" src="https://github.com/user-attachments/assets/f677b158-6f18-415f-91a6-5db6411e265e" />









