# UML Analysis and Design: Cinema / Movie Ticket Booking System

This document provides a complete UML analysis and design for an online Cinema Ticket Booking System, following academic standards.

---

## Table of Contents
1. [Project Description](#part-1---system-description)
2. [Use Case Diagram](#part-2---use-case-diagram)
3. [Activity Diagram](#part-3---activity-diagram)
4. [Swimlane Diagram](#part-4---swimlane-diagram)
5. [Class Diagram](#part-5---class-diagram)
6. [Sequence Diagram](#part-6---sequence-diagram)
7. [Draw.io / diagrams.net Import Instructions](#drawio--diagramsnet-import-instructions)

---

## PART 1 - SYSTEM DESCRIPTION

### 1. Project Introduction
The "Cinema / Movie Ticket Booking System" is a web-based application designed to provide customers with a convenient way to browse movies, select seats, and book tickets online.

### 2. System Objectives
- Provide 24/7 booking convenience.
- Real-time seat availability tracking.
- Efficient administrative management.

### 3. Software Importance
Increases reach and sales while providing valuable data insights and improving customer satisfaction through seamless digital experiences.

### 4. Problem Statement
Manual booking is slow, prone to errors, and inconvenient. Lack of real-time updates leads to overbooking and customer frustration.

### 5. Functional Requirements
- **Customer:** Register, Login, Browse, Search, View Details, Select Seats, Book, Pay, Cancel, Confirm.
- **Admin:** Manage Movies, Schedules, Users, and View Reports.

### 6. Non-Functional Requirements
- High performance and scalability.
- Secure transactions (SSL/Payment Gateways).
- Intuitive usability and high availability.

---

## PART 2 - USE CASE DIAGRAM

### Diagram
```mermaid
graph TD
    subgraph "Cinema Ticket Booking System"
        UC1(Register)
        UC2(Login)
        UC3(Browse Movies)
        UC4(Search Movie)
        UC5(View Movie Details)
        UC6(Select Seats)
        UC7(Book Ticket)
        UC8(Make Payment)
        UC9(Cancel Booking)
        UC10(Receive Confirmation)
        UC11(Add Movie)
        UC12(Edit Movie)
        UC13(Delete Movie)
        UC14(Manage Schedules)
        UC15(Manage Users)
        UC16(View Reports)
        UC17(Process Payment)
        UC18(Validate Payment)

        UC7 -.->|"<<include>>"| UC6
        UC8 -.->|"<<include>>"| UC18
        UC10 -.->|"<<extend>>"| UC7
    end

    Customer((Customer))
    Admin((Admin))
    PaymentSystem((Payment System))

    Customer --> UC1
    Customer --> UC2
    Customer --> UC3
    Customer --> UC4
    Customer --> UC5
    Customer --> UC7
    Customer --> UC8
    Customer --> UC9

    Admin --> UC2
    Admin --> UC11
    Admin --> UC12
    Admin --> UC13
    Admin --> UC14
    Admin --> UC15
    Admin --> UC16

    PaymentSystem --> UC17
    PaymentSystem --> UC18
    UC8 --- PaymentSystem
```

### Explanation
- **Includes:** "Book Ticket" includes "Select Seats" as it's a mandatory part of the process.
- **Extends:** "Receive Confirmation" extends "Book Ticket", occurring only after a successful booking.
- **Actors:** Customer (Primary), Admin (Primary), Payment System (Secondary/External).

---

## PART 3 - ACTIVITY DIAGRAM

### Diagram
```mermaid
stateDiagram-v2
    [*] --> Login
    Login --> BrowseMovies
    BrowseMovies --> SelectMovie
    SelectMovie --> SelectShowTime
    SelectShowTime --> SelectSeats
    SelectSeats --> ProceedToPayment

    state payment_decision <<choice>>
    ProceedToPayment --> payment_decision

    payment_decision --> ConfirmBooking : Payment Successful
    payment_decision --> ShowPaymentError : Payment Failed

    ConfirmBooking --> GenerateTicket
    GenerateTicket --> SendConfirmation
    SendConfirmation --> [*]

    ShowPaymentError --> ProceedToPayment : Retry
    ShowPaymentError --> [*] : Cancel
```

### Explanation
Models the sequential flow of ticket booking. It features a decision node for payment status, leading to either ticket generation or error handling.

---

## PART 4 - SWIMLANE DIAGRAM

### Diagram
```mermaid
graph TD
    subgraph Customer
        C1(Login) --> C2(Select Movie)
        C2 --> C3(Select Seats)
        C3 --> C4(Initiate Payment)
    end

    subgraph "Cinema System"
        S1[Display Movies]
        S2[Validate Booking]
        S3[Request Payment]
        S4[Generate Ticket]
        S5[Confirm Success]
        S6[Display Error]

        C1 --> S1
        S1 --> C2
        C3 --> S2
        S2 --> S3
        S3 --> P1
        P2 -- Success --> S4
        P2 -- Failure --> S6
        S4 --> S5
        S5 --> C5(Receive Ticket)
    end

    subgraph "Payment Gateway"
        P1[Verify Payment]
        P2{Return Status}

        P1 --> P2
    end
```

### Explanation
Distinguishes responsibilities between the User, Internal System, and External Gateway, showing exactly how control passes between them.

---

## PART 5 - CLASS DIAGRAM

### Diagram
```mermaid
classDiagram
    class User {
        +int userId
        +String name
        +String email
        +String password
        +login()
        +register()
    }

    class Customer {
        +bookTicket()
        +cancelBooking()
    }

    class Admin {
        +addMovie()
        +deleteMovie()
        +manageSchedule()
    }

    class Movie {
        +int movieId
        +String title
        +String genre
        +int duration
        +getMovieDetails()
    }

    class Booking {
        +int bookingId
        +Date bookingDate
        +double totalPrice
        +confirmBooking()
    }

    class Seat {
        +String seatNumber
        +String status
        +reserveSeat()
    }

    class Payment {
        +int paymentId
        +double amount
        +String paymentStatus
        +processPayment()
    }

    class Ticket {
        +int ticketId
        +String qrCode
        +generateTicket()
    }

    User <|-- Customer : Inheritance
    User <|-- Admin : Inheritance

    Customer "1" -- "0..*" Booking : books
    Booking "1" *-- "1" Ticket : Composition

    Movie "1" -- "0..*" Booking : has
    Movie "1" o-- "1..*" Seat : Aggregation

    Booking "1" -- "1" Payment : paid by
    Payment ..> "1" PaymentGateway : Dependency (External)

    class PaymentGateway {
        <<interface>>
        +verifyTransaction()
    }
```

### Explanation
- **Inheritance:** Customer/Admin from User.
- **Composition:** Ticket is part of Booking.
- **Aggregation:** Seat is part of Movie.
- **Multiplicity:** Clearly defined associations (e.g., 1 Customer to many Bookings).

---

## PART 6 - SEQUENCE DIAGRAM

### Diagram
```mermaid
sequenceDiagram
    actor Customer
    participant FrontEnd
    participant BookingController
    participant MovieSystem
    participant PaymentGateway
    participant TicketSystem

    Customer->>FrontEnd: Select Movie & ShowTime
    FrontEnd->>BookingController: Request Seat Availability
    BookingController->>MovieSystem: Check Seats(movieId, showId)
    MovieSystem-->>BookingController: Seat Status
    BookingController-->>FrontEnd: Display Available Seats

    Customer->>FrontEnd: Select Seats & Confirm Booking
    FrontEnd->>BookingController: Process Booking(seats, userId)

    BookingController->>PaymentGateway: Process Payment(amount)
    activate PaymentGateway

    alt Payment Successful
        PaymentGateway-->>BookingController: Payment Success
        BookingController->>TicketSystem: Generate Ticket(bookingId)
        activate TicketSystem
        TicketSystem-->>BookingController: Ticket Details (QR Code)
        deactivate TicketSystem
        BookingController-->>FrontEnd: Show Success & Ticket
        FrontEnd-->>Customer: Provide Confirmation
    else Payment Failed
        PaymentGateway-->>BookingController: Payment Failed
        deactivate PaymentGateway
        BookingController-->>FrontEnd: Show Error Message
        FrontEnd-->>Customer: Notify Failure
    end
```

### Explanation
Visualizes the temporal order of messages. Shows the synchronous calls from UI to Controller and the conditional handling of payment results.

---

## DRAW.IO / DIAGRAMS.NET IMPORT INSTRUCTIONS

To edit these diagrams in Draw.io:
1. Go to [app.diagrams.net](https://app.diagrams.net).
2. Click on **Arrange** > **Insert** > **Advanced** > **Mermaid...**.
3. Copy and paste the Mermaid code block from this report into the text area.
4. Click **Insert**.
5. Draw.io will automatically render the UML diagram as an editable object.
