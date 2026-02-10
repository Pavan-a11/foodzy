# Foodzy
A minimal REST API that models a Swiggy-like food ordering workflow.
Built with Spring Boot + MongoDB.

## Features
- Restaurant & Menu management
- User registration & authentication
- Pagination, sorting, filtering

## Technology Stack
- Java 17+, Spring Boot
- MongoDB (Spring Data MongoDB)
- Maven
- Docker

## Endpoints

- Actuators - added as a probe to determine if the application is started and running correctly.
  - `/actuator/health` - in all environments
  - `/actuator/info` - in dev only 


