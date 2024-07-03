# Park and Charge Platform Context Map

## Bounded Contexts and Their Relationships

### Context Mapping

#### User Management Context
- **Pattern**: Customer-Supplier
- **Description**: Supplies user data to the **Booking Context** and **Charging Station Management Context**.

#### Booking Context
- **Pattern**: Anti-Corruption Layer
- **Description**: Verifies station *availability* from the **Charging Station Management Context** *availability* without directly coupling to its model.

- **Pattern**: Customer-Supplier
- **Description**: Supplies booking data to the **Payment Context** for payment processing.

#### Statistics and Analytics Context
- **Pattern**: Conformist
- **Description**: Consumes and conforms to the data provided by the **Booking Context** and the **Charging Station Management Context** to provide meaningful analytics.

----
![image](uploads/a59ee854d6a5b4e99c6659397506dd60/image.png)