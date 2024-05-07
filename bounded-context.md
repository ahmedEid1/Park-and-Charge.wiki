# Park and Charge Platform Bounded Contexts

| Bounded Context          | Focus                                                       | Domain Concepts                                         |
|--------------------------|------------------------------------------------------------|--------------------------------------------------------|
| **User Management**      | Managing all platform users and their details              | - **User**: Base entity with common attributes<br> - **Station Owner**: Specific to station owners<br> - **Car Owner**: Specific to car owners |
| **Charging Station Management** | Handling creation, modification, and management of charging stations | - **Charging Station**: Represents stations owned by owners<br> - **Availability**: Defines specific time slots when stations are available |
| **Booking**              | Searching and booking available charging stations          | - **Booking**: Represents reservation of a station<br> - **Availability**: Linked to booking for checking time intervals |
| **Payment**              | Managing payments and financial transactions               | - **Payment**: Records payment transactions for bookings |
| **Statistics and Analytics** | Analyzing station usage and providing insights to owners | - **Statistics**: Aggregates usage data to analyze booking frequency and revenue |

----
![image](uploads/ae6a54711dd69406499bd12b3fdc6562/image.png)