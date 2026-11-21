# Application layers

MNS Event Booking System follows the four-layer architecture taught in
SWEN90007 Software Design and Architecture. The layers below describe
the planned implementation for the C# portfolio project.

## Presentation Layer

**C# project** `src/Ticketing.Web`

ASP.NET Core controllers, pages and view models belong here. This layer
reads and validates request input, identifies the signed-in user, calls
the appropriate service operation, and presents the result.

For example, the seat selection page sends the selected seat IDs and
the attendee's identity to the reservation service.

## Service Layer

**C# project** `src/Ticketing.Application`

This layer coordinates use cases such as publishing an event, reserving
seats, starting Stripe Checkout, confirming payment, expiring holds and
checking in attendees. It checks resource ownership, loads domain objects
through the Data Source Layer, invokes their behaviour, and decides when
to commit the Unit of Work.

For example, `ReserveSeats` loads the selected seats, asks the Domain
Model to create a pending booking, and requests a single commit for the
booking and all seat holds.

## Domain Model Layer

**C# project** `src/Ticketing.Domain`

Domain objects such as `Event`, `SeatingSection`, `Seat` and `Booking`
hold business state and rules. This layer calculates ticket totals,
defines valid booking state transitions, and determines whether a
booking can be checked in.

Persisted domain objects use the **Identity Field** pattern. For example,
a `Booking` carries a booking ID that identifies its database record.

## Data Source Layer

**C# project** `src/Ticketing.Infrastructure`

**Data Mappers** translate between PostgreSQL rows and domain objects.
A **Unit of Work** coordinates changes across mappers in a single
database transaction. Schema migrations, constraints, indexes and the
Stripe gateway also belong here.

During a reservation, each seat claim checks availability as part of
the database write. If any seat is unavailable, the Unit of Work rolls
back the booking and every seat claim. The Service Layer returns the
outcome to Presentation so the attendee can select different seats.

## How the layers are tested

Unit tests cover pricing and booking state transitions in the Domain
Model and use-case decisions in the Service Layer. PostgreSQL integration
tests verify Data Mapper behaviour, transaction rollback and competing
seat claims. k6 sends concurrent requests through the Presentation Layer.
After a last-seat burst, PostgreSQL should contain one active hold and
one matching pending booking.