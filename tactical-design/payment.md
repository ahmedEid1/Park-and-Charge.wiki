## Entities

### CreditEntry
- **Attributes**:
  - `ID` (CreditEntryId): Unique identifier for the credit entry
  - `CarOwnerId` (CarOwnerId): Identifier of the car owner
  - `TotalAmount` (Money): Total amount of the credit entry

- **Methods**:
  - `addCreditAmount(Money creditAmount)`: Adds a specified amount to the total amount
  - `subtractCreditAmount(Money creditAmount)`: Subtracts a specified amount from the total amount
  - `getCarOwnerId()`: Returns the car owner ID
  - `getTotalAmount()`: Returns the total amount
  - `setTotalAmount(Money amount)`: Sets the total amount

### Payment
- **Attributes**:
  - `ID` (PaymentId): Unique identifier for the payment
  - `BookingId` (BookingId): Identifier of the related booking
  - `CarOwnerId` (CarOwnerId): Identifier of the car owner
  - `Amount` (Money): Amount of the payment
  - `CreatedAt` (ZonedDateTime): Creation timestamp
  - `UpdatedAt` (ZonedDateTime): Last updated timestamp
  - `Status` (PaymentStatus): Status of the payment (e.g., PENDING, PAID, CANCELLED, FAILED)

- **Methods**:
  - `pay()`: Marks the payment as paid and updates the timestamp
  - `cancel()`: Marks the payment as cancelled and updates the timestamp
  - `fail()`: Marks the payment as failed and updates the timestamp
  - `getBookingId()`: Returns the booking ID
  - `getCarOwnerId()`: Returns the car owner ID
  - `getAmount()`: Returns the payment amount
  - `getStatus()`: Returns the payment status
  - `getCreatedAt()`: Returns the creation timestamp
  - `getUpdatedAt()`: Returns the last updated timestamp

## Value Objects

### CreditEntryId
- **Attributes**:
  - `ID` (String): Unique identifier for a credit entry, generated using UUID

### PaymentId
- **Attributes**:
  - `ID` (String): Unique identifier for a payment, generated using UUID

### Other Value Objects
- **CarOwnerId**: Represents the car owner identifier
- **BookingId**: Represents the booking identifier
- **Money**: Represents monetary values
- **PaymentStatus**: Represents the status of the payment (e.g., PENDING, PAID, CANCELLED, FAILED)

## Aggregates

### Payment (Root)
- Manages the life cycle of payment entities
- Ensures consistency within the boundary
- **Attributes**:
  - `ID` (PaymentId): Unique identifier for the payment
  - `BookingId` (BookingId): Identifier of the related booking
  - `CarOwnerId` (CarOwnerId): Identifier of the car owner
  - `Amount` (Money): Amount of the payment
  - `CreatedAt` (ZonedDateTime): Creation timestamp
  - `UpdatedAt` (ZonedDateTime): Last updated timestamp
  - `Status` (PaymentStatus): Status of the payment (e.g., PENDING, PAID, CANCELLED, FAILED)
- **Methods**:
  - `pay()`: Marks the payment as paid and updates the timestamp
  - `cancel()`: Marks the payment as cancelled and updates the timestamp
  - `fail()`: Marks the payment as failed and updates the timestamp
  - `getBookingId()`: Returns the booking ID
  - `getCarOwnerId()`: Returns the car owner ID
  - `getAmount()`: Returns the payment amount
  - `getStatus()`: Returns the payment status
  - `getCreatedAt()`: Returns the creation timestamp
  - `getUpdatedAt()`: Returns the last updated timestamp

## Services

### PaymentDomainService
- **Methods**:
  - `createPayment(CarOwnerId carOwnerId, BookingId bookingId, Money amount)`: Creates a new payment
  - `pay(Payment payment, CreditEntry creditEntry)`: Marks the payment as paid and updates the credit entry
  - `cancel(Payment payment, CreditEntry creditEntry)`: Cancels the payment and updates the credit entry

## Repositories

### PaymentRepository
- CRUD operations on **Payment** entities
- **Methods**:
  - `save(Payment payment)`: Saves a new payment
  - `findById(String paymentId)`: Finds a payment by ID
  - `update(Payment payment)`: Updates an existing payment
---
![image](uploads/7883eb2b4aed459972838e9df18070dc/image.png)