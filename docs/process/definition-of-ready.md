# Definition of Ready (DoR)

A story only moves to **Ready** (and can be started) when it meets all of the following:

- [ ] **Clear value**, as "As a `<role>` I want `<goal>` so that `<benefit>`".
- [ ] **Acceptance criteria** in *Given / When / Then* form, including the relevant error cases.
- [ ] **Bounded scope:** it is clear what is in and what is out.
- [ ] **Dependencies** identified and not blocking (other stories, contracts, infrastructure).
- [ ] **Known technical impact:** affected services, changing contracts, whether an ADR is needed.
- [ ] **Size** estimated as S, M or L. XL gets split.
- [ ] **Mode** decided with the [learning path](learning-path.md): `mode:assist` for a reference or a kind of work already practised, `mode:hands-on` for a pending repetition.
- [ ] New business terms added to the [glossary](../glossary.md).

## Example story
```markdown
**As a** customer **I want** to accept a quote for my transport request **so that** my pet's transport is booked.

### Acceptance criteria
- **Given** a transport request in status QUOTED with a valid quote
  **When** the owning customer accepts that quote
  **Then** the request moves to ACCEPTED and the `booking.quote-accepted` event is published.
- **Given** a transport request that already has an accepted quote
  **When** the customer tries to accept another one
  **Then** the response is 409 with a `QUOTE_NOT_ACCEPTABLE` Problem Details.
- **Given** a customer who does not own the transport request
  **When** they try to accept a quote
  **Then** the response is 404.

**Services:** booking-service · **Contracts:** booking OpenAPI (new endpoint), Avro `booking.quote-accepted` · **Size:** M · **Mode:** assist
```
