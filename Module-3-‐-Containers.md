Containers abstract the operating system, so that the code can be exchanged across machines with different OSs.
They replaced virtual machines, that were adding an additional OS on top of the existing one. Containers are lighter, because they only add the kernel and only the functionalities of the OS that are needed by that application. i.e. if the application did not need to write to a file system then that functionality would not be provided to the container.
**Containers are very fast.**
