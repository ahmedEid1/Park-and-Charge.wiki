## Entities
**Booking** and **Availability** are the key entities in the Booking bounded context.

### Availability
- **Attributes**:
  - `ID` (AvailabilityId): Unique identifier for each freely selectable period
  - `ChargingStationID` (ChargingStationId): Identifier of the associated charging station
  - `TimePeriod` (TimePeriod): Time period indicating the start and end of the freely selectable interval
  - `CostPerHour` (Money): Price charged per hour for the interval
  - `Bookings` (List<TimePeriod>): List of time periods already booked

### Booking
- **Attributes**:
  - `ID` (BookingId): Unique identifier for the booking
  - `AvailabilityID` (AvailabilityId): Identifier of the availability that the booking is part of
  - `TimePeriod` (TimePeriod): Time period indicating the start and end of the booked interval
  - `Cost` (Money): Price charged for the booking
  - `CarOwnerID` (CarOwnerId): Identifier of the car owner who booked the station
  - `Status` (BookingStatus): Status of the booking (e.g., PENDING, CONFIRMED, CANCELLED)

## Value Objects

- **ID**: Encapsulates unique identifiers
  - Types: `AvailabilityId`, `BookingId`, `ChargingStationId`, `CarOwnerId`
- **TimePeriod**: Represents the time period values for `StartTime` and `EndTime` and handles overlaps
  - Attributes:
    - `StartTime` (DateTime): Start time of the period
    - `EndTime` (DateTime): End time of the period
- **Money**: Encapsulates monetary values like `Cost` and `CostPerHour`
  - Attributes:
    - `Amount` (BigDecimal): The monetary amount

## Aggregates
- **Availability** (Root):
  - Manages the life cycle of **Booking** created in an Availability
  - Ensures consistency within the boundary
  - Attributes: `ID` (AvailabilityId), `ChargingStationID` (ChargingStationId), `TimePeriod` (TimePeriod), `CostPerHour` (Money), `Bookings` (List<TimePeriod>)
  - Relationships: Manages **Booking** entities created in an Availability
  - Methods: 
    - `isTimePeriodAvailable(TimePeriod period)`: Checks if the period is available
    - `calculateCostForPeriod(TimePeriod period)`: Calculates the cost for the given period

## Services

- **BookingService**: Handles the entire process of creating a booking (validating, creation, and firing event)
  - Methods:
    - `bookChargingStation(userID (CarOwnerId), availabilityID (AvailabilityId), startTime (DateTime), endTime (DateTime))`: Orchestrates the booking process, ensuring that the selected time interval is available and then creates a **Booking** and the related events (payment).

## Repositories

- **AvailabilityRepository**: CRUD operations on **Availability** entities
- **BookingRepository**: CRUD operations on **Booking** entities

## Factories
No

----
![image](uploads/5ec4a9575818d2dd9e2ed3564b88d926/image.png)