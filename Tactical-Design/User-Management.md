## Entities
**User** is the key entity in the User Management bounded context.

### User
- **Attributes**:
  - `ID` (UserId): Unique identifier for the user
  - `Name` (Name): Name of the user
  - `Email` (Email): Email address of the user
  - `Roles` (List<UserRole>): List of roles assigned to the user

## Value Objects

- **ID**: Encapsulates unique identifiers
  - Types: `UserId`
- **Name**: Represents the name of the user
  - Attributes:
    - `FirstName` (String): First name of the user
    - `LastName` (String): Last name of the user
- **Email**: Represents the email address of the user
  - Attributes:
    - `EmailAddress` (String): The email address
- **UserRole**: Represents the role assigned to the user
  - Attributes:
    - `RoleName` (String): The name of the role

## Aggregates
- **User** (Root):
  - Manages the life cycle of **User** within the user management context
  - Ensures consistency within the boundary
  - Attributes: `ID` (UserId), `Name` (Name), `Email` (Email), `Roles` (List<UserRole>)
  - Methods:
    - `update(Name name, Email email, List<UserRole> roles)`: Updates the user's details
    - `addRole(UserRole role)`: Adds a new role to the user
    - `removeRole(UserRole role)`: Removes a role from the user
    - `setRoles(List<UserRole> roles)`: Sets the roles for the user

## Services

- **UserService**: Handles the processes related to managing users
  - Methods:
    - `createUser(Name name, Email email, List<UserRole> roles)`: Creates a new user
    - `updateUser(UserId userId, Name name, Email email, List<UserRole> roles)`: Updates an existing user's details

## Repositories

- **UserRepository**: CRUD operations on **User** entities

## Factories
No
---
## Diagram
![image](uploads/78963e7f1001e628f1086139e59ae445/image.png)