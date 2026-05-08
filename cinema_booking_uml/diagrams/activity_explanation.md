# Activity Diagram - Explanation

## 1. Diagram Description
The Activity Diagram illustrates the step-by-step workflow of the "Movie Ticket Booking Process". it shows the flow of control from the initial login to the final ticket confirmation or error handling.

## 2. Symbols Used
- **Filled Circle:** Start node, representing the beginning of the workflow.
- **Rounded Rectangles:** Activity nodes, representing the actions performed by the user or system.
- **Diamond Shape (Choice):** Decision node used for branching logic (e.g., payment success vs. failure).
- **Arrows:** Transitions that show the direction of the flow.
- **Guards (Text on arrows):** Conditions that must be met to follow a specific path.
- **Bullseye Circle:** End node, representing the completion of the process.

## 3. Workflow Step-by-Step
1. **Start:** User initiates the process.
2. **Login:** User authenticates their identity.
3. **Browse & Select:** User browses the movie catalog, selects a specific movie, and chooses a convenient showtime.
4. **Seat Selection:** User interacts with the seating chart to pick their preferred seats.
5. **Payment Processing:** User proceeds to the payment stage.
6. **Decision Node:** The system evaluates the payment status:
    - **IF Payment Successful:**
        - **Confirm Booking:** The booking is finalized in the database.
        - **Generate Ticket:** A digital ticket with a QR code is created.
        - **Send Confirmation:** The user receives a notification (email/SMS).
    - **ELSE Payment Failed:**
        - **Show Payment Error:** User is notified of the failure.
        - **Retry/Cancel:** User can choose to try again or exit the process.
7. **End:** The workflow terminates.
