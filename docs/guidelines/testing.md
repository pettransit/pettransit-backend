# Testing guidelines

> Tests are production code: same quality, same standards. Their purpose is to **let us change code with confidence**, not to hit a coverage number.

## Test pyramid
| Level | What it tests | Tools | Amount | Speed |
|---|---|---|---|---|
| **Domain unit** | Business rules of aggregates and value objects | JUnit 5, AssertJ | Many | Milliseconds, no Spring |
| **Application unit** | Use cases with port fakes | JUnit 5, AssertJ, fakes | Plenty | Milliseconds, no Spring |
| **Adapter integration** | One adapter against the real technology (PostgreSQL, Mongo, Kafka, REST) | Testcontainers, `@DataJpaTest`, `@WebMvcTest`… | One or more per adapter | Seconds |
| **Contract** | Producer and consumer honour the contract (API or events) | Spring Cloud Contract or Pact | Per integration between services | Seconds |
| **Architecture** | Hexagonal dependency rules | ArchUnit | One set per service | Seconds |
| **End-to-end** | Critical business flows with everything running | Testcontainers / Compose | Few | Minutes |

## Rules
- **Given / When / Then** (Arrange / Act / Assert) structure, visually separated.
- **Names describe behaviour**:
  ```java
  @Test
  @DisplayName("rejects accepting a quote when the request is not QUOTED")
  void rejectsAcceptingQuoteWhenRequestIsNotQuoted() { … }
  ```
- **One behaviour per test.** Several assertions are fine if they verify the same behaviour.
- **Verify behaviour, not implementation.** Don't assert "method X was called" when the outcome can be asserted instead.
- **In-memory fakes for ports** (`InMemoryTransportRequestRepository`) over mocks: more readable and they don't break when refactoring.
- **Mockito sparingly**, only for dependencies that are hard to fake. **Don't mock what you don't own** (e.g. `JpaRepository`, the Kafka client): test those with Testcontainers.
- **Test data builders / object mothers** for readable test objects (`aTransportRequest().quoted().build()`).
- **Deterministic tests**: injected clock (`Clock.fixed`), no dependency on execution order, **no `Thread.sleep`** (use Awaitility for asynchronous code).
- **Testcontainers** with reusable containers and Spring Boot `@ServiceConnection`. Images use the same versions as `compose.yaml`.
- **Every fixed bug comes with a test** that reproduces it.

## Metrics
- **Coverage (JaCoCo):** at least 80% of **new code**. A floor, not a goal.
- **Mutation testing (PIT)** on `domain` and `application`, with a mutation score threshold (set when it is configured). PIT makes small changes to the code (e.g. turns `>` into `>=`) and checks that some test fails. It measures whether tests truly **verify** anything, which coverage does not.

## Layout
```
src/test/java/...            unit and architecture tests (fast)
src/integrationTest/java/... Testcontainers integration tests (separate Gradle task)
```
Fast tests can run constantly; integration tests run in `check` and in CI.
