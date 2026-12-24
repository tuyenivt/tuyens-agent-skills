---
name: backend-idempotency
description: Design and review idempotency for retryable POST endpoints and event consumers - keys, dedup tables, atomic check-and-act, TTL. Stack-adaptive.
metadata:
  category: integration
  tags: [idempotency, retries, integration, safety, multi-stack]
user-invocable: false
---

# Idempotency

> Load `Use skill: stack-detect` first to determine the project stack.

## When to Use

- POST or PATCH operations with side effects
- Operations retried over unreliable networks
- Event and message consumers (webhooks, queues, brokers)

## Rules

- Repeated calls with the same idempotency key must return the same result without re-executing side effects. The two exceptions: a key whose first execution is still in flight gets the in-flight response below, and a key re-sent with a different payload is rejected.
- Idempotency state lives in the database (not memory, not cache alone). A domain table whose natural key is unique (one posting per event id) is itself the store when the side effect is database-local: replay re-reads the domain row, mismatch compares the request to the stored fields, and there is no in-flight state to report. An external side effect called directly, not through an outbox row, always needs the key table below.
- Database-local side effects: the idempotency check and the business operation run in a single transaction that ends by writing the stored response. External side effects called directly (gateway, email): commit `processing` first - see Record schema and lifecycle.
- Use database-level uniqueness for atomicity: a unique constraint plus a conditional insert (`INSERT ... ON CONFLICT DO NOTHING` on PostgreSQL 9.5+ and SQLite 3.24+; on MySQL a plain `INSERT` catching error 1062 - `ON DUPLICATE KEY UPDATE` row counts flip under the `CLIENT_FOUND_ROWS` driver flag, and `INSERT IGNORE` downgrades duplicate, null, and foreign-key errors alike to warnings). Never check-then-act, even inside a transaction. An advisory lock serializes concurrent attempts but stores nothing, so a later retry re-executes; it complements the unique constraint, never replaces it.
- A key is required, not optional, on an endpoint whose side effect is financial or irreversible: a request without one - an empty header value counts as without - is rejected with `400`, never processed unprotected. On a GraphQL mutation the key is a required argument (`idempotencyKey: String!`): an omitted key fails schema validation (`400` under `application/graphql-response+json`, `200` with `errors` under `application/json`), and the resolver still rejects an empty string with a field error (`200`, `errors`, and `data.<field>: null` - or `data: null` when the field's type is non-null).
- A client-generated key is scoped to its caller (the authenticated principal, or the API key or tenant when there is no user): the unique constraint is `(caller_id, idem_key)`, or one caller's key replays another caller's stored response.
- Set a TTL on stored idempotency records. It bounds growth, but it also bounds the guarantee: once the TTL sweep deletes an expired record the same key executes again as new (a row not yet swept still replays). Set it longer than the longest retry window any client or broker can produce (HTTP client retries run hours; SQS retention reaches 14 days; manual replays are the long tail), not to whatever keeps the table small; with the retry window unknown, use at least 24 h for HTTP clients and the source's configured retention for consumers (SQS: the queue's `MessageRetentionPeriod`; Kafka: the topic's `retention.ms`, default 7 days, and for `-1` the longest replay the team supports), marked assumed. A domain-table unique key has no TTL; that is the point of using it.
- Prefer natural business keys when one exists - they prevent duplicates across client sessions and across re-emitted events. Client-generated UUIDs and broker message IDs are the fallback: a message ID dedups deliveries, the natural key dedups the effect.

## Patterns

### Key strategy selection

| Strategy              | When to use                                                | Example                                                 |
| --------------------- | ---------------------------------------------------------- | ------------------------------------------------------- |
| Natural business key  | Operation has inherent uniqueness (one payment per order)  | `order_id + payment_type` as composite                  |
| Client-generated UUID | Generic POST endpoints with no natural key                 | `Idempotency-Key: "550e8400-e29b-41d4-a716-446655440000"` |
| Content hash          | Same payload should always produce the same result         | SHA-256 of normalized request body                      |
| Message ID            | Event consumer deduplicating broker redelivery only - a producer publishing the same business event twice mints fresh broker IDs, so end-to-end dedup keys on the payload's event `id` or a natural key | Kafka `(topic, partition, offset)`, SQS `MessageId` (redelivery); RabbitMQ has none unless the producer sets `message_id`; payload event `id` (end-to-end) |

A consumer's dedup key is `(handler, event id)`: two handlers of one event never share a row. Each consumer group keeps its own dedup state; another group consuming the same topic is irrelevant to it. A domain table whose unique key is a different id than the event (one posting per charge id) dedups the effect, not the delivery: it is the store only when every event producing that effect may collapse to one row; otherwise the dedup table keyed by event id stays.

### Atomic check-and-act

```sql
-- Bad - check-then-act races: two concurrent requests both pass the check
SELECT * FROM idempotency_keys WHERE idem_key = :k;   -- not found
-- ... execute business logic ...
INSERT INTO idempotency_keys (idem_key, ...) VALUES (:k, ...);

-- Good (PostgreSQL; SQLite 3.35+ with the `expires_at` expression below) - the unique constraint decides the winner atomically
INSERT INTO idempotency_keys (caller_id, idem_key, status, request_hash, expires_at)
VALUES (:caller, :k, 'processing', :hash, now() + :ttl)
ON CONFLICT (caller_id, idem_key) DO NOTHING
RETURNING idem_key;
-- Row returned: this request owns the key - proceed.
-- No row (READ COMMITTED; under REPEATABLE READ or SERIALIZABLE SQLSTATE 40001 is raised instead, by a concurrent holder or,
--   under SERIALIZABLE, by SSI with no holder - roll back and rerun the insert in a new transaction): the holder's row is committed. Roll back this
--   transaction, then re-read in a new short transaction with a locking read held to its end
--   (SELECT ... FOR SHARE; MySQL 5.7 LOCK IN SHARE MODE; SQL Server FROM ... WITH (HOLDLOCK); SQLite: a plain read inside a write transaction),
--   and branch inside it:
--   no row (a TTL sweep ran in between)  -> retry the insert once; a second miss is a 500
--   request_hash differs                 -> 422, whatever the status
--   processing                           -> in-flight response (below)
--   completed/failed                     -> replay the stored response
```

`(caller_id, idem_key)` is declared `PRIMARY KEY` (or `UNIQUE`) - the constraint is the mechanism. `key` is a reserved word on MySQL; use a column name that is portable. MySQL: `INSERT` and catch 1062 (1213 or 1205 is a rerun, not a conflict); `NOW() + INTERVAL :ttl_hours HOUR`; no `RETURNING`. SQL Server: `INSERT` and catch 2627 (constraint) or 2601 (unique index) (1205 is a rerun, not a conflict); `DATEADD(hour, :ttl_hours, SYSUTCDATETIME())`; `OUTPUT inserted.idem_key` between the column list and `VALUES` in place of `RETURNING` (`OUTPUT ... INTO` a table variable when the table has triggers). SQLite: `datetime('now', '+' || :ttl_hours || ' hours')`, and the connection has a nonzero busy timeout (`PRAGMA busy_timeout` or the driver's timeout option; SQLite's own default is 0) - at 0 a competing insert fails with `SQLITE_BUSY` instead of waiting for the holder; a transaction that reads before its first write opens with `BEGIN IMMEDIATE`, since a deferred one that has read fails with `SQLITE_BUSY` whatever the timeout. `:ttl` is set from the retry window (Rules), never a fixed literal.

### Record schema and lifecycle

Store enough to replay the original response and to reconcile: `caller_id`, `idem_key`, `status` (`processing | completed | failed`), `request_hash` (over the method, path, and body; over the method, path, and query when there is no body), `response_code`, `response_body`, `expires_at`, and for external side effects `provider_key` (the idempotency key sent to the provider) and `correlation_id` (stored in the provider's metadata); the domain row holds what is needed to rebuild the provider request. If the same key arrives with a different `request_hash`, reject with `422` - never replay a response for a different payload.

- Side effects inside the database: dedup insert, business operation, and the `UPDATE ... SET status = 'completed', response_code, response_body` in one transaction. A crash rolls everything back, so a retry re-executes cleanly; `processing` is never observed by others, and a transient error leaves no row. An external effect sent through an outbox row in that transaction keeps the operation in this case.
- Side effects outside the database (payment gateway, email): commit `processing` first, execute, then commit `completed` with the response. A row stuck in `processing` past the operation timeout means outcome unknown - never silently re-execute. Reconciliation is a designed component, not a note: a periodic sweeper queries rows in `processing` older than the timeout and resolves each against the provider - within the provider's key lifetime (Stripe API v1: 24 hours from first use, and a re-send replays the recorded outcome, errors included; API v2: 30 days, and a re-send re-runs failed work and skips work that succeeded - the sweeper reads the provider's API version for both the lifetime and what a re-send does) re-send the same request with `provider_key` and take the outcome it returns, except a replayed `5xx`, which is still outcome unknown - look the operation up by `correlation_id` (a provider `409` means still in flight: wait, do not resend); past that lifetime look the operation up by `correlation_id`, never re-send - alerting on any it cannot settle. The timeout is the provider's own maximum response time plus a margin - shorter and you sweep live operations, longer and money sits unreconciled. An endpoint with external side effects and no sweeper is an incomplete implementation. A downstream that documents no idempotency key (an internal service, a partner webhook) is resolved by lookup only, and key support is stated as a requirement on it in that operation's Recommendation; with no lookup either, the sweeper alerts a person and never re-sends.
- An external call that provably had no effect (connection refused) deletes its `processing` row, so a retry executes.
- `completed` and `failed` both replay the stored response. `failed` records deterministic business failures (e.g., insufficient funds).

### In-flight duplicate

When a key exists with `status = 'processing'`, the original is still running. Return `409 Conflict` (the response the Idempotency-Key draft specifies), optionally with `Retry-After` as advice. Do not start a second execution. A gateway timeout shorter than the operation (a load balancer answering `504` while the handler still runs) makes the client retry into this `409`; raise the gateway timeout above the operation's, or answer `202` with a status URL.

### Event / message consumer

```
# Bad - blind apply on every delivery
on payment_intent.succeeded(event):
    order.status = PAID
    order.save()

# Good - dedup row and state change in one transaction (database-local effect: no status column needed)
on payment_intent.succeeded(event):
    try:
        with transaction:
            if dedup.insert(handler, event.id, expires_at) == 0:   # a committed dedup row exists (the insert waits while
                return                                            # its holder is uncommitted): applied - drop the redelivery
            if order.status == PAID: return               # terminal state - keep the dedup row, drop
            if order.status != AWAITING_PAYMENT:          # not applicable yet - roll back so nothing is recorded
                raise NotYetApplicable
            order.status = PAID
            order.save()
    except NotYetApplicable:
        park(event)                                       # its own transaction; or nack / leave uncommitted
# Crash mid-handler rolls back the dedup row too - the next delivery reprocesses
# instead of silently dropping the event.
```

A competing delivery's conditional insert blocks on the unique index until the holder commits or aborts, so a conflict (`0` rows on PostgreSQL READ COMMITTED and SQLite, error 1062 on MySQL, error 2627 or 2601 on SQL Server) always means applied, SQLSTATE 40001 under PostgreSQL REPEATABLE READ or SERIALIZABLE means roll back and rerun the delivery in a new transaction (the insert returns `0` once the holder's row is committed; under SERIALIZABLE the insert itself raises 40001 with no holder, so 40001 alone never means applied), a holder that aborted lets the insert succeed, and on InnoDB a waiter can get error 1213 (deadlock) or 1205 (lock wait timeout) instead - roll back and rerun, never applied; on SQLite the wait is on the database write lock, bounded by the busy timeout, and `SQLITE_BUSY` at its expiry is likewise roll back and rerun, never applied; a consumer that calls an external effect directly (a send, a charge), not through an outbox row, uses the HTTP-style key table with `processing` instead, and a duplicate delivery that finds the key `processing` is left unconsumed for redelivery, never answered `409`. `park` writes in its own transaction - anything written inside the rolled-back one is lost. Redelivery after a rollback is broker-specific: SQS redelivers after the visibility timeout (SQS FIFO blocks the whole message group until a redrive policy's `maxReceiveCount` sends it to the DLQ, or until retention expires when no redrive policy is set); RabbitMQ redelivers on a nack/reject with `requeue=true` (on 4.0 quorum queues up to the default `delivery-limit` of 20, then dead-lettered or dropped; on 4.4 a `basic.reject` requeue still counts toward it and a `basic.nack` requeue does not, so a nacking consumer bounds its own retries, then nacks with `requeue=false`) or when the channel closes, or on `consumer_timeout` (default 30 minutes on 3.8.17+; 4.0 closes the channel, 4.4 cancels the consumer and requeues on a quorum queue and does not enforce it on a classic one) - a nack with `requeue=false` dead-letters or drops it; Kafka does not - the consumer must not commit the offset and must `seek` back to it, or a later commit skips the record for good; Celery re-executes with `acks_late=True` when the worker's broker connection drops, on the Redis and SQS transports also when a task outlives the broker's `visibility_timeout` (Redis default 1 hour; the original may still be running), and with any ack mode when an ETA, countdown, or retry delay exceeds it, on child-process loss only with `task_reject_on_worker_lost=True`, and on `autoretry_for` - every retry path the dedup must cover. External events may arrive out of order - check entity state, and distinguish "already applied" (consume) from "not applicable yet" (leave unconsumed) so the event is never lost; an event consumed without its effect applied is a lost event and in scope here. A consumer whose dedup row stores the payload hash, or whose store is the domain table, compares the event with it on a `0` insert; the same event id with a different hash is logged and the delivery dead-lettered - there is no caller to answer `422`.

### Stack-specific application

After stack-detect, wire the pattern in the detected ecosystem: the framework's transaction management around the dedup insert, business operation, and completion write; the engine's conflict handling (`ON CONFLICT`, error 1062, error 2627/2601); for HTTP, a middleware or service wrapper. For background jobs, broker dedup covers only part of the flow: SQS FIFO deduplication IDs suppress duplicates for a fixed 5-minute window; Kafka exactly-once covers consume-transform-produce within Kafka. A consumer writing to an external store, or any retry window longer than the broker's, still needs application-layer dedup.

Write `<language> (no framework detected)` when stack-detect reports a known `Language` and `Framework: unknown`, and `unknown` when `Language` is `unknown`; in both cases carry the framework-docs recommendation in the `Notes` line. `**Engine:**` is stack-detect's `Database` value, else the datastore the reviewed code or the design names, which selects the conflict mechanism above. When Engine is `unknown` and neither names a datastore, state idempotency as a requirement on that choice - the store must support an atomic conditional insert (unique constraint or conditional write) - as a `Gaps` entry with `Missing: store capability`.

## Output Format

Consuming workflows parse this structure. Order gaps by severity, High first. The stack-detect block is not emitted; its values fill the Stack and Engine lines.

```
## Idempotency Assessment

**Stack:** {language / framework | <language> (no framework detected) | unknown}

**Engine:** {stack-detect Database value, else the datastore the reviewed code or design names | unknown}

**Notes:** {"consult the framework's transaction docs to wire the pattern" when Stack is unknown or has no framework detected | omitted otherwise}

### Gaps                                        {when at least one gap}

- [Severity: High | Medium | Low] {operation or endpoint} - {gap description}
  - Missing: {one or more, comma-separated: idempotency key (none, or accepted and never read - values that presuppose a working key are then not listed), key not required, key not caller-scoped, key reused by the client for a new operation, natural key unused, natural key not unique, dedup table (absent, or not durable - an in-process map or cache), atomic conditional insert, transactional check, locking re-read, retry bound on re-read, processing commit before external call, completion write, reconciliation sweeper, reconciliation fields (provider key stored and sent on every attempt, in-process retries included; correlation id), provider key lifetime, entity-state guard (the entity's status or existence unchecked, or an update that matched no row ignored), in-flight response, gateway timeout below operation, redelivery path (offset committed before the effect, no seek, park inside the rolled-back transaction, a dead letter nothing replays), handler-qualified key, payload mismatch guard, TTL (absent or shorter than the retry window), store capability}
  - Risk: {the duplicate or lost effect - e.g., double charge, double publish, double insert, lost event}
  - Recommendation: {concrete pattern and mechanism for the detected stack, citing the file where the fix lands even when it is outside the reviewed set, or the design component that must carry it}

### No Gaps Found                               {instead, when none: one sentence stating idempotency is adequate}
```

**Severity** - by the consequence of the defect (a duplicate or a lost effect), not by which element is missing:

- **High**: the duplicated or lost effect is financial or irreversible (a charge, a refund, an order shipped, an email or webhook sent, a payment event consumed unapplied), whatever element is missing - including a TTL shorter than the retry window, a key that is accepted but not required, and a key not scoped to its caller (cross-caller replay leaks another caller's response)
- **Medium**: the duplicate or loss is a recoverable database write (a consumer without dedup on a non-idempotent write - a counter increment, an appended row - or a missing entity-state guard on a non-financial entity)
- **Low**: hygiene with no duplicate reachable today - a natural business key available but not used, a dedup key not qualified by handler where only one handler exists

One `Gaps` entry per operation - a handler or consumer together with every call it makes and every layer (router, middleware) that guards it; every missing element of that operation goes in its one `Missing` list, and its Recommendation carries one fix per element. A domain table meant as the store (the code reads the domain row to detect a repeat) but lacking the constraint is `natural key not unique`; `dedup table` is written when no durable store exists (none, or an in-process map or cache). The reviewed set is the named operations; a defect in an adjacent file is reported when it sits on a named operation's retry path, and a guard or fix in a file the review did not read is reported from what the reviewed code shows, the entry ending `(unverified - <file> not read)`. A race between two first executions under different keys (two workers claiming the same batch row, a read-modify-write on a balance) is `architecture-concurrency`'s finding: name it in the Recommendation, not in `Missing`. In design mode (no code yet), `Gaps` holds the requirements the design must satisfy, with `Risk:` stating the consequence if omitted; a review mixing implemented and proposed side effects handles each in its own entry, and the code decides which is which when a document's labels are stale. A side effect dispatched before the business transaction commits (an event published or an email sent from inside it) is `backend-transaction-patterns`' finding: name it in the Recommendation, not in `Missing`; an external call made before the `processing` row commits is this skill's `processing commit before external call`.

## Avoid

- Relying on client retries without server-side protection
