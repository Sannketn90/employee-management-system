# Employee Management System – Spring Boot REST API

A Spring Boot 3 REST API to manage employees, with pagination, sorting, dynamic filtering and Swagger documentation.

## Tech stack
- Java 17, Spring Boot 3.5, Gradle
- Spring Data JPA + PostgreSQL
- JPA Specifications for dynamic, combinable filters
- MapStruct (entity ↔ DTO), Bean Validation
- springdoc-openapi (Swagger UI)
- Global exception handling (not found, duplicate email, validation errors)

## Features
- Full CRUD for employees (UUID ids)
- Pagination and sorting on any field (`page`, `size`, `sortBy`, `sortDir`)
- Filter by name, department, salary range and joining-date range; filters combine freely
- Unique email check that returns `409 Conflict`
- Request validation (`@NotBlank`, `@Email`, `@NotNull`)
- Database credentials read from environment variables

## API
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/employees` | Create an employee |
| GET | `/api/employees/{id}` | Get one employee |
| PUT | `/api/employees/{id}` | Update an employee |
| DELETE | `/api/employees/{id}` | Delete an employee |
| GET | `/api/employees` | List with pagination, sorting and basic filters |
| GET | `/api/employees/search` | Advanced search (salary range, joining-date range) |

Example:
```bash
curl "http://localhost:8080/api/employees/search?department=IT&minSalary=40000&joiningDateFrom=2024-01-01&page=0&size=5&sortBy=salary&sortDir=desc"
```

Employee JSON:
```json
{
  "name": "Asha Patel",
  "email": "asha@example.com",
  "department": "IT",
  "salary": 55000,
  "joiningDate": "2024-03-15"
}
```

## Run locally
1. Create a PostgreSQL database named `ems_db`.
2. Set the database password (URL and username default to `localhost:5432/ems_db` and `postgres`):
   ```bash
   export DB_PASSWORD=your_password
   # optional: export DB_URL=... DB_USERNAME=...
   ```
3. Start the app:
   ```bash
   ./gradlew bootRun
   ```
4. Open Swagger UI: `http://localhost:8080/swagger-ui/index.html`

## Project structure
```
controller/              REST endpoints
service/                 business logic
repository/              JPA repository
repository/specification dynamic filters (JPA Specifications)
entity/                  JPA entity, API model and page response
mapper/                  MapStruct mapper
exception/               custom exceptions and global handler
config/                  OpenAPI configuration
```
