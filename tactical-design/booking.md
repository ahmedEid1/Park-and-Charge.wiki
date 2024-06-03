## Entities
**Booking** and **Availability** are the key entities in the Booking bounded context.

### Availability
- **Attributes**:
  - `ID`: Unique identifier for each freely selectable period
  - `StationID`: Identifier of the associated charging station
  - `StartTime`: Start of the freely selectable interval
  - `EndTime`: End of the interval
  - `PricePerHour`: Price charged for the interval

### Booking
- **Attributes**:
  - `ID`: Unique identifier for the booking
  - `UserID`: Identifier of the car owner who booked the station
  - `AvailabilityID`: Identifier of the availability that the booking is part of
  - `StartTime`: Start of the booked interval
  - `EndTime`: End of the booked interval
  - `Price`: Price charged for the booking

## Value Objects

- **ID**: Encapsulates unique identifiers
- **DateTime**: Represents the date and time values for `StartTime` and `EndTime` _(could be considered part of a domain-specific value object if additional behaviors are required)_
- **Money**: Encapsulates monetary values like `Price` and `PricePerHour`

## Aggregates
- **Availability** (Root):
  - Manages the life cycle of **Booking** created in an Availability
  - Ensures consistency within the boundary
  - Attributes: `ID`, `StationID`, `StartTime`, `EndTime`, `PricePerHour`, `BookingStatus`
  - Relationships: Manages **Booking** entities created in an Availability

## Services

- **BookingService**: Handles the entire process of creating a booking (validating, creation, and firing event)
  - Methods:
    - `bookChargingStation(userID, availabilityID, startTime, endTime)`: Orchestrates the booking process, ensuring that the selected time interval is available and then creates a **Booking** and the related events (payment).

## Repositories

- **AvailabilityRepository**: CRUD operations on **Availability** entities
- **BookingRepository**: CRUD operations on **Booking** entities

## Factories
No

----
![image](uploads/9ef8b11c6ddcdfa68164959a1556657b/image.png)