
# Service Structure Overview

## Domain (Domain-core, Application Service)

### Domain-core
Contains the core business logic, entities, value objects, and domain services.

- **Entities**: Represent the main business objects with identity.
- **Value Objects**: Immutable objects distinguished only by their properties.
- **Domain Services**: Contain domain-specific logic.
- **Exceptions**: Custom exceptions for domain-specific errors.

### Application Service
Mediates between the domain core and other layers, orchestrating business logic.

- **DTOs (Data Transfer Objects)**: Transfer data between layers.
- **Input Ports (Service Interfaces)**: Define operations the application service can perform.
- **Output Ports (Repository Interfaces)**: Define operations for persisting and retrieving domain objects.

## Application
Handles user requests and processes application-specific logic.

- **Controllers**: Receive and handle HTTP requests.

## Data Access
Implements data persistence and retrieval logic.

- **Repositories**: Concrete implementations of repository interfaces.
- **Entities**: Data models that map to database tables.
- **Mappers**: Convert between domain models and data models (Entities).

## Container
Manages infrastructure setup, including configuration, dependency injection, and bootstrapping.

- **Configuration**: Configures the application.
- **Bootstrapping**: Starts the application.
-------------
### Design Principles

- **Separation of Concerns**: Each layer has a distinct responsibility, promoting cleaner and more maintainable code.
- **Hexagonal Architecture**: Ports and adapters make the application easily testable and maintainable, facilitating the replacement or updating of external systems without affecting core business logic.
- **Domain-Driven Design**: Focus on domain entities, value objects, and domain services to accurately represent core business logic and isolate it from infrastructural concerns.
- **Scalability and Flexibility**: Modular structure allows for independent development, testing, and deployment, which is crucial for microservices-based architectures.
---