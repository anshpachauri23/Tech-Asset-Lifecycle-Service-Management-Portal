# Testing Strategy

We rely on comprehensive unit tests using JUnit/Mockito in the backend and Jasmine/Karma in the frontend.

## Mockito vs Java 23 Quirks
Java 23 disabled Dynamic Agent loading entirely. The Spring Boot backend uses `Mockito-Inline` and the JVM property `-XX:+EnableDynamicAgentLoading` to force Mockito to spin up byte buddy class agents.

Because local versions of environments fluctuate, this is why the repository relies completely on *Dockerized GitHub Action Workflows* running **Java 21 LTS** and **Node 20 LTS** in the cloud to guarantee stable builds and avoid compiler breaks!

## Commands
```bash
# Backend Test 
cd backend && ./mvnw test

# Frontend Test
cd frontend && npm test
```
