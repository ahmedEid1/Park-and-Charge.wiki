# Domain Concepts  (*Lab Assignment 2, Task 2.2*)

## Entities

### User
- **Attributes**: Id, Name, Email, Roles
- **Description**: can be an Admin, Station Owner, Car Owner, or can be a combination of them. different roles allows the user to perform different operation


### Charging Station
- **Attributes**: StationID, OwnerID, Location, List of Availabilities, and Current status
- **Description**: Physical locations equipped with charging equipment for electric vehicles, owned by station owners and offered for defined time periods with selected prices to booked by car owners.

### Availability
- **Attributes**: Id, Time Period, Cost Per Hour, List of Bookings, and Status.
- **Description**: describe a time period in which the station is available to be booked by a specific price.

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