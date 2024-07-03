# Context Map - Lab Assignment 4, Task 2

#### User Management Context
- **Pattern**: Customer-Supplier _**(Only exists for payment mock, will not be there if we are using a real payment gateway)**_
   - **Description**: calls the "`Payment Context`" when a user is created a credit entry for the user
     - Customer: User Management Context
     - Supplier: Payment Context

#### Booking Context
- **Pattern**: Anti-Corruption Layer
   - **Description**: Get the Availability from the `Charging Station Context` and then map it to the 
      Availability entity of the Booking Context.

- **Pattern**: Customer-Supplier
   
    - **Description**: the `Charging Station Context` to sync (add/remove) bookings for an 
           availability.
     - Customer: Booking  Context
     - Supplier: Charging Station Context

- **Pattern:** Customer-Supplier  
    - **Description:** The `Payment Context` handles payment transactions when creating or canceling a booking.  
        - **Customer:** Booking Context  
        - **Supplier:** Payment Context  
        - **Details:**
            - When a booking is created, the Booking Context requests the Payment Context to create a payment.
            - When a booking is canceled, the Booking Context requests the Payment Context to cancel the payment.

- **Pattern:** Conformist  
    - **Description:** The `Statistics Context` conforms to the events published by the Booking Context to update booking count and total revenue.
        - **Details:**
            - When a booking is created, the Booking Context publishes an event that the Statistics Context subscribes to in order to increase the booking count and total revenue.
            - When a booking is canceled, the Booking Context publishes an event that the Statistics Context subscribes to in order to decrease the booking count and total revenue.

----
![image](uploads/97483295c1e291bc139473789d16e8fa/image.png)