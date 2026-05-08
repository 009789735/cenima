# Use Case Diagram - Explanation

## 1. Diagram Description
The Use Case Diagram represents the high-level functional requirements of the Cinema Ticket Booking System. It identifies the interactions between the system and its external actors (Customer, Admin, and Payment System).

## 2. Symbols Used
- **Stick Figures (Actors):** Represent external entities that interact with the system.
- **Ovals (Use Cases):** Represent the specific functions or services provided by the system.
- **System Boundary (Rectangle):** Defines the scope of the system; use cases are inside, actors are outside.
- **Solid Lines (Associations):** Indicate communication between an actor and a use case.
- **Dashed Arrows (Include/Extend):** Represent specialized relationships between use cases.

## 3. Relationships
- **Association:** A direct link between an Actor and a Use Case (e.g., Customer interacts with "Book Ticket").
- **\<\<include\>\>:** Indicates that a use case is incomplete without the included use case.
    - *Example:* "Book Ticket" includes "Select Seats" because a booking cannot occur without choosing seats.
    - *Example:* "Make Payment" includes "Validate Payment" as validation is a mandatory step in the payment process.
- **\<\<extend\>\>:** Indicates an optional behavior or a consequence that happens under certain conditions.
    - *Example:* "Receive Confirmation" extends "Book Ticket". Once the ticket is successfully booked, the system provides a confirmation.

## 4. Actor Roles & Flow
- **Customer:** The primary user who registers, logs in, browses movies, searches for titles, views details, selects seats, books tickets, makes payments, and can cancel bookings.
- **Admin:** The power user responsible for managing the system's content (movies, schedules, users) and viewing business reports.
- **Payment System:** A secondary actor (external system) that handles the processing and validation of financial transactions initiated by the "Make Payment" use case.
