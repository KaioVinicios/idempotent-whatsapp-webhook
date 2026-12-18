# Non-functional requirements
<!-- author-stamp: session=bd9ca370-9b20-490c-a699-f739015b51bf | author=Kaio Vinícios <kvsgpro@outlook.com> | at=2026-12-18T14:25:27-03:00 -->

Quality requirements of the system, grouped by ISO/IEC 25010 characteristic. Each entry follows the [NFR template](../_templates/nfr.md).

## Reliability
<!-- author-stamp: session=bd9ca370-9b20-490c-a699-f739015b51bf | author=Kaio Vinícios <kvsgpro@outlook.com> | at=2026-12-18T14:25:27-03:00 -->

### NFR-001 — Each message is stored exactly once
<!-- author-stamp: session=bd9ca370-9b20-490c-a699-f739015b51bf | author=Kaio Vinícios <kvsgpro@outlook.com> | at=2026-12-18T14:25:27-03:00 -->

- **Characteristic:** Reliability (fault tolerance)
- **Requirement:** When the provider delivers a message whose `message.id` has already been received, including when both deliveries arrive at the same time, the service shall not store it again.
- **Fit criterion:** In the 1,000-webhook end-to-end test, with the fake provider resending part of the webhooks (20% by default) and some duplicates delivered concurrently, the database holds exactly one record per distinct `message.id`, and none is missing.
- **Verification:** automated end-to-end test; not written yet
- **Scope:** webhook endpoint, queue and worker
- **Rationale:** The provider delivers each message at least once and resends when the answer is slow. The challenge evaluates "real idempotency, not just most of the time", so the guarantee must also hold under concurrency.
- **Source:** [PRD-001](../prds/PRD-001-idempotent-whatsapp-webhook.md); [CHALLENGE.md, Deliverables](../../CHALLENGE.md#deliverables)

### NFR-002 — Each message is replied to exactly once
<!-- author-stamp: session=bd9ca370-9b20-490c-a699-f739015b51bf | author=Kaio Vinícios <kvsgpro@outlook.com> | at=2026-12-18T14:25:27-03:00 -->

- **Characteristic:** Reliability (fault tolerance)
- **Requirement:** The worker shall send exactly one reply per stored message, including when a send attempt fails and is retried, and when an attempt reported as failed had in fact been delivered.
- **Fit criterion:** In the 1,000-webhook end-to-end test, with the fake provider failing part of `POST /messages` (10% with HTTP 500 by default), the fake provider's record of `POST /messages` holds exactly one reply per `message.id`, and none is missing.
- **Verification:** automated end-to-end test; not written yet
- **Scope:** worker and its client for the provider's `POST /messages`
- **Rationale:** A duplicate reply is visible and confusing to the patient; a missing one leaves the patient unanswered. If grouping (debounce, a bonus item) ships, this requirement changes to one reply per group of messages.
- **Source:** [PRD-001](../prds/PRD-001-idempotent-whatsapp-webhook.md); [CHALLENGE.md, Deliverables](../../CHALLENGE.md#deliverables)

### NFR-003 — Failed replies are retried with backoff
<!-- author-stamp: session=bd9ca370-9b20-490c-a699-f739015b51bf | author=Kaio Vinícios <kvsgpro@outlook.com> | at=2026-12-18T14:25:27-03:00 -->

- **Characteristic:** Reliability (recoverability)
- **Requirement:** If sending a reply fails, the worker shall retry it after a delay that grows with each attempt, up to a configured maximum number of attempts.
- **Fit criterion:** Against a provider that fails a given number of times in a row, each retry waits longer than the one before it, and attempts stop at the configured maximum. The maximum and the delays are set in the queue ADR.
- **Verification:** automated integration test against a provider stub; not written yet
- **Scope:** worker
- **Rationale:** The provider is sometimes down. Retrying at once would hit it while it is still failing and spend the attempts in a burst.
- **Source:** [PRD-001](../prds/PRD-001-idempotent-whatsapp-webhook.md); [CHALLENGE.md, Deliverables](../../CHALLENGE.md#deliverables)

## Performance efficiency
<!-- author-stamp: session=bd9ca370-9b20-490c-a699-f739015b51bf | author=Kaio Vinícios <kvsgpro@outlook.com> | at=2026-12-18T14:25:27-03:00 -->

### NFR-004 — The webhook answers without processing the message
<!-- author-stamp: session=bd9ca370-9b20-490c-a699-f739015b51bf | author=Kaio Vinícios <kvsgpro@outlook.com> | at=2026-12-18T14:25:27-03:00 -->

- **Characteristic:** Performance efficiency (time behaviour)
- **Requirement:** When `POST /webhook` receives a valid payload, the service shall enqueue it and answer `200` without storing the message or calling the provider during the request.
- **Fit criterion:** With every worker stopped, `POST /webhook` still answers `200` to valid payloads, and the jobs stay in the queue until a worker starts. A latency threshold is an open question in PRD-001.
- **Verification:** automated integration test; not written yet
- **Scope:** `POST /webhook`
- **Rationale:** A slow answer makes the provider resend, which adds duplicate deliveries.
- **Source:** [PRD-001](../prds/PRD-001-idempotent-whatsapp-webhook.md); [CHALLENGE.md, Context](../../CHALLENGE.md#context)

## Flexibility
<!-- author-stamp: session=bd9ca370-9b20-490c-a699-f739015b51bf | author=Kaio Vinícios <kvsgpro@outlook.com> | at=2026-12-18T14:25:27-03:00 -->

### NFR-005 — The whole system starts with one command
<!-- author-stamp: session=bd9ca370-9b20-490c-a699-f739015b51bf | author=Kaio Vinícios <kvsgpro@outlook.com> | at=2026-12-18T14:25:27-03:00 -->

- **Characteristic:** Flexibility (installability)
- **Requirement:** The system shall start with `docker compose up`: the service, its workers, the fake provider, Redis and the database.
- **Fit criterion:** On a fresh clone, on a machine with only Docker installed, `docker compose up` brings every service up with no other command to run and no file to create.
- **Verification:** manual check on a fresh clone before each delivery
- **Scope:** whole system
- **Rationale:** The challenge evaluates how easy the project is to run.
- **Source:** [PRD-001](../prds/PRD-001-idempotent-whatsapp-webhook.md); [CHALLENGE.md, Deliverables](../../CHALLENGE.md#deliverables)

## Security
<!-- author-stamp: session=bd9ca370-9b20-490c-a699-f739015b51bf | author=Kaio Vinícios <kvsgpro@outlook.com> | at=2026-12-18T14:25:27-03:00 -->

### NFR-006 — Only fictitious personal data
<!-- author-stamp: session=bd9ca370-9b20-490c-a699-f739015b51bf | author=Kaio Vinícios <kvsgpro@outlook.com> | at=2026-12-18T14:25:27-03:00 -->

- **Characteristic:** Security (confidentiality)
- **Requirement:** The repository shall contain only fictitious personal data: every name, phone number, CPF and message text in code, fixtures, seeds, tests and documents is synthetic.
- **Fit criterion:** No personal data of a real person anywhere in the repository or its Git history.
- **Verification:** manual review of fixtures, seeds and test data in every pull request
- **Scope:** whole repository
- **Rationale:** The domain is healthcare. Health data is sensitive personal data under the LGPD (Lei nº 13.709/2018, art. 5, II), and the jobs README forbids real data in any challenge.
- **Source:** [PRD-001](../prds/PRD-001-idempotent-whatsapp-webhook.md); [CHALLENGE.md, General rules](../../CHALLENGE.md#general-rules)
