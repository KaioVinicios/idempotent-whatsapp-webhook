# Idempotent WhatsApp webhook with a queue

> Translated from Portuguese. Sources: the challenge [`desafios/webhook-idempotente.md`](https://github.com/JulioPeixoto/analu-jobs/blob/main/desafios/webhook-idempotente.md) and the [jobs README](https://github.com/JulioPeixoto/analu-jobs/blob/main/README.md) of the `analu-jobs` repository, retrieved on 2026-12-18. If this translation and the originals disagree, the originals prevail.
>
> [Analu](https://analu.app) is a WhatsApp assistant for medical offices and clinics: it talks to patients, books, reschedules and confirms appointments, and gives the clinic a dashboard with schedule, patients and finances. This challenge is in the Backend list, which the jobs README recommends for the Software Engineer Intern role.

## Context

Every message a patient sends on WhatsApp reaches us through a **webhook**: the provider makes a `POST` to our server. But the provider:

- may send the **same message more than once**
- expects a fast answer (if we take too long, it resends)
- is sometimes down when we try to reply

And patients often send several messages in a row: "hi", "how are you?", "I'd like to book an appointment". Replying three times feels odd.

Your job is to receive these messages, process each one **exactly once** and reply without duplicating.

## The provider (simulated)

You will also build a **fake provider**, a separate server that:

1. Fires webhooks at your server in the format below
2. Sometimes resends the same webhook (configurable, e.g. 20% of the time)
3. Exposes `POST /messages` for you to send replies, and fails part of them (configurable, e.g. 10% with HTTP 500)
4. Stores everything it received on `POST /messages`, so you can check whether any reply was duplicated

```json
{
  "event": "message.received",
  "message": {
    "id": "wamid.ABC123",
    "from": "+5511900000001",
    "to": "+5511900009999",
    "text": "I'd like to book an appointment",
    "timestamp": "2027-03-01T09:00:00-03:00"
  }
}
```

## Deliverables

- [ ] `POST /webhook`: validates the payload, puts it on the queue and answers `200` quickly (without processing it there)
- [ ] A queue with a worker (BullMQ + Redis, or another one; justify the choice)
- [ ] A message with the same `id` is processed **only once**, even when it arrives twice at the same time
- [ ] The worker saves the message to the database and replies to the patient (the reply can be fixed, such as "We received your message!")
- [ ] A failed reply is retried with backoff, **without** sending two replies when the first attempt actually succeeded
- [ ] `docker compose up` starts everything (your server, the fake provider, Redis, the database)
- [ ] A test that fires 1,000 webhooks with resends and failures and, at the end, checks that every message was saved once and every message was replied to once

## Bonus

- [ ] **Grouping (debounce):** messages from the same patient sent less than N seconds apart produce a single reply
- [ ] Webhook signature: the provider signs the body with HMAC and you reject anything that does not match
- [ ] Dead letter: a message that failed every attempt goes to a place where it can be inspected and reprocessed
- [ ] A "typing..." indicator while processing, without a failure in it bringing the job down

## Hard core

- [ ] Ordering: messages from the same patient are processed in the order they were sent, even with several workers running in parallel
- [ ] Explain in the README what happens if the worker dies **after** sending the reply and **before** marking it as sent, and how your system handles it

## What we evaluate

- Real idempotency (not just "most of the time")
- Understanding of partial failures and retries
- Tests that prove the behavior under resends and concurrency
- How easy it is to run the project

## Rules from the jobs README

These apply to every challenge in `analu-jobs`.

### General rules

- **Always fictitious data.** This is healthcare: no names, phone numbers or CPFs (Brazilian taxpayer IDs) of real people (LGPD, the Brazilian data protection law).
- **TypeScript** is preferred, but not mandatory. If you choose another language, say why in the README.
- You may use AI to write code. You must be able to explain every line in the conversation afterwards.
- Small commits with clear messages count in your favor.

### How to deliver

1. Solve it in a **public** repository of yours on GitHub.
2. Write a README saying how to run it, what you did, what you left out and why.
3. Share the repository with [JulioPeixoto](https://github.com/JulioPeixoto) on GitHub.

You do not need to do every bonus. It is better to deliver the basics well done, tested and explained than everything half done.

### What we look at in any challenge

- Is the business rule right, including the edge cases?
- Are there tests for what matters?
- Is the code easy to read for someone who did not write it?
- Does the README make clear how to run it and which decisions were made?

### Suggested stack

This is what Analu uses. You do **not** need to know all of it, but using it in the challenge would be good. Only the parts that concern this challenge are listed; the jobs README also lists the frontend and AI stacks.

- TypeScript everywhere, in a monorepo with [Turborepo](https://turbo.build) and [Bun](https://bun.sh)
- [Hono](https://hono.dev) with typed RPC and OpenAPI
- PostgreSQL with [Drizzle ORM](https://orm.drizzle.team)
- Queues with [BullMQ](https://docs.bullmq.io) and Redis (WhatsApp messages, reminders, billing)
- Tests with `bun test`
- Sentry and OpenTelemetry to know what happens in production
- GitHub Actions for CI
