## Entities
**ChargingStation**, **Availability**, and **Booking** are the key entities in the Charging Station bounded context.

### ChargingStation
- **Attributes**:
  - `ID` (ChargingStationId): Unique identifier for the charging station
  - `Name` (String): Name of the charging station
  - `OwnerID` (ChargingStationOwnerId): Identifier of the owner of the charging station
  - `Location` (Location): Location details of the charging station
  - `Availabilities` (List<Availability>): List of available time periods for the charging station

### Availability
- **Attributes**:
  - `ID` (AvailabilityId): Unique identifier for each freely selectable period
  - `TimePeriod` (TimePeriod): Time period indicating the start and end of the freely selectable interval
  - `CostPerHour` (Money): Price charged per hour for the interval
  - `Bookings` (List<Booking>): List of bookings within this availability period

### Booking
- **Attributes**:
  - `ID` (BookingId): Unique identifier for the booking
  - `TimePeriod` (TimePeriod): Time period indicating the start and end of the booked interval

## Value Objects

- **ID**: Encapsulates unique identifiers
  - Types: `ChargingStationId`, `AvailabilityId`, `BookingId`, `ChargingStationOwnerId`
- **TimePeriod**: Represents the time period values for `StartTime` and `EndTime` and handles overlaps
  - Attributes:
    - `StartTime` (LocalDateTime): Start time of the period
    - `EndTime` (LocalDateTime): End time of the period
- **Money**: Encapsulates monetary values like `Cost` and `CostPerHour`
  - Attributes:
    - `Amount` (BigDecimal): The monetary amount
    - `Currency` (String): The currency code (e.g., USD, EUR)
- **Location**: Encapsulates the location details of the charging station
  - Attributes:
    - `Latitude` (Double): Latitude coordinate
    - `Longitude` (Double): Longitude coordinate
    - `Address` (String): Address details

## Aggregates
- **ChargingStation** (Root):
  - Manages the life cycle of **Availability** and **Booking** within the charging station
  - Ensures consistency within the boundary
  - Attributes: `ID` (ChargingStationId), `Name` (String), `OwnerID` (ChargingStationOwnerId), `Location` (Location), `Availabilities` (List<Availability>)
  - Relationships: Manages **Availability** and **Booking** entities within the charging station
  - Methods:
    - `addAvailability(Availability availability)`: Adds a new availability period to the charging station

## Services

- **ChargingStationService**: Handles the processes related to managing charging stations
  - Methods:
    - `addAvailability(Availability availability)`: Adds a new availability period to the charging station

## Repositories

- **ChargingStationRepository**: CRUD operations on **ChargingStation** entities
- **AvailabilityRepository**: CRUD operations on **Availability** entities
- **BookingRepository**: CRUD operations on **Booking** entities

## Factories
No

---
## Diagram
![image](uploads/8ce5f511e66a13af090c477a2c078593/image.png)