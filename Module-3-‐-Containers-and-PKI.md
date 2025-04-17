
## Containers
Containers abstract the operating system, so that the code can be exchanged across machines with different OSs.  
Before containers, virtual machines were used, i.e. the OS + the application. It was portable but heavy.
Containers leverage the Linux OS (the kernel in particular) that runs either on the hosting machine or on a VM in Docker Desktop.
If you think of the kernel as a barebone OS, fresh from a new installation and without all useless components, like drivers, GUI, etc., the trick is that they use this kernel as OS, which is a sort of virgin OS of a new computer, and add the file system from the docker image, created ad hoc just to run that single application that the user created or downloaded from docker hub.
it's like the kernel has no python, no applications, and is always Linux (maybe can run on windows too, but the traditional is Linux).  

Virtual machine = Applications + Libraries + OS
Container = Applications + Libraries

The image, instead, does not contain the OS, but only the installations changes to the OS which are necessary. 
Containers are lighter, because they only add the kernel and only the functionalities of the (custom created) OS that are needed by that application. i.e. if the application did not need to write to a file system then that functionality would not be provided to the container.  
**Containers are very fast.**  

Container images can be built on top of other container images, much like a stack of books. For example, a standardized image for Linux could have Node.js and NPM and build on top of it. On top of that, we could add our own application image of an Express Web Server from NPM.  
Once we have an image built, we can store that image in a Cloud repository, such as DockerHub, and use it to provision machines in the Cloud or share it within our organization. 
So while a container only runs one process, it can be composed of a stack of layers, i.e. python and a python script on top, or node.js and NPM + something else.
 
The instructions to build that image may be just a dozen or so lines in the "Dockerfile":  

Create an application (i.e. hello.py) and to share:
1. Create a **docker file** with the components and installations needed, i.e. my python files, pip install python, some python library, which ports to expose, etc.
2. `docker build` --> docker reads the docker file and creates the docker image
3. Publish in DockerHub (tag + upload), or save as .tar and share with others

Use the application:
1. `docker pull <image_name>` Download from DockerHub
2. `docker run <image_name> + details including port, password, etc.` run the image and make it a working container
3. in case of more images that need to work together, you create a docker compose .yaml file with these details
  - `docker-compose up` launches all containers defined in the .yaml
  - `docker-compose down` terminates them

Suppose I create a python file hello.py on python 3.9 and using pandas:
`import pandas as pd  `  
`print("hello world!")`  

1. The docker file would look something like this. Note that it uses an existing image (the official Python 3.9 image) and then builds on top:  

`# Use a Python base image`  
`FROM python:3.9`  

`# Set the working directory inside the container`  
`WORKDIR /app`  

`# Copy the script into the container`  
`COPY hello.py .`. 

`# Install dependencies`  
`RUN pip install --no-cache-dir pandas`  

`# Command to run the script`  
`CMD ["python", "hello.py"]`  

2. `docker build -t hello .` Run the container to make sure it workd: `docker run hello`
3. save as .tar: `docker save -o hello.tar hello` or publish on DockerHub: 
  - `docker login -u <your-dockerhub-username>`
  - `docker tag hello <your-dockerhub-username>/hello`
  - `docker push <your-dockerhub-username>/hello`


Now, suppose you have built a website but you need to interface it to a database; in this case, you can simply create an image of your site, based on an existing image of node for example.  
Then, you can simply download the database image together with your image, network them together and make them work together.
The rule is **one process per container**.

docker-compose is enough usually up to 10 containers or for local projects.
kubernetes is needed in the cloud, or on prem when you have more than 10 containers. Kubernetes offers scaling, load balancing, auto-restart in case of failure, and more.


***


## PKI: Public Key Infrastructure

It is one method used when 2 machines interact with each other.
The public key is known by anyone. The private key you keep it secret.
If one key encrypts, only the other one decripts, and vice-versa. the same key cannot decript a message that it has encrypted.

The method of public key and private key makes two jobs essentially:
- one is to encrypt a message
- the other one is a digital signature
This major differ in the way public and private key are used.  
- Suppose that you want to **encrypt a message**: you ask the counterpart to send you her public key and you will use it to encrypt the message. Then the other part will be the only one who can decrypt the message using their private key.  
- On the other side, if you want to produce a **digital signature**, you give your public key to the counterpart who will need to verify your digital signature and you use your private key to digitally sign the document. Everybody (even an attacker) will be able to verify that **the signature is yours** because it can only be opened with your public key, and also that **the document has not been changed** since, because it act like is a hash of the document so they will hash their own document and verify their hashing is the same as yours.
So in this case the hashing is also a form of encryption: an attacker can see the hashed document, but cannot read the original document.


The method of using **a public key and a private key** serves two main purposes:

- One is to **encrypt a message**
- The other is to create a **digital signature**

The difference between these two operations lies in **how the public and private keys are used**:

- Suppose you want to **encrypt a message**:  
  You ask your counterpart to send you their **public key**, which you then use to encrypt the message.  
  Only the recipient, using their **private key**, will be able to decrypt and read it.

- On the other hand, if you want to create a **digital signature**:  
  You use your **private key** to sign the message, and share your **public key** with others so they can verify the signature.

  Anyone — even an attacker — can verify that:
  1. **The signature is truly yours**, because only your public key can match a signature generated by your private key, and  
  2. **The document hasn't been altered**, because the signature typically includes a **hash of the original document**.  
     The recipient can compute the hash of the document they received and compare it with the signed hash.  
     If they match, the document is intact.

> ⚠️ In this context, **hashing is not encryption**, but it provides **data integrity**.  
> While an attacker can see the hash, they **cannot reconstruct the original document** from it — making it a secure way to ensure content hasn't been changed.
