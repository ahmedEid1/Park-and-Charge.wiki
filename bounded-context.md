# Park and Charge Platform Bounded Contexts

### Bounded Contexts

#### User Management
- **Focus**: Managing all platform users and their details
- **Domain Concepts**:
  - **User**: Base entity with common attributes
  - **Station Owner**: Specific to station owners
  - **Car Owner**: Specific to car owners

#### Charging Station Management
- **Focus**: Handling creation, modification, and management of charging stations
- **Domain Concepts**:
  - **Charging Station**: Represents stations owned by owners
  - **Availability**: Defines specific time slots when stations are available

#### Booking
- **Focus**: Searching and booking available charging stations
- **Domain Concepts**:
  - **Booking**: Represents reservation of a station
  - **Availability**: Linked to booking for checking time intervals

#### Payment
- **Focus**: Managing payments and financial transactions
- **Domain Concepts**:
  - **Payment**: Records payment transactions for bookings

#### Statistics and Analytics
- **Focus**: Analyzing station usage and providing insights to owners

----
![image](uploads/ae6a54711dd69406499bd12b3fdc6562/image.png)