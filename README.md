The API Gateway acts as the single entry point into the Windward microservices ecosystem.
It provides intelligent request routing, authentication delegation, and load balancing, ensuring secure and efficient cross-service communication.

🚀 Features

Centralized Routing → Directs incoming requests to the appropriate microservice (Auth, Product, Notification).

Authentication Delegation → Validates OAuth2/JWT tokens before forwarding requests.

Service Discovery Integration → Works with Eureka Server to resolve service locations dynamically, eliminating DNS lookups.

Load Balancing → Distributes traffic across multiple instances of a microservice.

Cross-cutting Concerns → Provides a place to apply logging, rate-limiting, and security policies globally.

🛠️ Tech Stack

Spring Cloud Gateway

Spring Security (OAuth2 Resource Server)

Spring Cloud Netflix Eureka Client

Spring Boot
