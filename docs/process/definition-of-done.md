# Definition of Done (DoD)

A story is only closed when it meets all of the following:

## Functionality
- [ ] **All** acceptance criteria are met.
- [ ] The feature has been tested end to end with the local stack running.

## Code quality
- [ ] Meets the [code guidelines](../guidelines/code.md): SOLID, tactical DDD, clean code, reviewer checklist.
- [ ] The build passes **without warnings**: Spotless, Error Prone + NullAway, ArchUnit.
- [ ] No rule disabled or suppressed without justification.

## Tests
- [ ] Unit, integration and contract tests green, following the [testing guidelines](../guidelines/testing.md).
- [ ] At least 80% coverage on new code; PIT threshold met on the domain.
- [ ] SonarCloud quality gate passed.

## Contracts and documentation
- [ ] Contracts (OpenAPI, Avro, Protobuf) updated and backward compatible.
- [ ] ADR written if an architectural or convention decision was made.
- [ ] `docs/services/<service>.md` updated if the service's behaviour changes.
- [ ] `docs/learning/<topic>.md` created if a new concept is introduced.
- [ ] Glossary and diagrams up to date.
- [ ] [Learning path](learning-path.md) updated if the story built a reference or a repetition.

## Review
- [ ] Small PR, atomic commits, complete didactic description.
- [ ] `code-reviewer` feedback addressed.
- [ ] CI green.
- [ ] **The human can explain the code in their own words** and has approved the PR.
