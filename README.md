# Employee Management Microservices

A production-style microservices application built with **Spring Boot 3**, 
**PostgreSQL**, and **Docker**. Demonstrates REST API design, 
microservices architecture, CI/CD pipelines, and database integration.

## Architecture

                         +-------------------+
                         |      Client       |
                         | (Web / Postman)   |
                         +---------+---------+
                                   |
                                   v
                     +--------------------------+
                     |       API Gateway        |
                     |  Spring Cloud Gateway    |
                     |       Port: 8080         |
                     +------------+-------------+
                                  |
                +-----------------+-----------------+
                |                                   |
                v                                   v
    +------------------------+        +------------------------+
    |    Employee Service    |        |   Department Service   |
    |      Port: 8081        |        |      Port: 8082        |
    +-----------+------------+        +-----------+------------+
                |                                 |
                v                                 v
    +------------------------+        +------------------------+
    |   Employee Database    |        |  Department Database   |
    |      (MySQL/H2)        |        |      (MySQL/H2)        |
    +------------------------+        +------------------------+

                ^
                |
        +-------+-------+
        |    Jenkins    |
        | CI/CD Pipeline|
        +-------+-------+
                |
                v
        +---------------+
        |    Docker     |
        | Containers    |
        +---------------+
        
## Tech Stack
- Java 17, Spring Boot 3.2
- Spring Data JPA, PostgreSQL
- Springdoc OpenAPI (Swagger UI)
- Docker & Docker Compose
- Jenkins CI/CD pipeline

## Running Locally

### Prerequisites
- Java 17+, Maven 3.9+, Docker Desktop

### Steps
```bash
# 1. Start PostgreSQL
docker-compose up postgres -d

# 2. Run Employee Service
cd employee-service && mvn spring-boot:run

# 3. Run Department Service
cd department-service && mvn spring-boot:run
```

## API Documentation
- Employee Service Swagger: http://localhost:8081/swagger-ui.html
- Department Service Swagger: http://localhost:8082/swagger-ui.html

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST   | /api/v1/employees | Create employee |
| GET    | /api/v1/employees | List all employees |
| GET    | /api/v1/employees/{id} | Get by ID |
| PUT    | /api/v1/employees/{id} | Update employee |
| DELETE | /api/v1/employees/{id} | Delete employee |
<<<<<<< HEAD

=======
>>>>>>> 5f36464b82308cdca6b2c14a3c50f49079672bdf
