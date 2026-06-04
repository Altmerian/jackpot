# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

IMPORTANT:
This project is a one-time task to showcase user skills and approach to building a backend service. It is not intended for production use.

This is a **Jackpot Service** backend application that processes bets for jackpot pool contributions and evaluates jackpot rewards. The service receives bets via REST API, publishes them to Kafka, processes contributions to jackpot pools, and evaluates reward eligibility.

**Key Business Logic:**
- Bets are published to Kafka topic `jackpot-bets`
- Each bet contributes to a matching jackpot pool based on configurable contribution strategies (Fixed or Variable percentage)
- Jackpots have configurable reward strategies (Fixed or Variable chance) with the ability to extend both strategies in the future
- When a jackpot is won, the pool resets to its initial value

## Tech Stack & Versions

- **Java 25** with preview features enabled
- **Spring Boot 3.5.7** (configuration in YAML format)
- **Gradle** for build management
- **Apache Kafka** (spring-kafka) for message streaming
- **Spring Data JPA** for persistence
- **H2 Database** (in-memory) for development
- **Apache Avro** for message serialization and schema management
- **Lombok** for reducing boilerplate
- **JUnit 5** with Spring Boot Test and Spring Kafka Test for testing

## Build & Development Commands

```bash
# Clean and build the project (produces executable JAR in build/libs)
./gradlew clean build

# Run tests
./gradlew test

# Run the application locally
./gradlew bootRun

# Run verification (tests, static checks) without rebuilding
./gradlew check
```

## Project Structure

```
src/main/java/com/pshakhlovich/jackpot/  # Main application code (package may evolve)
src/main/resources/                      # Configuration files
  ├── application.yml                    # Spring Boot configuration
src/test/java/                           # Test code mirroring main package structure
build/                                   # Generated artifacts (never edit manually)
docs/                                    # Project documentation
```

## Architecture & Design Patterns

### Strategy Pattern for Extensibility

The system uses the **Strategy Pattern** to support multiple configurations for:

1. **Contribution Strategies** (how bets contribute to jackpot pools):
   - Fixed: constant percentage of bet amount
   - Variable: percentage decreases as pool grows
   - Future strategies can be added by implementing the same interface

2. **Reward Strategies** (how jackpot rewards are determined):
   - Fixed: constant percentage chance
   - Variable: chance increases with pool size, reaching 100% at pool limit
   - Future strategies can be added by implementing the same interface

### Domain Models

**Bet** (published to Kafka):
- Bet ID
- User ID
- Jackpot ID
- Bet Amount

**Jackpot Contribution** (persisted):
- Bet ID
- User ID
- Jackpot ID
- Stake Amount
- Contribution Amount
- Current Jackpot Amount
- Created At Date

**Jackpot Reward** (persisted):
- Bet ID
- User ID
- Jackpot ID
- Jackpot Reward Amount
- Created At Date

### Layer Responsibilities

- **Controllers**: REST endpoints for bet submission and reward evaluation (thin layer, no business logic)
- **Services**: Business logic for jackpot contribution calculation and reward evaluation
- **Kafka Producer/Consumer**: Handle bet publishing and consumption from `jackpot-bets` topic
- **Repositories**: Data access layer using Spring Data JPA
- **Strategy Implementations**: Contribution and reward calculation algorithms

## Configuration Notes

- Use `application.yml` for all configuration
- H2 database runs in-memory; schema is auto-created by Spring Data JPA
- Server runs on port 8080 by default

## Coding Style & Naming Conventions
- Java 25 language level with preview features.
- ALWAYS check the official latest SpringBoot and Java documentation for the latest versions of the libraries and frameworks used in this project. Check `/HELP.md` for documentation links.
- Enable Lombok annotations when needed; use records for data classes focused and avoid business logic in controllers.

## Testing Strategy

- Use `@WebMvcTest` for controller slice tests
- Use `@DataJpaTest` for repository tests
- Use `@SpringBootTest` with `spring-kafka-test` for integration tests involving Kafka
- Mock Kafka producer if needed to simplify testing
- Focus on testing contribution calculation logic and reward evaluation logic
- Test class naming: use `*Tests` suffix (e.g., `JackpotServiceTests`)
- Test method naming: use descriptive `should...` or `when...` format

## Tools & Documentation References

Use `Ref` MCP tool for actual documentation search for API usage, libraries, and frameworks. Check `/HELP.md` for links to Spring Boot 3.5.7 documentation and other relevant resources.

## Documentation References

See `/HELP.md` for links to:
- Spring Boot 3.5.7 documentation
- Spring Data JPA guides
- Spring Kafka documentation
- Gradle documentation

See `/docs/assignment.md` for initial original requirements and use cases.
See `/docs/brief.md` for technical stack summary.
