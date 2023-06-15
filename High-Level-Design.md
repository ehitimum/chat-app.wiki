## High-Level Design

The chat system is divided into three main components: stateless services, stateful services, and third-party integrations.
![Design](file:///home/ehitimum/Downloads/Chat%20System%201%20(1).png)

### Stateless Services

Stateless services handle common features like login, signup, and user profiles. They can be implemented as monolithic or microservices and are accessed through a load balancer. Service discovery provides clients with a list of available chat servers.

### Stateful Service

The chat service allows clients to maintain persistent WebSocket connections for real-time messaging. Service discovery prevents server overload and ensures a seamless user experience.

### Third-Party Integration

Push notifications notify users about new messages, even when the app is inactive, enhancing user engagement.

## Scalability

Initially designed for a single server, scalability is important as the user base grows. Horizontal scaling by adding more servers handles the increasing number of concurrent connections.

## Storage

The data layer requires careful consideration. Generic data (user profiles, settings) is stored in relational databases with replication and sharding. Chat history, accessed in a specific pattern, is stored in key-value stores for scalability, low latency, and efficient random access.