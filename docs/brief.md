# Jackpot Service Brief

This document provides a brief overview of the Jackpot Service, outlining its main functionalities and requirements.
IMPORTANT: This is a one-time task to showcase my skills and approach to building a backend service. It is not intended for production use.

- original assignment: `/docs/assignment.md`

## Tech Stack

- Java 25 with preview features
- Spring Boot 3.5.7 with yml configuration
- Apache Kafka (spring-kafka) with JSON serialization (JsonSerializer/JsonDeserializer)
- Spring Data JPA
- H2 In-Memory Database
- Gradle
- docker-compose for local Kafka setup (optional, can use @EmbeddedKafka for tests)
- SpringBoot `spring-boot-starter-test` and `spring-kafka-test` with JUnit 5 for testing
- Jakarta Bean Validation for entity validation
- Awaitility for async testing

**Note**: JSON serialization chosen over Avro for this showcase to prioritize implementation speed while maintaining production-grade quality. Spring Boot 3.5.7 has excellent JSON support.

## Development Environment

### Local Kafka Setup (docker-compose)
- Kafka broker on `localhost:9092`
- Zookeeper on `localhost:2181`
- Kafka UI on `http://localhost:8090` for monitoring and debugging

### Testing
- Uses `@EmbeddedKafka` from spring-kafka-test
- No external Kafka dependencies required for tests
- Tests are isolated and can run in CI/CD without Docker

### Quick Start
```bash
# Start local Kafka
docker-compose up -d

# Run application
./gradlew bootRun

# Run tests (uses embedded Kafka)
./gradlew test
```