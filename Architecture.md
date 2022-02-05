GOLMI roughly follows a model-view-controller (MVC) architecture. 
The tasks of each component and the communication between components is 
sketched out in the following block diagram:

![Block diagram of Golmi's MVC architecture](https://github.com/clp-research/golmi/blob/main/resources/img/MVC_architecture.png)

Communication between server and client is realized through SocketIO.
The events exchanged are described in the *Events* entry.