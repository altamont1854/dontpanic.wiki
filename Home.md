What are the cons of Monolithic Architecture?
Application can grow into a monster with millions of lines of code
The code base becomes too large for any developer to understand
As the complexity increases the code base becomes difficult to understand
Slows down development. The larger the application the longer the startup time 
Have to redeploy the whole application to update any part of the application
Different modules have different hardware applications 
Since the whole application runs as one instance/service we have to
compromise the choice of hardware we have to use	
Adoption of new tech becomes difficult as we have to rewrite the whole application



How does Microservices tackle complexity?
In the Microservices scheme of things each functional area becomes a mini application with its own REST API or web UI. Typically each microservice will have its own container. It will also need it’s own database. This essential to ensure loose coupling. This also allows each microservice to use a database which is suitable for its purpose.

How do the apps communicate to the various microservices?
If they try to communicate individually to each and every microservice it will be a disaster. This is where the API gateway comes in. The microservices interact with their consumers through an intermediary known as API Gateway. The API Gateway can also do load balancing, caching, access control, monitoring and API metering.


What are the differences between Microservices and Services Oriented Architecture?
Microservices doesn’t use heavyweight Web Services. It uses lightweight protocols like REST.
Unlike SOA, microservices doesn’t use a Enterprise Service Bus

Benefits of Microservices
Microservices breaks down the monolith to tackle the complexity
The monolith is divided into well defined modules
This fine grained design approach enforces high levels of modularity impossible with monolith
Teams can focus on one or two microservices.	
They can choose the technology they want as long as they honor the API
Agreement
Microservices enables continuous deployment
Developers can check in their code without worrying about impacting other microservices
Supports scaling independently. Microservices can be cloned individually to meet the demand
Allows deployment of various types of VMs depending on the nature of the microservice.
For e.g. a CPU intensive application can be hosted on a Amazon EC2
Instance optimized for compute

Drawbacks of Microservices
 
The intent of breaking down the monolith should be reduction of complexity not some metric like lines of code
Remote Procedure Calls between Microservices can be slower compared to inter module communication in monolith where they are functions calling each other.
The developers will have to update multiple databases owned by different services. So they have to write with consistency in mind.
Testing is more complicated. 
For e.g. before starting a microservice we have to start all the dependent services
Implementing changes that span multiple microservices can be complicated
Deploying is a problem. This is why we have to use PaaS like Kubernetes
            

