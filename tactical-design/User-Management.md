### User Management

the primary focus is on handling the creation, modification, and management of users within the platform.

#### Entities

1. **User**
   - Attributes:
     - `UserID`: Unique identifier for the user
     - `Name`: Full name of the user
     - `Email`: Contact email address
     - `Password`: Encrypted user password
     - `PaymentInfo`: Information for billing and payments
     - `Roles`: List of roles assigned to the user (Admin, StationOwner, CarOwner)

#### Value Objects

1. **PaymentInfo**
   - billing and payment details such as credit card information or bank account details

2. **Email**
   - a valid email address format

3. **Password**
   - password hashing and validation logic

4. **Role**
   - a role assigned to a user (Admin, StationOwner, CarOwner)

#### Aggregates

1. **User (Root)**
   - Manages the lifecycle of the user entities

#### Services

1. **UserService**
   - Handles the creation, modification, and deletion of users and their roles
   - Methods:
     - `createUser(name, email, password, paymentInfo?)`: Registers a new user
     - `updateUser(userID, name, email, password, paymentInfo?)`: Modifies details of an existing user
     - `deleteUser(userID)`: Deletes a user
     - `assignRole(userID, role)`: Assigns a role to a user (Admin, StationOwner, CarOwner)
     - `removeRole(userID, role)`: Removes a role from a user

#### Repositories

1. **UserRepository**
   - CRUD operations for User entities
   - Methods:
     - `save(user)`: Persists a user
     - `findById(userID)`: Finds a user by its ID
     - `findByEmail(email)`: Finds a user by their email
     - `deleteById(userID)`: Deletes a user by its ID

#### Factories

1. **UserFactory**
no
---
## Diagram
![image](uploads/c4e4934827c0986c85daf7f89b32f76d/image.png)