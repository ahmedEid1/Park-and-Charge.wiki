## Entities

### CreditEntry
- **Attributes**:
  - `ID` (CreditEntryId): Unique identifier for the credit entry
  - `CarOwnerId` (CarOwnerId): the owner of the credit
  - `Amount` (BigDecimal): Amount of the credit entry

### Payment
- **Attributes**:
  - `ID` (String): Unique identifier for the payment
  - `UserId` (String): Identifier of the user making the payment
  - `OrderId` (String): Identifier of the order related to the payment
  - `Status` (String): Status of the payment (e.g., completed, pending)
  - `Created At` (LocalDateTime): Creation Time
  - `Update At` (LocalDateTime): Update Time
  - `Amount` (Double): Amount of the payment

## Value Objects

### CreditEntryId
- **Attributes**:
  - `ID` (String): Unique identifier for a credit entry, generated using UUID

## Aggregates

### Payment (Root)
- Manages the life cycle of payment entities
- Ensures consistency within the boundary


## Services

### PaymentService
- Handles the processes related to managing payments
- **Methods**:
  - `createPayment(Payment payment)`: Creates a new payment
  - `completePayment(Payment payment)`: Complete a new payment
  - `cancellPayment(Payment payment)`: Cancell a new payment

## Repositories

### PaymentRepository
- CRUD operations on **Payment** entities
- **Methods**:
  - `save(Payment payment)`: Saves a new payment
  - `findById(String paymentId)`: Finds a payment by ID
---
![image](uploads/3f725cde4738d7148fc8bda2194a7337/image.png)