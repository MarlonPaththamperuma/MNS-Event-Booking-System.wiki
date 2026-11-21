# GitHub standards

The source repository holds the C# application, database migrations, tests and CI configuration. This wiki records how the app is designed, tested and released. I maintain both as the project's solo developer.

## Issues and branches

Use an issue for each feature, defect or design decision that needs tracking. A feature issue describes the user outcome and acceptance criteria. A bug issue records the build, environment, reproduction steps, expected and actual results, and evidence. Link relevant test IDs and add a label such as `feature`, `bug`, `testing` or `documentation`.

| Change | Example branch | Example commit |
| --- | --- | --- |
| Feature | `feature/12-seat-holds` | `feat: reserve selected seats atomically` |
| Bug fix | `fix/24-duplicate-payment-event` | `fix: confirm each booking once` |
| Test coverage | `test/26-seat-reservation-race` | `test: cover competing seat holds` |
| Documentation | `docs/31-uat-scenarios` | `docs: add checkout acceptance scenarios` |

Branch from the source repository's `main`. Use an issue number when the work has a linked issue. Keep each branch and commit focused on a single change and use commit subjects that describe the outcome.

## Pull requests and CI

1. Open a pull request to `main`. Describe the change and its user impact, link the issue with `Closes #…` when the PR resolves it, and list how the change was verified.
2. Include the test IDs and results for affected flows. Call out database migrations, payment behaviour changes and any manual verification still pending. Attach screenshots or logs when they clarify a result.
3. Review the diff against the issue as the author. Check error paths and regression coverage, and update related wiki pages when user behaviour or architecture changes.
4. Squash merge after the applicable checks pass and delete the branch. Once CI is configured, require the established build and test checks on `main` if branch protection is available. Author review is the solo workflow.

Once the solution exists, run `dotnet build` and `dotnet test` locally for code changes. The planned GitHub Actions checks build the solution and run unit and PostgreSQL integration tests. Use test doubles for routine CI checks against the payment boundary and record Stripe sandbox verification separately.

## Data and secrets

- Put credentials and Stripe API and webhook keys in local configuration or CI secrets. Commit example configuration with placeholders.
- Keep customer data, credentials and raw webhook payloads out of issues, PRs, CI logs and screenshots. Use synthetic fixtures and sanitised evidence.
- Version schema changes with the code and tests that depend on them. Document any migration steps a reviewer needs to verify the change.

## Wiki changes

The wiki is a separate Git repository. Update the affected Markdown pages there, check local links and diagram source, and record the changes in a focused documentation commit. When a code change affects the wiki, reference the relevant wiki page in the source pull request.

[Wiki home](https://github.com/MarlonPaththamperuma/MNS-Event-Booking-System/wiki/Home) · [Quality assurance](https://github.com/MarlonPaththamperuma/MNS-Event-Booking-System/wiki/Quality-Assurance) · [GitHub branch protection documentation](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
