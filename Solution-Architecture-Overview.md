
## Solution Architecture Overview 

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
  - **Availability Client**: get an availability a sync new booking to it.
  - **Payment Client**: Interacts with Payment Service for payment verification.
  - **Statistics Client**: Sends booking data to Statistics Service.

- **User Management Service**:
  - **Payment Client**: Create the Credit Entry when the user is created.

### Communication Flow
1. **Client Request**: Routed through the API Gateway.
2. **Service Interaction**: Gateway routes request to the appropriate service (e.g., Booking Service).
3. **Feign Client Calls**: Booking Service may call other services using Feign clients (e.g., to check availability or process payments).
4. **Service Response**: Responses from inter-service calls are processed within the initial service.
5. **Final Response**: Sent back to the frontend through the API Gateway.