# Domain Concepts  (*Lab Assignment 2, Task 2.2*)

This section provides an overview of the key domain concepts within the Park and Charge Platform, aligned with the Domain-Driven Design (DDD) principles. The UML diagram illustrates the entities, their attributes, and the relationships between them.

## Entities

### Station Owner
- **Attributes**: OwnerID, Name, Email, Password, PaymentInfo
- **Description**: Represents the proprietors of charging stations. They manage station details and bookings, and have access to usage statistics and financial transactions.

### Car Owner
- **Attributes**: UserID, Name, Email, Password, PaymentInfo
- **Description**: Represents the users who own electric vehicles and are looking to book charging stations. They can search, book, and make payments for charging stations.

### Charging Station
- **Attributes**: StationID, OwnerID, Location, Capacity, AvailabilityStatus
- **Description**: Physical locations equipped with charging equipment for electric vehicles, owned by station owners and available for bookings by car owners.

### Booking
- **Attributes**: BookingID, UserID, StationID, StartTime, EndTime, Price
- **Description**: The action of reserving a charging station for a specified time at a certain price, made by car owners.

### Payment
- **Attributes**: PaymentID, BookingID, Amount, PaymentDate
- **Description**: Financial transactions corresponding to bookings made by car owners.

## Relationships

- **Station Owner to Charging Station**: A station owner can manage multiple charging stations, reflected by a one-to-many relationship.
- **Car Owner to Booking**: Car owners can have multiple bookings, making this a one-to-many relationship.
- **Charging Station to Booking**: Each charging station can have multiple bookings at different times, hence a one-to-many relationship.
- **Booking to Payment**: Each booking results in one payment, establishing a one-to-one relationship.

## UML Domain Model

Below is the UML domain model which visualizes the entities and their relationships.

![diagram__2_](uploads/d47d0b5c1b84a848301cad254c3a4d0e/diagram__2_.png)

## Concept Descriptions

### Charging Station
- **Role in Application**: The fundamental entity that provides the service for which the platform is built, acting as the cornerstone for all transactions and interactions within the application.

### Booking
- **Role in Application**: The critical process that organizes the use of charging stations, avoiding scheduling conflicts and ensuring an orderly operation of services provided by the platform.

---
[Back to Main Page](./Home)

