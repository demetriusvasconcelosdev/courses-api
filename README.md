# API de Cursos

Create, filter and update programming courses through Spring Boot.

## Run locally

Use Java 21 and Maven 3.9. Run `mvn spring-boot:run` on port 8080.

POST /courses with {"name":"Java","category":"Backend","active":true}. GET /courses?search=java. PUT or DELETE /courses/{id}. Records are kept in memory for this local demo.

## Project structure

Domain records and the application service have no Spring dependencies. Wiring creates the service once for the web adapters. The service currently stores data in process.

## Verification

Run `mvn package` with Java 21.
