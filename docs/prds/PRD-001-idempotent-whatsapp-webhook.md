---
id: PRD-001
title: "Idempotent WhatsApp webhook"
status: draft
owner: "Kaio Vinícios"
---

# PRD-001 — Idempotent WhatsApp webhook
<!-- author-stamp: session=bd9ca370-9b20-490c-a699-f739015b51bf | author=Kaio Vinícios <kvsgpro@outlook.com> | at=2026-12-18T14:25:07-03:00 -->

## Problem
<!-- author-stamp: session=bd9ca370-9b20-490c-a699-f739015b51bf | author=Kaio Vinícios <kvsgpro@outlook.com> | at=2026-12-18T14:25:07-03:00 -->

Patients write to clinics over WhatsApp, and each message reaches the service as a webhook `POST` from the provider. The provider delivers each message at least once: it may send the same message more than once, it resends when the service is slow to answer, and it is sometimes down when the service sends a reply. Patients also send several short messages in a row.

A service that processes every delivery as it arrives stores duplicates and answers the same message more than once. A service that retries a failed reply without care answers twice when the first attempt had in fact been delivered. Both are visible to the patient.

Source: [CHALLENGE.md](../../CHALLENGE.md#context).

## Goals
<!-- author-stamp: session=bd9ca370-9b20-490c-a699-f739015b51bf | author=Kaio Vinícios <kvsgpro@outlook.com> | at=2026-12-18T14:25:07-03:00 -->

- Every message is stored exactly once, however many times it is delivered and however concurrent those deliveries are.
- Every message gets exactly one reply, including when the provider fails part of the send attempts.
- The webhook answers the provider quickly, without processing the message in the request.
- Anyone can start the whole system with one command and watch a test prove the guarantees above.

## Non-goals
<!-- author-stamp: session=bd9ca370-9b20-490c-a699-f739015b51bf | author=Kaio Vinícios <kvsgpro@outlook.com> | at=2026-12-18T14:25:07-03:00 -->

- Meaningful replies: the reply text is fixed ("We received your message!"); no LLM, no scheduling.
- A real WhatsApp provider: the system talks only to the fake provider built in this project.
- A clinic dashboard or any other UI.
- Production deployment: the challenge asks only for `docker compose up`.

## Success metrics
<!-- author-stamp: session=bd9ca370-9b20-490c-a699-f739015b51bf | author=Kaio Vinícios <kvsgpro@outlook.com> | at=2026-12-18T14:25:07-03:00 -->

| Metric | Baseline | Target | Source (event / query) | Measured at |
| ------ | -------- | ------ | ---------------------- | ----------- |
| Messages stored more than once | n/a (new system) | 0 | 1,000-webhook end-to-end test, database records per `message.id` | every test run |
| Messages replied to more than once | n/a (new system) | 0 | same test, fake provider's record of `POST /messages` | every test run |
| Messages never stored or never replied to | n/a (new system) | 0 | same test, both records compared with the webhooks fired | every test run |

## Users
<!-- author-stamp: session=bd9ca370-9b20-490c-a699-f739015b51bf | author=Kaio Vinícios <kvsgpro@outlook.com> | at=2026-12-18T14:25:07-03:00 -->

- **Patients** who write to a clinic on WhatsApp and expect one answer, not three.
- **Analu reviewers**, who evaluate the delivery against [What we evaluate](../../CHALLENGE.md#what-we-evaluate).

No personas are documented in `knowledge/product/` yet.

## Scope
<!-- author-stamp: session=bd9ca370-9b20-490c-a699-f739015b51bf | author=Kaio Vinícios <kvsgpro@outlook.com> | at=2026-12-18T14:25:07-03:00 -->

### In scope
<!-- author-stamp: session=bd9ca370-9b20-490c-a699-f739015b51bf | author=Kaio Vinícios <kvsgpro@outlook.com> | at=2026-12-18T14:25:07-03:00 -->

- `POST /webhook`: validate the payload, enqueue it and answer `200` without processing it.
- A queue and a worker that store each message and reply to the patient with a fixed text.
- Deduplication by `message.id`, including deliveries of the same id that arrive at the same time.
- Retries with backoff for failed replies, without a second reply when an earlier attempt succeeded.
- The fake provider, as a separate server.
- `docker compose up` for the whole system.
- The 1,000-webhook end-to-end test.
- The bonus and hard core items, as later phases of the [release plan](#release-plan).

### Out of scope
<!-- author-stamp: session=bd9ca370-9b20-490c-a699-f739015b51bf | author=Kaio Vinícios <kvsgpro@outlook.com> | at=2026-12-18T14:25:07-03:00 -->

- Event types other than `message.received`, and messages other than text.

## Constraints and dependencies
<!-- author-stamp: session=bd9ca370-9b20-490c-a699-f739015b51bf | author=Kaio Vinícios <kvsgpro@outlook.com> | at=2026-12-18T14:25:07-03:00 -->

### From the challenge
<!-- author-stamp: session=bd9ca370-9b20-490c-a699-f739015b51bf | author=Kaio Vinícios <kvsgpro@outlook.com> | at=2026-12-18T14:25:07-03:00 -->

Source: [CHALLENGE.md](../../CHALLENGE.md).

- **The fake provider is part of this project and runs as a separate server.** It fires webhooks in the payload format of the challenge, resends a configurable share of them (20% in the example), fails a configurable share of `POST /messages` (10% with HTTP 500 in the example) and records every `POST /messages` it receives, so duplicate replies can be counted.
- **The payload format is given:** `event`, and `message` with `id`, `from`, `to`, `text` and `timestamp`. `message.id` is the key that identifies a message across deliveries.
- **`POST /webhook` only validates, enqueues and answers `200`.** No processing happens in the request, because a slow answer makes the provider resend.
- **Processing happens in a queue worker.** BullMQ with Redis is suggested; any other queue must be justified.
- **Exactly once holds under concurrency.** Two deliveries of the same id at the same time still produce one stored message, and the challenge rejects "most of the time".
- **Retries use backoff and must not duplicate a reply** when an attempt reported as failed had in fact been delivered.
- **`docker compose up` starts everything:** the server, the fake provider, Redis and the database.
- **An automated test proves the guarantees:** it fires 1,000 webhooks with resends and failures and checks at the end that every message was stored once and replied to once.
- **The README explains the crash window** (hard core): what happens if the worker dies after sending a reply and before recording it as sent, and how the system handles it.

### From the jobs README
<!-- author-stamp: session=bd9ca370-9b20-490c-a699-f739015b51bf | author=Kaio Vinícios <kvsgpro@outlook.com> | at=2026-12-18T14:25:07-03:00 -->

Source: [CHALLENGE.md, Rules from the jobs README](../../CHALLENGE.md#rules-from-the-jobs-readme).

- **Fictitious data only.** The domain is healthcare, so no name, phone number or CPF of a real person may appear anywhere: code, fixtures, seeds, tests or documents (LGPD).
- **TypeScript is preferred.** Another language is allowed if the README says why.
- **The suggested stack** is Bun, Hono, PostgreSQL with Drizzle, Redis with BullMQ and `bun test`. Using it counts in favor; it is not mandatory.
- **AI assistance is allowed,** but the author must be able to explain every line.
- **Small commits with clear messages** count in favor.
- **Delivery:** a public GitHub repository, shared with the reviewer, with a README that says how to run the project, what was done, what was left out and why.
- **Priority:** the core done well, tested and explained is worth more than every bonus half done.

## Risks and assumptions
<!-- author-stamp: session=bd9ca370-9b20-490c-a699-f739015b51bf | author=Kaio Vinícios <kvsgpro@outlook.com> | at=2026-12-18T14:25:07-03:00 -->

| Assumption or risk | Impact if wrong | How we will validate |
| ------------------ | --------------- | -------------------- |
| An HTTP 500 from `POST /messages` does not tell whether the reply was delivered. | A retry after a hidden success sends a second reply. | The 1,000-webhook test, with the fake provider also failing after it has recorded a reply. |
| The worker can die between sending a reply and recording it as sent. | The job is retried after the restart and the patient gets a second reply. | A test that stops the worker at that point (hard core). |
| Deliveries of the same id can reach two workers at the same time. | A check-then-insert race stores the message twice. | A test that delivers the same id in parallel. |
| Retries with the example failure rate always end in a delivered reply within the attempt limit. | A message stays without a reply and the 1,000-webhook test fails intermittently. | Choose the attempt limit from the failure rate; run the test repeatedly before delivery. |

## Release plan
<!-- author-stamp: session=bd9ca370-9b20-490c-a699-f739015b51bf | author=Kaio Vinícios <kvsgpro@outlook.com> | at=2026-12-18T14:25:07-03:00 -->

1. **Core:** every item of [Deliverables](../../CHALLENGE.md#deliverables). This is the delivery that must be complete, tested and explained.
2. **Bonus:** grouping (debounce), HMAC webhook signature, dead letter with reprocessing, and the "typing..." indicator. Grouping changes the reply guarantee from one reply per message to one reply per group of messages, so the success metrics change with it.
3. **Hard core:** per-patient ordering with several workers in parallel, and the README explanation of the crash window.

## Open questions
<!-- author-stamp: session=bd9ca370-9b20-490c-a699-f739015b51bf | author=Kaio Vinícios <kvsgpro@outlook.com> | at=2026-12-18T14:25:07-03:00 -->

- How fast must `POST /webhook` answer? The challenge says only "quickly". — Kaio Vinícios
- What is the retry policy: maximum attempts, backoff curve, and what happens after the last attempt before the dead letter bonus exists? — Kaio Vinícios, in the queue ADR
- May the fake provider's `POST /messages` accept an idempotency key, or must it behave like a provider without one? This decides how exactly-once replies are achieved. — Kaio Vinícios, in an ADR
- Should the fake provider's failures include replies it recorded but answered with HTTP 500? The challenge's "the first attempt actually succeeded" suggests so. — Kaio Vinícios
- Which language, runtime and queue? The jobs README prefers TypeScript and suggests Bun and BullMQ. — Kaio Vinícios, in ADRs
- If grouping ships, what is N, the window in seconds? — Kaio Vinícios

---

Stories that implement this PRD cite `prd: PRD-001`; their list comes from the epic in GitHub Projects or from the generated traceability matrix, not from this file.
