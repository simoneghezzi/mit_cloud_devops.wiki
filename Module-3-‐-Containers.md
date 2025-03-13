Containers abstract the operating system, so that the code can be exchanged across machines with different OSs.
They replaced virtual machines, that were adding an additional OS on top of the existing one. Containers are lighter, because they only add the kernel and only the functionalities of the OS that are needed by that application. i.e. if the application did not need to write to a file system then that functionality would not be provided to the container.  
**Containers are very fast.**  

Container images can be built on top of other container images, much like a stack of books. For example, a standardized image for Linux could have Node.js and NPM and build on top of it. On top of that, we could add our own application image of an Express Web Server from NPM.  
Once we have an image built, we can store that image in a Cloud repository, such as DockerHub, and use it to provision machines in the Cloud or share it within our organization.  
The instructions to build that image may be just a dozen or so lines in the "Dockerfile."

