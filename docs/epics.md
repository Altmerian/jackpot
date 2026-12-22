# Jackpot Service - Epic Breakdown

## Epic Overview

**Epic Title:** Deliver Jackpot Contribution & Reward Engine  
**Epic Slug:** jackpot-engine  
**Epic Goal:** Provide reviewers with a fully runnable jackpot backend that ingests bets, updates jackpot pools, and evaluates rewards deterministically.  
**Epic Scope:** Covers REST ingestion, Kafka messaging, contribution persistence, reward evaluation, deterministic odds, configuration seeding, and minimal-essential testing/documentation.  
**Success Criteria:**  
- POST `/api/bets` publishes Avro bets and triggers contribution updates for fixed and variable profiles.  
- Kafka consumer persists contribution records with accurate pool math and logging.  
- GET `/api/jackpots/{betId}/evaluation` returns deterministic reward results and resets pools on payout.  
- README and tests enable reviewers to boot service and validate flows within 10 minutes.  
**Dependencies:** docker-compose services (Kafka + Schema Registry); no upstream application dependencies.

---

## Epic Details

### Story Summaries

1. **Story 1 – Implement bet ingestion and contribution processing**  
   - Delivers REST bet publishing, Avro schema generation, Kafka producer/consumer wiring, contribution strategies, and persistence updates.  
   - Leaves system with accurate pool growth and contribution records for both fixed and variable jackpots.
2. **Story 2 – Implement jackpot evaluation and deterministic payout loop**  
   - Adds evaluation endpoint, reward strategies, deterministic RNG, reward persistence, pool reset, tests, and documentation updates.  
   - Leaves system providing end-to-end evaluation responses with reproducible outcomes.

### Story Map

```
Epic: Deliver Jackpot Contribution & Reward Engine
├── Story 1: Implement bet ingestion and contribution processing (5 points)
└── Story 2: Implement jackpot evaluation and deterministic payout loop (5 points)
```

**Total Story Points:** 10  
**Estimated Timeline:** 1 sprint (approx. 1 week at 2 points/day)  
**Implementation Sequence:** Complete Story 1 first (establish ingestion + pool updates), then Story 2 (evaluation + payout logic).  
**Epic Dependencies:** None beyond seeded jackpot profiles and running Kafka stack.
