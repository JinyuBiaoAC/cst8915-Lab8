# Explanation on using lock kubernetes on docker desktop

<img width="1993" height="804" alt="711582221-f51dc64d-4774-462a-a4fe-bd0dbfc46e7a" src="https://github.com/user-attachments/assets/b849a863-163f-46d7-8c5d-b3c60307f61d" />
<img width="1523" height="1661" alt="711582401-f331b76d-dd50-414a-a157-b257f3350c46" src="https://github.com/user-attachments/assets/faea5cd9-9910-4edb-800f-f245968424ef" />
<img width="3186" height="1622" alt="711582553-25701c98-f947-4256-aa76-c69f538a4738" src="https://github.com/user-attachments/assets/e2524492-a060-46ad-89a4-c4e85e41fd0c" />
<img width="3192" height="1630" alt="711582796-a57eaad4-cf56-4eff-86f4-479805e68c8a" src="https://github.com/user-attachments/assets/e55c2432-9629-4a7f-a882-3beb565306d8" />

  Due to regional and VM quota restrictions on my Azure for Students subscription, I was unable to deploy an Azure Kubernetes Service (AKS) cluster with the required worker nodes, as shown in the screenshots above.

  Since I was previously allowed to use local Kubernetes on Docker Desktop for Lab 6, I followed the same approach for Lab 8.

  I created a local Kubernetes cluster with one control plane and two worker nodes and successfully deployed all eight services using my own Docker images.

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
