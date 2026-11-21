# Test plan

This plan covers the first demo release of MNS Event Booking System. It is maintained by the developer. The test cases below are planned and have yet to be executed.

## Scope and environments

Verify organiser event setup and publishing, attendee browsing and pricing, seat reservations, checkout and booking history, organiser sales, and check-in. The payment scope is one-time ticket purchases through the Stripe sandbox.

| Test level | Environment and data | Use |
| --- | --- | --- |
| Unit | Local and planned CI, with deterministic time and price fixtures. | Price and currency calculations, validation and booking state transitions. |
| Integration | Isolated PostgreSQL with migrations applied and fixtures reset between cases. Use a Stripe test double to control failures, timeouts and event order. | Database constraints, atomic seat claims, real concurrent requests, authorisation and payment reconciliation. |
| Load and concurrency | Grafana k6 against a dedicated test instance of the ASP.NET Core app and PostgreSQL, with synthetic accounts and seeded events. | Measure booking performance as concurrent traffic grows and validate the outcome of competing seat claims. |
| Stripe boundary | Local or demo environment with Stripe sandbox configuration and webhook delivery. | Hosted Checkout, declined test cards, signed events and payment confirmation without a browser return. |
| Manual acceptance | Browser against the candidate build with separate attendee and organiser sessions, synthetic data and Stripe test payments. | Developer execution of the [BDD acceptance scenarios](https://github.com/MarlonPaththamperuma/MNS-Event-Booking-System/wiki/Manual-User-Acceptance-Testing). |

## Coverage matrix

The `UAT` column points to manual checks that share the same user outcome. Cases that depend on precise timing or server-side state use automated integration checks.

| ID | Scenario | Expected evidence | Test level | UAT |
| --- | --- | --- | --- | --- |
| `TP-01` | Role and authentication boundaries | Anonymous users and attendees cannot publish events, access sales or check in attendees. Organiser accounts cannot purchase tickets. Access is also enforced on direct requests. | Integration | `UAT-12` |
| `TP-02` | Draft, validate, publish and browse an event | Invalid input produces a clear error and no saved invalid event. Drafts are hidden from attendees. Publishing makes the event and its seating tiers discoverable. | Unit, integration, manual | `UAT-01`, `UAT-02` |
| `TP-03` | Price a multi-seat booking | The server calculates the total from selected seat prices. The amount and currency agree across the review page, stored booking and Stripe Checkout. Changing a client-supplied amount does not change the charge. | Unit, integration, Stripe, manual | `UAT-03`, `UAT-05` |
| `TP-04` | Competing reservations and partial availability | Release two requests together for the same seat. Exactly one succeeds. A multi-seat request with any unavailable seat fails without holding the other seats. Verify final PostgreSQL state. | Integration, manual | `UAT-03`, `UAT-04` |
| `TP-05` | Successful payment | A matching paid session confirms the booking and sells the held seats atomically. Webhook delivery still confirms the booking if the attendee never returns from Checkout. | Integration, Stripe, manual | `UAT-05` |
| `TP-06` | Declined, cancelled and abandoned checkout | A decline leaves the booking unconfirmed. Cancellation or expiry returns seats to sale once the associated checkout can no longer succeed. | Unit, integration, Stripe, manual | `UAT-06` to `UAT-08` |
| `TP-07` | Duplicate, invalid or mismatched payment events | A signed event replay or another notification for the same paid session produces one confirmation. Invalid signatures, wrong sessions, wrong amounts or wrong currencies do not confirm a booking. | Integration, Stripe | — |
| `TP-08` | Payment and hold expiry race | Exercise both orderings and a delayed webhook. A verified paid checkout retains its seats and is confirmed exactly once. A definitively expired unpaid checkout releases its seats. Compare final booking and inventory rows. | Integration | — |
| `TP-09` | Organiser sales, ownership and check-in | An owner can check in a confirmed booking once. Pending or cancelled bookings and events owned by a different organiser cannot be checked in. Cross-owner attempts cannot disclose sales or change state. | Integration, manual | `UAT-10` to `UAT-12` |
| `TP-10` | Attendee booking history | History retains event, seats, amount and state across sign-ins. Another attendee cannot access the booking detail through its direct URL. | Integration, manual | `UAT-05`, `UAT-08`, `UAT-09` |
| `TP-11` | Ticket-sale load | Measure p95 latency, requests per second and unexpected error rate for browsing and booking requests as the virtual-user count rises. Record the load at which performance degrades. | k6 load | — |
| `TP-12` | Last-seat contention under load | Exactly one of the competing reservation requests succeeds. The other requests report the seat as unavailable, and PostgreSQL contains exactly one active hold and one matching pending booking for the seat. | k6 concurrency | — |

## k6 load and concurrency testing

- **Ticket-sale load (`TP-11`).** Script virtual attendees to browse an event, reserve available seats, view their booking and cancel the unpaid hold. Give each virtual user its own test account and a distinct set of seats so the run measures successful booking traffic. Use `ramping-vus` to build from a low-load baseline to higher traffic and hold each stage long enough to measure it.
- **Last-seat burst (`TP-12`).** Use `per-vu-iterations` with one attempt per virtual user. Sign in with separate accounts before the burst, then have each user request the same seat at a common target time. Repeat with fresh fixtures. Count successful reservations and expected seat-unavailable responses separately from timeouts and server errors. After each run, query PostgreSQL for active holds and pending bookings for the seat. Keep the synchronised PostgreSQL integration tests for precise request ordering and partial-reservation rollback.
- **Results and thresholds.** Record the candidate commit, environment, virtual-user schedule, k6 summary and database checks. Use the initial baseline to set p95 latency and unexpected error thresholds by operation. Any duplicate claim fails the run. If latency or errors rise, compare the affected stage with application logs and PostgreSQL lock waits to investigate the cause.

These scenarios exercise the app’s own HTTP endpoints. Stripe Checkout and webhook delivery are covered by the Stripe boundary tests.

[Grafana k6 executors](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/) · [Grafana k6 metrics and thresholds](https://grafana.com/docs/k6/latest/using-k6/metrics/)

## Running a release candidate

1. Record the candidate commit, environment, browser, migrated database and Stripe sandbox. Seed the fixture accounts and events from the [manual UAT setup](https://github.com/MarlonPaththamperuma/MNS-Event-Booking-System/wiki/Manual-User-Acceptance-Testing#test-setup).
2. Run the unit and PostgreSQL integration suites. For both seat contention and checkout expiry races, use synchronised start points or controlled event order and check committed records after every run.
3. Run `TP-11` and `TP-12` against the candidate in the dedicated test environment. Save the k6 summary, committed database results and any defect links with the release record.
4. Verify the Stripe sandbox and complete the manual cases. Record actual outcomes, screenshots or sanitised logs, and GitHub issue links for failures or blockers. Retest on the revised candidate after a fix.
5. Accept the candidate for demo when the build and automated suites pass, the k6 scenarios satisfy the database checks and agreed performance thresholds, all manual acceptance cases pass, and there are no unresolved Critical or High defects. Record remaining lower-severity defects and the release decision with the evidence.

[Wiki home](https://github.com/MarlonPaththamperuma/MNS-Event-Booking-System/wiki/Home) · [Quality assurance](https://github.com/MarlonPaththamperuma/MNS-Event-Booking-System/wiki/Quality-Assurance) · [Manual user acceptance testing](https://github.com/MarlonPaththamperuma/MNS-Event-Booking-System/wiki/Manual-User-Acceptance-Testing) · [Stripe testing documentation](https://docs.stripe.com/testing)
