# Class Diagram - Explanation

## 1. Diagram Description
The Class Diagram provides a static view of the system's structure. It describes the system's classes, their attributes, methods, and the relationships between them.

## 2. Symbols & Relationships
- **Class Box:** Contains the class name, attributes (+ for public), and methods.
- **Inheritance (`<|--`):** Represents an "is-a" relationship. Both `Customer` and `Admin` are types of `User`.
- **Association (`--`):** Represents a general relationship between two classes.
- **Composition (`*--`):** A strong "part-of" relationship where the part cannot exist without the whole. A `Ticket` belongs to exactly one `Booking`.
- **Aggregation (`o--`):** A weak "part-of" relationship where the part can exist independently. A `Movie` has many `Seats`, but seats are physically part of a cinema hall, not the movie itself.
- **Dependency (`..>`):** Indicates that one class depends on another. `Payment` depends on the `PaymentGateway` interface to verify transactions.
- **Multiplicity:**
    - `1`: Exactly one.
    - `0..*`: Zero or more.
    - `1..*`: One or more.

## 3. Relationships Explained
- **User Hierarchy:** `User` is the base class providing common identity (ID, name, email). `Customer` and `Admin` specialize this with their own specific operations.
- **Booking Process:** A `Customer` can make multiple `Bookings` (`1 to 0..*`). Each `Booking` is associated with one `Movie` and one `Payment`.
- **Ticket Lifecycle:** A `Ticket` is the physical/digital manifestation of a `Booking`. It is modeled using **Composition** because if a booking is deleted, the ticket no longer serves a purpose.
- **Seating:** A `Movie` (in a specific showtime context) uses multiple `Seats`. This is **Aggregation** as the seats exist in the theater regardless of the movie being played.
- **Payment:** The `Payment` class manages the internal transaction state but relies on an external `PaymentGateway` for the actual processing.
