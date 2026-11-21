# Quality assurance

The first release prioritises accurate seat inventory, trustworthy booking confirmation and correct access to organiser functions. I own the quality process as the developer, including automated test coverage, manual acceptance testing, defect triage and the release decision.

## Quality risks and controls

| Risk | Planned design control | Verification |
| --- | --- | --- |
| Two attendees reserve or buy the same seat | Use PostgreSQL constraints and a transaction to claim all requested seats or roll back the reservation. | Run synchronised integration requests and a k6 burst against the same seat. Inspect the final booking and seat records. See `TP-04` and `TP-12`. |
| A ticket sale overwhelms the booking app or database | Measure capacity on a repeatable test environment and investigate slow requests, connection pool saturation and lock waits. | Use k6 virtual users to ramp up browsing and reservation traffic and measure latency, throughput and unexpected errors. See `TP-11`. |
| The booking total differs from the amount charged | Calculate prices on the server, store the agreed total and currency, and verify the Stripe payment against the booking. | Compare displayed, stored and Stripe totals. Test mismatched payment metadata and amounts. See `TP-03` and `TP-07`. |
| Payment is missing, counted twice, or arrives during release of a hold | Verify Stripe webhook signatures, apply confirmation once per booking, update booking and seats atomically, and verify checkout is closed and payment can no longer succeed before releasing seats. | Replay duplicate events and exercise cancellation or expiry racing with payment. See `TP-05` to `TP-08`. |
| An organiser can access another organiser's sales or check-in | Apply role and event ownership checks on the server for each protected operation. | Test with separate organiser and attendee accounts, including direct navigation where applicable. See `TP-01` and `TP-09`. |
| An attendee cannot find or understand the result of a booking | Show the event, seats, amount and current booking status in booking history. | Check that pending, paid and cancelled outcomes remain visible to the rightful attendee after signing back in. See `TP-10`. |

## How verification fits into development

1. **Before implementation** — write observable acceptance criteria and identify the data and failure paths the change affects.
2. **During implementation** — verify pricing and state transitions with unit tests. Exercise persistence, ownership and contention against PostgreSQL. Add a regression check at the layer where the defect occurred.
3. **Before merge** — review the diff and run the relevant automated tests. For changes to a user journey, execute the related manual scenarios and record the outcome in the PR or linked test run.
4. **Before a demo release** — run the [test plan](https://github.com/MarlonPaththamperuma/MNS-Event-Booking-System/wiki/Test-Plan) against the release candidate and complete the [manual acceptance run](https://github.com/MarlonPaththamperuma/MNS-Event-Booking-System/wiki/Manual-User-Acceptance-Testing) in the Stripe sandbox. Link the build or commit, results and any open defects in the release record.

I’ll run k6 against a dedicated test instance of the app and PostgreSQL before a demo release and after changes to seat locking or reservation request handling. I’ll compare the results with the baseline for the same workload and inspect the committed database state after each contention run. [Load test scenarios](https://github.com/MarlonPaththamperuma/MNS-Event-Booking-System/wiki/Test-Plan#k6-load-and-concurrency-testing)

## Defect severity and triage

| Severity | Meaning | Example |
| --- | --- | --- |
| Critical | Money or seat inventory is inconsistent, or a user accesses another user's protected data. | A seat is sold twice, or an organiser sees another organiser's attendee list. |
| High | A first-release journey fails without a workable alternative. | Stripe confirms payment but the paid booking never becomes available to check in. |
| Medium | A workflow is impaired but can still be completed. | An attendee can recover a booking by reopening history after an unclear confirmation screen. |
| Low | A cosmetic or wording issue with no effect on the result. | An inconsistent label on the event list. |

Create a GitHub issue with the related test ID, revision, environment, steps, expected and actual outcomes, and sanitised evidence. After a fix, rerun the failing case and the nearby flows that share the same logic, then link the revision and result when closing the issue.

[Wiki home](https://github.com/MarlonPaththamperuma/MNS-Event-Booking-System/wiki/Home) · [GitHub standards](https://github.com/MarlonPaththamperuma/MNS-Event-Booking-System/wiki/GitHub-Standards) · [Test plan](https://github.com/MarlonPaththamperuma/MNS-Event-Booking-System/wiki/Test-Plan)
