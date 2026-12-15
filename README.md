# Karate DSL API Tests + Gatling Load Tests

API test automation with [Karate DSL](https://github.com/karatelabs/karate), containerized with Docker, plus load testing with Gatling.

## What this demonstrates

- BDD-style API tests with Karate (readable scenarios, built-in assertions and data-driven examples)
- Running the suite in Docker (`Dockerfile` + `docker-compose.yml`) for a reproducible environment
- Performance checks with Gatling on top of the same API scenarios
- Maven-based build (`pom.xml`)

## Project structure

```
src/test/java/     # Karate features and runners
Dockerfile         # Test environment image
docker-compose.yml # Local orchestration
pom.xml            # Maven build
```

## How to run

With Maven:

```bash
mvn test
```

With Docker:

```bash
docker compose up --build
```

## Stack

Karate DSL · Java · Maven · Docker · Gatling
