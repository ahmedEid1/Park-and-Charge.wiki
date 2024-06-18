# Park and Charge Platform Domain Model


## Domain Concepts - (*Lab Assignment 2, Task 2.2*)
- [Domain Concepts](./domain concepts)

## Strategic Design - Lab Assignment 4
- [Domain Model](./domain model)
- [Bounded Context](./bounded context)
- [Context Mapping](./context mapping)

## Tactical Design - Lab Assignment 5, Task 1
- [Booking](./tactical-design/booking)
- [Charging Station Management](./tactical-design/Charging Station Management)
- [User Management](./tactical-design/User Management)

___________

# Domain Concepts  (*Lab Assignment 2, Task 2.2*)

This section provides an overview of the key domain concepts within the Park and Charge Platform, aligned with the Domain-Driven Design (DDD) principles. The UML diagram illustrates the entities, their attributes, and the relationships between them.

## Entities

### Station Owner
- **Attributes**: OwnerID, Name, Email, Password, PaymentInfo
- **Description**: They manage station details and bookings, and have access to usage statistics and financial transactions.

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

### User
- **Attributes**: 
  - `UserID`: Unique identifier for the user
  - `Name`: Full name of the user
  - `Email`: Contact email address
  - `Password`: Encrypted user password
  - `PaymentInfo`: Information for billing and payments

### Station Owner (inherits from User)
- **Additional Attributes**: 
  - `OwnerID`: Unique identifier for the station owner

### Car Owner (inherits from User)
- **Additional Attributes**: 
  - `CarOwnerID`: Unique identifier for the car owner

### Charging Station
- **Attributes**: 
  - `StationID`: Unique identifier for the charging station
  - `OwnerID`: Associated station owner's identifier
  - `Location`: Physical location of the charging station
  - `Capacity`: Maximum number of vehicles that can charge simultaneously
  - `AvailabilityStatus`: Indicates whether the station is generally available or in use
  - `Availability`: List of freely selectable time intervals offered by the station owner

### Availability
- **Attributes**: 
  - `AvailabilityID`: Unique identifier for each freely selectable period
  - `StationID`: Identifier of the associated charging station
  - `StartTime`: Start of the freely selectable interval
  - `EndTime`: End of the interval
  - `PricePerInterval`: Price charged for the interval
  - `BookingStatus`: Indicates if the interval is booked or available

### Booking
- **Attributes**: 
  - `BookingID`: Unique identifier for the booking
  - `UserID`: Identifier of the car owner who booked the station
  - `StationID`: Identifier of the reserved charging station
  - `StartTime`: Start of the booked interval
  - `EndTime`: End of the booked interval
  - `Price`: Price charged for the booking

### Payment
- **Attributes**: 
  - `PaymentID`: Unique identifier for the payment transaction
  - `BookingID`: Identifier of the related booking
  - `Amount`: Amount paid for the booking
  - `PaymentDate`: Date of the transaction

### Statistics
- **Attributes**: 
  - `StationID`: Identifier of the associated charging station
  - `BookingCount`: Number of bookings made for this station
  - `TotalRevenue`: Total revenue generated by the station

## Relationships
1. **User to Station Owner / Car Owner**: A user can be a station owner, car owner, or both.
2. **Station Owner to Charging Station**: One station owner can manage multiple charging stations.
3. **Charging Station to Availability**: A charging station can have multiple available time intervals, each with different pricing.
4. **Availability to Booking**: Each availability interval can either remain available or result in one or more booking.
5. **Charging Station to Booking**: A charging station can have multiple bookings over different time intervals.
6. **Car Owner to Booking**: A car owner can have multiple bookings.
7. **Booking to Payment**: Each booking results in one payment.
----
![image](uploads/e690f7f0a5ef1ee79bb9c6d5c4c671e1/image.png)