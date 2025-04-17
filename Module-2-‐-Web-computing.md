**Module 2 - Web computing**

IoT started to track supply chain, and used dedicated protocols such as MQTT.  
It later simplified by using HTTP GET and POST calls, and JSON files, that the server can collect and the browser could read through APIs.

**Syncronous vs asyncronous**: it refers to the sequentiality vs. parallel execution of tasks, not the latency: in sync, an application, i.e. the web server, waits for the response completion from another machine before making another request. in async, the client can send multiple requests to different servers at the same time.

3 revolutiorary technologies gave birth to modern programming and the cloud:
- **cross machine computation**: started as Google introduced horizontal scaling of machines; more machines needed to collaborate; also Amazon started working with APIs across the company systems.
Initially SOAP + XML, long to write and to debug; over time, http and javascript (+JSON, AJAX, V8, Typescript) evolved and simplified this process, allowing to break monolithic applications into simpler pieces (microservices) that can parallelize tasks and as a consequence be much faster. 
The flip coin of asyncronous is that it makes computing not a mathematical exercise anymore, i.e. a pre-defined sequence of steps in a process, but more a statistical one; 
  * i.e. when I call 3 different services, one time I can get the first service first, other times the second, etc. so, it is more difficult to reconstruct the sequence of events, which is not defined up-front
  * also, since I get services from around the globe, I can get slight differences based on latency. this makes tests more difficult: you need to have ranges of tolerance, because the temperature in Milano now can return 10 different responses based on latency of the different microservices.  
- **Node.js** (based on V8) brought asyncronous to the web server (in addition to the one already in the browser); adds a compiler in the backend, to the web server, that can run message-based, asyncronous applications. This means you still have a compiler in the front end (V8 in chrome and Edge, others in other browsers) and one in the backend, that can parallelize tasks, being message based. i.e. when you open google maps (i.e. in the browser), it can now send multiple requests to open files with satellite images that follow your location.  
Before node.js, the browser would request such images one by one, i.e. wait for the image to be sent from the web server, and then requesting the new image. now it can send such images requests in parallel to the web server, and load whichever comes first. On the flip side, writing tests and debugging in loosely coupled microservices is more difficult, as the outcome is more variable, responses come sometimes seconds later, and different loggings need to be coordinated, instead of one in the monolith.
- **open source** movement developed many small libraries that simplified and amplified Node.js. NPM (Node Package Manager) has 2 billion downloads a day. Node.js, like NPM and jQuery, are part of the Linux Foundation.





