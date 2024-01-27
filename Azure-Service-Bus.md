## How to implement Azure Service Bus in .NET

reference:
[Azure Message Service Bus : Queue Example with ASP.NET](https://www.youtube.com/watch?v=M6viDf4Dbq8&t=48s)
[How to use Azure Service Bus Topics ](https://youtu.be/kfjUSibSico?si=MFRWmhk1bzWhidsM)

Create an Azure Service Bus Namespace:
Go to the Azure Portal (https://portal.azure.com/).
Click on "Create a resource," then select "Service Bus" from the Azure Marketplace.
Fill in the required details to create a new Service Bus Namespace.

### Create a Queue:
Inside your Service Bus Namespace, navigate to the "Queues" section.
Click on "Add" to create a new Queue.
Provide a name for your Queue and configure other settings as needed.

Get Connection String:
In order for your application to connect to the Queue, you need the connection string.
Go to the "Shared access policies" section of your Service Bus Namespace.
Create a new policy or use the existing "RootManageSharedAccessKey" policy.
Copy the "Primary Connection String" for later use in your application.
Use Azure SDK or Azure Service Bus NuGet Package:

In your .NET application (C#), you can use the Azure SDK for Service Bus or the Azure Service Bus NuGet package.
Install the NuGet package (Microsoft.Azure.ServiceBus) or use the Azure SDK (Azure.Messaging.ServiceBus).
Code Implementation - Send a Message to the Queue:

Write code to send a message to the Queue using the Service Bus client.
```c#
using System;
using Microsoft.Azure.ServiceBus;

class Program
{
    const string ServiceBusConnectionString = "your_connection_string";
    const string QueueName = "your_queue_name";
    static IQueueClient queueClient;

    static void Main()
    {
        queueClient = new QueueClient(ServiceBusConnectionString, QueueName);

        // Send a message
        SendMessageAsync().GetAwaiter().GetResult();

        // Close the connection
        queueClient.CloseAsync().GetAwaiter().GetResult();
    }

    static async Task SendMessageAsync()
    {
        // Create a message
        string messageBody = "Hello, Azure Queue!";
        var message = new Message(Encoding.UTF8.GetBytes(messageBody));

        // Send the message to the queue
        await queueClient.SendAsync(message);
        Console.WriteLine($"Sent message: {messageBody}");
    }
}

```
Code Implementation - Receive Messages from the Queue:

Write code to receive messages from the Queue.
```c#
using System;
using Microsoft.Azure.ServiceBus;

class Program
{
    const string ServiceBusConnectionString = "your_connection_string";
    const string QueueName = "your_queue_name";
    static IQueueClient queueClient;

    static void Main()
    {
        queueClient = new QueueClient(ServiceBusConnectionString, QueueName);

        // Receive messages
        RegisterOnMessageHandlerAndReceiveMessages();

        Console.ReadLine(); // Keep the application running
    }

    static void RegisterOnMessageHandlerAndReceiveMessages()
    {
        var messageHandlerOptions = new MessageHandlerOptions(ExceptionReceivedHandler)
        {
            MaxConcurrentCalls = 1,
            AutoComplete = false
        };

        // Register the function that will process messages
        queueClient.RegisterMessageHandler(ProcessMessagesAsync, messageHandlerOptions);
    }

    static async Task ProcessMessagesAsync(Message message, CancellationToken token)
    {
        // Process the message
        Console.WriteLine($"Received message: {Encoding.UTF8.GetString(message.Body)}");

        // Complete the message (remove it from the queue)
        await queueClient.CompleteAsync(message.SystemProperties.LockToken);
    }

    static Task ExceptionReceivedHandler(ExceptionReceivedEventArgs exceptionReceivedEventArgs)
    {
        // Handle exceptions
        Console.WriteLine($"Message handler encountered an exception: {exceptionReceivedEventArgs.Exception}");
        return Task.CompletedTask;
    }
}

```