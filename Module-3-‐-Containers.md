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



