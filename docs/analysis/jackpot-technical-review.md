# Jackpot Backend Service - Technical Review & Interview Preparation

## Executive Summary

**Overall Assessment**: Strong implementation demonstrating solid understanding of:
- Microservices architecture with Kafka messaging
- Clean Code principles and SOLID design
- Concurrency control with pessimistic locking
- Strategy pattern for extensibility
- Comprehensive testing approach

**Rating**: 8.5/10 - Production-ready foundation with some areas for enhancement

---

## 1. Job Requirements Analysis

### Position: Senior Backend Engineer at Sporty Group

**Key Requirements from Job Posting**:
- 6+ years experience in relevant role ✅
- Spring Boot, Spring Cloud, Spring Data expertise ✅
- Highly scalable web backends ✅
- Microservices architecture ✅
- Container solutions (Docker, Kubernetes) ✅
- Message Queues (RocketMQ/Kafka) ✅
- Advanced OOD and design patterns ✅
- Non-functional qualities (resiliency, maintainability) ⚠️ (Partially)

**Technology Stack Alignment**:
- Java 25 (Job asks for Java 8+) ✅
- Spring Boot ✅
- Kafka (instead of RocketMQ) ✅
- Docker ✅
- MySQL concepts via H2 ✅
- Redis, ElasticSearch, K8s - Not demonstrated ⚠️

---

## 2. Implementation Review

### 2.1 Architecture Overview

Your implementation follows a **layered architecture** with clear separation:

```
┌─────────────────────────────────────────┐
│          API Layer (Controllers)         │
│  - BetController                         │
│  - JackpotEvaluationController          │
└────────────────┬────────────────────────┘
                 │
┌────────────────▼────────────────────────┐
│         Service Layer                    │
│  - BetPublishingService                  │
│  - ContributionService                   │
│  - JackpotEvaluationService              │
└────────────────┬────────────────────────┘
                 │
┌────────────────▼────────────────────────┐
│      Strategy Pattern Layer              │
│  - ContributionStrategy implementations  │
│  - RewardStrategy implementations        │
│  - StrategyRegistry                      │
└────────────────┬────────────────────────┘
                 │
┌────────────────▼────────────────────────┐
│      Messaging Layer (Kafka)             │
│  - BetMessageProducer                    │
│  - BetMessageListener                    │
└─────────────────────────────────────────┘
                 │
┌────────────────▼────────────────────────┐
│    Persistence Layer (Repositories)      │
│  - JackpotRepository                     │
│  - JackpotContributionRepository         │
│  - JackpotRewardRepository               │
└─────────────────────────────────────────┘
```

### 2.2 Strengths

#### ✅ Excellent Use of Strategy Pattern

**ContributionStrategy & RewardStrategy Interfaces**:
```java
public interface ContributionStrategy {
    ContributionStrategyType type();
    ContributionResult contribute(Jackpot jackpot, BigDecimal betAmount);
}
```

**Benefits Demonstrated**:
- **Open/Closed Principle**: New strategies can be added without modifying existing code
- **Single Responsibility**: Each strategy handles one specific calculation
- **Dependency Inversion**: Services depend on abstractions, not concrete implementations
- **Extensibility**: Adding new strategies requires only implementing the interface

**Registry Pattern**:
```java
@Component
public class StrategyRegistry {
    private final Map<ContributionStrategyType, ContributionStrategy> contributionStrategies;
    // Automatically registers all strategy implementations via constructor injection
}
```

#### ✅ Proper Concurrency Control

**Pessimistic Locking**:
```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@QueryHints(@QueryHint(name = "jakarta.persistence.lock.timeout", value = "5000"))
@Query("SELECT j FROM Jackpot j WHERE j.id = :id")
Optional<Jackpot> findByIdForUpdate(@Param("id") String id);
```

**Analysis**:
- ✅ Prevents race conditions in concurrent bet processing
- ✅ Ensures jackpot pool consistency
- ✅ Configurable timeout prevents deadlocks
- ✅ Used in both contribution and evaluation paths

**Alternative Discussion Point**: Optimistic locking vs Pessimistic locking trade-offs

#### ✅ Kafka with Transactional Semantics

**Producer Configuration**:
```java
props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);
props.put(ProducerConfig.ACKS_CONFIG, "all");
props.put(ProducerConfig.RETRIES_CONFIG, 3);
factory.setTransactionIdPrefix(TRANSACTION_ID_PREFIX);
```

**Benefits**:
- **Exactly-once semantics** for message delivery
- **Atomic operations** with `executeInTransaction`
- **No duplicate contributions** from retries
- **Proper error handling** with retry logic

#### ✅ Avro Schema Evolution Support

**Schema Definition** (bet.avsc):
```json
{
  "type": "record",
  "name": "Bet",
  "namespace": "com.pshakhlovich.jackpot.avro",
  "fields": [...]
}
```

**Benefits**:
- **Type safety** at compile time
- **Schema registry integration** for backward/forward compatibility
- **Efficient binary serialization**
- **Subject naming strategy** for topic-record mapping

#### ✅ Comprehensive Testing Strategy

**Test Coverage Includes**:
1. **Integration Tests** with embedded Kafka
2. **Unit Tests** for services with mocked dependencies
3. **Deterministic testing** using `DeterministicRandom`

**Example Test Quality**:
```java
@Test
void shouldPublishBetAndPersistContribution() throws Exception {
    // Given-When-Then structure
    // Uses Awaitility for async verification
    // Asserts business logic correctness
}
```

#### ✅ Configuration-Driven Design

**External Configuration** (application.yml):
- Different jackpot profiles without code changes
- Environment-specific settings via property placeholders
- Type-safe configuration with `@ConfigurationProperties`

#### ✅ Clean Code Practices

1. **Records for DTOs** - Immutable, concise
2. **Lombok** - Reduces boilerplate
3. **Builder pattern** - Fluent entity construction
4. **Meaningful naming** - Clear intent
5. **Single Responsibility** - Each class has one job

### 2.3 Areas for Improvement

#### ⚠️ Error Handling & Resilience

**Current Implementation**:
```java
@ExceptionHandler(IllegalArgumentException.class)
public ResponseEntity<ApiErrorResponse> handleIllegalArgument(IllegalArgumentException ex) {
    // Maps all IllegalArgumentExceptions to 404
}
```

**Issues**:
1. **Overly Generic Exception Handling**
   - Uses `IllegalArgumentException` for business logic errors
   - Same exception type for "not found" and "invalid state"
   - Makes debugging harder

**Recommendations**:
```java
// Custom exceptions for different error scenarios
public class JackpotNotFoundException extends RuntimeException { }
public class BetAlreadyProcessedException extends RuntimeException { }
public class InsufficientJackpotPoolException extends RuntimeException { }

// Domain-specific error handler
@ExceptionHandler(JackpotNotFoundException.class)
public ResponseEntity<ApiErrorResponse> handleJackpotNotFound(JackpotNotFoundException ex) {
    return ResponseEntity.status(HttpStatus.NOT_FOUND).body(...);
}
```

#### ⚠️ Missing Retry & Circuit Breaker

**Current**: No retry logic for transient failures
**Production Need**: 
- Circuit breaker for Kafka producer
- Exponential backoff for retries
- Dead Letter Queue (DLQ) for failed messages

**Recommendation**:
```java
@Configuration
public class ResilienceConfig {
    @Bean
    public CircuitBreaker kafkaCircuitBreaker() {
        return CircuitBreaker.of("kafka-producer", 
            CircuitBreakerConfig.custom()
                .failureRateThreshold(50)
                .waitDurationInOpenState(Duration.ofSeconds(30))
                .build());
    }
}
```

#### ⚠️ Observability Gaps

**Missing**:
1. **Distributed Tracing** - No correlation IDs across services
2. **Custom Metrics** - No business metrics exposed
3. **Structured Logging** - Logs lack context correlation

**Recommendations**:
```java
// Add to application.yml
management:
  metrics:
    export:
      prometheus:
        enabled: true
  tracing:
    sampling:
      probability: 1.0

// Add custom metrics
@Component
public class JackpotMetrics {
    private final MeterRegistry registry;
    
    public void recordContribution(String jackpotId, BigDecimal amount) {
        registry.counter("jackpot.contribution", 
            "jackpot_id", jackpotId).increment(amount.doubleValue());
    }
    
    public void recordReward(String jackpotId, boolean won) {
        registry.counter("jackpot.reward", 
            "jackpot_id", jackpotId, 
            "outcome", won ? "win" : "loss").increment();
    }
}
```

#### ⚠️ API Versioning

**Current**: No versioning strategy
**Production Need**: 
```java
@RequestMapping("/api/v1/bets")  // Version in URL
// OR
@RequestMapping(value = "/api/bets", headers = "API-Version=1")  // Version in header
```

#### ⚠️ Rate Limiting

**Missing**: No protection against DoS or abuse
**Recommendation**:
```java
@Configuration
public class RateLimitConfig {
    @Bean
    public RateLimiter betPublishingRateLimiter() {
        return RateLimiter.of("bet-publishing", 
            RateLimiterConfig.custom()
                .limitForPeriod(100)
                .limitRefreshPeriod(Duration.ofSeconds(1))
                .timeoutDuration(Duration.ofMillis(100))
                .build());
    }
}
```

#### ⚠️ Database Indexing Strategy

**Current Schema**:
```sql
CREATE INDEX idx_jackpot_contribution_bet ON jackpot_contribution (bet_id);
CREATE INDEX idx_jackpot_reward_bet ON jackpot_reward (bet_id);
```

**Missing**:
- Composite index on `(bet_id, jackpot_id)` for faster lookups
- Index on `jackpot_contribution.created_at` for time-based queries
- Consider partitioning for large tables

**Recommendation**:
```sql
CREATE INDEX idx_contribution_bet_jackpot ON jackpot_contribution (bet_id, jackpot_id);
CREATE INDEX idx_contribution_jackpot_created ON jackpot_contribution (jackpot_id, created_at);
```

#### ⚠️ Missing User ID in Evaluation

**Issue**: 
```java
@GetMapping
public ResponseEntity<JackpotEvaluationResponse> evaluate(
    @RequestParam String betId,
    @RequestParam String jackpotId) {
    // No user ID verification
}
```

**Security Risk**: Any user can evaluate any bet
**Recommendation**: Add authentication and verify bet ownership

#### ⚠️ Money Handling with BigDecimal

**Good**: Using BigDecimal for money
**Missing**: 
- No currency specification
- Scale consistency could be better enforced

**Recommendation**:
```java
public class Money {
    private final BigDecimal amount;
    private final Currency currency;
    private static final int SCALE = 2;
    
    public Money(BigDecimal amount, Currency currency) {
        this.amount = amount.setScale(SCALE, RoundingMode.HALF_UP);
        this.currency = currency;
    }
    
    public Money add(Money other) {
        if (!this.currency.equals(other.currency)) {
            throw new IllegalArgumentException("Cannot add different currencies");
        }
        return new Money(this.amount.add(other.amount), this.currency);
    }
}
```

#### ⚠️ Configuration Validation

**Missing**: Runtime validation of strategy configurations
**Example**:
```java
@Component
public class JackpotConfigurationValidator implements ApplicationListener<ApplicationReadyEvent> {
    
    @Override
    public void onApplicationEvent(ApplicationReadyEvent event) {
        // Validate that all jackpots have required strategy parameters
        jackpotRepository.findAll().forEach(jackpot -> {
            validateContributionStrategy(jackpot);
            validateRewardStrategy(jackpot);
        });
    }
}
```

---

## 3. SOLID Principles Analysis

### Single Responsibility Principle ✅

Each class has one clear responsibility:
- `BetController` - HTTP request handling
- `ContributionService` - Contribution business logic
- `StrategyRegistry` - Strategy lookup
- `BetMessageProducer` - Kafka publishing

### Open/Closed Principle ✅

**Excellent implementation** via Strategy Pattern:
- Adding new contribution/reward strategies requires NO modification to existing code
- Only need to implement interface and Spring auto-registers it

### Liskov Substitution Principle ✅

All strategy implementations are interchangeable:
```java
ContributionStrategy strategy = strategyRegistry.getContributionStrategy(type);
// Can be FixedContributionStrategy or VariableDecayContributionStrategy
ContributionResult result = strategy.contribute(jackpot, betAmount);
```

### Interface Segregation Principle ✅

Interfaces are focused and minimal:
- `ContributionStrategy` - Only contribution logic
- `RewardStrategy` - Only reward evaluation
- No "fat interfaces" with unused methods

### Dependency Inversion Principle ⚠️

**Good**: Services depend on interfaces (Strategy abstractions)
**Could Improve**: Some coupling to concrete implementations in configuration

---

## 4. Design Patterns Identified

### 1. Strategy Pattern ⭐⭐⭐⭐⭐
**Implementation**: ContributionStrategy, RewardStrategy
**Quality**: Excellent - Textbook implementation

### 2. Builder Pattern ⭐⭐⭐⭐
**Implementation**: Entity builders via Lombok
**Quality**: Good use for complex object construction

### 3. Repository Pattern ⭐⭐⭐⭐
**Implementation**: Spring Data JPA repositories
**Quality**: Standard implementation, good query methods

### 4. DTO Pattern ⭐⭐⭐⭐
**Implementation**: Request/Response records
**Quality**: Clean, immutable DTOs

### 5. Factory Pattern (Implicit) ⭐⭐⭐
**Implementation**: StrategyRegistry acts as factory
**Quality**: Could be more explicit factory interface

### 6. Command Pattern (Partial) ⭐⭐⭐
**Implementation**: Message-driven processing with Kafka
**Quality**: Good async command handling

---

## 5. Production Readiness Assessment

### ✅ What's Production-Ready

1. **Transactional consistency** with Kafka and database
2. **Concurrency control** with pessimistic locking
3. **Schema evolution** support with Avro
4. **Configuration externalization**
5. **Basic monitoring** with Spring Actuator
6. **Automated testing** coverage
7. **Docker containerization**

### ⚠️ What Needs Enhancement

#### Critical (Must Have)

1. **Authentication & Authorization**
   - JWT tokens or OAuth2
   - User context in all operations
   - Audit logging

2. **API Rate Limiting**
   - Prevent DoS attacks
   - Fair usage policies

3. **Enhanced Error Handling**
   - Custom exception hierarchy
   - Proper HTTP status codes
   - Client-friendly error messages

4. **Health Checks**
   - Database connectivity
   - Kafka connectivity
   - Schema Registry availability

#### Important (Should Have)

5. **Distributed Tracing**
   - Spring Cloud Sleuth + Zipkin
   - Correlation IDs across services

6. **Custom Business Metrics**
   - Contribution rates
   - Win/loss ratios
   - Pool levels

7. **Dead Letter Queue**
   - Handle poison messages
   - Retry failed processing

8. **Database Migration Strategy**
   - Backward-compatible schema changes
   - Data migration scripts
   - Rollback procedures

#### Nice to Have

9. **API Documentation**
   - OpenAPI/Swagger
   - Request/response examples

10. **Load Testing**
    - Performance benchmarks
    - Scalability testing

11. **Feature Flags**
    - Gradual rollout
    - A/B testing capability

---

## 6. Scalability Considerations

### Current Implementation

**Strengths**:
- ✅ Kafka provides horizontal scaling for message processing
- ✅ Stateless services enable multiple instances
- ✅ Database connection pooling

**Limitations**:
- ⚠️ Pessimistic locking creates contention bottleneck
- ⚠️ Single database instance (no sharding)
- ⚠️ No caching layer

### Scaling Strategy Recommendations

#### Short-term (Handle 1K+ TPS)

```java
// 1. Add Redis caching for jackpot reads
@Cacheable(value = "jackpots", key = "#id")
public Jackpot getRequired(String id) {
    return jackpotRepository.findById(id)...;
}

// 2. Partition Kafka topic by jackpot ID
kafkaTemplate.send(BETS_TOPIC, jackpotId, bet); // Partition by key

// 3. Read replicas for database
@Transactional(readOnly = true)
public Jackpot getRequired(String id) {
    // Routes to read replica
}
```

#### Long-term (Handle 100K+ TPS)

```java
// 1. Event Sourcing for jackpot state
public class JackpotAggregate {
    public void apply(ContributionEvent event) {
        this.currentPool = this.currentPool.add(event.amount);
    }
}

// 2. CQRS - Separate read and write models
@Service
public class JackpotQueryService {
    // Reads from denormalized view
}

@Service
public class JackpotCommandService {
    // Writes to event store
}

// 3. Database sharding by jackpot ID
public interface ShardingStrategy {
    String determineShard(String jackpotId);
}
```

---

## 7. Interview Follow-up Questions with Explanations

### Category: Architecture & Design

#### Q1: "Why did you choose pessimistic locking over optimistic locking?"

**Your Answer Should Cover**:
```
"I chose pessimistic locking because:

1. **Business Context**: Jackpot pool must be strictly consistent. We cannot 
   afford race conditions where multiple bets read the same pool value and 
   create inconsistent states.

2. **Conflict Probability**: High contention expected on popular jackpots. 
   Optimistic locking would cause frequent retry storms.

3. **Trade-offs Considered**:
   - Pessimistic: Guarantees consistency, but reduces throughput
   - Optimistic: Higher throughput, but retry complexity and potential starvation

4. **Timeout Strategy**: Set 5-second timeout to prevent deadlocks while 
   allowing reasonable queue processing.

**Alternative I Considered**: 
For extreme scale, I'd move to an event-sourcing model where jackpot state 
is reconstructed from events, eliminating locks entirely. Or use Redis with 
Lua scripts for atomic operations."
```

**Follow-up**: "How would you handle the scenario where lock timeout causes failures?"
**Answer**: 
- Implement exponential backoff retry on client side
- Add monitoring/alerting for lock timeout rates
- Consider increasing timeout or optimizing transaction duration
- If persistent, indicates need for architectural change (sharding/CQRS)

---

#### Q2: "How would you handle schema evolution with Avro when you need to add a new field to the Bet message?"

**Your Answer Should Cover**:
```
"Avro provides excellent schema evolution support. For adding a new field:

1. **Backward Compatible** (Old producer → New consumer):
   ```json
   {
     "name": "newField",
     "type": "string",
     "default": "defaultValue"  // Required for backward compatibility
   }
   ```
   Consumers can read messages from old producers because field has default.

2. **Forward Compatible** (New producer → Old consumer):
   Old consumers ignore unknown fields automatically.

3. **Deployment Strategy**:
   - Deploy consumers first (they can handle both old and new formats)
   - Then deploy producers
   - This ensures zero downtime

4. **Schema Registry**:
   - Validates compatibility before allowing registration
   - Maintains version history
   - Enables rollback if needed

**Breaking Changes**:
If I needed a breaking change, I'd:
- Create new topic (jackpot-bets-v2)
- Dual-write temporarily
- Migrate consumers
- Deprecate old topic
```

**Follow-up**: "What about removing a field?"
**Answer**: Requires all consumers to stop using it first. Timeline:
1. Deploy consumers that don't use the field
2. Wait for old consumer instances to drain
3. Deploy producers without the field
4. More complex than adding, requires careful coordination

---

#### Q3: "Your current implementation processes contributions synchronously after receiving from Kafka. How would you improve throughput?"

**Your Answer Should Cover**:
```
"Current bottleneck is pessimistic locking on jackpot table. Several approaches:

**Approach 1: Batch Processing**
```java
@KafkaListener(topics = BETS_TOPIC, batchListener = "true")
public void onBets(@Payload List<Bet> bets) {
    // Group bets by jackpot ID
    Map<String, List<Bet>> betsByJackpot = bets.stream()
        .collect(Collectors.groupingBy(Bet::getJackpotId));
    
    // Process each jackpot's bets in single transaction
    betsByJackpot.forEach((jackpotId, jackpotBets) -> {
        // One lock acquisition per batch instead of per bet
        jackpotRepository.findByIdForUpdate(jackpotId).ifPresent(jackpot -> {
            BigDecimal totalContribution = calculateTotalContribution(jackpotBets);
            jackpot.increasePool(totalContribution);
            jackpotRepository.save(jackpot);
            // Save all contributions
            saveBatchContributions(jackpotBets, jackpot);
        });
    });
}
```

**Benefits**: 
- N bets → 1 lock per jackpot instead of N locks
- Significant throughput improvement

**Approach 2: Actor Model (Akka/Vert.x)**
```java
// One actor per jackpot processes bets sequentially
public class JackpotActor extends AbstractActor {
    private BigDecimal currentPool;
    
    public Receive createReceive() {
        return receiveBuilder()
            .match(ContributionCommand.class, this::processContribution)
            .build();
    }
    
    private void processContribution(ContributionCommand cmd) {
        // No locking needed - actor guarantees single-threaded processing
        currentPool = currentPool.add(cmd.amount);
        // Persist asynchronously
    }
}
```

**Benefits**:
- No database locks needed for read-modify-write
- Process millions of bets per second
- Natural partitioning by jackpot ID

**Approach 3: Redis for Hot Data**
```java
// Keep current pool in Redis, sync to DB periodically
public void applyContribution(Bet bet) {
    // Atomic Redis operation
    Double newPool = redisTemplate.opsForValue()
        .increment("jackpot:" + bet.getJackpotId(), bet.getContribution());
    
    // Async persist to DB (eventual consistency)
    asyncPersist(bet, newPool);
}
```

**Trade-offs**:
- Extreme throughput
- Eventual consistency (acceptable for contribution tracking)
- Requires careful Redis cluster management
"
```

---

#### Q4: "How would you implement fair reward distribution if the current deterministic approach isn't acceptable?"

**Your Answer Should Cover**:
```
"The deterministic approach is for testing. Production would need true randomness.

**Approach 1: Secure Random with Seed Persistence**
```java
public class SecureRandomRewardEvaluator {
    private final SecureRandom secureRandom = new SecureRandom();
    
    public RewardResult evaluate(String betId, Jackpot jackpot) {
        // Generate cryptographically secure random
        double draw = secureRandom.nextDouble();
        
        // Persist seed and draw for audit
        auditRepository.save(AuditRecord.builder()
            .betId(betId)
            .randomSeed(secureRandom.getSeed())
            .randomDraw(draw)
            .timestamp(Instant.now())
            .build());
        
        // Evaluate
        boolean win = draw < probability;
        return new RewardResult(win, draw, probability);
    }
}
```

**Approach 2: Verifiable Random Function (VRF)**
```java
// Blockchain-inspired provably fair gambling
public class VRFRewardEvaluator {
    public RewardResult evaluate(String betId, Jackpot jackpot) {
        // Combine multiple sources of entropy
        String entropy = combineEntropy(
            betId,
            serverSeed,  // Pre-committed by server
            clientSeed,  // Provided by user
            blockchainHash  // External randomness
        );
        
        // Generate provably fair random number
        double draw = sha256Hash(entropy);
        
        // Anyone can verify fairness
        return new RewardResult(win, draw, probability, proof);
    }
}
```

**Approach 3: External Randomness Oracle**
```java
// Use Chainlink VRF or similar service
public class OracleRewardEvaluator {
    @Autowired
    private RandomnessOracleClient oracle;
    
    public RewardResult evaluate(String betId, Jackpot jackpot) {
        // Request random number from oracle
        RandomnessRequest request = oracle.requestRandomness(betId);
        
        // Oracle provides verifiable random number
        VerifiableRandom vr = oracle.fulfill(request.id);
        
        // Verify proof
        if (!oracle.verify(vr.proof)) {
            throw new InvalidRandomnessException();
        }
        
        return evaluateWithRandom(vr.value, jackpot);
    }
}
```

**Regulatory Compliance**:
- Gaming industry requires certified RNGs
- Audit trails mandatory
- Provable fairness important for user trust
```

---

### Category: Kafka & Messaging

#### Q5: "What happens if a consumer processes a message but fails before committing the offset?"

**Your Answer Should Cover**:
```
"In my current implementation with `AckMode.RECORD`:

**Scenario**:
1. Consumer receives Bet message
2. `applyContribution()` saves to database successfully
3. Consumer crashes before Kafka commit
4. Kafka redelivers message to another consumer
5. **Risk**: Duplicate contribution to jackpot pool

**My Protection Mechanisms**:

1. **Idempotency via Unique Bet ID**:
```java
@Transactional
public void applyContribution(Bet bet) {
    // Check if already processed
    if (contributionRepository.existsByBetId(bet.getBetId())) {
        log.warn("Bet {} already processed, skipping", bet.getBetId());
        return; // Idempotent
    }
    
    // Process contribution
    Jackpot jackpot = jackpotRepository.findByIdForUpdate(bet.getJackpotId());
    // ... rest of logic
}
```

2. **Transactional Outbox Pattern** (Better approach):
```java
@Transactional
public void applyContribution(Bet bet) {
    // 1. Save contribution
    contributionRepository.save(contribution);
    
    // 2. Save to outbox table in same transaction
    outboxRepository.save(OutboxEvent.builder()
        .eventType("CONTRIBUTION_APPLIED")
        .aggregateId(bet.getJackpotId())
        .payload(contribution)
        .build());
    
    // If DB commit succeeds, Kafka offset is committed
    // If DB commit fails, transaction rolls back AND offset not committed
}

// Separate process publishes outbox events reliably
@Scheduled(fixedDelay = 100)
public void publishOutboxEvents() {
    outboxRepository.findUnpublished().forEach(event -> {
        kafkaTemplate.send("contribution-events", event);
        event.markPublished();
    });
}
```

**Best Practice for Production**:
Use Spring Kafka's `ChainedKafkaTransactionManager`:
```java
@Bean
public ChainedKafkaTransactionManager chainedTransactionManager(
        KafkaTransactionManager kafkaTransactionManager,
        PlatformTransactionManager dbTransactionManager) {
    
    return new ChainedKafkaTransactionManager(
        kafkaTransactionManager, 
        dbTransactionManager);
}

// Now both DB and Kafka commit/rollback together
```

This ensures **exactly-once processing** - either both succeed or both fail."
```

---

#### Q6: "How would you handle Kafka consumer lag in production?"

**Your Answer Should Cover**:
```
"Consumer lag indicates processing can't keep up with production rate.

**Monitoring**:
```java
@Component
public class KafkaLagMonitor {
    @Scheduled(fixedRate = 60000)
    public void checkLag() {
        Map<TopicPartition, Long> lag = adminClient.currentLag();
        
        lag.forEach((tp, lagSize) -> {
            if (lagSize > THRESHOLD) {
                alerting.sendAlert("High Kafka lag", 
                    "Topic: " + tp.topic() + 
                    ", Partition: " + tp.partition() + 
                    ", Lag: " + lagSize);
            }
            
            metrics.gauge("kafka.consumer.lag", lagSize, 
                "topic", tp.topic(), 
                "partition", String.valueOf(tp.partition()));
        });
    }
}
```

**Solutions**:

1. **Scale Consumers Horizontally**:
```yaml
# application.yml
spring:
  kafka:
    listener:
      concurrency: 3  # More threads per instance

# OR deploy more instances
# With 3 topic partitions, max 3 consumer instances useful
```

2. **Batch Processing**:
```java
@KafkaListener(
    topics = BETS_TOPIC, 
    batchListener = "true",
    containerFactory = "batchListenerFactory")
public void processBatch(@Payload List<Bet> bets) {
    // Process 100 bets at once instead of 1
    batchProcessor.process(bets);
}
```

3. **Optimize Processing Logic**:
```java
// Bad - N+1 queries
bets.forEach(bet -> {
    Jackpot jackpot = repository.findById(bet.getJackpotId());  // DB call per bet
    // process
});

// Good - Batch queries
Set<String> jackpotIds = bets.stream()
    .map(Bet::getJackpotId)
    .collect(Collectors.toSet());
    
Map<String, Jackpot> jackpots = repository.findByIdIn(jackpotIds).stream()
    .collect(Collectors.toMap(Jackpot::getId, j -> j));
    
bets.forEach(bet -> {
    Jackpot jackpot = jackpots.get(bet.getJackpotId());  // In-memory lookup
    // process
});
```

4. **Priority Lanes**:
```java
// High-value bets → fast lane topic
if (bet.getBetAmount().compareTo(HIGH_VALUE_THRESHOLD) >= 0) {
    kafkaTemplate.send("jackpot-bets-priority", bet);
} else {
    kafkaTemplate.send("jackpot-bets-standard", bet);
}

// Deploy more consumers for priority topic
```

5. **Pause Consumption if Downstream Slow**:
```java
@Component
public class BackpressureHandler {
    @Autowired
    private KafkaListenerEndpointRegistry registry;
    
    @Scheduled(fixedRate = 5000)
    public void checkBackpressure() {
        if (databaseConnectionPool.getActiveConnections() > THRESHOLD) {
            // Pause consumption
            registry.getListenerContainer("betListener").pause();
            
            // Resume when healthy
            if (databaseConnectionPool.getActiveConnections() < RESUME_THRESHOLD) {
                registry.getListenerContainer("betListener").resume();
            }
        }
    }
}
```
"
```

---

### Category: Database & Transactions

#### Q7: "Explain your use of pessimistic locking. What could go wrong?"

**Your Answer Should Cover**:
```
"I use pessimistic locking in `findByIdForUpdate()` to prevent concurrent modifications to jackpot pool.

**What Could Go Wrong**:

1. **Deadlocks**:
```java
// Transaction 1: Locks jackpot A, then tries to lock jackpot B
// Transaction 2: Locks jackpot B, then tries to lock jackpot A
// Result: Deadlock

**Prevention**:
- Always acquire locks in consistent order (e.g., by jackpot ID alphabetically)
- Set lock timeout to detect deadlocks
- Application-level lock ordering:

```java
public void processMultiJackpotBet(List<String> jackpotIds) {
    // Sort to ensure consistent lock order
    List<String> sortedIds = jackpotIds.stream()
        .sorted()
        .collect(Collectors.toList());
    
    sortedIds.forEach(id -> {
        Jackpot j = repository.findByIdForUpdate(id).orElseThrow();
        // process
    });
}
```

2. **Lock Contention / Throughput Degradation**:
```
High traffic on popular jackpot → Queue forms → Throughput drops

**Solutions**:
a) Hot/Cold separation:
```java
// Move hot data to Redis with Lua scripts (atomic, no locks)
local current = redis.call('GET', KEYS[1])
local updated = current + ARGV[1]
redis.call('SET', KEYS[1], updated)
return updated
```

b) Event Sourcing:
```java
// No locks needed - just append events
public void contribute(ContributionEvent event) {
    eventStore.append(event);  // Append-only, lock-free
}

// Reconstruct state from events
public BigDecimal getCurrentPool(String jackpotId) {
    return eventStore.getEvents(jackpotId).stream()
        .map(ContributionEvent::getAmount)
        .reduce(initialPool, BigDecimal::add);
}
```

3. **Lock Timeout Failures**:
```
Set timeout to 5000ms. If exceeded, throws PessimisticLockException.

**Handling**:
```java
@Transactional
public void applyContribution(Bet bet) {
    try {
        Jackpot jackpot = repository.findByIdForUpdate(bet.getJackpotId())
            .orElseThrow();
        // process
    } catch (PessimisticLockException ex) {
        log.error("Lock timeout for jackpot {}", bet.getJackpotId());
        // Retry with exponential backoff
        // Or publish to DLQ for manual intervention
        dlqProducer.send(bet, "LOCK_TIMEOUT");
    }
}
```

4. **Long-Running Transactions**:
```
Holding lock while doing slow operations blocks other transactions.

**Anti-pattern**:
```java
@Transactional
public void process(Bet bet) {
    Jackpot j = repository.findByIdForUpdate(bet.getJackpotId());
    
    // BAD: External API call while holding lock
    externalService.notifyUser(bet.getUserId());  // 2 seconds!
    
    j.increasePool(amount);
    repository.save(j);
}
```

**Correct Approach**:
```java
@Transactional
public void process(Bet bet) {
    Jackpot j = repository.findByIdForUpdate(bet.getJackpotId());
    j.increasePool(amount);
    repository.save(j);
    // Transaction commits here - lock released
}

// External call AFTER transaction completes
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void onContributionComplete(ContributionEvent event) {
    externalService.notifyUser(event.getUserId());
}
```
"
```

---

#### Q8: "How would you implement read/write splitting for database scalability?"

**Your Answer Should Cover**:
```
"Read/write splitting routes writes to primary and reads to replicas.

**Spring Boot Implementation**:

```java
// 1. Define routing data source
public class RoutingDataSource extends AbstractRoutingDataSource {
    @Override
    protected Object determineCurrentLookupKey() {
        return TransactionSynchronizationManager.isCurrentTransactionReadOnly() 
            ? "replica" 
            : "primary";
    }
}

// 2. Configuration
@Configuration
public class DataSourceConfig {
    @Bean
    @ConfigurationProperties("spring.datasource.primary")
    public DataSource primaryDataSource() {
        return DataSourceBuilder.create().build();
    }
    
    @Bean
    @ConfigurationProperties("spring.datasource.replica")
    public DataSource replicaDataSource() {
        return DataSourceBuilder.create().build();
    }
    
    @Bean
    @Primary
    public DataSource dataSource() {
        RoutingDataSource routingDataSource = new RoutingDataSource();
        
        Map<Object, Object> targetDataSources = new HashMap<>();
        targetDataSources.put("primary", primaryDataSource());
        targetDataSources.put("replica", replicaDataSource());
        
        routingDataSource.setTargetDataSources(targetDataSources);
        routingDataSource.setDefaultTargetDataSource(primaryDataSource());
        
        return routingDataSource;
    }
}

// 3. Usage in services
@Service
public class JackpotService {
    
    // Routes to PRIMARY (has @Lock annotation)
    @Transactional
    public void applyContribution(Bet bet) {
        Jackpot j = repository.findByIdForUpdate(bet.getJackpotId());
        // write operation
    }
    
    // Routes to REPLICA
    @Transactional(readOnly = true)
    public Jackpot getJackpot(String id) {
        return repository.findById(id).orElseThrow();
    }
    
    // Routes to REPLICA
    @Transactional(readOnly = true)
    public List<JackpotContribution> getContributions(String jackpotId) {
        return contributionRepository.findByJackpotId(jackpotId);
    }
}
```

**Replication Lag Handling**:
```java
// Problem: User contributes, immediately queries, but replica hasn't caught up yet
// Solution: Read-your-writes consistency

@Service
public class ConsistentReadService {
    
    @Autowired
    @Qualifier("primaryDataSource")
    private DataSource primaryDataSource;
    
    // Force read from primary for recent writes
    @Transactional(readOnly = true)
    public Jackpot getJackpotAfterWrite(String id) {
        // Check if this user just wrote
        if (recentWrites.contains(userId, id)) {
            // Read from primary to guarantee consistency
            return forceReadFromPrimary(id);
        }
        
        // Otherwise, read from replica
        return repository.findById(id).orElseThrow();
    }
    
    private Jackpot forceReadFromPrimary(String id) {
        return jdbcTemplate.queryForObject(
            "SELECT * FROM jackpot WHERE jackpot_id = ?",
            new BeanPropertyRowMapper<>(Jackpot.class),
            id
        );
    }
}
```

**Monitoring**:
```java
@Component
public class ReplicationLagMonitor {
    @Scheduled(fixedRate = 10000)
    public void checkLag() {
        // Query replica's replication lag
        Long lagSeconds = jdbcTemplate.queryForObject(
            "SELECT TIMESTAMPDIFF(SECOND, last_applied, NOW()) FROM replication_status",
            Long.class
        );
        
        if (lagSeconds > THRESHOLD) {
            alerting.sendAlert("High replication lag: " + lagSeconds + "s");
        }
        
        metrics.gauge("database.replication.lag", lagSeconds);
    }
}
```
"
```

---

### Category: Spring Boot & Microservices

#### Q9: "How would you implement circuit breaker for external service calls?"

**Your Answer Should Cover**:
```
"Circuit breaker prevents cascading failures when downstream services are slow/down.

**Using Resilience4j** (preferred for Spring Boot):

```java
// 1. Dependencies
// build.gradle
implementation 'io.github.resilience4j:resilience4j-spring-boot3:2.2.0'
implementation 'org.springframework.boot:spring-boot-starter-aop'

// 2. Configuration
// application.yml
resilience4j:
  circuitbreaker:
    instances:
      externalService:
        registerHealthIndicator: true
        slidingWindowSize: 10
        minimumNumberOfCalls: 5
        failureRateThreshold: 50
        waitDurationInOpenState: 30s
        permittedNumberOfCallsInHalfOpenState: 3
        automaticTransitionFromOpenToHalfOpenEnabled: true
        
  retry:
    instances:
      externalService:
        maxAttempts: 3
        waitDuration: 1s
        exponentialBackoffMultiplier: 2

// 3. Implementation
@Service
public class ExternalServiceClient {
    
    private final CircuitBreaker circuitBreaker;
    private final Retry retry;
    
    public ExternalServiceClient(CircuitBreakerRegistry cbRegistry,
                                  RetryRegistry retryRegistry) {
        this.circuitBreaker = cbRegistry.circuitBreaker("externalService");
        this.retry = retryRegistry.retry("externalService");
    }
    
    public UserProfile getUserProfile(String userId) {
        // Compose circuit breaker + retry
        Supplier<UserProfile> supplier = () -> 
            restTemplate.getForObject("/users/" + userId, UserProfile.class);
        
        supplier = CircuitBreaker.decorateSupplier(circuitBreaker, supplier);
        supplier = Retry.decorateSupplier(retry, supplier);
        
        try {
            return supplier.get();
        } catch (CallNotPermittedException ex) {
            // Circuit is OPEN
            log.error("Circuit breaker is open for external service");
            return getUserProfileFallback(userId);
        } catch (Exception ex) {
            // Other failure
            log.error("Failed to get user profile", ex);
            return getUserProfileFallback(userId);
        }
    }
    
    private UserProfile getUserProfileFallback(String userId) {
        // Return cached data or default
        return cacheService.getCachedProfile(userId)
            .orElse(UserProfile.createDefault(userId));
    }
}

// 4. Monitoring
@Component
public class CircuitBreakerMetrics {
    
    @EventListener
    public void onStateTransition(CircuitBreakerOnStateTransitionEvent event) {
        log.warn("Circuit breaker {} transitioned from {} to {}",
            event.getCircuitBreakerName(),
            event.getStateTransition().getFromState(),
            event.getStateTransition().getToState());
        
        metrics.counter("circuit.breaker.state.transition",
            "name", event.getCircuitBreakerName(),
            "from", event.getStateTransition().getFromState().name(),
            "to", event.getStateTransition().getToState().name())
            .increment();
    }
    
    @EventListener
    public void onFailure(CircuitBreakerOnFailureEvent event) {
        log.error("Circuit breaker {} recorded failure",
            event.getCircuitBreakerName(), event.getThrowable());
        
        metrics.counter("circuit.breaker.failures",
            "name", event.getCircuitBreakerName(),
            "exception", event.getThrowable().getClass().getSimpleName())
            .increment();
    }
}
```

**State Transitions**:
```
CLOSED (normal) → OPEN (many failures) → HALF_OPEN (testing) → CLOSED/OPEN

- CLOSED: All requests pass through
- OPEN: All requests immediately fail (fallback), no calls to service
- HALF_OPEN: Limited requests to test if service recovered
```

**Bulkhead Pattern** (limit concurrent calls):
```java
resilience4j:
  bulkhead:
    instances:
      externalService:
        maxConcurrentCalls: 10
        maxWaitDuration: 100ms

@Service
public class ExternalServiceClient {
    private final Bulkhead bulkhead;
    
    public UserProfile getUserProfile(String userId) {
        Supplier<UserProfile> supplier = () -> callExternalService(userId);
        supplier = Bulkhead.decorateSupplier(bulkhead, supplier);
        
        try {
            return supplier.get();
        } catch (BulkheadFullException ex) {
            log.warn("Bulkhead full, rejecting request");
            throw new ServiceOverloadedException();
        }
    }
}
```
"
```

---

#### Q10: "How would you implement distributed tracing across multiple services?"

**Your Answer Should Cover**:
```
"Distributed tracing tracks requests across service boundaries.

**Using Spring Cloud Sleuth + Zipkin**:

```java
// 1. Dependencies
// build.gradle
implementation 'org.springframework.cloud:spring-cloud-starter-sleuth'
implementation 'org.springframework.cloud:spring-cloud-sleuth-zipkin'
implementation 'io.micrometer:micrometer-tracing-bridge-brave'

// 2. Configuration
// application.yml
spring:
  application:
    name: jackpot-service
  sleuth:
    sampler:
      probability: 1.0  # 100% sampling for dev, reduce in prod
  zipkin:
    base-url: http://zipkin:9411
    enabled: true

management:
  tracing:
    enabled: true
    sampling:
      probability: 0.1  # Sample 10% in production
    propagation:
      type: B3  # Zipkin propagation format
      
  metrics:
    distribution:
      percentiles-histogram:
        http.server.requests: true

// 3. Automatic Trace Propagation
// Sleuth automatically adds headers:
// X-B3-TraceId: Unique ID for entire request chain
// X-B3-SpanId: Unique ID for this service's processing
// X-B3-ParentSpanId: Previous service's span ID
// X-B3-Sampled: Whether this trace is sampled

// 4. Custom Spans
@Service
public class ContributionService {
    
    @Autowired
    private Tracer tracer;
    
    @NewSpan(name = "apply-contribution")  // Creates new span
    public void applyContribution(Bet bet) {
        // Add custom tags
        Span span = tracer.currentSpan();
        span.tag("jackpot.id", bet.getJackpotId());
        span.tag("bet.amount", bet.getBetAmount().toString());
        
        try {
            // Business logic
            processContribution(bet);
            
            span.tag("result", "success");
        } catch (Exception ex) {
            span.tag("result", "failure");
            span.tag("error", ex.getMessage());
            throw ex;
        }
    }
    
    // Manual span creation for fine-grained control
    public void complexOperation() {
        Span span = tracer.nextSpan().name("complex-operation").start();
        try (Tracer.SpanInScope ws = tracer.withSpan(span)) {
            // Step 1
            Span childSpan1 = tracer.nextSpan().name("step-1").start();
            try (Tracer.SpanInScope ws1 = tracer.withSpan(childSpan1)) {
                doStep1();
            } finally {
                childSpan1.end();
            }
            
            // Step 2
            Span childSpan2 = tracer.nextSpan().name("step-2").start();
            try (Tracer.SpanInScope ws2 = tracer.withSpan(childSpan2)) {
                doStep2();
            } finally {
                childSpan2.end();
            }
        } finally {
            span.end();
        }
    }
}

// 5. Kafka Trace Propagation
// Automatically handled by Sleuth for Kafka
@KafkaListener(topics = "jackpot-bets")
public void onBet(@Payload Bet bet, 
                  @Header(KafkaHeaders.RECEIVED_MESSAGE_KEY) String key,
                  @Headers MessageHeaders headers) {
    
    // Trace automatically continued from producer
    // headers contain trace IDs
    
    log.info("Processing bet {}", bet.getBetId());
    // Trace ID automatically logged via MDC
}

// 6. Database Query Spans
@Configuration
public class DataSourceConfig {
    @Bean
    public DataSource dataSource() {
        DataSource ds = createDataSource();
        // Wrap with tracing
        return TracingDataSource.create(ds, tracer);
    }
}

// Now database queries appear in traces:
// Span: SELECT * FROM jackpot WHERE jackpot_id = ?
// Duration: 15ms

// 7. Correlation ID in Logs
// Automatically added to MDC:
// [traceId=abc123,spanId=def456] Processing bet bet-001

// logback-spring.xml
<pattern>
    %d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} 
    [traceId=%X{traceId:-},spanId=%X{spanId:-}] - %msg%n
</pattern>

// 8. Example Trace Flow:
/*
API Gateway
├── [150ms] POST /api/bets
│   ├── [10ms] Validate request
│   ├── [5ms] Call JackpotService.getRequired
│   │   └── [3ms] SELECT FROM jackpot
│   ├── [8ms] Publish to Kafka
│   └── [2ms] Return response
│
Kafka Consumer
├── [200ms] Process message
│   ├── [5ms] Call ContributionService.applyContribution
│   │   ├── [15ms] SELECT FROM jackpot FOR UPDATE
│   │   ├── [50ms] Apply contribution strategy
│   │   ├── [10ms] INSERT INTO jackpot_contribution
│   │   └── [5ms] UPDATE jackpot
│   └── [115ms] Commit offset
*/

// 9. Zipkin UI Query Examples
// - Find all traces with errors
// - Find slow traces (> 1 second)
// - Find traces for specific jackpot ID
// - Compare trace durations over time

// 10. Performance Considerations
// - Sampling in production (10-20%)
// - Async reporting to Zipkin
// - Local aggregation before sending
```

**Benefits**:
- **Debugging**: Find exact slow component in distributed system
- **Monitoring**: Identify bottlenecks
- **SLA Tracking**: Measure end-to-end latency
- **Error Correlation**: Connect errors across services
"
```

---

### Category: Testing & Quality

#### Q11: "How would you test the pessimistic locking behavior?"

**Your Answer Should Cover**:
```
"Testing concurrent access with locks requires careful test setup.

**Approach 1: CompletableFuture for Parallelism**:

```java
@SpringBootTest
@Transactional
class JackpotConcurrencyTest {
    
    @Autowired
    private ContributionService contributionService;
    
    @Autowired
    private JackpotRepository jackpotRepository;
    
    @Test
    void shouldHandleConcurrentContributions() throws Exception {
        // Given: One jackpot with initial pool
        Jackpot jackpot = createJackpot("test-jackpot", new BigDecimal("1000.00"));
        jackpotRepository.save(jackpot);
        
        // When: 10 concurrent contributions of $10 each
        int numberOfThreads = 10;
        BigDecimal contributionAmount = new BigDecimal("10.00");
        
        ExecutorService executor = Executors.newFixedThreadPool(numberOfThreads);
        CountDownLatch startLatch = new CountDownLatch(1);
        CountDownLatch endLatch = new CountDownLatch(numberOfThreads);
        
        List<CompletableFuture<Void>> futures = IntStream.range(0, numberOfThreads)
            .mapToObj(i -> CompletableFuture.runAsync(() -> {
                try {
                    // Wait for all threads to be ready
                    startLatch.await();
                    
                    // Each thread opens its own transaction
                    TransactionTemplate txTemplate = new TransactionTemplate(transactionManager);
                    txTemplate.execute(status -> {
                        Bet bet = createBet("bet-" + i, "test-jackpot", contributionAmount);
                        contributionService.applyContribution(bet);
                        return null;
                    });
                } catch (Exception e) {
                    throw new RuntimeException(e);
                } finally {
                    endLatch.countDown();
                }
            }, executor))
            .collect(Collectors.toList());
        
        // Start all threads simultaneously
        startLatch.countDown();
        
        // Wait for all to complete
        endLatch.await(30, TimeUnit.SECONDS);
        CompletableFuture.allOf(futures.toArray(new CompletableFuture[0])).get();
        
        // Then: Pool increased by exactly $100
        Jackpot result = jackpotRepository.findById("test-jackpot").orElseThrow();
        assertThat(result.getCurrentPool()).isEqualByComparingTo("1100.00");
        
        // Verify all contributions persisted
        assertThat(contributionRepository.count()).isEqualTo(numberOfThreads);
        
        executor.shutdown();
    }
    
    @Test
    void shouldHandleLockTimeoutGracefully() {
        // Given: Jackpot and long-running transaction
        Jackpot jackpot = createJackpot("test-jackpot", new BigDecimal("1000.00"));
        jackpotRepository.save(jackpot);
        
        // When: Transaction 1 holds lock for 10 seconds
        CountDownLatch tx1Started = new CountDownLatch(1);
        
        CompletableFuture<Void> tx1 = CompletableFuture.runAsync(() -> {
            TransactionTemplate txTemplate = new TransactionTemplate(transactionManager);
            txTemplate.setTimeout(15); // 15 second timeout
            
            txTemplate.execute(status -> {
                Jackpot j = jackpotRepository.findByIdForUpdate("test-jackpot").orElseThrow();
                tx1Started.countDown();
                
                // Hold lock for 10 seconds
                try {
                    Thread.sleep(10000);
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
                
                j.increasePool(new BigDecimal("10.00"));
                jackpotRepository.save(j);
                return null;
            });
        });
        
        // Wait for tx1 to acquire lock
        tx1Started.await();
        
        // Transaction 2 tries to acquire lock (5 second timeout)
        CompletableFuture<Void> tx2 = CompletableFuture.runAsync(() -> {
            TransactionTemplate txTemplate = new TransactionTemplate(transactionManager);
            
            txTemplate.execute(status -> {
                try {
                    // This should timeout after 5 seconds
                    Jackpot j = jackpotRepository.findByIdForUpdate("test-jackpot").orElseThrow();
                    j.increasePool(new BigDecimal("20.00"));
                    jackpotRepository.save(j);
                    return null;
                } catch (PessimisticLockException ex) {
                    // Expected
                    return null;
                }
            });
        });
        
        // Then: tx2 should timeout, tx1 should complete successfully
        assertThatThrownBy(() -> tx2.get())
            .hasCauseInstanceOf(PessimisticLockException.class);
        
        tx1.get(); // Should complete successfully
        
        Jackpot result = jackpotRepository.findById("test-jackpot").orElseThrow();
        assertThat(result.getCurrentPool()).isEqualByComparingTo("1010.00"); // Only tx1's change
    }
}
```

**Approach 2: Testcontainers for Real Database**:
```java
@SpringBootTest
@Testcontainers
class JackpotConcurrencyIntegrationTest {
    
    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15")
        .withDatabaseName("jackpot")
        .withUsername("test")
        .withPassword("test");
    
    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }
    
    @Test
    void shouldPreventRaceCondition() {
        // Test with real PostgreSQL locking behavior
        // ...
    }
}
```

**Approach 3: Chaos Testing**:
```java
@Test
void shouldHandleLockContentionUnderLoad() {
    // Simulate high contention
    int numberOfThreads = 100;
    int numberOfBetsPerThread = 10;
    
    // Same jackpot for all bets (maximum contention)
    String hotJackpotId = "hot-jackpot";
    
    StopWatch stopWatch = new StopWatch();
    stopWatch.start();
    
    // Run load test
    // ...
    
    stopWatch.stop();
    
    // Measure
    double throughput = (numberOfThreads * numberOfBetsPerThread) / 
                        (stopWatch.getTotalTimeSeconds());
    
    log.info("Throughput: {} bets/second", throughput);
    
    // Assert reasonable performance
    assertThat(throughput).isGreaterThan(50);  // Minimum 50 bets/second
}
```
"
```

---

#### Q12: "How would you implement a comprehensive monitoring strategy?"

**Your Answer Should Cover**:
```
"Complete observability requires metrics, logs, traces, and alerts.

**1. Business Metrics** (Micrometer + Prometheus):

```java
@Component
public class JackpotMetrics {
    
    private final MeterRegistry registry;
    private final Counter contributionCounter;
    private final Counter rewardCounter;
    private final Gauge poolGauge;
    
    public JackpotMetrics(MeterRegistry registry, JackpotRepository jackpotRepository) {
        this.registry = registry;
        
        // Counter: Total contributions
        this.contributionCounter = Counter.builder("jackpot.contributions.total")
            .description("Total number of contributions")
            .tag("application", "jackpot-service")
            .register(registry);
        
        // Counter: Total rewards
        this.rewardCounter = Counter.builder("jackpot.rewards.total")
            .description("Total number of rewards paid")
            .register(registry);
        
        // Gauge: Current pool sizes
        jackpotRepository.findAll().forEach(jackpot -> {
            Gauge.builder("jackpot.pool.current", jackpot, j -> j.getCurrentPool().doubleValue())
                .tag("jackpot_id", jackpot.getId())
                .tag("strategy", jackpot.getRewardStrategy().name())
                .description("Current jackpot pool amount")
                .register(registry);
        });
    }
    
    public void recordContribution(String jackpotId, BigDecimal amount, ContributionStrategyType strategy) {
        contributionCounter.increment();
        
        // Detailed metrics
        registry.summary("jackpot.contribution.amount")
            .record(amount.doubleValue());
        
        registry.counter("jackpot.contributions.by_strategy",
            "strategy", strategy.name(),
            "jackpot_id", jackpotId)
            .increment();
    }
    
    public void recordReward(String jackpotId, boolean won, BigDecimal amount) {
        rewardCounter.increment();
        
        registry.counter("jackpot.rewards.outcome",
            "outcome", won ? "win" : "loss",
            "jackpot_id", jackpotId)
            .increment();
        
        if (won) {
            registry.summary("jackpot.reward.amount",
                "jackpot_id", jackpotId)
                .record(amount.doubleValue());
        }
    }
    
    public void recordProcessingTime(String operation, long durationMs) {
        registry.timer("jackpot.processing.time",
            "operation", operation)
            .record(durationMs, TimeUnit.MILLISECONDS);
    }
}

// Usage in service
@Service
public class ContributionService {
    
    public void applyContribution(Bet bet) {
        Stopwatch stopwatch = Stopwatch.createStarted();
        
        try {
            // ... business logic
            
            metrics.recordContribution(
                bet.getJackpotId(),
                contribution.getAmount(),
                jackpot.getContributionStrategy()
            );
        } finally {
            metrics.recordProcessingTime("apply_contribution", 
                stopwatch.elapsed(TimeUnit.MILLISECONDS));
        }
    }
}
```

**2. Custom Health Indicators**:

```java
@Component
public class KafkaHealthIndicator implements HealthIndicator {
    
    @Autowired
    private KafkaTemplate<String, Bet> kafkaTemplate;
    
    @Override
    public Health health() {
        try {
            // Send test message to check Kafka connectivity
            RecordMetadata metadata = kafkaTemplate.send("health-check", "ping")
                .get(5, TimeUnit.SECONDS)
                .getRecordMetadata();
            
            return Health.up()
                .withDetail("kafka", "connected")
                .withDetail("brokers", metadata.partition())
                .build();
        } catch (Exception e) {
            return Health.down()
                .withDetail("kafka", "disconnected")
                .withException(e)
                .build();
        }
    }
}

@Component
public class JackpotHealthIndicator implements HealthIndicator {
    
    @Autowired
    private JackpotRepository jackpotRepository;
    
    @Override
    public Health health() {
        try {
            long count = jackpotRepository.count();
            
            if (count == 0) {
                return Health.down()
                    .withDetail("jackpots", "none configured")
                    .build();
            }
            
            return Health.up()
                .withDetail("jackpots.count", count)
                .build();
        } catch (Exception e) {
            return Health.down()
                .withException(e)
                .build();
        }
    }
}
```

**3. Structured Logging** (Logback with JSON):

```xml
<!-- logback-spring.xml -->
<configuration>
    <appender name="JSON" class="ch.qos.logback.core.ConsoleAppender">
        <encoder class="net.logstash.logback.encoder.LogstashEncoder">
            <customFields>{"app":"jackpot-service"}</customFields>
            <fieldNames>
                <timestamp>timestamp</timestamp>
                <version>version</version>
                <message>message</message>
                <logger>logger</logger>
                <thread>thread</thread>
                <level>level</level>
                <stackTrace>stack_trace</stackTrace>
            </fieldNames>
        </encoder>
    </appender>
    
    <root level="INFO">
        <appender-ref ref="JSON"/>
    </root>
</configuration>
```

```java
// Usage with structured fields
@Service
public class ContributionService {
    
    public void applyContribution(Bet bet) {
        MDC.put("bet_id", bet.getBetId());
        MDC.put("jackpot_id", bet.getJackpotId());
        MDC.put("user_id", bet.getUserId());
        MDC.put("bet_amount", bet.getBetAmount().toString());
        
        try {
            log.info("Processing contribution");
            // ... business logic
            
            log.info("Contribution applied successfully",
                kv("contribution_amount", result.getContributionAmount()),
                kv("updated_pool", result.getUpdatedPool()));
        } catch (Exception e) {
            log.error("Failed to apply contribution", e);
            throw e;
        } finally {
            MDC.clear();
        }
    }
}
```

**4. Alerting Rules** (Prometheus Alert Manager):

```yaml
# prometheus-alerts.yml
groups:
  - name: jackpot_alerts
    interval: 30s
    rules:
      # High error rate
      - alert: HighErrorRate
        expr: rate(http_server_requests_seconds_count{status=~"5.."}[5m]) > 0.05
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "High error rate detected"
          description: "Error rate is {{ $value }}% over last 5 minutes"
      
      # Kafka consumer lag
      - alert: HighConsumerLag
        expr: kafka_consumer_lag > 1000
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High Kafka consumer lag"
          description: "Consumer lag is {{ $value }} messages"
      
      # Database connection pool exhaustion
      - alert: DatabaseConnectionPoolExhausted
        expr: hikaricp_connections_active / hikaricp_connections_max > 0.9
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Database connection pool near exhaustion"
          description: "{{ $value }}% of connections in use"
      
      # Jackpot pool anomaly
      - alert: JackpotPoolAnomalyDetected
        expr: abs(delta(jackpot_pool_current[10m])) > 10000
        for: 1m
        labels:
          severity: warning
        annotations:
          summary: "Unusual jackpot pool change detected"
          description: "Pool changed by {{ $value }} in 10 minutes"
```

**5. Dashboards** (Grafana):

```
Dashboard: Jackpot Service Overview
├── Row 1: Key Metrics
│   ├── Total Contributions (24h)
│   ├── Total Rewards Paid (24h)
│   ├── Win Rate %
│   └── Average Pool Size
├── Row 2: Performance
│   ├── API Response Time (p50, p95, p99)
│   ├── Kafka Consumer Lag
│   ├── Database Query Time
│   └── Error Rate
├── Row 3: Business Metrics
│   ├── Contributions by Jackpot (graph)
│   ├── Pool Growth Over Time (graph)
│   ├── Reward Distribution (histogram)
│   └── Strategy Usage (pie chart)
└── Row 4: Infrastructure
    ├── CPU Usage
    ├── Memory Usage
    ├── Database Connections
    └── JVM Metrics
```

**6. Log Aggregation** (ELK Stack):

```java
// Elasticsearch query examples for troubleshooting

// Find all errors for specific bet
{
  "query": {
    "bool": {
      "must": [
        { "term": { "bet_id": "bet-123" }},
        { "term": { "level": "ERROR" }}
      ]
    }
  }
}

// Find slow contributions (> 1 second)
{
  "query": {
    "bool": {
      "must": [
        { "term": { "operation": "apply_contribution" }},
        { "range": { "duration_ms": { "gte": 1000 }}}
      ]
    }
  }
}

// Aggregate error counts by exception type
{
  "aggs": {
    "error_types": {
      "terms": {
        "field": "exception_class",
        "size": 10
      }
    }
  }
}
```
"
```

---

### Category: Security

#### Q13: "What security vulnerabilities exist in your current implementation?"

**Your Answer Should Cover**:
```
"My current implementation has several security gaps:

**1. No Authentication/Authorization**:

**Current Risk**:
```java
@PostMapping
public BetResponse publishBet(@Valid @RequestBody BetRequest request) {
    // Anyone can publish bets for any user
    // No verification that requester owns the userId
}
```

**Fix with Spring Security**:
```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(authorize -> authorize
                .requestMatchers("/actuator/health").permitAll()
                .requestMatchers("/api/**").authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt.jwtAuthenticationConverter(jwtConverter()))
            );
        
        return http.build();
    }
    
    @Bean
    public JwtAuthenticationConverter jwtConverter() {
        JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
        converter.setJwtGrantedAuthoritiesConverter(jwt -> {
            // Extract roles from JWT
            Collection<GrantedAuthority> authorities = new ArrayList<>();
            List<String> roles = jwt.getClaimAsStringList("roles");
            roles.forEach(role -> authorities.add(new SimpleGrantedAuthority(role)));
            return authorities;
        });
        return converter;
    }
}

// Secure service layer
@Service
public class BetPublishingService {
    
    public String publish(BetRequest request, Authentication auth) {
        // Verify user can publish for this userId
        String authenticatedUserId = auth.getName();
        if (!request.userId().equals(authenticatedUserId)) {
            throw new AccessDeniedException("Cannot publish bet for another user");
        }
        
        // ... rest of logic
    }
}
```

**2. No Rate Limiting**:

**Current Risk**: DoS attack by flooding API
**Fix with Bucket4j**:
```java
@Component
public class RateLimitInterceptor implements HandlerInterceptor {
    
    private final Map<String, Bucket> cache = new ConcurrentHashMap<>();
    
    @Override
    public boolean preHandle(HttpServletRequest request, 
                            HttpServletResponse response, 
                            Object handler) throws Exception {
        
        String userId = extractUserId(request);
        
        Bucket bucket = cache.computeIfAbsent(userId, k -> {
            // 100 requests per minute per user
            Bandwidth limit = Bandwidth.classic(100, Refill.intervally(100, Duration.ofMinutes(1)));
            return Bucket.builder()
                .addLimit(limit)
                .build();
        });
        
        if (bucket.tryConsume(1)) {
            return true;
        } else {
            response.setStatus(429); // Too Many Requests
            response.getWriter().write("Rate limit exceeded");
            return false;
        }
    }
}
```

**3. No Input Sanitization**:

**Current Risk**: Though using Bean Validation, no protection against:
- XSS in betId/userId strings
- SQL injection (mitigated by JPA, but still concern)

**Fix**:
```java
public record BetRequest(
    @NotBlank
    @Pattern(regexp = "^[a-zA-Z0-9-_]{1,64}$", 
             message = "betId must be alphanumeric")
    String betId,
    
    @NotBlank
    @Pattern(regexp = "^[a-zA-Z0-9-_]{1,64}$",
             message = "userId must be alphanumeric")
    String userId,
    
    @NotBlank
    @Pattern(regexp = "^[a-zA-Z0-9-_]{1,64}$",
             message = "jackpotId must be alphanumeric")
    String jackpotId,
    
    @NotNull
    @Positive
    @Max(value = 1000000, message = "betAmount exceeds maximum")
    BigDecimal betAmount
) {}
```

**4. Sensitive Data in Logs**:

**Current Risk**:
```java
log.info("Processing bet {}", bet);  // Logs entire bet object, may contain PII
```

**Fix**:
```java
@Data
@ToString(exclude = {"userId"})  // Don't log userId
public class Bet {
    private String betId;
    private String userId;  // PII - exclude from logs
    // ...
}

// Or use structured logging with explicit fields
log.info("Processing bet",
    kv("bet_id", bet.getBetId()),
    kv("jackpot_id", bet.getJackpotId())
    // Deliberately omit userId
);
```

**5. No API Versioning**:

**Current Risk**: Breaking changes affect all clients
**Fix**: Version endpoints
```java
@RequestMapping("/api/v1/bets")
public class BetControllerV1 {
    // Original implementation
}

@RequestMapping("/api/v2/bets")
public class BetControllerV2 {
    // Enhanced implementation with breaking changes
}
```

**6. No HTTPS Enforcement**:

**Fix**:
```yaml
server:
  ssl:
    enabled: true
    key-store: classpath:keystore.p12
    key-store-password: ${SSL_KEYSTORE_PASSWORD}
    key-store-type: PKCS12
  port: 8443

# Redirect HTTP to HTTPS
@Configuration
public class HttpsRedirectConfig {
    @Bean
    public TomcatServletWebServerFactory servletContainer() {
        TomcatServletWebServerFactory tomcat = new TomcatServletWebServerFactory() {
            @Override
            protected void postProcessContext(Context context) {
                SecurityConstraint constraint = new SecurityConstraint();
                constraint.setUserConstraint("CONFIDENTIAL");
                SecurityCollection collection = new SecurityCollection();
                collection.addPattern("/*");
                constraint.addCollection(collection);
                context.addConstraint(constraint);
            }
        };
        
        tomcat.addAdditionalTomcatConnectors(redirectConnector());
        return tomcat;
    }
    
    private Connector redirectConnector() {
        Connector connector = new Connector("org.apache.coyote.http11.Http11NioProtocol");
        connector.setScheme("http");
        connector.setPort(8080);
        connector.setSecure(false);
        connector.setRedirectPort(8443);
        return connector;
    }
}
```

**7. Kafka Security**:

**Current Risk**: No encryption, no authentication
**Fix**:
```yaml
spring:
  kafka:
    properties:
      security.protocol: SASL_SSL
      sasl.mechanism: SCRAM-SHA-512
      sasl.jaas.config: |
        org.apache.kafka.common.security.scram.ScramLoginModule required
          username="${KAFKA_USERNAME}"
          password="${KAFKA_PASSWORD}";
      ssl.truststore.location: /etc/kafka/truststore.jks
      ssl.truststore.password: ${TRUSTSTORE_PASSWORD}
```

**8. Audit Logging**:

**Current Gap**: No audit trail for sensitive operations
**Fix**:
```java
@Aspect
@Component
public class AuditLoggingAspect {
    
    @Around("@annotation(Audited)")
    public Object auditOperation(ProceedingJoinPoint joinPoint) throws Throwable {
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        String user = auth != null ? auth.getName() : "anonymous";
        
        String operation = joinPoint.getSignature().getName();
        Object[] args = joinPoint.getArgs();
        
        AuditEvent event = AuditEvent.builder()
            .timestamp(Instant.now())
            .user(user)
            .operation(operation)
            .arguments(Arrays.toString(args))
            .build();
        
        try {
            Object result = joinPoint.proceed();
            event.setStatus("SUCCESS");
            return result;
        } catch (Exception e) {
            event.setStatus("FAILURE");
            event.setError(e.getMessage());
            throw e;
        } finally {
            auditRepository.save(event);
        }
    }
}

@Service
public class JackpotEvaluationService {
    
    @Audited  // Automatically logs all evaluations
    public RewardResult evaluate(String betId, String jackpotId) {
        // ...
    }
}
```
"
```

---

## 8. Key Talking Points for Interview

### What Went Well ✅

1. **"I implemented the Strategy pattern for extensibility..."**
   - New contribution/reward strategies without code changes
   - Registry pattern for automatic registration
   - Demonstrates OCP (Open/Closed Principle)

2. **"I used pessimistic locking to ensure data consistency..."**
   - Prevents race conditions in concurrent processing
   - Configurable timeout to avoid deadlocks
   - Understand trade-offs (consistency vs throughput)

3. **"I implemented exactly-once semantics with Kafka..."**
   - Transactional producer
   - Idempotent producer configuration
   - Proper error handling and retry logic

4. **"I chose Avro for schema evolution support..."**
   - Type-safe serialization
   - Backward/forward compatibility
   - Schema Registry integration

5. **"I wrote comprehensive tests..."**
   - Integration tests with embedded Kafka
   - Unit tests with mocked dependencies
   - Deterministic testing for reproducibility

### What Could Be Improved ⚠️

1. **"Given more time, I would add authentication and authorization..."**
   - JWT/OAuth2 integration
   - User context propagation
   - Role-based access control

2. **"For production, I would implement circuit breakers..."**
   - Resilience4j for fault tolerance
   - Fallback mechanisms
   - Bulkhead pattern for resource isolation

3. **"I would enhance observability with distributed tracing..."**
   - Spring Cloud Sleuth + Zipkin
   - Correlation IDs across services
   - Custom business metrics

4. **"For scale, I would consider event sourcing..."**
   - Eliminate locking bottleneck
   - Audit trail built-in
   - Time-travel debugging

---

## 9. Expected Skill Demonstrations

During the interview, you may be asked to:

### Live Coding Exercises

**Possible Scenarios**:
1. Implement a new contribution strategy (test OOP understanding)
2. Add caching layer (test Spring knowledge)
3. Write test for concurrent scenario (test concurrency understanding)
4. Debug a deadlock scenario (test debugging skills)
5. Optimize a slow query (test database knowledge)

### Whiteboard Architecture

**Possible Scenarios**:
1. Design high-availability setup for service
2. Explain how to scale to 100K TPS
3. Design disaster recovery plan
4. Explain database sharding strategy
5. Design multi-region deployment

### System Design Discussion

**Topics You Should Be Prepared to Discuss**:
- CAP theorem and your choices
- Eventual consistency vs strong consistency
- Event-driven architecture
- CQRS and Event Sourcing
- Microservices patterns (Saga, Circuit Breaker, etc.)
- Database scaling strategies
- Cache invalidation strategies
- Message ordering guarantees
- Idempotency in distributed systems

---

## 10. Questions to Ask the Interviewer

**About Architecture**:
1. "What's your current message queue usage? RocketMQ vs Kafka?"
2. "How do you handle database migrations with zero downtime?"
3. "What's your strategy for API versioning?"
4. "How do you manage microservices communication?"

**About Operations**:
1. "What's your deployment pipeline like? CI/CD tools?"
2. "How do you monitor services in production?"
3. "What's your on-call rotation like?"
4. "How do you handle incident management?"

**About Team**:
1. "What does code review process look like?"
2. "How do you balance technical debt vs feature development?"
3. "What's the team structure for backend services?"
4. "How do you handle knowledge sharing?"

---

## 11. Summary Scorecard

| Category | Your Implementation | Production Gap | Priority |
|----------|-------------------|----------------|----------|
| Architecture | ⭐⭐⭐⭐ | Good layering, clear boundaries | Low |
| Design Patterns | ⭐⭐⭐⭐⭐ | Excellent Strategy pattern | None |
| Concurrency | ⭐⭐⭐⭐ | Proper locking, could scale better | Medium |
| Messaging | ⭐⭐⭐⭐⭐ | Excellent Kafka implementation | None |
| Testing | ⭐⭐⭐⭐ | Good coverage, could add chaos tests | Low |
| Security | ⭐⭐ | No auth, no rate limiting | **High** |
| Observability | ⭐⭐⭐ | Basic metrics, needs tracing | Medium |
| Error Handling | ⭐⭐⭐ | Functional but not production-ready | **High** |
| Scalability | ⭐⭐⭐ | Can scale horizontally with limits | Medium |
| Documentation | ⭐⭐⭐⭐ | Good README, clear code | Low |

**Overall**: Strong foundation demonstrating senior-level understanding of Spring Boot, Kafka, and system design. Primary gaps are in production-readiness aspects (security, resilience, observability) rather than core technical implementation.

---

## 12. Final Recommendations

### Before the Interview

1. **Review your code thoroughly** - Be prepared to explain every decision
2. **Run the application** - Ensure it works flawlessly
3. **Prepare demo scenarios** - Show end-to-end flow
4. **Study Sporty's stack** - Especially RocketMQ, ShardingSphere, Redis
5. **Practice whiteboard** - System design and live coding

### During the Interview

1. **Acknowledge gaps proactively** - "I focused on core functionality, but for production I would add..."
2. **Explain trade-offs** - "I chose pessimistic locking because... The alternative would be..."
3. **Show growth mindset** - "I learned about [X] while implementing this"
4. **Ask clarifying questions** - Don't assume requirements
5. **Think aloud** - Explain your thought process

### Key Messages to Convey

1. **Strong fundamentals** - "I understand concurrency, transactions, and distributed systems"
2. **Production awareness** - "I know what's missing for production and how to add it"
3. **Scalability mindset** - "Here's how I would scale this to handle 100K TPS..."
4. **Quality focus** - "I write tests, use design patterns, and follow best practices"
5. **Continuous learning** - "I'm excited to learn your stack (RocketMQ, ShardingSphere, etc.)"

---

## Good Luck! 🚀

You've built a solid implementation that demonstrates:
- ✅ Strong Spring Boot knowledge
- ✅ Excellent design patterns usage
- ✅ Good understanding of distributed systems
- ✅ Proper testing practices
- ✅ Clean code principles

The main areas to emphasize are your awareness of production requirements and how you would enhance the implementation for scale, security, and reliability. Your implementation shows you can code well - now show you can architect for production!
