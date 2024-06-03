### Charging Station Management

the primary focus is on handling the creation, modification, and management of charging stations and their Availabilities.

#### Entities

1. **Charging Station**
   - Attributes:
     - `ID`: Unique identifier for the charging station
     - `OwnerID`: Identifier of the station owner
     - `Location`: Physical location of the charging station
     - `Capacity`: Maximum number of vehicles that can charge simultaneously

2. **Availability**
   - Attributes:
     - `ID`: Unique identifier for each freely selectable period
     - `StationID`: Identifier of the associated charging station
     - `StartTime`: Start of the freely selectable interval
     - `EndTime`: End of the interval
     - `PricePerInterval`: Price charged for the interval
     - `Bookings`: List of bookings-ids associated with the charging station

#### Value Objects

1. **Location**
   - latitude, longitude, and address

2. **Capacity**
   - maximum number of vehicles that can charge simultaneously

3. **DateTime**
   - the start and end times for availability intervals

4. **Money**
   - the currency and amount charged for an interval

5. **Id**
   - unique identifier

#### Aggregates

1. **Charging Station (Root)**
   - Relationships: Manages `Availability` entities associated with a Charging Station

2. **Availability (Part)**
   - Managed by the Charging Station aggregate root

#### Services

1. **ChargingStationService**
   - Handles the creation, modification, and deletion of charging stations, and availabilities

   - Methods:
     - `createChargingStation(ownerID, location, capacity)`
     - `updateChargingStation(stationID, location, capacity)`
     - `deleteChargingStation(stationID)`: Deletes a charging station
     - `addAvailability(stationID, startTime, endTime, pricePerInterval)`
     - `updateAvailability(availabilityID, startTime, endTime, pricePerInterval)`
     - `deleteAvailability(availabilityID)`

#### Repositories

1. **ChargingStationRepository**
   - CRUD operations for Charging Station entities
   - Methods:
     - `save(chargingStation)`
     - `findById(stationID)`
     - `deleteById(stationID)`

2. **AvailabilityRepository**
   - CRUD operations for Availability entities
   - Methods:
     - `save(availability)`
     - `findById(availabilityID)`
     - `findByStationId(stationID)`: Finds all availability periods for a given charging station
     - `deleteById(availabilityID)`

#### Factories
no

---
## Diagram
![image](uploads/7c56e080375491dba1d507f3bad8cdfc/image.png)