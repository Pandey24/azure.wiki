### What is microservices?
Microservices are a software architecture style where an application is divided into a set of small, independent services, each of which is responsible for a specific business capability. These services can be developed, deployed, and scaled independently, promoting agility and flexibility in software development.

Reference: [microservices.io](https://microservices.io/)
[ Microservices Interview Questions & Answers ](https://youtu.be/CbiO9khAOS4?si=EKlT3RV11t-sa9Gd)

[ Microservices Interview Questions & Answers ](https://youtube.com/playlist?list=PLyHJZXNdCXsdvaw5eGW9kMnbll88B8kG2&si=fd0YG7ZeWqeBD2OM)

[microservices-interview-questions-answer](https://www.dotnettricks.com/learn/microservices/microservices-interview-questions-answer)

[Introduction to .NET Microservices (.NET 8)](https://www.youtube.com/watch?v=Nw4AZs1kLAs)

### Microservices architecture design patterns: 
The five main microservices architecture design patterns are: Decomposition, Integration, Database, Observability, Cross-cutting concern.

**Decomposition:**
Description: Decomposition involves breaking down a monolithic system into smaller, more manageable microservices. It's the foundational step in adopting a microservices architecture.
Benefits: Enables independent development, deployment, and scalability of individual microservices.
 - Decompose by Business capability, Decompose by Subdomain

**Integration:**
Description: Integration patterns address how microservices communicate and interact with each other. This includes synchronous and asynchronous communication mechanisms.
Benefits: Ensures seamless collaboration between microservices, facilitating the flow of data and functionality across the system.
  - An **API Gateway** acts as a single entry point for clients, handling tasks such as authentication, request routing, and aggregating responses from multiple microservices.

**Database:**
Description: Database patterns in microservices architecture focus on how data is managed, stored, and accessed. It often involves choices between different types of databases, such as SQL or NoSQL databases.
Benefits: Allows for flexibility in choosing the right database technology for each microservice's specific data requirements.
 - **Saga Pattern**: Break transactions into a series of smaller, independent steps (sagas) with compensating transactions to ensure eventual consistency.
 - **CQRS** : Command Query Responsibility Segregation (CQRS)  design pattern that has a separate service, model, and database for insert operations in the database. This acts as a command layer and separate service, model, and database for query data that acts as a query layer.

**Communication pattern:** It involve How microservices interact with each other. It involves the protocols, mechanisms, and styles of communication to ensure seamless collaboration between distributed services.
  - RESTful APIs: this is syncronus ways(request and response) way to communicate
  - Message queues : Asynchronous communication using message queues (like using service bus)
**Cross-cutting Concern:**
Description: Cross-cutting concerns are aspects of a system that affect multiple components, such as logging, security, and caching. Cross-cutting concern patterns address how these concerns are implemented and managed in a microservices architecture.
Benefits: Promotes consistency and reusability of code related to common concerns across different microservices.
 - Service Discovery:Enables flexible and dynamic interactions between microservices, especially in a dynamic environment where instances can come and go.
 - Circuit Breaker: Improves system resilience by isolating faults and preventing cascading failures in dependent services.

**Observability:**
Description: Observability patterns involve designing microservices with built-in monitoring, logging, and tracing capabilities. This ensures that the system's behavior can be easily understood and diagnosed.
Benefits: Facilitates debugging, performance monitoring, and overall system health assessment.
 - Log aggregation, performance metrices, Distributed tracing, health checking

**Deployment patterns**  it involve strategies for releasing, updating, and managing the deployment of microservices.
