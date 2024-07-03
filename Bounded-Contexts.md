# Bounded Contexts - Lab Assignment 4, Task 1

### Bounded Contexts

#### User Management
- **Focus**: Managing all platform users and their details
- **Domain Concepts**:
  - **User**: a User has different roles (Car Owner, Station Owner, and admin)


#### Charging Station Management
- **Focus**: Handling creation, modification, and management of charging stations and their availabilities
- **Domain Concepts**:
  - **Charging Station**: has multiple  Availabilities.
  - **Availability**: A Time Slot in which the station can be booked, has multiple bookings.
  - **Booking**: a time slot in an Availability that have been blocked by a car owner.

#### Booking
- **Focus**: booking available charging stations
- **Domain Concepts**:
  - **Booking**: Represents reservation of a station
  - **Availability**: The Available Time Period of which the booking time slot has been selected

#### Payment
- **Focus**: Managing payments and financial transactions
- **Domain Concepts**:
  - **Payment**: Records payment transactions for a booking
  - **Credit Entry**: Represent the a User Credit Card, that you can deposit or withdraw from 

#### Statistics
- **Focus**: Analyzing station usage and providing insights to owners
- **Domain Concepts**:
  - **Statistic**: Records The booking count and total revenue of a station

----
![image](uploads/6fbeae18aeb8a7f616febbd891574ab0/image.png)