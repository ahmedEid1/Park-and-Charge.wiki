# Park and Charge Platform Context Map

## Bounded Contexts and Their Relationships

| Bounded Context                     | Context Mapping Pattern | Relationship Description                                           |
|--------------------------------------|-------------------------|--------------------------------------------------------------------|
| **User Management Context**         | Customer-Supplier       | Provides user data to the Booking Context for car owners.         |
| **Charging Station Management Context** | Shared Kernel         | Shares availability data with the Booking Context.                 |
| **Charging Station Management Context** | Conformist            | Provides usage data to the Statistics and Analytics Context.       |
| **Booking Context**                 | Anti-Corruption Layer   | Verifies station availability from the Charging Station Management Context without directly coupling to its model. |
| **Booking Context**                 | Customer-Supplier       | Sends confirmed booking data to the Payment Context for payment processing. |
| **Booking Context**                 | Conformist              | Provides booking statistics to the Statistics and Analytics Context. |

### Mapping
- **Shared Kernel**:
  - **Charging Station Management Context** and **Booking Context** both rely on a consistent `Availability` model to ensure accurate scheduling.

- **Customer-Supplier**:
  - The **User Management Context** provides user data to the **Booking Context**.
  - The **Booking Context** provides confirmed booking data to the **Payment Context**.

- **Conformist**:
  - The **Statistics and Analytics Context** uses booking and usage data directly from other contexts to provide meaningful analytics.

- **Anti-Corruption Layer**:
  - The **Booking Context** verifies station availability via an abstraction layer, protecting against tight coupling with the Charging Station Management Context.
----
![image](uploads/bb5759c0f15e507d260789dba1e7b96e/image.png)