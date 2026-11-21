# Manual user acceptance testing

**Tester and release decision owner** — Marlon Paththamperuma, project developer. Run each scenario manually in the browser while acting as the attendee or organiser. Each row gives the acceptance criteria, why the case matters, and the steps to reproduce it. All cases start as **Not run**.

## Test setup

1. Record the candidate commit, environment URL, browser and test date. Apply the database migrations and prepare synthetic test data. Use a fresh fixture for each case that changes a seat or booking.
2. Prepare **Organiser A** and **Organiser B**, and **Attendee A** and **Attendee B**. Use separate browser profiles or private sessions so that role and ownership checks use the correct account. Keep test account passwords in local configuration.
3. Prepare a future **Harbour Live** event owned by Organiser A with Standard seats `S1` and `S2` at AUD 60 each and Premium seat `P1` at AUD 120. Prepare a published **Last Seat Show** owned by Organiser A with one available seat, `S1`. Use the event state specified in each case. These amounts and names are test fixtures.
4. Confirm Stripe is in test mode and the build can receive sandbox webhooks. Use `4242 4242 4242 4242` for a successful payment and `4000 0000 0000 0002` for a generic decline, with any future expiry and any three-digit CVC. Record the configured hold duration for the expiry case. [Stripe test card reference](https://docs.stripe.com/testing)

## US-01 — Publish an event

As an organiser, I want to prepare an event and publish it when it is ready for attendees.

| Test ID | Acceptance criteria | Rationale | User flow | Status | Notes |
| --- | --- | --- | --- | --- | --- |
| `UAT-01` | **Given** Organiser A has valid event details and seating sections, **when** they save a draft and then publish it, **then** the draft stays hidden from attendees until publication and the published event shows the correct venue, date, tiers and prices. | Draft events should stay private until they are ready for sale. | 1. As Organiser A, create and save Harbour Live as a draft.<br>2. As Attendee A, open the event list and check that it is absent.<br>3. As Organiser A, publish the draft.<br>4. As Attendee A, refresh, open the event and compare the details and prices. | Not run | — |
| `UAT-02` | **Given** Organiser A is creating an event, **when** they submit a past date or a section with zero capacity, **then** the form identifies the invalid field and the invalid event is never saved. | Prevents unusable events and seating sections. | 1. Open the event form as Organiser A.<br>2. Enter otherwise valid details and a past date. Save and verify the date error.<br>3. Change to a future date, set one section capacity to zero and try again.<br>4. Verify the capacity error and check that neither submission created a draft. | Not run | — |

## US-02 — Select and reserve seats

As an attendee, I want to know the price and hold available seats while I pay.

| Test ID | Acceptance criteria | Rationale | User flow | Status | Notes |
| --- | --- | --- | --- | --- | --- |
| `UAT-03` | **Given** Standard `S1` and Premium `P1` are available at Harbour Live, **when** Attendee A reserves both, **then** the app shows an AUD 180 total and one pending booking for both seats, and Attendee B cannot reserve those seats. | Checks tier pricing and whether a reservation holds all selected seats. | 1. Open published Harbour Live as Attendee A.<br>2. Select `S1` and `P1` and check the total before reserving.<br>3. Reserve both seats and open the pending booking in history.<br>4. As Attendee B, refresh the event and check both seats are unavailable. | Not run | — |
| `UAT-04` | **Given** two attendees have the same last available seat on screen, **when** Attendee A reserves it and Attendee B submits from the older view, **then** only A has a pending booking and B receives an availability message. | Verifies the user-facing response to stale availability. | 1. Open Last Seat Show in both attendee sessions and select `S1` in both.<br>2. Submit in A's session and verify the pending booking.<br>3. Without refreshing B's page, submit B's reservation.<br>4. Check B receives a clear message and has no pending booking for that seat. | Not run | — |

## US-03 — Pay for a booking and view its status

As an attendee, I want my booking to reflect what happened at checkout and be able to find it later.

| Test ID | Acceptance criteria | Rationale | User flow | Status | Notes |
| --- | --- | --- | --- | --- | --- |
| `UAT-05` | **Given** Attendee A has a pending booking for Harbour Live `S1` and `P1`, **when** they pay through Stripe using the successful test card, **then** Checkout shows AUD 180 and the app shows one confirmed booking for both seats after payment verification. | Verifies the full purchase journey, amount and history. | 1. Open Checkout for the pending booking.<br>2. Verify the total and currency, then complete payment with the successful test card.<br>3. Return to booking history and check the event, seats, amount and confirmed status.<br>4. Refresh and verify a single booking remains. Refresh the event in B's session and check both seats are unavailable. | Not run | — |
| `UAT-06` | **Given** Attendee A is paying for a held seat, **when** Stripe declines the test card, **then** Checkout displays an error and the app does not show a confirmed booking. | Prevents a declined charge from appearing as a successful purchase. | 1. Reserve a fresh seat and open Checkout.<br>2. Submit the generic-decline test card.<br>3. Verify the decline message, return to the app and check the booking remains unconfirmed. | Not run | — |
| `UAT-07` | **Given** an unpaid pending booking with an open Checkout session, **when** Attendee A cancels the reservation in the app, **then** the booking shows as cancelled, the old Checkout session cannot accept payment and Attendee B can reserve the released seat. | Verifies that cancelling a booking closes off payment before releasing inventory. | 1. Reserve a seat as A and open Checkout. Leave its address available for the next step.<br>2. Return to the app, cancel the reservation and verify its status.<br>3. Reopen the previous Checkout page and verify it is expired.<br>4. As B, refresh the event and reserve that seat. | Not run | — |
| `UAT-08` | **Given** Attendee A leaves Checkout without paying, **when** the hold expires and the app finishes releasing it, **then** A's booking leaves pending without confirmation and Attendee B can reserve the seat. | Returns abandoned inventory to sale and gives the original attendee a clear outcome. | 1. Reserve a fresh seat as A, open Checkout and leave without paying or cancelling.<br>2. Wait for the configured hold duration and expiry processing.<br>3. Reopen the old Checkout page, verify it is expired and inspect A's booking history.<br>4. As B, refresh the event and reserve that seat. | Not run | — |
| `UAT-09` | **Given** Attendee A has a confirmed booking, **when** A signs in again and Attendee B tries to open the same booking URL, **then** A can see their booking details and B cannot view them. | Verifies persistent history and attendee privacy. | 1. As A, open a confirmed booking and copy its detail URL.<br>2. Sign out and sign back in as A. Verify the correct event, seats, amount and status are still shown.<br>3. Open the same URL as B in a separate session and check that no booking details are displayed. | Not run | — |

## US-04 — View sales and check in attendees

As an organiser, I want to see bookings for my events and admit attendees with confirmed bookings.

| Test ID | Acceptance criteria | Rationale | User flow | Status | Notes |
| --- | --- | --- | --- | --- | --- |
| `UAT-10` | **Given** Harbour Live has a confirmed booking, **when** Organiser A opens the event's sales view and checks it in, **then** the row shows the correct seats and paid amount and the booking becomes checked in exactly once. | Verifies that the owner can reconcile a sale and record admission. | 1. Open sales for Harbour Live as Organiser A.<br>2. Find the confirmed booking and compare its seats and amount to the fixture.<br>3. Check the booking in and reopen or refresh the view.<br>4. Verify the checked-in state persists and a second check-in cannot be recorded. | Not run | — |
| `UAT-11` | **Given** an event has an unpaid pending booking and a cancelled booking, **when** its organiser opens the event's check-in view, **then** neither booking is eligible for check-in. | Prevents admission for unpaid or cancelled bookings. | 1. Prepare pending and cancelled bookings for the same event, using different seats.<br>2. As Organiser A, open the event's check-in view and look up each booking.<br>3. Verify the action is unavailable or rejected and neither booking becomes checked in. | Not run | — |
| `UAT-12` | **Given** Harbour Live belongs to Organiser A, **when** Organiser B or Attendee A opens its sales or check-in link, **then** neither can view the sales data or change a booking status. | Verifies that role and event ownership both matter. | 1. As Organiser A, copy the sales and check-in page addresses for Harbour Live.<br>2. Open each address as Organiser B, then as Attendee A.<br>3. Verify access is denied or the page is unavailable without disclosing sales details.<br>4. As Organiser A, verify the original booking status has not changed. | Not run | — |

## Run record

Use **Pass** when every expected result is observed, **Fail** when an observed result differs, and **Blocked** when a prerequisite prevents execution. Record the date next to the status and link the actual result, sanitised evidence or GitHub issue in Notes. Keep each run tied to its candidate commit so results can be compared after fixes.

| Run date | Candidate commit | Environment and browser | Tester | Release decision and evidence |
| --- | --- | --- | --- | --- |
| — | — | — | Marlon Paththamperuma | Not run |

[Wiki home](https://github.com/MarlonPaththamperuma/MNS-Event-Booking-System/wiki/Home) · [Test plan](https://github.com/MarlonPaththamperuma/MNS-Event-Booking-System/wiki/Test-Plan) · [Quality assurance](https://github.com/MarlonPaththamperuma/MNS-Event-Booking-System/wiki/Quality-Assurance)
