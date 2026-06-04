# Jackpot Service - Technical Specification

**Author:** Pavel
**Date:** 2025-10-26
**Project Level:** 1
**Project Type:** software
**Development Context:** Level 1 coherent feature delivering core jackpot service capabilities for hiring assignment showcase

---

## Source Tree Structure

```
build.gradle                                  # add Avro plugin, Kafka/Spring dependencies, JPA tuning
docker-compose.yml                            # single-broker Kafka + Schema Registry + kpow-lite UI
src/main/avro/bet.avsc                        # Avro schema for jackpot bet events

src/main/java/com/pshakhlovich/jackpot/JackpotServiceApplication.java      # rename DemoApplication, enable Kafka
src/main/java/com/pshakhlovich/jackpot/config/KafkaProducerConfig.java
src/main/java/com/pshakhlovich/jackpot/config/KafkaConsumerConfig.java
src/main/java/com/pshakhlovich/jackpot/config/KafkaTopicsConfig.java
src/main/java/com/pshakhlovich/jackpot/config/JackpotProperties.java       # @ConfigurationProperties binding
src/main/java/com/pshakhlovich/jackpot/config/DataSeeder.java              # bootstrap jackpots from config

src/main/java/com/pshakhlovich/jackpot/api/BetController.java
src/main/java/com/pshakhlovich/jackpot/api/JackpotEvaluationController.java
src/main/java/com/pshakhlovich/jackpot/api/dto/BetRequest.java
src/main/java/com/pshakhlovich/jackpot/api/dto/BetResponse.java
src/main/java/com/pshakhlovich/jackpot/api/dto/JackpotEvaluationRequest.java
src/main/java/com/pshakhlovich/jackpot/api/dto/JackpotEvaluationResponse.java
src/main/java/com/pshakhlovich/jackpot/api/mapper/BetMapper.java

src/main/java/com/pshakhlovich/jackpot/domain/model/Jackpot.java
src/main/java/com/pshakhlovich/jackpot/domain/model/JackpotContribution.java
src/main/java/com/pshakhlovich/jackpot/domain/model/JackpotReward.java
src/main/java/com/pshakhlovich/jackpot/domain/model/ContributionStrategyType.java
src/main/java/com/pshakhlovich/jackpot/domain/model/RewardStrategyType.java

src/main/java/com/pshakhlovich/jackpot/domain/strategy/contribution/ContributionStrategy.java
src/main/java/com/pshakhlovich/jackpot/domain/strategy/contribution/FixedContributionStrategy.java
src/main/java/com/pshakhlovich/jackpot/domain/strategy/contribution/VariableDecayContributionStrategy.java
src/main/java/com/pshakhlovich/jackpot/domain/strategy/reward/RewardStrategy.java
src/main/java/com/pshakhlovich/jackpot/domain/strategy/reward/FixedRewardStrategy.java
src/main/java/com/pshakhlovich/jackpot/domain/strategy/reward/VariableRampRewardStrategy.java
src/main/java/com/pshakhlovich/jackpot/domain/strategy/StrategyRegistry.java

src/main/java/com/pshakhlovich/jackpot/messaging/BetMessageProducer.java
src/main/java/com/pshakhlovich/jackpot/messaging/BetMessageListener.java
src/main/java/com/pshakhlovich/jackpot/service/BetPublishingService.java
src/main/java/com/pshakhlovich/jackpot/service/ContributionService.java
src/main/java/com/pshakhlovich/jackpot/service/JackpotEvaluationService.java
src/main/java/com/pshakhlovich/jackpot/service/JackpotService.java
src/main/java/com/pshakhlovich/jackpot/service/dto/ContributionResult.java
src/main/java/com/pshakhlovich/jackpot/service/dto/RewardResult.java

src/main/java/com/pshakhlovich/jackpot/repository/JackpotRepository.java
src/main/java/com/pshakhlovich/jackpot/repository/JackpotContributionRepository.java
src/main/java/com/pshakhlovich/jackpot/repository/JackpotRewardRepository.java

src/main/resources/application.yml                     # Kafka + jackpot profiles
src/main/resources/db/migration/V1__init_schema.sql

src/test/java/com/pshakhlovich/jackpot/service/ContributionServiceTests.java
src/test/java/com/pshakhlovich/jackpot/service/JackpotEvaluationServiceTests.java
src/test/java/com/pshakhlovich/jackpot/api/BetControllerIntegrationTests.java
src/test/java/com/pshakhlovich/jackpot/support/DeterministicRandom.java

src/test/resources/application-test.yml
README.md                                             # refresh run instructions + endpoints
docs/tech-spec.md                                     # this document (kept under version control)
```

---

## Technical Approach

Design the level 1 feature as an end-to-end jackpot service slice that exercises REST → Kafka → persistence → evaluation loop inside a single Spring Boot 3.5.7 application. The approach emphasizes clean segregation of concerns:

- **API layer** exposes contract-stable DTOs and delegates to application services.
- **Messaging layer** publishes Avro bet records to Kafka and consumes them via Spring Kafka listener with idempotent processing and transactional writes.
- **Domain layer** encapsulates jackpot state transitions using strategy interfaces for contribution and reward formulas.
- **Persistence layer** uses Spring Data JPA over H2, with schema bootstrapped by Flyway-style SQL migration and seeded configuration for two jackpot profiles (fixed and variable).
- **Configuration** leverages `@ConfigurationProperties` to bind contribution/reward curves defined in YAML, enabling future strategy expansion without code changes.

The service runs synchronously for API interactions, while contribution updates execute asynchronously via Kafka consumer. Evaluation endpoint queries persisted contributions and jackpot state, applies reward logic deterministically, emits reward records, and resets pools when thresholds are met. Observability hooks (structured logging, metrics stubs) are included to support reviewer inspection.

---

## Implementation Stack

- **Language:** Java 25 (preview enabled via Gradle toolchain)
- **Framework:** Spring Boot 3.5.7 (spring-boot-starter-web, spring-boot-starter-validation, spring-boot-starter-actuator)
- **Messaging:** Spring for Apache Kafka 3.2.0 (via Boot 3.5.7 BOM) with Confluent Avro serializer `io.confluent:kafka-avro-serializer:7.7.0`
- **Persistence:** Spring Data JPA (Boot-managed) with H2 `org.h2database:h2:2.3.232` and Flyway `org.flywaydb:flyway-core:10.18.1`
- **Serialization:** Apache Avro `org.apache.avro:avro:1.11.3` compiled via Gradle plugin `com.github.davidmc24.gradle.plugin.avro:1.9.1`
- **Testing:** JUnit 5, Spring Boot Test, Spring Kafka Test with Embedded Kafka, AssertJ `org.assertj:assertj-core:3.25.3`, Awaitility `org.awaitility:awaitility:4.2.1`
- **Build:** Gradle 8.10 configured with Java toolchain + Lombok `org.projectlombok:lombok:1.18.32`
- **Observability:** Micrometer actuator with Logback `ch.qos.logback:logback-classic:1.5.6` for structured JSON logging
- **Container orchestration (local):** Docker Compose v2.29.7 bundling Kafka broker, Schema Registry, and optional kpow-lite UI

---

## Technical Details

### Domain modeling
- Define entities `Jackpot`, `JackpotContribution`, `JackpotReward` using JPA annotations with UUID identifiers and optimistic locking on jackpot row to guard concurrent updates.
- Map contribution and reward strategies as enums (`ContributionStrategyType`, `RewardStrategyType`) persisted with readable names to allow future strategy registration.
- Maintain `currentPool`, `initialPool`, `rewardCap`, `decayRate`, and `rampRate` fields as `BigDecimal` with scale 2 and rounding mode HALF_UP.

### Contribution flow
1. API receives `BetRequest` → validated (Bean Validation) → mapped to domain model.
2. `BetPublishingService` uses `BetMessageProducer` to publish Avro `Bet` record to `jackpot-bets` topic with key = jackpotId.
3. `BetMessageListener` annotated with `@KafkaListener` consumes messages with concurrency 1 per partition, deserializes Avro, and calls `ContributionService`.
4. `ContributionService` loads target jackpot via `JackpotRepository.findByIdWithLock(...)` (pessimistic write) to ensure single-writer semantics.
5. Resolve contribution strategy via `StrategyRegistry`; apply formula:
   - Fixed: `contribution = betAmount * fixedRate`.
   - Variable decay: `effectiveRate = max(minRate, initialRate - (decayRate * (currentPool / decayPivot)))`.
6. Update jackpot pool (`currentPool = currentPool + contribution`), persist contribution record (including snapshot of pool).
7. Emit structured log with bet ID, jackpot ID, contribution amount, resulting pool.

### Reward evaluation flow
1. `JackpotEvaluationController` loads bet context (bet amount + jackpot) via `JackpotService.lookupBet(betId)`; if missing, returns 404.
2. `JackpotEvaluationService` selects reward strategy:
   - Fixed: probability = configured fixed percentage.
   - Variable ramp: `probability = min(maxProbability, baseProbability + rampRate * (currentPool / rewardCap))`; if `currentPool >= rewardCap`, probability is 100%.
3. Use deterministic seeded RNG (`DeterministicRandom` seeded by betId + jackpotId) to ensure repeatable tests; store probability and random draw in response.
4. When reward hit: calculate `payout = min(currentPool, rewardCap)`, persist `JackpotReward`, reset jackpot `currentPool = initialPool`, and append `RewardResult`.
5. Respond with `JackpotEvaluationResponse` containing win flag, payout, updated pool, and probability breakdown.

### Configuration
- `application.yml` hosts jackpot configs under `jackpot.profiles` (two entries: `fixed-warmup`, `decaying-marathon`).
- Bind into `JackpotProperties` record; `DataSeeder` persists profiles at startup if absent.
- Expose Kafka bootstrap, schema registry, and consumer group IDs as properties with sensible defaults referencing docker-compose services.

### Avro schema
- `src/main/avro/bet.avsc` defines record with fields `{betId (string), userId (string), jackpotId (string), betAmount (double), createdAt (long)}`.
- Gradle Avro plugin generates Java class `com.pshakhlovich.jackpot.avro.Bet`.
- Schema version tracked in Git to allow reviewers to inspect compatibility strategy.

---

## Development Setup

1. Install Java 25 (Temurin build) and ensure `JAVA_HOME` points to the JDK.
2. Install Docker Desktop (or Docker Engine + Compose v2); verify `docker compose version`.
3. Install Gradle wrapper dependencies by running `./gradlew --version` once (downloads wrapper artifacts).
4. Start supporting services: `docker compose up -d` (Kafka broker, Schema Registry, schema UI).
5. Export environment variables if overriding defaults (`KAFKA_BOOTSTRAP`, `SCHEMA_REGISTRY_URL`).
6. Run `./gradlew clean build` to compile code, generate Avro classes, and execute tests.
7. Launch app locally via `./gradlew bootRun` (uses H2 + embedded Kafka configs).
8. Access actuator health at `http://localhost:8080/actuator/health` to confirm readiness.

---

## Implementation Guide

### 1. Messaging backbone
1. Generate Avro classes: `./gradlew generateAvroJava`.
2. Implement `KafkaTopicsConfig` to declare `jackpot-bets` topic bean with partitions=3, replicas=1 (local).
3. Configure `KafkaProducerConfig` (Confluent serializer, transactional.id = `jackpot-producer`).
4. Implement `BetMessageProducer` with `KafkaTemplate<String, Bet>`; enable retries and error logging.

### 2. API layer
1. Create DTOs and `BetController` exposing `POST /api/bets` → delegate to `BetPublishingService`.
2. Build `JackpotEvaluationController` with `GET /api/jackpots/{betId}/evaluation`, mapping to service response.
3. Add exception handler advice for domain errors (jackpot not found, evaluation before contribution).

### 3. Domain + persistence
1. Model entities with JPA annotations; add repositories extending `JpaRepository`.
2. Implement `StrategyRegistry` to map enums to concrete strategies wired via Spring.
3. Implement `ContributionService` and `JackpotEvaluationService` orchestrating repositories and strategies.

### 4. Kafka consumer
1. Implement `BetMessageListener` annotated `@KafkaListener(topics = "jackpot-bets")`.
2. Within listener, start transaction (Spring Kafka + JPA chained transaction manager).
3. Invoke `ContributionService` and commit offsets on success; on failure, rely on default retry/backoff.

### 5. Data seeding + configuration
1. Create `JackpotProperties` record with nested config for each profile.
2. Implement `DataSeeder` (CommandLineRunner) to seed jackpots if DB empty.
3. Wire `application.yml` to include two profiles with distinct fixed/variable strategies.

### 6. Story generation prerequisites
1. Ensure `docs/tech-spec.md` committed as source-of-truth.
2. After completing services, run Level 1 stories workflow to derive epic/stories.

### 7. Documentation refresh
1. Update README with architecture overview, run instructions, sample curl commands.
2. Include section describing deterministic evaluation RNG to aid reviewers.

---

## Testing Approach

**Unit tests**
- `ContributionServiceTests`: verify fixed and variable contributions adjust pool correctly and persist contribution records.
- `JackpotEvaluationServiceTests`: confirm deterministic outcomes for fixed and ramping probabilities, including pool reset on win.
- Mock strategy registry dependencies with Mockito to isolate service logic.

**Integration tests**
- `BetControllerIntegrationTests` annotated with `@SpringBootTest` + `@AutoConfigureMockMvc` + `@EmbeddedKafka` to ensure bet publish endpoint writes to Kafka and listener processes message, validating DB state via repositories.
- Use embedded Kafka + H2 to keep tests deterministic and fast (<5s).

**Testing philosophy**
- Focus on essential paths: contribution success, evaluation win/loss, jackpot reset. Avoid redundant tests for trivial getters/setters.
- Provide fixture builders for bets/jackpots to reduce duplication.
- Use `DeterministicRandom` seeded by betId for repeatable probability assertions.

---

## Deployment Strategy

1. Local development: run `./gradlew bootRun` (uses embedded Kafka configuration for manual smoke tests).
2. Demo environment: `docker compose up -d && ./gradlew bootRun` to connect to containerized Kafka / Schema Registry.
3. Packaging: `./gradlew bootJar`; distribute `build/libs/jackpot-service.jar`.
4. Runtime configuration through environment variables (`SPRING_KAFKA_BOOTSTRAP-SERVERS`, `JACKPOT_PROFILES[0].…`).
5. No production deployment targeted—scope limited to assignment showcase. Document manual verification steps in README.

---

## Post-Review Follow-ups

**Review Date:** 2025-10-27
**Reviewer:** Pavel (AI Senior Developer Review)
**Story:** 1.2 - Implement jackpot evaluation and deterministic payout loop

### Critical Concurrency Improvements Required

1. **Pessimistic Locking for Evaluation Flow** - Tech spec line 114 mentions `findByIdWithLock` for contribution flow but evaluation flow (lines 121-128) lacks equivalent protection. Add explicit pessimistic write lock with timeout for jackpot loads in evaluation service to prevent race conditions where multiple simultaneous evaluations could create multiple winners.

2. **Optimistic Locking Implementation** - Line 106 specifies "optimistic locking on jackpot row" but implementation is missing. Add `@Version` field to Jackpot entity for defense-in-depth concurrency control.

3. **Concurrent Evaluation Test Coverage** - Add integration tests verifying that multiple simultaneous evaluation requests are properly serialized and only one winner is paid per jackpot state.

**References:** Story 1.2 review section, `/docs/backlog.md`
