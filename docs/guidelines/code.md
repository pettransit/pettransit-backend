# Code guidelines — Quality standards

> **Principle:** anything that can be checked automatically is checked by the build or CI ([ADR-0015](../adr/0015-quality-enforced-by-tooling.md)). This guide covers what a machine **cannot** judge: design, readability and intent.
>
> The goal is code that can be understood by reading it, changed without fear, and stands at the level of a top software company.

## 1. SOLID applied to our architecture
The hexagonal architecture ([ADR-0003](../adr/0003-hexagonal-architecture.md)) is largely SOLID applied at service level.

| Principle | Meaning | How it applies in PetTransit |
|---|---|---|
| **S** — Single responsibility | A class has one reason to change | **One class per use case** (`AcceptQuoteService`), not a 2,000-line `BookingService`. Controllers only translate HTTP ↔ command |
| **O** — Open/closed | Extend without modifying existing code | What varies is modelled as a strategy: `NotificationChannel` (email, push), travel requirement rules per country |
| **L** — Liskov substitution | An implementation can replace another without surprises | The JPA adapter, the Mongo adapter and the in-memory fake of a port honour the same contract and pass the same tests |
| **I** — Interface segregation | Small, intention-revealing interfaces | Specific ports (`LoadPetPort`, `SavePetPort`) instead of a generic 20-method repository |
| **D** — Dependency inversion | High-level code does not depend on low-level code; both depend on abstractions | **The domain defines the ports; infrastructure implements them.** The domain knows nothing about Spring, JPA or Kafka |

**Also:**
- **KISS** and **YAGNI**: the simplest solution that works; nothing built "just in case".
- **Composition over inheritance**.
- **Tell, don't ask**: ask an object to do something instead of pulling its data out to do it elsewhere.
- **Fail fast**.
- **Law of Demeter**.
- **DRY with judgement**: remove duplicated *knowledge*, not lines that merely look alike. **Never share domain code between microservices** to avoid repetition; that couples them ([ADR-0002](../adr/0002-microservices-by-bounded-context.md)).

## 2. Domain design (tactical DDD)

### Rich domain, not anaemic
Business rules live in the domain, not in services that shuffle getters and setters.

❌ **Don't** (anaemic: the rule lives outside, anyone can break the state):
```java
if (request.getStatus() == Status.QUOTED) {
    request.setStatus(Status.ACCEPTED);
    request.setAcceptedQuoteId(quote.getId());
}
```

✅ **Do** (the object protects its invariants and speaks the business language):
```java
public final class TransportRequest {

    private final TransportRequestId id;
    private TransportRequestStatus status;
    private @Nullable QuoteId acceptedQuoteId;
    private final List<DomainEvent> domainEvents = new ArrayList<>();

    public void acceptQuote(Quote quote) {
        if (status != TransportRequestStatus.QUOTED) {
            throw new QuoteNotAcceptableException(id, status);
        }
        if (!quote.isFor(id)) {
            throw new QuoteDoesNotBelongToRequestException(quote.id(), id);
        }
        this.acceptedQuoteId = quote.id();
        this.status = TransportRequestStatus.ACCEPTED;
        domainEvents.add(new QuoteAccepted(id, quote.id(), quote.price()));
    }
}
```

### Value objects
Business concepts are not represented with loose primitives (`String`, `double`). Use **immutable `record`s that validate on construction**, so an invalid one cannot exist.

```java
public record Weight(BigDecimal kilograms) {

    private static final BigDecimal MAX_KILOGRAMS = new BigDecimal("120");

    public Weight {
        Objects.requireNonNull(kilograms, "kilograms must not be null");
        if (kilograms.signum() <= 0 || kilograms.compareTo(MAX_KILOGRAMS) > 0) {
            throw new InvalidWeightException(kilograms);
        }
    }
}
```
Candidates: `Money` (amount + currency, never `double`), `Weight`, `Coordinates`, `Email`, `CountryCode`, and typed identifiers (`PetId`, `BookingId`) so one `UUID` is never confused with another.

### Other domain rules
- **Aggregates with clear boundaries**: a transaction modifies **a single aggregate**. Other aggregates are referenced by id, never by object.
- **Invariants in constructors or factory methods** (`Pet.register(...)`). No framework-driven empty constructors in the domain.
- **Domain events** in the past tense (`QuoteAccepted`, `TripDelivered`). They are internal to the service and are translated into *integration events* (Avro contracts) in the adapter ([events.md](events.md)).
- **Persistence models separate from the domain**: JPA entities and Mongo documents live in `adapter.out.persistence` and are mapped (MapStruct). The domain carries no `@Entity` or `@Document`.
- **Time is injected** (`java.time.Clock`). Never call `Instant.now()` directly in the domain, so it can be tested.

## 3. Structure and naming

### Service packages
```
com.pettransit.booking
├── domain/
│   ├── model/           TransportRequest, Quote, Booking, value objects
│   ├── event/           QuoteAccepted, BookingConfirmed…
│   ├── exception/       domain exceptions
│   └── port/out/        LoadTransportRequestPort, SaveTransportRequestPort…
├── application/
│   ├── port/in/         AcceptQuoteUseCase (+ AcceptQuoteCommand)
│   └── service/         AcceptQuoteService
├── adapter/
│   ├── in/web/          TransportRequestController, DTOs, mappers, error handler
│   ├── in/messaging/    Kafka consumers
│   ├── out/persistence/ JPA entities, Spring Data repositories, adapters
│   └── out/messaging/   outbox, producers
└── config/              Spring configuration and @ConfigurationProperties
```

### Naming conventions
| Element | Convention | Example |
|---|---|---|
| Inbound port | `<Action>UseCase` | `AcceptQuoteUseCase` |
| Command / query | `<Action>Command` / `<Query>Query` (`record`) | `AcceptQuoteCommand` |
| Use case | `<Action>Service` | `AcceptQuoteService` |
| Outbound port | `<Verb><Object>Port` | `LoadPetPort` |
| Outbound adapter | `<Object><Technology>Adapter` | `TransportRequestJpaAdapter` |
| REST controller | `<Resource>Controller` | `TransportRequestController` |
| API DTO | `<Resource>Request` / `<Resource>Response` | `CreateTransportRequestRequest` |
| Event | Past-tense fact | `QuoteAccepted` |
| Domain exception | Describes the violated rule | `QuoteNotAcceptableException` |

Names come from the [glossary](../glossary.md). Meaningless generic names are banned: `Manager`, `Helper`, `Util`, `Data`, `Info`, `Processor`.

## 4. Clean code with modern Java
- **Constructor injection only.** No field `@Autowired`. Dependencies are `final`.
- **Typed configuration**: `@ConfigurationProperties` on a validated `record`; no `@Value` scattered around.
- **Immutable by default**: `record`s, `final` fields, `List.copyOf(...)` instead of exposing mutable collections.
- **Explicit nullness**: packages are `@NullMarked` (JSpecify), anything nullable is `@Nullable`, and NullAway checks it at compile time.
- **Never return `null`**: use `Optional` (return types only, never fields or parameters) or an empty collection.
- **Modern features where they add clarity**: `sealed` interfaces with exhaustive `switch` for states and results, pattern matching, text blocks.
- **Short methods at a single level of abstraction.** If a block needs a comment to explain it, it probably deserves its own well-named method.
- **No magic numbers or strings**: named constants or value objects.
- **No commented-out code, no `TODO` without an issue**: at most `// TODO(#123): …`.
- **Comments explain *why*, never *what*.** Long explanations go to `docs/`.
- **Javadoc** on ports and public domain APIs, not on getters or the obvious.

## 5. Errors
- **Explicit, unchecked domain exceptions** with business meaning, extending a base `DomainException` per service.
- **Never swallowed.** No generic `catch (Exception e)` except at system boundaries.
- **Centralised translation** to HTTP in the web adapter (`@RestControllerAdvice` → `ProblemDetail`, RFC 9457). See [api.md](api.md).
- Technical errors (database down) are not disguised as business errors.

## 6. Logging
- SLF4J with parameterised messages (`log.info("Quote {} accepted", quoteId)`), **structured JSON** output, with `traceId` and business identifiers (`bookingId`, `tripId`) in the MDC.
- **Levels:**
  - `ERROR`: something failed and needs attention.
  - `WARN`: abnormal but recovered.
  - `INFO`: business milestones.
  - `DEBUG`: diagnostics.
- **Never log sensitive data**: passwords, tokens, payment data, unnecessary personal data.
- An exception is logged **once**, where it is handled, not in every layer that rethrows it.

## 7. Security
- **Validate all input** in the adapter (Bean Validation) and enforce invariants in the domain.
- **Authorisation by role and by resource ownership.**
- **Least privilege** for database users, scopes and containers (non-root user).
- Follow the **OWASP Top 10**. No secrets in code or logs.

## 8. `code-reviewer` checklist
What the reviewer agent and the human check on every PR:
- [ ] Does the design respect SOLID and the aggregate / service boundaries?
- [ ] Is there business logic outside the domain (controllers, adapters, mappers)?
- [ ] Do names express the business and follow the glossary? Is it understandable without explanations?
- [ ] Do value objects prevent invalid states?
- [ ] Do tests verify behaviour rather than implementation? Do they cover edge cases?
- [ ] Are errors, logging (no sensitive data) and security handled properly?
- [ ] Is there unnecessary complexity or abstraction (YAGNI)?
- [ ] Are docs, contracts and ADRs up to date?
