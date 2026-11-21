# C4 diagrams

These diagrams describe the proposed first-release architecture. The design assumes one ASP.NET Core web application with server-side booking logic and expiry processing, a PostgreSQL database, and Stripe-hosted Checkout. The web app serves the UI and handles incoming Stripe events.

The three views come from one [editable Radical model](./assets/c4/MNS-Event-Booking-System.radical). Open the file in Radical Studio with **Open → File**, then switch to **Designer** to edit it. After changing a view, use **Settings → Export as PNG** to update its image in `assets/c4/`.

[Radical Studio](https://studio.radical.tools/) · [Radical.Tools guide](https://www.radical.tools/manual.html)

## Level 1 — System context

The booking system serves attendees and event organisers. Stripe is the external payment system.

![C4 system context showing attendees and organisers using the booking system, attendees paying through Stripe, and the booking system exchanging Checkout requests and payment events with Stripe.](./assets/c4/01-system-context.png)

## Level 2 — Containers

The web application and the database sit inside the system boundary. PostgreSQL stores events, seating, reservations, bookings and external payment references. Stripe collects the attendee's payment details on its hosted page.

![C4 container diagram showing the ASP.NET Core web app and PostgreSQL database within the booking system boundary, alongside attendees, organisers and Stripe.](./assets/c4/02-containers.png)

## Level 3 — Web application components

The booking component owns seat and booking state changes. The expiry worker invokes the same booking rules as web requests. The Stripe gateway manages checkout sessions and verifies incoming event signatures. Persistence applies the database transactions for seat claims and booking confirmation.

![C4 component diagram showing the web endpoints, event management, booking lifecycle, reservation expiry worker, Stripe gateway and persistence components within the web app.](./assets/c4/03-web-app-components.png)

Stripe API calls run outside database transactions. Booking confirmation and assigning sold seats to the booking commit together. Before releasing a hold, the booking component verifies that any associated checkout can no longer succeed. The [test plan](https://github.com/MarlonPaththamperuma/MNS-Event-Booking-System/wiki/Test-Plan) covers the race between hold expiry and payment confirmation.

[Wiki home](https://github.com/MarlonPaththamperuma/MNS-Event-Booking-System/wiki/Home) · [C4 model reference](https://c4model.com/diagrams) · [Stripe Checkout fulfilment reference](https://docs.stripe.com/checkout/fulfillment?ui=full-page)
