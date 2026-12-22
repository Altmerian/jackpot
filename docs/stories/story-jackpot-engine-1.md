# Story: Implement bet ingestion and contribution processing

Status: done

## Story

As a hiring panel engineer,
I want the service to ingest bets via REST and update jackpot pools automatically,
so that I can verify contribution logic for fixed and variable jackpot profiles end to end.

## Acceptance Criteria

1. Posting to `POST /api/bets` with a valid payload returns HTTP 202 and publishes an Avro `Bet` message to the `jackpot-bets` topic with schema and field values matching the request.  
2. The Kafka consumer persists a `JackpotContribution` record with accurate contribution math for the fixed-rate profile, updating the jackpot pool atomically.  
3. The variable decay contribution strategy decreases its effective contribution rate as the pool grows, and the resulting contribution/pool values are logged for audit.

## Tasks / Subtasks

- [x] Implement REST controller, DTOs, mapper, and validation for `POST /api/bets` (AC#1).  
- [x] Configure Avro schema generation, Kafka producer transaction settings, and topic bean declarations (AC#1, AC#2).  
- [x] Implement contribution strategies, repositories, and transactional consumer workflow to persist contributions (AC#2).  
- [x] Seed jackpot profiles and verify variable decay rate behavior with structured logging (AC#3).  
- [x] Add unit tests for `ContributionService` covering fixed/variable strategies and embedded Kafka integration test for `POST /api/bets` flow (AC#1, AC#2, AC#3).

## Dev Notes

### Technical Summary

Build the ingestion pipeline defined in `docs/tech-spec.md` Implementation Guide sections 1–4: REST endpoint, Avro producer, Kafka listener, contribution services, and seeding.

### Project Structure Notes

- Files to modify: `build.gradle`, `docker-compose.yml`, `src/main/avro/bet.avsc`, `src/main/java/com/pshakhlovich/jackpot/JackpotServiceApplication.java`, `src/main/java/com/pshakhlovich/jackpot/config/**`, `src/main/java/com/pshakhlovich/jackpot/api/**`, `src/main/java/com/pshakhlovich/jackpot/messaging/**`, `src/main/java/com/pshakhlovich/jackpot/domain/**`, `src/main/java/com/pshakhlovich/jackpot/repository/**`, `src/main/java/com/pshakhlovich/jackpot/service/**`, `src/main/resources/application.yml`, `src/main/resources/db/migration/V1__init_schema.sql`.  
- Expected test locations: `src/test/java/com/pshakhlovich/jackpot/service/ContributionServiceTests.java`, `src/test/java/com/pshakhlovich/jackpot/api/BetControllerIntegrationTests.java`.  
- Estimated effort: 5 story points (approx. 3 working days).

### References

- **Tech Spec:** See `docs/tech-spec.md#implementation-guide` (sections 1–4).  
- **Architecture:** `docs/tech-spec.md#technical-details` (Contribution flow).

## Dev Agent Record

### Context Reference

<!-- Path(s) to story context XML will be added here by context workflow -->

### Agent Model Used

<!-- Will be populated during dev-story execution -->

### Debug Log References

- 2025-10-26: Task "Implement REST controller, DTOs, mapper, and validation for `POST /api/bets`" (AC#1)
  - Prepare DTOs (`BetRequest`, optional response) with validation annotations; enforce positive bet amounts and non-blank IDs; document schema expectations.
  - Implement `BetMapper` to translate DTO → Avro model, populating timestamps and ensuring schema compatibility.
  - Create REST controller endpoint returning 202 and delegating to publishing service, surfacing validation errors via advice.
  - Wire `BetPublishingService` to call Kafka producer and capture publish outcome (log correlation id) to satisfy AC#1 messaging requirement.
  - Add integration/unit tests covering happy path (202 + Avro payload) and validation errors (400) plus mapper conversion edge cases.
- 2025-10-27: Tasks across AC#1–#3 – wired Kafka Avro pipeline, contribution strategies, data seeding, and integration/unit tests ensuring consumer persistence and variable decay logging with Awaitility-backed assertions.
- 2025-10-27: Infrastructure improvement – migrated docker-compose.yml from Zookeeper-based Kafka to KRaft mode (Kafka 3.3+ native metadata management). Removed Zookeeper service entirely, reconfigured Kafka with KRaft environment variables (CLUSTER_ID, PROCESS_ROLES: broker+controller, CONTROLLER_QUORUM_VOTERS). Aligns with modern Kafka best practices and simplifies local development stack.

### Completion Notes List

- Ready for review on 2025-10-27: Implemented end-to-end bet ingestion including Avro schema, REST endpoint, Kafka producer/consumer, contribution strategies with structured logging, Flyway migration + seeding, and meaningful unit/integration coverage (ContributionService, BetController with embedded Kafka).
- Infrastructure improvement on 2025-10-27: Migrated docker-compose.yml to KRaft mode, removing Zookeeper dependency entirely. Aligns with modern Kafka 3.3+ best practices and simplifies local development infrastructure.
- End-to-end verification on 2025-10-27: Tested complete flow with KRaft Kafka infrastructure. AC#1: POST /api/bets returned HTTP 202, published Avro messages to jackpot-bets topic (offsets 0,2). AC#2: Fixed rate contribution (bet-001: 100×0.10=10.00, pool 500→510) persisted atomically. AC#3: Variable decay contribution (bet-002: 200×0.112=22.40, pool 1000→1022.40) with structured logging showing effectiveRate calculations. Kafka consumer processed 2 messages successfully with zero errors.

### File List

- build.gradle
- docker-compose.yml
- docs/stories/story-jackpot-engine-1.md
- src/main/avro/bet.avsc
- src/main/java/com/pshakhlovich/jackpot/JackpotServiceApplication.java
- src/main/java/com/pshakhlovich/jackpot/api/ApiExceptionHandler.java
- src/main/java/com/pshakhlovich/jackpot/api/BetController.java
- src/main/java/com/pshakhlovich/jackpot/api/dto/BetRequest.java
- src/main/java/com/pshakhlovich/jackpot/api/dto/BetResponse.java
- src/main/java/com/pshakhlovich/jackpot/api/mapper/BetMapper.java
- src/main/java/com/pshakhlovich/jackpot/config/DataSeeder.java
- src/main/java/com/pshakhlovich/jackpot/config/JackpotProperties.java
- src/main/java/com/pshakhlovich/jackpot/config/KafkaConsumerConfig.java
- src/main/java/com/pshakhlovich/jackpot/config/KafkaProducerConfig.java
- src/main/java/com/pshakhlovich/jackpot/config/KafkaTopicsConfig.java
- src/main/java/com/pshakhlovich/jackpot/config/TimeConfig.java
- src/main/java/com/pshakhlovich/jackpot/domain/model/ContributionStrategyType.java
- src/main/java/com/pshakhlovich/jackpot/domain/model/Jackpot.java
- src/main/java/com/pshakhlovich/jackpot/domain/model/JackpotContribution.java
- src/main/java/com/pshakhlovich/jackpot/domain/model/JackpotReward.java
- src/main/java/com/pshakhlovich/jackpot/domain/model/RewardStrategyType.java
- src/main/java/com/pshakhlovich/jackpot/domain/strategy/StrategyRegistry.java
- src/main/java/com/pshakhlovich/jackpot/domain/strategy/contribution/ContributionStrategy.java
- src/main/java/com/pshakhlovich/jackpot/domain/strategy/contribution/FixedContributionStrategy.java
- src/main/java/com/pshakhlovich/jackpot/domain/strategy/contribution/VariableDecayContributionStrategy.java
- src/main/java/com/pshakhlovich/jackpot/domain/strategy/reward/FixedRewardStrategy.java
- src/main/java/com/pshakhlovich/jackpot/domain/strategy/reward/RewardStrategy.java
- src/main/java/com/pshakhlovich/jackpot/domain/strategy/reward/VariableRampRewardStrategy.java
- src/main/java/com/pshakhlovich/jackpot/messaging/BetMessageListener.java
- src/main/java/com/pshakhlovich/jackpot/messaging/BetMessageProducer.java
- src/main/java/com/pshakhlovich/jackpot/repository/JackpotContributionRepository.java
- src/main/java/com/pshakhlovich/jackpot/repository/JackpotRepository.java
- src/main/java/com/pshakhlovich/jackpot/repository/JackpotRewardRepository.java
- src/main/java/com/pshakhlovich/jackpot/service/BetPublishingService.java
- src/main/java/com/pshakhlovich/jackpot/service/ContributionService.java
- src/main/java/com/pshakhlovich/jackpot/service/JackpotService.java
- src/main/java/com/pshakhlovich/jackpot/service/dto/ContributionResult.java
- src/main/java/com/pshakhlovich/jackpot/service/dto/RewardResult.java
- src/main/resources/application.yml
- src/main/resources/db/migration/V1__init_schema.sql
- src/test/java/com/pshakhlovich/jackpot/api/BetControllerIntegrationTests.java
- src/test/java/com/pshakhlovich/jackpot/service/ContributionServiceTests.java
