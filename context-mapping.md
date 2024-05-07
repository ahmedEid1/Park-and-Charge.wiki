# Park and Charge Platform Context Map

## Bounded Contexts and Their Relationships

| Bounded Context                     | Context Mapping Pattern | Relationship Description                                           |
|--------------------------------------|-------------------------|--------------------------------------------------------------------|
| **User Management Context**         | Customer-Supplier       | Provides user data to the Booking Context for car owners.         |
| **Booking Context**                 | Anti-Corruption Layer   | Verifies station availability from the Charging Station Management Context without directly coupling to its model. |
| **Booking Context**                 | Customer-Supplier       | Sends confirmed booking data to the Payment Context for payment processing. |
| Statistics and Analytics Context               | Conformist              | Provides booking statistics to the Statistics and Analytics Context. | uses booking and usage data directly from **Booking Context**  and **Charging Station Management Context** to provide meaningful analytics.

### Mapping

- **Customer-Supplier**:
  - The **User Management Context** provides user data to the **Booking Context**.
  - The **Booking Context** provides confirmed booking data to the **Payment Context**.

- **Conformist**:
  - The **Statistics and Analytics Context** uses booking and usage data directly from other contexts to provide meaningful analytics.

- **Anti-Corruption Layer**:
  - The **Booking Context** verifies station availability via an abstraction layer, protecting against tight coupling with the Charging Station Management Context.
----
![image](uploads/8373e5573d77d0266edd7add67eab185/image.png)