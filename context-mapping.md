# Park and Charge Platform Context Map

## Bounded Contexts and Their Relationships

| Bounded Context                     | Context Mapping Pattern | Relationship Description                                           |
|--------------------------------------|-------------------------|--------------------------------------------------------------------|
| **User Management Context**         | Customer-Supplier       | Supply user data to the **Booking Context** and **Charging Station Management Context**.         |
| **Booking Context**                 | Anti-Corruption Layer   | Verifies station _availability_ from the **Charging Station Management Context**  _availability_ without directly coupling to its model. |
| **Booking Context**                 | Customer-Supplier       | Supply booking data to the ***Payment Context** for payment processing. |
| **Statistics and Analytics Context**               | Conformist             |consumes and conforms to the data provided by the **Booking Context**  and the **Charging Station Management Context** to provide meaningful analytics.
----
![image](uploads/a59ee854d6a5b4e99c6659397506dd60/image.png)