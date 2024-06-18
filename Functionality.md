
## Contents
- [Functional Requirements](./Functional Requirements)
- [Business Domain](./Business-Domain)




# Functional Requirements (*Lab Assignment 2, Task 2.1*)

This section outlines the specific functionalities implemented in the application.

- **Function 1**: **User Registration**
  - **Description**: Allows new users to register by providing necessary details including name, contact information, and payment details. Essential for user identification and transaction management.
  - **Priority**: High
  - **Actors**: New users
  - **Purpose**: Ensures that all users are properly authenticated and able to engage securely with the platform's services, and distingue between different types of users.

- **Function 2**: **Charging Station Management**
  - **Description**: Enables users to create, modify, view, and delete information about their charging stations. This includes details such as location, capacity, price, and availability.
  - **Priority**: High
  - **Actors**: Charging station owners
  - **Purpose**: Allows station owners to effectively manage their resources and ensure accurate data is available to potential users.

- **Function 3**: **Charging Station Status Viewing**
  - **Description**: Owners can check the current status (in use or not) of their charging stations at any time to manage and monitor usage.
  - **Priority**: Medium
  - **Actors**: Charging station owners
  - **Purpose**: Provides real-time status updates to station owners, enhancing their ability to control and manage their stations.

- **Function 4**: **Offer Charging Station**
  - **Description**: Owners can offer their charging stations for use at a freely selectable time interval and amount of money.
  - **Priority**: High
  - **Actors**: Charging station owners
  - **Purpose**: Facilitates commercializing private charging infrastructure, increasing accessibility for electric vehicle owners.

- **Function 5**: **Search for Available Charging Stations**
  - **Description**: Users can search for available charging stations by specifying a time interval and location. This functionality supports efficient booking.
  - **Priority**: High
  - **Actors**: Electric car owners
  - **Purpose**: Enhances user experience by simplifying the process of finding and booking a charging station.

- **Function 6**: **Book Charging Station**
  - **Description**: Users can book available charging stations for a specified time interval, during which the station will not be available to others.
  - **Priority**: High
  - **Actors**: Electric car owners
  - **Purpose**: Ensures the reservation and exclusive use of a charging station once booked, preventing double bookings.

- **Function 7**: **Usage Statistics**
  - **Description**: Provide statistics on charging station usage, including how often each station was booked and at what price.
  - **Priority**: Low
  - **Actors**: Charging station owners
  - **Purpose**: Offers valuable insights to station owners regarding their stations' usage patterns and profitability.

- **Function 8**: **Cancel In-Progress Charging**
  - **Description**: Owners can cancel a charging process that is currently in progress. This feature needs strict controls to avoid misuse.
  - **Priority**: Medium
  - **Actors**: Charging station owners
  - **Purpose**: Provides emergency control to station owners to manage ongoing operations effectively.

- **Function 9**: **Display Charging Stations on Map**
  - **Description**: Visually display the location of free charging stations on a map to help users find stations conveniently.
  - **Priority**: Medium
  - **Actors**: All users
  - **Purpose**: Enhances navigability and usability of the platform by visually integrating geographical data.

---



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

