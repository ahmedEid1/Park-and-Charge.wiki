# Implementation
- [Technologies](./Technologies)

## Solution Architecture Description

### Microservices
- **Booking Service**: Manages booking operations.
- **Charging Station Service**: Handles charging station information and operations.
- **Payment Service**: Manages payment processing.
- **Statistics Service**: Processes statistical data.
- **User Management Service**: Manages user information, authentication, and authorization.

### Infrastructure Services
- **Config Server**: Centralized configuration management.
- **Eureka Server**: Service discovery and registration.
- **Gateway Server**: API Gateway routing client requests.
- **Keycloak**: Authentication and authorization.
- **PostgreSQL**: Database for persisting data.

### Frontend
- **Frontend Application**: Single-page application (SPA) interacting with backend services through the API Gateway.

### Containerization and Orchestration
- **Docker and Docker Compose**: Containerization and orchestration of services.

### Service Communication
Services communicate using Feign clients, which simplify HTTP requests between microservices.

- **Booking Service**:
  - **Availability Feign Client**: Checks availability with other services.
  - **Payment Feign Client**: Interacts with Payment Service for payment verification.
  - **Statistics Feign Client**: Sends booking data to Statistics Service.

- **User Management Service**:
  - **Payment Feign Client**: Handles user-related payment operations with Payment Service.

### Communication Flow
1. **Client Request**: Routed through the API Gateway.
2. **Service Interaction**: Gateway routes request to the appropriate service (e.g., Booking Service).
3. **Feign Client Calls**: Booking Service may call other services using Feign clients (e.g., to check availability or process payments).
4. **Service Response**: Responses from inter-service calls are processed within the initial service.
5. **Final Response**: Sent back to the frontend through the API Gateway.
---
[Back to Main Page](./Home)
