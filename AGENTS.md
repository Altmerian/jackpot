# Repository Guidelines

## Project Context

IMPORTANT:
This project is a one-time task to showcase user skills and approach to building a backend service. It is not intended for production use.

- `docs/assignment.md`: The original assignment document detailing the requirements and use cases for the Jackpot Service.
- `docs/brief.md`: A brief overview of the Jackpot Service, outlining its main functionalities and requirements.

## Project Structure & Module Organization
- Core Java sources live in `src/main/java`, arranged by Spring Boot package name `com.pshakhlovich.jackpot`.
- Application configuration resides in `src/main/resources` (`application.yml` takes precedence; `application.properties` is fallback).
- Test fixtures are under `src/test/java`, mirroring the main package layout for easy navigation.
- Generated build artifacts are written to `build/`; avoid editing anything inside this directory.

## Build, Test, and Development Commands
- `./gradlew clean build`: cleans previous outputs and compiles all modules, producing an executable Spring Boot JAR in `build/libs`.
- `./gradlew test`: runs the project's JUnit 5 suite and Spring Boot test slices.
- `./gradlew bootRun`: launches the application locally using the configured Java toolchain and resources.
- `./gradlew check`: executes the standard verification lifecycle (tests, static checks) without rebuilding artifacts.

## Coding Style & Naming Conventions
- Java 25 language level with preview features.
- ALWAYS check the official latest SpringBoot and Java documentation for the latest versions of the libraries and frameworks used in this project. Check `/HELP.md` for documentation links.
- Enable Lombok annotations when needed; use records for data classes focused and avoid business logic in controllers.

## Testing Guidelines
- Tests use JUnit 5 with Spring Boot’s test starter; place unit tests alongside the package under test in `src/test/java`.
- Name test classes with the `*Tests` suffix and individual methods using descriptive `should...` or `when...` phrasing.
- Aim for meaningful coverage of service and repository layers; prefer slice tests (`@WebMvcTest`, `@DataJpaTest`) for focused scenarios.
- IMPORTANT: Focus on minimal essential tests to validate core functionality without superficial testing. 
- Run `./gradlew test` before pushing any changes and ensure the build directory is clean to avoid stale artifacts.

## Tools & Documentation References

Use `ref` MCP tool for actual documentation search for API usage, libraries, and frameworks. Check `/HELP.md` for links to Spring Boot 3.5.7 documentation and other relevant resources.