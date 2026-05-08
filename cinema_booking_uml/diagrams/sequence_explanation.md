# Sequence Diagram - Explanation

## 1. Diagram Description
The Sequence Diagram focuses on the dynamic behavior of the system, specifically the messages exchanged between objects over time during the "Book Movie Ticket" process.

## 2. Symbols Used
- **Actors (Stick Figure):** Represent external users.
- **Lifelines (Vertical Dashed Lines):** Represent the existence of an object over time.
- **Activation Bars (Thin Rectangles):** Indicate when an object is actively performing an operation.
- **Solid Arrows:** Synchronous messages (calls).
- **Dashed Arrows:** Return messages (responses).
- **Alt Block (Rectangle with "alt"):** Represents conditional logic (if/else).

## 3. Interaction Flow
1. **Selection:** The `Customer` selects a movie and time. The `FrontEnd` requests seat availability from the `BookingController`.
2. **Availability Check:** `BookingController` queries the `MovieSystem` to verify which seats are free. The results flow back to the `FrontEnd` for the user to see.
3. **Confirmation:** The `Customer` picks their seats and confirms. A booking request is sent deep into the system.
4. **Payment Processing:** The `BookingController` delegates the transaction to the `PaymentGateway`.
5. **Conditional Logic (Alt):**
    - **Successful Case:** If the gateway returns success, the `BookingController` triggers the `TicketSystem` to generate a QR-coded ticket. The customer receives a final confirmation.
    - **Failure Case:** If the gateway returns a failure (e.g., insufficient funds), an error is propagated back to the user, and no ticket is generated.
