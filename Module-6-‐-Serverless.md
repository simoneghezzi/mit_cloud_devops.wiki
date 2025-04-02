In the beginning, it was big computers on premises running a monolothic application.  
Then came virtual machines, still monolithic but more portable.  
Then came microservices: the steps can run on separate machines, typically containers, and talk via API with one another.  
Serverless is one more step forward, to the point of a single function per machine. A machine that you don't have to manage.
It kind of solves the problem of "can my code run on your machine" by moving even that code to the cloud. i.e. you can take your python code and make it available to the world via API.  

Serverless computing is a Cloud computing execution model in which the Cloud provider runs the server for you and dynamically manages the allocation of machine resources, i.e. scaling up or down, patching, etc.
It allows you to focus on the logic.
Pay per use, no charges when the function is not triggered.  
You literally don't see the server.  
Examples of serverless applications are storage (i.e. S3 to serve a statis website is a serverless application), chatbots, natural language processing, image recognition, databases (i.e. Google Firebase), API gateways, IAM services, messaging services and (Lambda) functions.
Note how a server can be a database server, too.

Limitations:  
❌ Cold starts can be an issue for latency-sensitive services.  
❌ Timeout limits (e.g., AWS Lambda max 15 minutes).  
❌ Stateful logic or heavy-duty computing may not be a good fit.   
❌ Lock in: make sure you run stuff on docker and kubernetes, and that you are well encapsulated, to avoind being locked in  

<img width="500" alt="image" src="https://github.com/user-attachments/assets/b4b38289-1e43-453b-8b66-4418ba1c95ca" />
