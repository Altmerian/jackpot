# Product Brief: Jackpot Service

**Date:** 2025-10-26
**Author:** Pavel
**Status:** Draft for PM Review

---

## Executive Summary

Jackpot Service is a Spring Boot + Kafka showcase that demonstrates how a backend engineer designs and validates an event-driven jackpot engine. The prototype solves the interview panel's need for a runnable artifact that proves architectural discipline, covers fixed/variable contribution and reward flows, and documents trade-offs thoroughly. Target reviewers can stand it up quickly, run deterministic tests, and inspect contribution/reward math to assess coding depth with minimal guidance.

---

## Problem Statement

- Hiring panel needs a runnable reference implementation to evaluate backend craftsmanship under realistic jackpot scenarios.
- Current assignment only states high-level requirements; without an executable service, reviewers must infer architecture and code quality from theory alone.
- Edge cases around variable jackpot contributions and reward odds remain unvalidated, reducing confidence in the candidate's engineering rigor.
- Review timelines are tight, so the artifact must boot quickly, expose deterministic tests, and document assumptions clearly.

---

## Proposed Solution

- Implement a Spring Boot service that ingests bets via REST, publishes them to the `jackpot-bets` Kafka topic (Avro), and persists normalized contribution records.
- Provide a Kafka consumer that enriches bets with jackpot configuration, applies fixed or decaying contribution formulas, and updates pool totals transactionally.
- Expose a deterministic evaluation endpoint that runs jackpot probability logic (fixed vs ramping odds) and resets pools on payout.
- Ship with clean Gradle build, automated tests, and containerized Kafka/H2 setup so reviewers can run `./gradlew test` and `docker-compose up` to validate behavior end-to-end.

---

## Target Users

### Primary User Segment

| Segment | Needs | Success Signals |
| --- | --- | --- |
| Hiring panel engineers | Rapidly assess architectural decisions, code clarity, and event-driven correctness within interview timelines | Can spin up service, run tests, and trace key flows inside 30 minutes |


---

## Goals and Success Metrics

### Business Objectives

- Demonstrate end-to-end mastery of Spring Boot, Kafka, Avro, and JPA in a cohesive codebase.
- Provide reviewers with production-grade coding patterns (error handling, modular design, testing discipline).
- Document reasoning and trade-offs to showcase senior-level communication skills.
- Ensure project can be cloned, built, and executed without extra configuration beyond provided scripts.


### User Success Metrics

- Reviewers complete happy-path smoke test in under 10 minutes.
- Test suite executes successfully on first run with clear reporting.
- README answers setup questions without back-and-forth clarification.
- Service logs surface traceable jackpot calculations for at least fixed and variable scenarios.


---

## Strategic Alignment and Financial Impact

### Financial Impact

- Primary value is time saved in technical interviews—reducing evaluation effort by ~1 hour per reviewer per candidate.
- Demonstrates candidate’s potential ROI through faster onboarding and reduced architectural rework post-hire.
- Enables reuse as internal teaching asset, lowering future prototype development costs.


### Company Objectives Alignment

- Supports talent acquisition OKR to streamline technical evaluations.
- Reinforces engineering excellence pillar by showcasing clean architecture and testing culture.
- Aligns with innovation initiatives around event-driven architectures for gaming services.


### Strategic Initiatives

- Technical hiring modernization: provide hands-on artifacts to evaluate candidates.
- Platform modernization: highlight Kafka-based jackpot patterns applicable to production teams.
- Knowledge sharing: create reference implementation for internal workshops.


---

## MVP Scope

### Core Features (Must Have)

- REST endpoint `/api/bets` publishing Avro-encoded bets to Kafka.
- Kafka consumer applying configured contribution strategies and persisting contributions.
- REST endpoint `/api/jackpots/{betId}/evaluation` returning reward outcome and resetting pool as required.
- Configuration-driven contribution and reward formulas (fixed + variable ramp profiles).
- In-memory H2 schema for jackpots, contributions, and rewards with migration scripts.
- Comprehensive README covering architecture, setup, and testing workflow.


### Out of Scope for MVP

- Real-money transaction handling or compliance workflows.
- Multi-tenant security hardening (authentication, authorization).
- Production deployment automation or cloud infrastructure IaC.
- UX or frontend components beyond API documentation.


### MVP Success Criteria

- Both REST endpoints and Kafka consumer function end-to-end using provided docker-compose stack.
- Contribution and reward calculations match documented formulas for fixed and variable modes.
- Automated tests cover success, failure, and boundary conditions for jackpot logic.
- Reviewers can trace events from API call → Kafka → persistence → evaluation without reading source deeply.


---

## Post-MVP Vision

### Phase 2 Features

- Real-time jackpot dashboard over WebSocket or SSE showing pool growth.
- Pluggable strategy registry to add new contribution/reward formulas dynamically.
- Historical analytics service summarizing jackpot performance for operators.


### Long-term Vision

- Expand the prototype into a modular jackpot platform blueprint with reusable domain models and integration adapters.
- Support multi-jurisdiction compliance rules and audit trails for regulated environments [NEEDS CONFIRMATION].
- Provide simulation tooling to tune contribution/reward curves before production rollout.


### Expansion Opportunities

- Offer sample integrations with messaging backbones beyond Kafka (e.g., Pulsar) to highlight portability.
- Package as accelerator template for future interviews or hackathons.
- Derive blog content or talks showcasing event-driven patterns in gaming.


---

## Technical Considerations

### Platform Requirements

- RESTful API surface documented via OpenAPI/Swagger.
- Local development via Docker Compose (Kafka broker, Schema Registry, optional UI).
- Supports Linux/macOS developer environments with Java 25 toolchain.
- Requires minimal environment variables: Kafka bootstrap servers, schema registry URL, contribution profiles.


### Technology Preferences

- Java 25 with preview features, Spring Boot 3.5.7.
- Spring Kafka with Avro serialization using Confluent serializers.
- Spring Data JPA with H2 in-memory database and Flyway-like migrations.
- Gradle build with testcontainers for integration tests [NEEDS CONFIRMATION].


### Architecture Considerations

- Event-driven core separating command (REST publish) from async processing (Kafka consumer).
- Contribution and reward engines follow strategy pattern to simplify future formula additions.
- Idempotent consumers to guard against Kafka replays.
- Clear domain layering: controller → application service → domain logic → persistence adapters.
- Observability via structured logging and metrics placeholders for future Prometheus integration.


---

## Constraints and Assumptions

### Constraints

- Time-boxed to a single working session (~90 minutes) per assignment instructions.
- No production deployment—focus on demonstrable local environment.
- Limited access to real jackpot configuration data; rely on seeded fixtures.
- Candidate operates solo; no dedicated QA or DevOps support.


### Key Assumptions

- Reviewers have Docker and Java toolchains installed locally.
- Kafka topic `jackpot-bets` is provisioned via docker-compose manifest.
- Evaluation traffic is low volume; performance tuning beyond local benchmarks is unnecessary.
- Stakeholders accept that security and compliance are deliberately minimal for this showcase.


---

## Risks and Open Questions

### Key Risks

- Variable contribution/reward formulas may misinterpret expected decay/growth curves without formal specification.
- Avro schema evolution edge cases untested beyond initial version.
- Limited time could reduce depth of negative-path testing.
- Potential reviewer mismatch if expectations favor production-ready hardening over showcase scope.


### Open Questions

- Should contribution decay and reward ramp functions be linear, exponential, or piecewise? [NEEDS CONFIRMATION]
- Are there maximum jackpot pool caps or regulatory constraints to encode?
- What audit requirements exist for tracking bet evaluation decisions?
- Is Avro schema registry namespace predetermined by the organization?


### Areas Needing Further Research

- Comparative analysis of jackpot mechanics used by major gaming platforms.
- Best practices for stateless vs stateful jackpot evaluation services.
- Testing strategies for probabilistic reward logic (property-based testing, simulations).
- Observability patterns for event-driven financial systems.


---

## Appendices

### A. Research Summary

docs/assignment.md and docs/brief.md served as primary inputs; no additional market analysis provided.

### B. Stakeholder Input

Single stakeholder: candidate delivering self-contained prototype for reviewer evaluation.

### C. References

docs/assignment.md, docs/brief.md

---

_This Product Brief serves as the foundational input for Product Requirements Document (PRD) creation._

_Next Steps: Handoff to Product Manager for PRD development using the `workflow prd` command._

## Workflow Context

### Initial Context Snapshot
- Source documents: docs/assignment.md (primary requirements) and docs/brief.md (tech stack baseline).
- Project intent: single-turn showcase of backend engineering skills; no production deployment expected.
- Success signal: deliver a self-contained Spring Boot + Kafka service that demonstrates end-to-end jackpot contribution and reward evaluation capabilities.
