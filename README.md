# Task 2 – Azure Managed Services

Azure Cosmos DB for MongoDB

Azure Cosmos DB for MongoDB is a fully managed database service that could replace the self-hosted MongoDB instance in the Algonquin Pet Store application.

It could be used to store customer orders and other application data. Since it supports MongoDB compatibility, the application could migrate to Cosmos DB with relatively minor changes, depending on the database features used.

Using this service would reduce the workload of managing database containers, backups, replication, and infrastructure. It would also improve scalability and availability as the number of customers and orders increases.

Azure Service Bus

Azure Service Bus is a fully managed messaging service that could replace RabbitMQ in the application. It provides message queues and topics for asynchronous communication between microservices.

For example, the order service could send order messages to a Service Bus queue, and the makeline service could consume and process those messages.

Azure Service Bus provides reliable message delivery, retry mechanisms, and dead-letter queues. It reduces the need to maintain a RabbitMQ instance inside the Kubernetes cluster. However, some application code would need to be modified to use Azure Service Bus.

References

https://learn.microsoft.com/en-us/azure/cosmos-db/mongodb/

https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-messaging-overview

# Demo Video

https://youtu.be/sw7lGJCqsSo