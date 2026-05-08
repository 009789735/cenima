# Swimlane Activity Diagram - Explanation

## 1. Diagram Description
The Swimlane Activity Diagram (also known as a Partitioned Activity Diagram) clarifies "who does what" in the movie booking process. It separates activities into columns (swimlanes) representing different entities: the Customer, the Cinema System, and the External Payment Gateway.

## 2. Symbols Used
- **Swimlanes (Subgraphs):** Rectangular partitions that group activities by responsibility.
- **Activities (Rounded Rectangles):** Actions performed within a specific swimlane.
- **Transitions (Arrows):** Show the flow of control across different entities.
- **Decision Node (Diamond):** Represents a choice point, usually based on an external response (e.g., payment status).

## 3. Responsibilities
- **Customer:** Responsible for input-driven actions like logging in, choosing a movie, selecting seats, and initiating the payment.
- **Cinema System:** Acts as the orchestrator. It manages the UI (Display Movies), validates data (Validate Booking), communicates with external systems (Request Payment), and handles internal logic (Generate Ticket).
- **Payment Gateway:** A specialized external entity responsible solely for verifying the transaction and returning a success or failure status.

## 4. Cross-Lane Flow
1. Flow starts in **Customer** lane (Login).
2. Control moves to **System** to fetch and Display Movies.
3. Control returns to **Customer** to Select Movie and Seats.
4. **System** Validates the selection and Requests Payment.
5. Flow enters **Payment Gateway** for Verification.
6. **Payment Gateway** returns status back to the **System**.
7. **System** either Generates Ticket (if success) or Displays Error (if failure).
8. Final control returns to **Customer** to Receive Ticket.
