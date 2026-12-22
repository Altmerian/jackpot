# Jackpot Service - Code Examples & Interview Scenarios

## Supplementary Material for Technical Interview Preparation

This document provides additional code examples, scenario-based solutions, and deep-dive explanations to complement the main technical review.

---

## Part 1: Advanced Scenario Implementations

### Scenario 1: Implementing Dead Letter Queue (DLQ)

**Interviewer**: "What happens when bet processing consistently fails? How do you handle poison messages?"

**Your Implementation**:

```java
// 1. DLQ Configuration
@Configuration
public class KafkaErrorHandlingConfig {
    
    @Bean
    public DeadLetterPublishingRecoverer deadLetterPublishingRecoverer(
            KafkaTemplate<String, Bet> kafkaTemplate,
            KafkaTemplate<String, FailedBet> dlqTemplate) {
        
        return new DeadLetterPublishingRecoverer(kafkaTemplate,
            (record, ex) -> {
                // Route to different DLQ topics based on exception type
                if (ex instanceof IllegalStateException) {
                    return new TopicPartition("jackpot-bets-dlq-validation", 0);
                } else if (ex instanceof PessimisticLockException) {
                    return new TopicPartition("jackpot-bets-dlq-timeout", 0);
                } else {
                    return new TopicPartition("jackpot-bets-dlq-general", 0);
                }
            });
    }
    
    @Bean
    public DefaultErrorHandler errorHandler(
            DeadLetterPublishingRecoverer recoverer) {
        
        // Exponential backoff: 1s, 2s, 4s before sending to DLQ
        ExponentialBackOffWithMaxRetries backOff = 
            new ExponentialBackOffWithMaxRetries(3);
        backOff.setInitialInterval(1000L);
        backOff.setMultiplier(2.0);
        backOff.setMaxInterval(10000L);
        
        DefaultErrorHandler errorHandler = new DefaultErrorHandler(
            recoverer, backOff);
        
        // Don't retry for certain exceptions
        errorHandler.addNotRetryableExceptions(
            IllegalArgumentException.class,
            ValidationException.class
        );
        
        return errorHandler;
    }
}

// 2. DLQ Consumer for Manual Processing
@Component
@Slf4j
public class DlqProcessor {
    
    @KafkaListener(
        topics = {"jackpot-bets-dlq-validation", 
                  "jackpot-bets-dlq-timeout", 
                  "jackpot-bets-dlq-general"},
        containerFactory = "dlqListenerFactory"
    )
    public void processDlqMessages(
            @Payload ConsumerRecord<String, Bet> record,
            @Header(KafkaHeaders.EXCEPTION_MESSAGE) String exceptionMessage,
            @Header(KafkaHeaders.EXCEPTION_STACKTRACE) String stackTrace) {
        
        log.error("Processing DLQ message. Topic: {}, Offset: {}, Error: {}",
            record.topic(),
            record.offset(),
            exceptionMessage);
        
        Bet bet = record.value();
        
        // Store in database for manual investigation
        DlqRecord dlqRecord = DlqRecord.builder()
            .originalTopic(record.topic())
            .partition(record.partition())
            .offset(record.offset())
            .betId(bet.getBetId())
            .jackpotId(bet.getJackpotId())
            .betAmount(bet.getBetAmount())
            .errorMessage(exceptionMessage)
            .stackTrace(stackTrace)
            .timestamp(Instant.now())
            .status(DlqStatus.PENDING)
            .build();
        
        dlqRepository.save(dlqRecord);
        
        // Send alert to operations team
        alertService.sendAlert(
            "DLQ Message Received",
            "Bet " + bet.getBetId() + " failed: " + exceptionMessage
        );
    }
}

// 3. Admin API for DLQ Management
@RestController
@RequestMapping("/admin/dlq")
public class DlqAdminController {
    
    @Autowired
    private DlqRepository dlqRepository;
    
    @Autowired
    private BetPublishingService betPublishingService;
    
    @GetMapping
    public Page<DlqRecord> getDlqMessages(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size,
            @RequestParam(required = false) DlqStatus status) {
        
        Pageable pageable = PageRequest.of(page, size, 
            Sort.by("timestamp").descending());
        
        if (status != null) {
            return dlqRepository.findByStatus(status, pageable);
        }
        return dlqRepository.findAll(pageable);
    }
    
    @PostMapping("/{id}/retry")
    public ResponseEntity<Void> retryDlqMessage(@PathVariable Long id) {
        DlqRecord record = dlqRepository.findById(id)
            .orElseThrow(() -> new NotFoundException("DLQ record not found"));
        
        try {
            // Reconstruct bet and retry
            BetRequest request = new BetRequest(
                record.getBetId(),
                record.getUserId(),
                record.getJackpotId(),
                record.getBetAmount()
            );
            
            betPublishingService.publish(request);
            
            record.setStatus(DlqStatus.RETRIED);
            record.setRetriedAt(Instant.now());
            dlqRepository.save(record);
            
            return ResponseEntity.ok().build();
        } catch (Exception e) {
            log.error("Failed to retry DLQ message", e);
            return ResponseEntity.status(500).build();
        }
    }
    
    @PostMapping("/{id}/discard")
    public ResponseEntity<Void> discardDlqMessage(
            @PathVariable Long id,
            @RequestBody String reason) {
        
        DlqRecord record = dlqRepository.findById(id)
            .orElseThrow(() -> new NotFoundException("DLQ record not found"));
        
        record.setStatus(DlqStatus.DISCARDED);
        record.setDiscardReason(reason);
        record.setDiscardedAt(Instant.now());
        dlqRepository.save(record);
        
        return ResponseEntity.ok().build();
    }
}
```

**Key Points to Mention**:
1. Exponential backoff before sending to DLQ
2. Separate DLQ topics by error type for easier management
3. Store DLQ messages in database for investigation
4. Admin interface for manual retry/discard
5. Alerting for operations team awareness

---

### Scenario 2: Implementing Optimistic Locking Alternative

**Interviewer**: "Your pessimistic locking limits throughput. How would you implement optimistic locking?"

**Your Implementation**:

```java
// 1. Add version field to entity
@Entity
@Table(name = "jackpot")
public class Jackpot {
    
    @Version
    @Column(name = "version")
    private Long version;  // Hibernate manages this automatically
    
    // ... other fields
}

// 2. Service with optimistic locking and retry
@Service
@Slf4j
public class OptimisticContributionService {
    
    @Autowired
    private JackpotRepository jackpotRepository;
    
    @Autowired
    private JackpotContributionRepository contributionRepository;
    
    @Autowired
    private StrategyRegistry strategyRegistry;
    
    @Retryable(
        value = {OptimisticLockingFailureException.class, 
                 StaleObjectStateException.class},
        maxAttempts = 5,
        backoff = @Backoff(delay = 100, multiplier = 2, maxDelay = 1000)
    )
    @Transactional
    public void applyContribution(Bet bet) {
        BigDecimal betAmount = BigDecimal.valueOf(bet.getBetAmount())
            .setScale(2, RoundingMode.HALF_UP);
        
        // Regular read (no lock)
        Jackpot jackpot = jackpotRepository.findById(bet.getJackpotId())
            .orElseThrow(() -> new IllegalArgumentException(
                "Jackpot %s not found".formatted(bet.getJackpotId())));
        
        ContributionStrategy strategy = strategyRegistry
            .getContributionStrategy(jackpot.getContributionStrategy());
        
        ContributionResult result = strategy.contribute(jackpot, betAmount);
        
        contributionRepository.save(
            JackpotContribution.builder()
                .betId(bet.getBetId())
                .jackpot(jackpot)
                .betAmount(betAmount)
                .contributionAmount(result.contributionAmount())
                .postContributionPool(result.updatedPool())
                .strategy(result.strategy())
                .build()
        );
        
        try {
            // Save updates version field
            // If another transaction modified jackpot, this throws OptimisticLockingFailureException
            jackpotRepository.save(jackpot);
            
            log.info("Contribution applied: betId={}, jackpotId={}, pool={}",
                bet.getBetId(),
                bet.getJackpotId(),
                result.updatedPool());
                
        } catch (OptimisticLockingFailureException ex) {
            log.warn("Optimistic locking failure for bet {}, retrying...", 
                bet.getBetId());
            throw ex;  // Retry annotation will handle this
        }
    }
    
    @Recover
    public void recoverFromOptimisticLock(
            OptimisticLockingFailureException ex, 
            Bet bet) {
        
        log.error("Failed to apply contribution after retries: betId={}", 
            bet.getBetId());
        
        // Send to DLQ or alert
        dlqProducer.send(bet, "OPTIMISTIC_LOCK_EXHAUSTED");
    }
}

// 3. Hybrid Approach: Optimistic for reads, Pessimistic for critical writes
@Service
public class HybridLockingService {
    
    @Transactional(readOnly = true)
    public Jackpot getJackpot(String id) {
        // Fast read, no locking
        return jackpotRepository.findById(id).orElseThrow();
    }
    
    @Retryable(value = OptimisticLockingFailureException.class, maxAttempts = 3)
    @Transactional
    public void applyContribution(Bet bet) {
        // Optimistic locking for contributions (high frequency, low conflict)
        Jackpot jackpot = jackpotRepository.findById(bet.getJackpotId())
            .orElseThrow();
        
        applyContributionLogic(jackpot, bet);
        
        jackpotRepository.save(jackpot);
    }
    
    @Transactional
    public RewardResult evaluate(String betId, String jackpotId) {
        // Pessimistic locking for reward evaluation (low frequency, high impact)
        // We cannot afford any race condition here
        Jackpot jackpot = jackpotRepository.findByIdForUpdate(jackpotId)
            .orElseThrow();
        
        return evaluateReward(jackpot, betId);
    }
}
```

**Comparison Table**:

| Aspect | Pessimistic Locking | Optimistic Locking | Hybrid |
|--------|--------------------|--------------------|--------|
| **Throughput** | Lower (queue forms) | Higher (no waiting) | Balanced |
| **Conflict Handling** | Prevents conflicts | Detects and retries | Strategic |
| **Use Case** | High contention | Low contention | Mixed workload |
| **Complexity** | Simple | Retry logic needed | Most complex |
| **Database Load** | Higher (locks held) | Lower (check at commit) | Optimized |
| **Latency** | Predictable | Variable (retries) | Best of both |

**When to Use Each**:
- **Pessimistic**: Critical operations where consistency is paramount (reward evaluation)
- **Optimistic**: High-throughput operations with low conflict rate (contributions)
- **Hybrid**: Production systems with mixed requirements

---

### Scenario 3: Implementing Saga Pattern for Distributed Transactions

**Interviewer**: "How would you handle a workflow where a bet needs to: (1) deduct from user wallet, (2) contribute to jackpot, (3) record transaction? These are separate services."

**Your Implementation**:

```java
// 1. Saga Orchestrator
@Service
@Slf4j
public class BetSagaOrchestrator {
    
    @Autowired
    private WalletServiceClient walletService;
    
    @Autowired
    private ContributionService contributionService;
    
    @Autowired
    private TransactionService transactionService;
    
    @Autowired
    private SagaStateRepository sagaStateRepository;
    
    @Transactional
    public void processBet(Bet bet) {
        // Create saga state
        SagaState saga = SagaState.builder()
            .betId(bet.getBetId())
            .currentStep(SagaStep.STARTED)
            .build();
        sagaStateRepository.save(saga);
        
        try {
            // Step 1: Deduct from wallet
            saga.setCurrentStep(SagaStep.WALLET_DEDUCTED);
            walletService.deduct(bet.getUserId(), bet.getBetAmount());
            sagaStateRepository.save(saga);
            
            // Step 2: Apply contribution
            saga.setCurrentStep(SagaStep.CONTRIBUTION_APPLIED);
            contributionService.applyContribution(bet);
            sagaStateRepository.save(saga);
            
            // Step 3: Record transaction
            saga.setCurrentStep(SagaStep.TRANSACTION_RECORDED);
            transactionService.recordBet(bet);
            sagaStateRepository.save(saga);
            
            // Complete saga
            saga.setCurrentStep(SagaStep.COMPLETED);
            saga.setCompletedAt(Instant.now());
            sagaStateRepository.save(saga);
            
            log.info("Bet saga completed: betId={}", bet.getBetId());
            
        } catch (Exception ex) {
            log.error("Saga failed at step: {}", saga.getCurrentStep(), ex);
            compensate(saga, ex);
        }
    }
    
    private void compensate(SagaState saga, Exception cause) {
        log.warn("Compensating saga: betId={}, failedStep={}", 
            saga.getBetId(), saga.getCurrentStep());
        
        saga.setStatus(SagaStatus.COMPENSATING);
        saga.setFailureReason(cause.getMessage());
        sagaStateRepository.save(saga);
        
        try {
            // Compensate in reverse order
            switch (saga.getCurrentStep()) {
                case TRANSACTION_RECORDED:
                    transactionService.reverseTransaction(saga.getBetId());
                    // Fall through
                case CONTRIBUTION_APPLIED:
                    contributionService.reverseContribution(saga.getBetId());
                    // Fall through
                case WALLET_DEDUCTED:
                    walletService.refund(
                        saga.getUserId(), 
                        saga.getBetAmount()
                    );
                    break;
            }
            
            saga.setStatus(SagaStatus.COMPENSATED);
            saga.setCompensatedAt(Instant.now());
            sagaStateRepository.save(saga);
            
            log.info("Saga compensated successfully: betId={}", saga.getBetId());
            
        } catch (Exception compensationEx) {
            log.error("Compensation failed for saga: betId={}", 
                saga.getBetId(), compensationEx);
            
            saga.setStatus(SagaStatus.COMPENSATION_FAILED);
            sagaStateRepository.save(saga);
            
            // Alert operations team
            alertService.sendCriticalAlert(
                "Saga Compensation Failed",
                "Manual intervention required for bet: " + saga.getBetId()
            );
        }
    }
}

// 2. Compensating Actions
@Service
public class ContributionService {
    
    @Transactional
    public void applyContribution(Bet bet) {
        // ... existing logic
    }
    
    @Transactional
    public void reverseContribution(String betId) {
        JackpotContribution contribution = contributionRepository
            .findByBetId(betId)
            .orElseThrow(() -> new IllegalStateException(
                "No contribution found to reverse: " + betId));
        
        Jackpot jackpot = jackpotRepository
            .findByIdForUpdate(contribution.getJackpot().getId())
            .orElseThrow();
        
        // Subtract contribution amount from pool
        BigDecimal newPool = jackpot.getCurrentPool()
            .subtract(contribution.getContributionAmount());
        jackpot.setCurrentPool(newPool);
        
        jackpotRepository.save(jackpot);
        
        // Mark contribution as reversed
        contribution.setReversed(true);
        contribution.setReversedAt(Instant.now());
        contributionRepository.save(contribution);
        
        log.info("Contribution reversed: betId={}, amount={}", 
            betId, contribution.getContributionAmount());
    }
}

// 3. Saga Recovery for Failed States
@Component
@Slf4j
public class SagaRecoveryScheduler {
    
    @Autowired
    private SagaStateRepository sagaStateRepository;
    
    @Autowired
    private BetSagaOrchestrator sagaOrchestrator;
    
    @Scheduled(fixedRate = 60000)  // Every minute
    public void recoverStuckSagas() {
        Instant threshold = Instant.now().minus(5, ChronoUnit.MINUTES);
        
        // Find sagas stuck in non-terminal states
        List<SagaState> stuckSagas = sagaStateRepository
            .findByStatusInAndUpdatedAtBefore(
                List.of(SagaStatus.STARTED, SagaStatus.COMPENSATING),
                threshold
            );
        
        stuckSagas.forEach(saga -> {
            log.warn("Recovering stuck saga: betId={}, step={}", 
                saga.getBetId(), saga.getCurrentStep());
            
            try {
                // Retry compensation
                sagaOrchestrator.compensate(saga, 
                    new TimeoutException("Saga recovery triggered"));
            } catch (Exception e) {
                log.error("Failed to recover saga: betId={}", 
                    saga.getBetId(), e);
            }
        });
    }
}
```

**Key Concepts**:
1. **Orchestration**: Central coordinator manages workflow
2. **Compensating Actions**: Each step has a reverse operation
3. **State Management**: Track progress and enable recovery
4. **Idempotency**: Operations safe to retry
5. **Eventual Consistency**: System reaches consistent state eventually

---

### Scenario 4: Implementing Cache-Aside Pattern

**Interviewer**: "Database queries are slow. How would you add caching?"

**Your Implementation**:

```java
// 1. Configuration
@Configuration
@EnableCaching
public class CacheConfig {
    
    @Bean
    public CacheManager cacheManager(RedisConnectionFactory connectionFactory) {
        RedisCacheConfiguration config = RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofMinutes(10))
            .serializeKeysWith(
                RedisSerializationContext.SerializationPair.fromSerializer(
                    new StringRedisSerializer()))
            .serializeValuesWith(
                RedisSerializationContext.SerializationPair.fromSerializer(
                    new GenericJackson2JsonRedisSerializer()));
        
        Map<String, RedisCacheConfiguration> cacheConfigurations = new HashMap<>();
        
        // Different TTL for different caches
        cacheConfigurations.put("jackpots", 
            config.entryTtl(Duration.ofHours(1)));  // Rarely changes
        
        cacheConfigurations.put("contributions", 
            config.entryTtl(Duration.ofMinutes(5)));  // Frequently changes
        
        return RedisCacheManager.builder(connectionFactory)
            .cacheDefaults(config)
            .withInitialCacheConfigurations(cacheConfigurations)
            .build();
    }
}

// 2. Cache-Aside Pattern with Manual Control
@Service
@Slf4j
public class JackpotCacheService {
    
    @Autowired
    private JackpotRepository jackpotRepository;
    
    @Autowired
    private RedisTemplate<String, Jackpot> redisTemplate;
    
    private static final String CACHE_KEY_PREFIX = "jackpot:";
    
    public Jackpot getJackpot(String id) {
        String key = CACHE_KEY_PREFIX + id;
        
        // Try cache first
        Jackpot cached = redisTemplate.opsForValue().get(key);
        if (cached != null) {
            log.debug("Cache hit for jackpot: {}", id);
            return cached;
        }
        
        // Cache miss - fetch from database
        log.debug("Cache miss for jackpot: {}", id);
        Jackpot jackpot = jackpotRepository.findById(id)
            .orElseThrow(() -> new NotFoundException("Jackpot not found: " + id));
        
        // Write to cache
        redisTemplate.opsForValue().set(key, jackpot, Duration.ofHours(1));
        
        return jackpot;
    }
    
    public void updateJackpot(Jackpot jackpot) {
        // Write to database
        jackpotRepository.save(jackpot);
        
        // Invalidate cache
        String key = CACHE_KEY_PREFIX + jackpot.getId();
        redisTemplate.delete(key);
        
        log.debug("Cache invalidated for jackpot: {}", jackpot.getId());
    }
}

// 3. Annotation-Based Caching (Simpler)
@Service
public class JackpotService {
    
    @Cacheable(value = "jackpots", key = "#id")
    public Jackpot getJackpot(String id) {
        log.info("Fetching jackpot from database: {}", id);
        return jackpotRepository.findById(id)
            .orElseThrow(() -> new NotFoundException("Jackpot not found: " + id));
    }
    
    @CachePut(value = "jackpots", key = "#jackpot.id")
    public Jackpot updateJackpot(Jackpot jackpot) {
        log.info("Updating jackpot: {}", jackpot.getId());
        return jackpotRepository.save(jackpot);
    }
    
    @CacheEvict(value = "jackpots", key = "#id")
    public void deleteJackpot(String id) {
        log.info("Deleting jackpot: {}", id);
        jackpotRepository.deleteById(id);
    }
    
    @CacheEvict(value = "jackpots", allEntries = true)
    public void clearJackpotCache() {
        log.info("Clearing all jackpot cache");
    }
}

// 4. Write-Through Cache (Update Cache and DB Together)
@Service
public class WriteThroughContributionService {
    
    @Autowired
    private JackpotRepository jackpotRepository;
    
    @Autowired
    private RedisTemplate<String, BigDecimal> poolCache;
    
    @Transactional
    public void applyContribution(Bet bet) {
        String poolKey = "jackpot:pool:" + bet.getJackpotId();
        
        // Update database
        Jackpot jackpot = jackpotRepository
            .findByIdForUpdate(bet.getJackpotId())
            .orElseThrow();
        
        BigDecimal contribution = calculateContribution(bet, jackpot);
        jackpot.increasePool(contribution);
        
        jackpotRepository.save(jackpot);
        
        // Update cache atomically
        poolCache.opsForValue().set(poolKey, jackpot.getCurrentPool());
        
        log.debug("Updated pool in DB and cache: jackpotId={}, pool={}", 
            bet.getJackpotId(), jackpot.getCurrentPool());
    }
    
    public BigDecimal getCurrentPool(String jackpotId) {
        String poolKey = "jackpot:pool:" + jackpotId;
        
        // Read from cache
        BigDecimal pool = poolCache.opsForValue().get(poolKey);
        if (pool != null) {
            return pool;
        }
        
        // Cache miss - read from database and populate cache
        Jackpot jackpot = jackpotRepository.findById(jackpotId)
            .orElseThrow();
        
        pool = jackpot.getCurrentPool();
        poolCache.opsForValue().set(poolKey, pool);
        
        return pool;
    }
}

// 5. Cache Warming Strategy
@Component
@Slf4j
public class CacheWarmer {
    
    @Autowired
    private JackpotRepository jackpotRepository;
    
    @Autowired
    private JackpotCacheService cacheService;
    
    @EventListener(ApplicationReadyEvent.class)
    public void warmCache() {
        log.info("Warming jackpot cache...");
        
        List<Jackpot> allJackpots = jackpotRepository.findAll();
        
        allJackpots.forEach(jackpot -> {
            cacheService.getJackpot(jackpot.getId());  // Populates cache
            log.debug("Cached jackpot: {}", jackpot.getId());
        });
        
        log.info("Cache warming completed. Cached {} jackpots", allJackpots.size());
    }
}

// 6. Monitoring Cache Performance
@Component
@Slf4j
public class CacheMetrics {
    
    @Autowired
    private CacheManager cacheManager;
    
    @Autowired
    private MeterRegistry meterRegistry;
    
    @Scheduled(fixedRate = 60000)
    public void recordCacheMetrics() {
        cacheManager.getCacheNames().forEach(cacheName -> {
            Cache cache = cacheManager.getCache(cacheName);
            
            if (cache instanceof RedisCache) {
                RedisCache redisCache = (RedisCache) cache;
                
                // Get statistics (requires configuration)
                CacheStatistics stats = redisCache.getStatistics();
                
                meterRegistry.gauge("cache.size", 
                    Tags.of("cache", cacheName), 
                    stats.getSize());
                
                meterRegistry.gauge("cache.hit.ratio",
                    Tags.of("cache", cacheName),
                    stats.getHitRatio());
                
                meterRegistry.counter("cache.hits",
                    Tags.of("cache", cacheName))
                    .increment(stats.getHits());
                
                meterRegistry.counter("cache.misses",
                    Tags.of("cache", cacheName))
                    .increment(stats.getMisses());
            }
        });
    }
}
```

**Cache Invalidation Strategies**:

1. **Time-Based (TTL)**: Entries expire after fixed duration
2. **Event-Based**: Invalidate on update events
3. **Cache-Aside**: Application manages cache
4. **Write-Through**: Update cache and DB together
5. **Write-Behind**: Update cache immediately, DB asynchronously

**Best Practices**:
- Cache immutable or slowly-changing data
- Set appropriate TTLs based on data volatility
- Monitor cache hit rates (aim for >80%)
- Handle cache failures gracefully (fallback to DB)
- Use cache warming for frequently accessed data
- Consider cache stampede protection

---

## Part 2: Database Optimization Techniques

### Scenario 5: Query Optimization

**Interviewer**: "This query is slow. How would you optimize it?"

```sql
-- Slow Query
SELECT c.*, j.name, j.current_pool 
FROM jackpot_contribution c
JOIN jackpot j ON c.jackpot_id = j.jackpot_id
WHERE c.created_at BETWEEN '2025-01-01' AND '2025-01-31'
ORDER BY c.created_at DESC;
```

**Analysis and Optimization**:

```java
// 1. Add Proper Indexes
@Entity
@Table(name = "jackpot_contribution",
    indexes = {
        @Index(name = "idx_contribution_created_at", 
               columnList = "created_at DESC"),
        @Index(name = "idx_contribution_jackpot_created", 
               columnList = "jackpot_id, created_at DESC")
    }
)
public class JackpotContribution {
    // ...
}

// 2. Use Native Query with Projection
public interface ContributionProjection {
    String getBetId();
    BigDecimal getContributionAmount();
    String getJackpotName();
    BigDecimal getCurrentPool();
    Instant getCreatedAt();
}

@Repository
public interface JackpotContributionRepository extends JpaRepository<JackpotContribution, UUID> {
    
    @Query(value = """
        SELECT 
            c.bet_id as betId,
            c.contribution_amount as contributionAmount,
            j.name as jackpotName,
            j.current_pool as currentPool,
            c.created_at as createdAt
        FROM jackpot_contribution c
        INNER JOIN jackpot j ON c.jackpot_id = j.jackpot_id
        WHERE c.created_at BETWEEN :startDate AND :endDate
        ORDER BY c.created_at DESC
        """, nativeQuery = true)
    List<ContributionProjection> findContributionsInDateRange(
        @Param("startDate") Instant startDate,
        @Param("endDate") Instant endDate
    );
}

// 3. Paginate Large Result Sets
@Query("""
    SELECT c FROM JackpotContribution c
    JOIN FETCH c.jackpot j
    WHERE c.createdAt BETWEEN :startDate AND :endDate
    ORDER BY c.createdAt DESC
    """)
Page<JackpotContribution> findContributionsInDateRangePaginated(
    @Param("startDate") Instant startDate,
    @Param("endDate") Instant endDate,
    Pageable pageable
);

// Usage
Pageable pageable = PageRequest.of(0, 100);  // 100 records per page
Page<JackpotContribution> page = repository
    .findContributionsInDateRangePaginated(startDate, endDate, pageable);

// 4. Batch Fetching to Avoid N+1 Problem
@Entity
public class JackpotContribution {
    
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "jackpot_id")
    @Fetch(FetchMode.JOIN)  // Use JOIN instead of SELECT
    private Jackpot jackpot;
    
    // ...
}

// 5. Query Plan Analysis
@Service
public class QueryAnalysisService {
    
    @PersistenceContext
    private EntityManager entityManager;
    
    public void analyzeQuery() {
        String sql = """
            EXPLAIN ANALYZE
            SELECT c.*, j.name, j.current_pool 
            FROM jackpot_contribution c
            JOIN jackpot j ON c.jackpot_id = j.jackpot_id
            WHERE c.created_at BETWEEN '2025-01-01' AND '2025-01-31'
            ORDER BY c.created_at DESC
            """;
        
        Query query = entityManager.createNativeQuery(sql);
        List<Object[]> results = query.getResultList();
        
        results.forEach(row -> {
            log.info("Query Plan: {}", Arrays.toString(row));
        });
    }
}

// 6. Database Connection Pool Tuning
spring:
  datasource:
    hikari:
      maximum-pool-size: 20  # Max connections
      minimum-idle: 5        # Min idle connections
      connection-timeout: 30000  # 30 seconds
      idle-timeout: 600000   # 10 minutes
      max-lifetime: 1800000  # 30 minutes
      
      # Performance
      auto-commit: false
      connection-test-query: SELECT 1
      
      # Monitoring
      metrics:
        enabled: true
      register-mbeans: true
```

**Optimization Checklist**:
- ✅ Add appropriate indexes
- ✅ Use projections for read-only queries
- ✅ Paginate large result sets
- ✅ Avoid N+1 queries with JOIN FETCH
- ✅ Analyze query execution plans
- ✅ Tune connection pool settings
- ✅ Monitor slow query logs
- ✅ Consider materialized views for complex aggregations

---

## Part 3: Production Deployment Strategies

### Scenario 6: Zero-Downtime Deployment

**Interviewer**: "How would you deploy a database schema change without downtime?"

**Your Strategy**:

```java
// Phase 1: Add new column (compatible with old code)
-- V2__add_user_tier_column.sql
ALTER TABLE jackpot_contribution 
ADD COLUMN user_tier VARCHAR(32);

// Phase 2: Deploy application v2 that writes to both old and new format
@Entity
public class JackpotContribution {
    
    // New field
    @Column(name = "user_tier")
    private String userTier;
    
    @PrePersist
    void onCreate() {
        // Populate new field when creating
        if (userTier == null) {
            userTier = "STANDARD";  // Default
        }
    }
}

@Service
public class MigrationService {
    
    // Backfill existing data
    @Transactional
    public void backfillUserTier() {
        int batchSize = 1000;
        int offset = 0;
        
        while (true) {
            List<JackpotContribution> batch = contributionRepository
                .findByUserTierIsNull(PageRequest.of(offset, batchSize));
            
            if (batch.isEmpty()) {
                break;
            }
            
            batch.forEach(contribution -> {
                // Calculate tier based on bet amount
                String tier = calculateUserTier(contribution.getBetAmount());
                contribution.setUserTier(tier);
            });
            
            contributionRepository.saveAll(batch);
            offset++;
            
            log.info("Backfilled batch {}, size {}", offset, batch.size());
        }
    }
}

// Phase 3: Make column non-nullable after backfill complete
-- V3__make_user_tier_not_null.sql
ALTER TABLE jackpot_contribution 
ALTER COLUMN user_tier SET NOT NULL;

// Phase 4: Deploy application v3 that relies on new column
```

**Deployment Steps**:

1. **Blue-Green Deployment**:
```yaml
# Kubernetes deployment strategy
apiVersion: apps/v1
kind: Deployment
metadata:
  name: jackpot-service-blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: jackpot-service
      version: blue
  template:
    metadata:
      labels:
        app: jackpot-service
        version: blue
    spec:
      containers:
      - name: jackpot-service
        image: jackpot-service:v1.0.0
        # ... container spec

---
apiVersion: v1
kind: Service
metadata:
  name: jackpot-service
spec:
  selector:
    app: jackpot-service
    version: blue  # Routes to blue initially
  ports:
  - port: 8080
    targetPort: 8080

# After validation, update service to point to green
# Then remove blue deployment
```

2. **Canary Release**:
```yaml
# Route 10% traffic to new version
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: jackpot-service
spec:
  hosts:
  - jackpot-service
  http:
  - match:
    - headers:
        canary:
          exact: "true"
    route:
    - destination:
        host: jackpot-service
        subset: v2
      weight: 100
  - route:
    - destination:
        host: jackpot-service
        subset: v1
      weight: 90
    - destination:
        host: jackpot-service
        subset: v2
      weight: 10  # 10% canary traffic
```

3. **Feature Flags**:
```java
@Component
public class FeatureFlags {
    
    @Value("${features.new-contribution-strategy.enabled:false}")
    private boolean newContributionStrategyEnabled;
    
    @Value("${features.new-contribution-strategy.rollout-percentage:0}")
    private int rolloutPercentage;
    
    public boolean isNewContributionStrategyEnabled(String userId) {
        if (!newContributionStrategyEnabled) {
            return false;
        }
        
        // Gradual rollout based on user ID hash
        int hash = Math.abs(userId.hashCode() % 100);
        return hash < rolloutPercentage;
    }
}

@Service
public class ContributionService {
    
    @Autowired
    private FeatureFlags featureFlags;
    
    public void applyContribution(Bet bet) {
        if (featureFlags.isNewContributionStrategyEnabled(bet.getUserId())) {
            applyContributionV2(bet);
        } else {
            applyContributionV1(bet);
        }
    }
}
```

---

## Part 4: Troubleshooting Scenarios

### Scenario 7: Memory Leak Investigation

**Interviewer**: "Your application's memory usage keeps growing. How do you investigate?"

**Your Approach**:

```java
// 1. Enable Heap Dump on OutOfMemoryError
// JVM flags:
// -XX:+HeapDumpOnOutOfMemoryError
// -XX:HeapDumpPath=/var/logs/heapdump.hprof
// -XX:+ExitOnOutOfMemoryError

// 2. Expose Memory Metrics
@Configuration
public class ActuatorConfig {
    
    @Bean
    public MeterRegistryCustomizer<MeterRegistry> metricsCommonTags() {
        return registry -> registry.config().commonTags(
            "application", "jackpot-service",
            "instance", InetAddress.getLocalHost().getHostName()
        );
    }
}

// Access metrics at /actuator/metrics
// jvm.memory.used{area="heap"}
// jvm.memory.max{area="heap"}
// jvm.gc.pause

// 3. Identify Suspected Leak
@Component
@Slf4j
public class MemoryLeakDetector {
    
    private final List<WeakReference<Object>> tracker = new ArrayList<>();
    
    @Scheduled(fixedRate = 60000)
    public void checkForLeaks() {
        // Force GC
        System.gc();
        
        // Check what survived
        long survivedObjects = tracker.stream()
            .filter(ref -> ref.get() != null)
            .count();
        
        if (survivedObjects > 10000) {
            log.warn("Potential memory leak detected: {} objects survived GC", 
                survivedObjects);
            
            // Analyze heap
            dumpHeap();
        }
    }
    
    private void dumpHeap() {
        try {
            MBeanServer server = ManagementFactory.getPlatformMBeanServer();
            HotSpotDiagnosticMXBean mxBean = ManagementFactory
                .newPlatformMXBeanProxy(server,
                    "com.sun.management:type=HotSpotDiagnostic",
                    HotSpotDiagnosticMXBean.class);
            
            String filename = "/tmp/heapdump-" + 
                System.currentTimeMillis() + ".hprof";
            
            mxBean.dumpHeap(filename, true);
            log.info("Heap dump created: {}", filename);
            
        } catch (Exception e) {
            log.error("Failed to create heap dump", e);
        }
    }
}

// 4. Common Leak Patterns to Check

// Pattern 1: Static Collections Growing Unbounded
@Component
public class UserSessionManager {
    // ❌ BAD: Never cleaned up
    private static final Map<String, UserSession> SESSIONS = new HashMap<>();
    
    // ✅ GOOD: Use Cache with TTL
    @Autowired
    private CacheManager cacheManager;
    
    public UserSession getSession(String userId) {
        Cache cache = cacheManager.getCache("user-sessions");
        return cache.get(userId, UserSession.class);
    }
}

// Pattern 2: Thread Local Not Cleaned
@Component
public class RequestContext {
    private static final ThreadLocal<RequestData> CONTEXT = new ThreadLocal<>();
    
    public static void setContext(RequestData data) {
        CONTEXT.set(data);
    }
    
    public static RequestData getContext() {
        return CONTEXT.get();
    }
    
    // ❌ MISSING: cleanup method
    // ✅ ADD THIS:
    public static void clear() {
        CONTEXT.remove();  // Important!
    }
}

// Use in filter
@Component
public class RequestContextFilter implements Filter {
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, 
                        FilterChain chain) throws IOException, ServletException {
        try {
            RequestContext.setContext(extractRequestData(request));
            chain.doFilter(request, response);
        } finally {
            RequestContext.clear();  // Always cleanup
        }
    }
}

// Pattern 3: Unclosed Resources
@Service
public class FileProcessingService {
    
    // ❌ BAD: Stream not closed
    public void processFile(String path) {
        Files.lines(Paths.get(path))
            .forEach(this::processLine);
    }
    
    // ✅ GOOD: Try-with-resources
    public void processFileCorrectly(String path) throws IOException {
        try (Stream<String> lines = Files.lines(Paths.get(path))) {
            lines.forEach(this::processLine);
        }
    }
}

// Pattern 4: Event Listeners Not Unregistered
@Component
public class EventPublisher {
    private final List<EventListener> listeners = new CopyOnWriteArrayList<>();
    
    public void subscribe(EventListener listener) {
        listeners.add(listener);
    }
    
    // ❌ MISSING: unsubscribe method
    // ✅ ADD THIS:
    public void unsubscribe(EventListener listener) {
        listeners.remove(listener);
    }
}

// 5. Profiling with Tools

// VisualVM Connection String:
// jmxremote.port=9010
// jmxremote.authenticate=false
// jmxremote.ssl=false

// Eclipse MAT Analysis:
// 1. Load heap dump
// 2. Run "Leak Suspects Report"
// 3. Check "Dominator Tree"
// 4. Identify objects consuming most memory

// 6. Prevention Strategies
@Configuration
public class ResourceManagementConfig {
    
    @Bean
    public ExecutorService taskExecutor() {
        // Bounded thread pool prevents unbounded growth
        return new ThreadPoolExecutor(
            5,     // core pool size
            10,    // max pool size
            60L,   // keep alive time
            TimeUnit.SECONDS,
            new ArrayBlockingQueue<>(100),  // Bounded queue
            new ThreadPoolExecutor.CallerRunsPolicy()  // Rejection policy
        );
    }
    
    @Bean
    public CacheManager cacheManager() {
        // Caches with size limits and TTL
        return CacheBuilder.newBuilder()
            .maximumSize(10000)
            .expireAfterWrite(10, TimeUnit.MINUTES)
            .recordStats()
            .build();
    }
}
```

---

## Part 5: Performance Testing

### Scenario 8: Load Testing Strategy

**Interviewer**: "How do you verify the system can handle expected load?"

**Your Implementation**:

```java
// 1. Gatling Load Test Script
// LoadTestSimulation.scala
class BetSubmissionSimulation extends Simulation {
  
  val httpProtocol = http
    .baseUrl("http://localhost:8080")
    .acceptHeader("application/json")
    .contentTypeHeader("application/json")
  
  val feeder = Iterator.continually(Map(
    "betId" -> s"bet-${UUID.randomUUID()}",
    "userId" -> s"user-${Random.nextInt(10000)}",
    "jackpotId" -> List("fixed-warmup", "decaying-marathon")(Random.nextInt(2)),
    "betAmount" -> (Random.nextDouble() * 100 + 10)
  ))
  
  val scn = scenario("Submit Bets")
    .feed(feeder)
    .exec(
      http("Submit Bet")
        .post("/api/bets")
        .body(StringBody(
          """{"betId":"${betId}","userId":"${userId}","jackpotId":"${jackpotId}","betAmount":${betAmount}}"""
        ))
        .check(status.is(202))
    )
    .pause(1)
  
  setUp(
    scn.inject(
      nothingFor(4 seconds),
      atOnceUsers(10),
      rampUsers(100) during (10 seconds),
      constantUsersPerSec(200) during (60 seconds),
      rampUsersPerSec(200) to 500 during (30 seconds),
      constantUsersPerSec(500) during (120 seconds)
    )
  ).protocols(httpProtocol)
   .assertions(
     global.responseTime.max.lt(5000),
     global.successfulRequests.percent.gt(99)
   )
}

// 2. JMeter Test Plan (Alternative)
// jackpot-load-test.jmx
/*
Thread Group:
  - Number of Threads: 1000
  - Ramp-up Period: 60 seconds
  - Loop Count: 100

HTTP Request:
  - Method: POST
  - Path: /api/bets
  - Body: ${__groovy(
      import groovy.json.JsonOutput
      JsonOutput.toJson([
        betId: "bet-" + UUID.randomUUID(),
        userId: "user-" + new Random().nextInt(10000),
        jackpotId: ["fixed-warmup", "decaying-marathon"][new Random().nextInt(2)],
        betAmount: new Random().nextDouble() * 100 + 10
      ])
    )}

Listeners:
  - Summary Report
  - View Results Tree
  - Response Time Graph
  - Aggregate Report
*/

// 3. K6 Load Test Script (Alternative)
// load-test.js
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Rate } from 'k6/metrics';

const failureRate = new Rate('failed_requests');

export const options = {
  stages: [
    { duration: '30s', target: 100 },  // Ramp up
    { duration: '2m', target: 500 },   // Stay at 500 RPS
    { duration: '30s', target: 0 },    // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<500', 'p(99)<1000'],
    failed_requests: ['rate<0.01'],
  },
};

export default function () {
  const betId = `bet-${Date.now()}-${__VU}`;
  const userId = `user-${Math.floor(Math.random() * 10000)}`;
  const jackpotId = ['fixed-warmup', 'decaying-marathon'][
    Math.floor(Math.random() * 2)
  ];
  const betAmount = Math.random() * 100 + 10;

  const payload = JSON.stringify({
    betId,
    userId,
    jackpotId,
    betAmount,
  });

  const params = {
    headers: {
      'Content-Type': 'application/json',
    },
  };

  const res = http.post('http://localhost:8080/api/bets', payload, params);

  check(res, {
    'status is 202': (r) => r.status === 202,
    'response time < 500ms': (r) => r.timings.duration < 500,
  }) || failureRate.add(1);

  sleep(0.1);
}

// 4. Chaos Engineering Tests
@SpringBootTest
public class ChaosEngineeringTests {
    
    @Autowired
    private BetController betController;
    
    @Test
    public void shouldHandleDatabaseSlowdown() throws Exception {
        // Inject latency
        DataSourceProxy proxy = (DataSourceProxy) dataSource;
        proxy.setQueryExecutionListener(new SlowQueryExecutionListener(
            Duration.ofSeconds(2)  // Simulate 2-second delay
        ));
        
        // Make requests
        List<CompletableFuture<Void>> futures = IntStream.range(0, 100)
            .mapToObj(i -> CompletableFuture.runAsync(() -> {
                BetRequest request = createBetRequest();
                betController.publishBet(request);
            }))
            .collect(Collectors.toList());
        
        // Verify system remains stable
        CompletableFuture.allOf(futures.toArray(new CompletableFuture[0]))
            .get(30, TimeUnit.SECONDS);
    }
    
    @Test
    public void shouldHandleKafkaPartialFailure() {
        // TODO: Simulate Kafka broker failure
        // Verify circuit breaker activates
        // Verify fallback behavior
    }
}

// 5. Performance Benchmarking
@State(Scope.Benchmark)
@BenchmarkMode(Mode.Throughput)
@OutputTimeUnit(TimeUnit.SECONDS)
public class ContributionServiceBenchmark {
    
    private ContributionService service;
    
    @Setup
    public void setup() {
        // Initialize Spring context
        ApplicationContext context = new AnnotationConfigApplicationContext(
            TestConfig.class
        );
        service = context.getBean(ContributionService.class);
    }
    
    @Benchmark
    public void benchmarkContribution() {
        Bet bet = createBet();
        service.applyContribution(bet);
    }
}

// Run: java -jar benchmarks.jar
// Results:
// ContributionServiceBenchmark.benchmarkContribution  thrpt  5  1234.567 ops/s

// 6. Continuous Performance Testing
// In CI/CD pipeline
pipeline {
  stages {
    stage('Load Test') {
      steps {
        sh 'gatling:test'
        
        // Parse results
        script {
          def results = readJSON file: 'target/gatling/*/js/stats.json'
          def p95 = results.stats.find { it.name == 'Global' }.percentiles.percentile95
          
          if (p95 > 1000) {
            error("Performance regression detected: p95=${p95}ms")
          }
        }
      }
    }
  }
}
```

**Performance Metrics to Track**:

1. **Response Time**:
   - p50 (median): < 100ms
   - p95: < 500ms
   - p99: < 1000ms

2. **Throughput**:
   - Target: 1000 bets/second
   - With 3 instances: 3000 bets/second

3. **Error Rate**:
   - < 0.1% errors under normal load
   - < 1% errors under peak load

4. **Resource Utilization**:
   - CPU: < 70% average
   - Memory: < 80% heap usage
   - Database: < 80% connection pool

5. **Kafka Metrics**:
   - Consumer lag: < 1000 messages
   - End-to-end latency: < 500ms

---

## Conclusion

This supplementary document provides you with:

1. **Advanced Implementation Examples**: Real production-grade code for complex scenarios
2. **Troubleshooting Techniques**: Systematic approaches to debugging issues
3. **Performance Optimization**: Concrete strategies for scaling
4. **Testing Strategies**: Comprehensive coverage from unit to load tests
5. **Production Readiness**: Deployment, monitoring, and operational considerations

**Key Takeaways**:

1. Always think about **trade-offs** - there's no one-size-fits-all solution
2. **Production readiness** requires more than just functional code
3. **Observability** is crucial for operating distributed systems
4. **Testing** should cover functional, performance, and chaos scenarios
5. **Incremental deployment** minimizes risk and enables fast rollback

Remember: In the interview, you don't need to know everything by heart. What matters is:
- Understanding the **concepts** and **principles**
- Ability to **reason through problems** systematically
- Awareness of **trade-offs** and when to use different approaches
- **Production mindset** - thinking beyond just making code work

Good luck with your interview! 🚀
