# payments-event-service

An event-driven payment settlement service built with **Java 21, Spring Boot 3, Apache Kafka and PostgreSQL**.
It accepts payments over a REST API, publishes them to Kafka, and settles them asynchronously by
posting double-entry ledger lines — with **exactly-once effects** even though Kafka only guarantees
at-least-once delivery.

The design mirrors the patterns used in real banking and payment platforms: idempotency keys on the
write API, a transactional inbox on the consumer, ordered partitions per payment, and a dead-letter
topic for poison messages.

[![CI](https://github.com/eklavyachamp28/payments-event-service/actions/workflows/ci.yml/badge.svg)](https://github.com/eklavyachamp28/payments-event-service/actions/workflows/ci.yml)

## Architecture

```mermaid
flowchart LR
    C[Client] -- "POST /api/payments\nIdempotency-Key" --> API[Payment API]
    API -- "INSERT payment (PENDING)" --> DB[(PostgreSQL)]
    API -- "after commit" --> T1[[payments.initiated]]
    T1 --> CONS[Settlement consumer]
    CONS -- "one transaction:\ninbox row + 2 ledger lines + status" --> DB
    CONS --> T2[[payments.settled]]
    CONS -. "retries exhausted" .-> DLT[[payments.initiated.DLT]]
```

**Flow**

1. `POST /api/payments` with an `Idempotency-Key` header stores the payment as `PENDING`.
   Replaying the same key returns the original payment (`200`) instead of creating another (`201`).
2. After the database transaction commits, a `PaymentInitiated` event is published, keyed by payment id
   so every event for one payment lands on the same partition and stays ordered.
3. The settlement consumer runs **one transaction** that inserts the event id into `processed_events`,
   posts a `DEBIT` on the customer account and a `CREDIT` on the merchant account, and marks the payment
   `SETTLED`. A redelivered event finds the inbox row and is skipped, so the ledger is never double-posted.
4. A `PaymentSettled` event is published for downstream systems (notifications, reporting, …).
5. Failures retry with exponential backoff (200 ms → ~5 s); non-retryable or exhausted records go to a
   dead-letter topic so a poison message never blocks the partition.

## Why these choices

| Concern | Decision |
|---|---|
| Duplicate client retries | `Idempotency-Key` + unique index; a concurrent race is resolved by re-reading the winner's row |
| Duplicate Kafka deliveries | Transactional inbox (`processed_events` keyed by event id) in the same transaction as the ledger write |
| Lost events on crash | Event is published only in `afterCommit`, so a consumer can never see a payment that doesn't exist |
| Ordering | Producer key = payment id → single partition per payment |
| Poison messages | `DefaultErrorHandler` with exponential backoff + `DeadLetterPublishingRecoverer` |
| Auditability | Double-entry ledger; debits always equal credits per payment (asserted in tests) |
| Schema safety | Flyway migrations + Hibernate `ddl-auto: validate` (catches entity/schema drift at startup) |

## Run it

```bash
docker compose up --build
# then
curl -X POST localhost:8080/api/payments \
  -H 'Content-Type: application/json' -H 'Idempotency-Key: order-1001' \
  -d '{"merchantId":"merchant-42","customerId":"customer-7","amount":1499.00,"currency":"INR"}'
curl localhost:8080/api/payments/<id>      # PENDING -> SETTLED within a second
```

Swagger UI: `http://localhost:8080/swagger-ui.html` · Health: `http://localhost:8080/actuator/health`

## Tests

```bash
mvn verify
```

- `SettlementServiceTest` — unit tests for duplicate / already-final / happy-path settlement.
- `PaymentFlowIT` — end-to-end test on **embedded Kafka** and an in-memory PostgreSQL-mode database
  (no Docker needed): REST → Kafka → settlement, ledger balance, idempotent replay, redelivered events,
  and validation errors.

## Project layout

```
src/main/java/com/aayusheklavya/payments
├── api/        REST controller, request/response records, ProblemDetail error handling
├── domain/     JPA entities (Payment, LedgerEntry, ProcessedEvent) and repositories
├── events/     Event records, topics, publisher, Kafka consumer
├── service/    PaymentService (idempotent create), SettlementService (transactional settlement)
└── config/     Topics, retry/DLT error handler
src/main/resources/db/migration   Flyway schema
```

## Roadmap

- [ ] Outbox table + Debezium instead of `afterCommit` publishing, for guaranteed delivery across crashes
- [ ] Refund flow (`PaymentRefundRequested` → compensating ledger lines)
- [ ] Prometheus metrics for settlement latency and DLT volume
- [ ] Helm chart for Kubernetes deployment

## Retry a payment request

Keep the same `Idempotency-Key` when retrying the same logical payment after a timeout. The service returns the original payment for a previously accepted key, so use a new key for a different payment, even if only the amount changes. The header must contain 1–128 characters. Consumers can poll the payment URL by its returned ID to observe settlement.

## Kafka address in local development

Kafka clients running on the host connect to `localhost:29092`. The Compose backend uses `kafka:9092` on the Docker network. Use the host address when running a client from your shell and the Docker address for services on the Compose network.

## Polling for settlement

A successful new payment returns HTTP 201 and a relative `Location` header for `GET /api/payments/{id}`. Poll that URL to observe settlement after accepting a payment. A replay returns HTTP 200 and the original payment ID in the response body.

## Running the backend from the host

If Kafka is running through Compose and the Spring process is running directly on the host, set `KAFKA_BOOTSTRAP=localhost:29092` when starting the backend. The standalone application's default is `localhost:9092`; Compose overrides it for containers.

## Inspecting failed settlement events

From the local Compose stack, inspect records routed to the dead-letter topic with `docker compose exec kafka /opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server kafka:9092 --topic payments.initiated.DLT --from-beginning --timeout-ms 5000`. This reads the topic without replaying the events to the settlement consumer.

## Database migrations

Flyway applies the initial schema on startup. The migration creates the payments, ledger entries, and processed-event tables. If the backend fails before serving requests, check the PostgreSQL connection and Flyway startup logs before testing the payment API.

## Payment request validation

The amount must be at least 0.01, with no more than 15 integer digits and four fractional digits. The currency field accepts three ASCII letters and is stored in uppercase. The API checks the format of the currency code; callers should supply a valid ISO 4217 code.

The settlement polling endpoint returns HTTP 404 for an unknown payment ID. Use the ID returned when the payment was accepted, including when a retry returns the original payment.

Settlement writes two ledger entries for the payment amount and currency: a debit for the customer and a credit for the merchant. For reconciliation checks, compare both sides using the payment ID and currency.
