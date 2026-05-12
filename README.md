# Spring Boot Machine Coding Starter

A ready-to-use Spring Boot 3.3 project template for machine coding interviews.

## Tech Stack
- Java 17
- Spring Boot 3.3.4
- Spring Data JPA
- H2 Database (in-memory)
- Lombok
- Validation
- Maven

## Features
- RESTful API with CRUD operations
- Global exception handling
- Request validation
- H2 Console for database inspection
- Sample Task entity with status management

## Quick Start

1. Clone and navigate:
```bash
cd machine-coding-starter
```

2. Run the application:
```bash
./mvnw spring-boot:run
```

Or with Maven:
```bash
mvn spring-boot:run
```

3. Access the API:
- Base URL: http://localhost:8080
- H2 Console: http://localhost:8080/h2-console
  - JDBC URL: `jdbc:h2:mem:appdb`
  - Username: `sa`
  - Password: (empty)

## API Endpoints

### Tasks
- `POST /api/tasks` - Create a task
- `GET /api/tasks` - Get all tasks
- `GET /api/tasks/{id}` - Get task by ID
- `GET /api/tasks/status/{status}` - Get tasks by status (PENDING, IN_PROGRESS, COMPLETED)
- `PUT /api/tasks/{id}` - Update a task
- `DELETE /api/tasks/{id}` - Delete a task

### Example Request
```json
{
  "title": "Complete the coding round",
  "description": "Implement the required feature",
  "status": "PENDING"
}
```

## Project Structure
```
src/main/java/com/example/machinecoding/
├── controller/     # REST controllers
├── service/        # Business logic
├── repository/     # JPA repositories
├── entity/         # JPA entities
├── dto/            # Data Transfer Objects
├── enums/          # Enumerations
└── exception/      # Exception handling
```

## Development
- Hot reload enabled via Spring DevTools
- SQL logging enabled in console
- Auto DDL update enabled (use `validate` in production)
