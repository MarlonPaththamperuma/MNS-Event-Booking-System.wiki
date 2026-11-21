# MNS Event Booking System

MNS Event Booking System is an independent portfolio project for a web app where organisers publish seated events and attendees reserve and pay for tickets. The app will be built in C# on ASP.NET Core, with PostgreSQL for booking data and Stripe as the external payment provider. The project is in the planning and setup stage, with a focus on database design and software quality assurance.

## First release

| User | What they can do |
| --- | --- |
| **Attendee** | Browse published events, view prices by seating tier, reserve available seats, cancel unpaid reservations, pay through Stripe, and view booking history. |
| **Organiser** | Create events with seating sections and ticket prices, publish events, view bookings and sales for their own events, and check in attendees with confirmed bookings. |

## How booking and payment work

1. The app calculates the ticket total, temporarily holds the selected seats, and creates a pending booking.
2. The attendee pays for the booking on a Stripe-hosted Checkout page. The app stores the Stripe session reference alongside the booking.
3. The server verifies the signature on Stripe's webhook and checks that the payment is complete and matches the booking total and currency. It then confirms the booking and marks the seats as sold in one database transaction. Repeated notifications are safe to process.
4. When a reservation is cancelled or expires, the app releases the seats once it has confirmed that any associated checkout is closed and the payment can no longer succeed. The first demo will use Stripe test payments.

[Stripe Checkout documentation](https://docs.stripe.com/checkout/fulfillment?ui=full-page)

## Database design and quality assurance

- **Seat availability.** Use database constraints and transactions to protect seat inventory. An integration test will send two simultaneous requests for the last seat and verify that only one reservation succeeds.
- **Load and concurrency testing.** Use Grafana k6 virtual users to simulate ticket-sale traffic, measure response times and error rates, and verify that a burst of competing requests cannot create duplicate seat holds. [Load test scenarios](https://github.com/MarlonPaththamperuma/MNS-Event-Booking-System/wiki/Test-Plan#k6-load-and-concurrency-testing)
- **Booking and payment consistency.** Test payment rejection, abandoned checkout, duplicate notifications, and payment arriving as a hold expires. Verify that a confirmed booking owns its seats and that replayed notifications leave the final state unchanged.
- **Organiser access.** Verify that organisers can view sales and check in attendees only for events they own.

## Project documentation

| Page | What it covers |
| --- | --- |
| [GitHub standards](https://github.com/MarlonPaththamperuma/MNS-Event-Booking-System/wiki/GitHub-Standards) | Issues, branches, commits, pull requests and wiki updates. |
| [Quality assurance](https://github.com/MarlonPaththamperuma/MNS-Event-Booking-System/wiki/Quality-Assurance) | Quality risks, verification responsibilities and defect triage. |
| [Test plan](https://github.com/MarlonPaththamperuma/MNS-Event-Booking-System/wiki/Test-Plan) | First-release test coverage, environments and release criteria. |
| [Manual user acceptance testing](https://github.com/MarlonPaththamperuma/MNS-Event-Booking-System/wiki/Manual-User-Acceptance-Testing) | Developer-run Given/When/Then scenarios and a test run record. |
| [C4 diagrams](https://github.com/MarlonPaththamperuma/MNS-Event-Booking-System/wiki/C4-Diagrams) | System context, containers and booking components. |

[Source repository](https://github.com/MarlonPaththamperuma/MNS-Event-Booking-System)
