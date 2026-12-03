# Pigeon - Webhook Delivery Service

A service that accepts events and delivers them to subscriber URLs over HTTP, and keeps trying when the other side misbehaves.

I'm building it from scratch, in public, to get better at backend engineering: API design, concurrency, failure handling, and system design under load.

## What a webhook is

When something happens in one system, it tells another system by sending an HTTP `POST` to a URL that system registered in advance. That's the whole idea. The hard part is everything around it: the receiver is slow, down, or returning errors, and events still have to arrive.

This service sits in the middle:

1. A producer calls this service's API to say "this event happened."
2. This service delivers the event to every subscriber that registered for it.
3. It records what happened to each delivery.

## Version 1

The smallest thing that works end to end.

- Register one subscriber URL.
- Accept an event through the API.
- Deliver that event to the subscriber with an HTTP `POST`.
- Record whether the delivery succeeded or failed.

Not in version 1: retries, multiple subscribers, authentication, signing, rate limits, a dashboard.

## Open design questions

Decisions I need to make and write down before or while building version 1.

- What does an event look like? Which fields are required?
- What does a producer get back when it submits an event: the delivery result, or just an acknowledgement?
- What counts as "delivered"? Which status codes, and how long do I wait?
- Where do events and delivery records live, and what survives a restart?
- What happens to an event that arrives while a delivery is still in progress?

Answers go in [`docs/decisions.md`](docs/decisions.md) with the reasoning, including the options I rejected.

## Roadmap

Each step is added only after the previous one works and has been load tested.

1. Retries with backoff, and a dead-letter list for events that never get through
2. A worker pool, with graceful shutdown that doesn't lose in-flight deliveries
3. Multiple subscribers and event types
4. Signed payloads so subscribers can verify the sender
5. Idempotency keys so a producer can safely resubmit
6. Per-subscriber rate limits, and backing off from subscribers that keep failing
7. Delivery log with a replay endpoint
8. Load testing, with a write-up of what broke first and why
9. Deployment

## Later

Ideas that are not allowed to interrupt the current step.

-

## How I'm building this

- No tutorials for the project as a whole; language and library docs are fine.
- Design on paper first, then code, then load test until something breaks, then fix that one thing.
- A fake subscriber server lives in this repo for testing. It can be told to be slow, fail, or go down.
- I post an update after every session, not just when something works.

## Running it

Coming with version 1.

## Build log

| Date | What I built | What broke | What I learned |
| --- | --- | --- | --- |
| 2026-12-03 | Repo and README | | |
