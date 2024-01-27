### Type of storage in azure

##Azure Service Bus
### what is azure service bus.how it is work
### how microservice communicate to each other
Azure Service Bus is a cloud messaging service that connects applications, devices, and services running in the cloud. It provides reliable and scalable messaging for applications. 
Azure Service Bus uses the Advanced Message Queuing Protocol (AMQP) to communicate between cloud applications and on-premises resources. It supports messaging patterns such as publish-subscribe, request-response, and queuing. 
Azure Service Bus is an asynchronous messaging cloud platform that enables users to send data between decoupled systems. Microsoft offers this feature as a service, which means that users don't need to host their own hardware to use it. 
#### Type of service bus
#### How Query Works:
App A sends a message to the Service Bus Queue.
The message is stored in the Queue, forming a line (like a real-world queue).
App B, or another part of your application, can continuously check the Queue and pick up messages in the order they were added.
This ensures a first-in-first-out (FIFO) order for processing messages.
### Type of azure functions