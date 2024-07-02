# Functional Requirements (*Lab Assignment 2, Task 2.1*)

This section outlines the specific functionalities implemented in the application.

- **Function 1**: **User Registration**
  - **Description**: Allows new users to register by providing necessary details including name, email and any other necessary information. Essential for user identification and transaction management.
  - **Priority**: High
  - **Actors**: New users
  - **Purpose**: Ensures that all users are properly authenticated and able to engage securely with the platform's services, and distingue between different types of users.

- **Function 2**: **Charging Station Management**
  - **Description**: Enables users to create, modify, view, and delete information about their charging stations. This includes details such as name, location, and different availabilities time periods.
  - **Priority**: High
  - **Actors**: Charging station owners
  - **Purpose**: Allows station owners to effectively manage their resources and ensure accurate data is available to potential users.

- **Function 3**: **Charging Station Status Viewing**
  - **Description**: Owners can check the current status (in use or not) of their charging stations at any time to manage and monitor usage.
  - **Priority**: Medium
  - **Actors**: Charging station owners
  - **Purpose**: allow the station owner to know the current status of his/her station, enhancing their ability to control and manage their stations.

- **Function 4**: **Offer Charging Station**
  - **Description**: Owners can offer their charging stations for use at a freely selectable time interval and amount of money.
  - **Priority**: High
  - **Actors**: Charging station owners
  - **Purpose**: Facilitates the commercialization of private charging infrastructure, increasing accessibility for electric vehicle owners.

- **Function 5**: **Search for Available Charging Stations**
  - **Description**: Users can search for available charging stations by specifying a time interval and location and radius. This functionality supports efficient booking.
  - **Priority**: High
  - **Actors**: Electric car owners
  - **Purpose**: Enhances user experience by simplifying the process of finding and booking a charging station.

- **Function 6**: **Book Charging Station**
  - **Description**: Users can book available charging stations for a specified time interval, during which the station will not be available to others.
  - **Priority**: High
  - **Actors**: Electric car owners
  - **Purpose**: Ensures the reservation and exclusive use of a charging station once booked, preventing double bookings.

- **Function 7**: **Usage Statistics**
  - **Description**: Provide statistics on the usage of charging stations, including how much a station was booked and its total revenue.
  - **Priority**: Low
  - **Actors**: Charging station owners
  - **Purpose**: Offers valuable insights to station owners regarding the usage and profitability of their stations.

- **Function 8**: **Cancel In-Progress Charging**
  - **Description**: Owners can cancel a charging process that is currently in progress. This feature needs strict controls to avoid misuse. if the booking was confirmed and paid, the money should be fully refund.
  - **Priority**: Medium
  - **Actors**: Charging station owners
  - **Purpose**: Provides emergency control to station owners to manage ongoing operations effectively.

- **Function 9**: **Display Charging Stations on Map**
  - **Description**: Visually display the location of free charging stations on a map to help users find stations conveniently.
  - **Priority**: Medium
  - **Actors**: All users
  - **Purpose**: Enhances navigability and usability of the platform by visually integrating geographical data.

---

[Back to Main Page](./Home)
