# Architecture

Views follow the **C4 model** (context → containers → components). The decisions behind this architecture are in the [ADRs](../adr/README.md).

> **See it in motion:** the [architecture simulator](../learning/architecture-simulator.html) replays a full trip and shows, action by action, which services, databases and events are involved. Download or clone the repository and open the file in a browser (GitHub shows HTML files as source). It is a learning aid with illustrative class names and REST paths; this document remains the source of truth, and the simulator is updated in the same PR whenever the flows here change.

## Level 1 — System context
```mermaid
flowchart LR
    customer([Customer])
    carrier([Carrier])
    admin([Administrator])
    system[PetTransit]
    mail[(Email server)]
    push[(Firebase Cloud Messaging)]
    pay[(Payment gateway<br/>simulated / Stripe test)]

    customer -- "Publishes requests, pays,<br/>tracks the trip" --> system
    carrier -- "Sends quotes, GPS,<br/>records stops" --> system
    admin -- "Verifies carriers" --> system
    system -- "Emails" --> mail
    system -- "Push notifications" --> push
    system -- "Charges" --> pay
```

## Level 2 — Containers
```mermaid
flowchart TB
    android[Android app<br/>Kotlin + Compose]
    web[Web client<br/>Angular]
    gw[API Gateway<br/>Spring Cloud Gateway]
    kc[Keycloak<br/>OAuth2 / OIDC]
    kcdb[(PostgreSQL<br/>keycloak)]

    subgraph services[Microservices]
        account[account-service]
        pet[pet-service]
        booking[booking-service]
        payment[payment-service]
        tracking[tracking-service]
        notification[notification-service]
    end

    subgraph stores[Data stores, one per service]
        accountdb[(PostgreSQL<br/>account)]
        petdb[(PostgreSQL<br/>pet)]
        minio[(MinIO<br/>S3)]
        bookingdb[(PostgreSQL<br/>booking)]
        paymentdb[(PostgreSQL<br/>payment)]
        trackingdb[(MongoDB<br/>tracking)]
        notificationdb[(MongoDB<br/>notification)]
    end

    kafka{{Kafka + Schema Registry}}

    android & web -- "REST + JWT / SSE" --> gw
    android & web -. "OIDC login" .-> kc
    kc --> kcdb
    gw --> account & pet & booking & payment & tracking
    booking -- "gRPC" --> pet

    account --> accountdb
    pet --> petdb & minio
    booking --> bookingdb
    payment --> paymentdb
    tracking --> trackingdb
    notification --> notificationdb

    account & booking & payment & tracking <--> kafka
    kafka --> notification
```
> The gateway does not route to `notification-service` (it only consumes events), and `pet-service` neither publishes nor consumes events.

## Services
| Service | Responsibility | Persistence | Exposes |
|---|---|---|---|
| `api-gateway` | Single entry point: routing, JWT validation, rate limiting | — | REST, SSE |
| `keycloak` | Identity, users and roles (`CUSTOMER`, `CARRIER`, `ADMIN`) | Its own PostgreSQL | OIDC |
| `account-service` | Customer and carrier profiles, vehicles, verification | PostgreSQL | REST |
| `pet-service` | Pets, health documents, travel requirements per country | PostgreSQL + MinIO | REST, gRPC |
| `booking-service` | Transport requests, quotes, bookings and their state machine (core domain) | PostgreSQL | REST |
| `payment-service` | Charges, refunds, compensations | PostgreSQL | REST |
| `tracking-service` | Trips, GPS positions, stops, incidents, live tracking | MongoDB | REST, SSE |
| `notification-service` | Email and push delivery, notification history | MongoDB | — (event consumer only) |

**Rule:** each service owns its data. No service accesses another service's database; information is obtained via API or events.

## Communication map
**Rule of thumb:**
- **Synchronous (REST / gRPC)** when the caller needs the answer right now to continue.
- **Asynchronous (Kafka)** to announce that something happened, so others react at their own pace.

See [ADR-0009](../adr/0009-synchronous-communication-rest-grpc.md) and [ADR-0010](../adr/0010-asynchronous-communication-kafka.md).

### Synchronous
| From → To | Protocol | Reason |
|---|---|---|
| Clients → Gateway → services | REST/JSON + JWT | User operations |
| Clients → Gateway → tracking | SSE | Live tracking (server → client) |
| Carrier app → tracking | REST (position batches) | GPS ingestion with an offline buffer on the phone |
| booking → pet | gRPC | When a request is created, the pet must be validated and a snapshot of its data stored |

### Asynchronous (events)
The diagram and the table below describe the same flows: **change them together**.

```mermaid
flowchart LR
    account[account-service]
    booking[booking-service]
    payment[payment-service]
    tracking[tracking-service]
    notification[notification-service]

    carrierVerified(["carrier.verified"])
    quoteAccepted(["booking.quote-accepted"])
    paymentResult(["payment.completed<br/>payment.failed"])
    bookingConfirmed(["booking.confirmed"])
    tripPositions(["trip.positions"])
    tripLifecycle(["trip.started<br/>trip.incident-reported<br/>trip.delivered"])

    account --> carrierVerified --> booking
    booking --> quoteAccepted --> payment
    payment --> paymentResult --> booking
    booking --> bookingConfirmed --> tracking & notification
    tracking --> tripPositions --> tracking
    tracking --> tripLifecycle --> booking & notification
```

| Event | Producer | Consumers | Reason |
|---|---|---|---|
| `carrier.verified` | account | booking | Booking keeps a **local replica** of verified carriers instead of querying them on every quote |
| `booking.quote-accepted` | booking | payment | Starts the payment saga |
| `payment.completed` / `payment.failed` | payment | booking | Continue or compensate the saga |
| `booking.confirmed` | booking | tracking, notification | Create the trip, notify both parties |
| `trip.positions` | tracking (ingestion) | tracking (processing) | Decouple GPS reception from persistence and broadcasting |
| `trip.started` / `trip.incident-reported` / `trip.delivered` | tracking | booking, notification | Advance the booking state, notify |

> Final topic and schema names are fixed in [docs/guidelines/events.md](../guidelines/events.md) and in the event catalog when implemented (E5).

## Booking lifecycle
```mermaid
stateDiagram-v2
    [*] --> REQUESTED: customer publishes the request
    REQUESTED --> QUOTED: a quote arrives
    QUOTED --> ACCEPTED: customer accepts a quote
    ACCEPTED --> PAYMENT_PENDING: charge started
    PAYMENT_PENDING --> CONFIRMED: payment.completed
    PAYMENT_PENDING --> PAYMENT_FAILED: payment.failed
    PAYMENT_FAILED --> QUOTED: customer may retry
    CONFIRMED --> IN_TRANSIT: trip.started
    IN_TRANSIT --> DELIVERED: trip.delivered
    DELIVERED --> COMPLETED: closure and rating
    REQUESTED --> CANCELLED
    QUOTED --> CANCELLED
    CONFIRMED --> CANCELLED: with refund
    COMPLETED --> [*]
    CANCELLED --> [*]
```
> Initial model. It is refined in E4 (including the split between `TransportRequest` and `Booking`), and any change is reflected here.

## Internal service architecture (hexagonal)
```
com.pettransit.<service>
├── domain/            Pure business model: aggregates, value objects, domain events, outbound ports
├── application/       Use cases (one application service per use case) and inbound ports
├── adapter/
│   ├── in/            web (REST), grpc, messaging (Kafka consumers)
│   └── out/           persistence (JPA / Mongo), messaging (producers, outbox), external clients
└── config/            Spring wiring (beans and properties)
```
Dependencies always point towards the domain, enforced by ArchUnit. See [ADR-0003](../adr/0003-hexagonal-architecture.md) and [docs/guidelines/code.md](../guidelines/code.md).
