## Azure Service Bus
### what is azure service bus.how it is work
### how microservice communicate to each other
Azure Service Bus is a cloud messaging service that connects applications, devices, and services running in the cloud. It provides reliable and scalable messaging for applications. 
Azure Service Bus uses the Advanced Message Queuing Protocol (AMQP) to communicate between cloud applications and on-premises resources. It supports messaging patterns such as publish-subscribe, request-response, and queuing. 
Azure Service Bus is an asynchronous messaging cloud platform that enables users to send data between decoupled systems. Microsoft offers this feature as a service, which means that users don't need to host their own hardware to use it. 
#### Type of service bus
#### Azure Service Query :
App A sends a message to the Service Bus Queue.(like we name query abcQuerybus)
The message is stored in the Queue, forming a line (like a real-world queue).
App B, or another part of your application, can continuously check the Queue (same name abcQuerybus) and pick up messages in the order they were added.
This ensures a first-in-first-out (FIFO) order for processing messages.
#### Azure Service Bus Topic:
App A sends a message to the Service Bus Topic.
The message is not sent directly to App B and App C but is published to the Topic.
App B and App C are subscribers to the Topic, waiting for messages.
Both App B and App C receive the message independently. It's like broadcasting a message to multiple receivers.
### Type of storage in azure
In Azure, there are various types of storage options available to meet different requirements. Here are some key Azure storage services:

**Azure Blob Storage**: Ideal for storing large amounts of unstructured data, such as documents, images, and videos.

**Azure Table Storage**: A NoSQL data store that is suitable for semi-structured data. It can be a good choice for applications that require high-throughput and scalable storage.

**Azure Queue Storage**: A service for queuing messages between applications. It enables asynchronous communication between different components of a system.

**Azure File Storage:** A fully managed file share in the cloud, suitable for both Windows and Linux VMs. It provides the capability to share files across applications.

**Azure Disk Storage:** Offers managed disks that can be attached to virtual machines. It provides persistent and high-performance block storage.
### Type of azure functions