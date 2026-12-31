# UserService

User authentication microservice for the SmartBus project, built from scratch using Spring Boot and JWT.

Note: I am building this service while learning, so it is a work in progress and the commit history may contain unused or experimental commits.

## Tech Stack

- Java 21
- Spring Boot (WebMVC, Data JPA, Validation)
- MySQL (`user_db`)
- Lombok
- Maven
- JWT (for authentication, to be added)

## Setup

1. Make sure MySQL is running on `localhost:3306`.
2. Update database credentials in `src/main/resources/application.properties` if needed (default uses `root` / `manager` and auto-creates `user_db`).
3. Run the application:

   On Windows:
   ```cmd
   mvnw.cmd spring-boot:run
   ```

   On Linux/macOS:
   ```bash
   ./mvnw spring-boot:run
   ```

## Current Progress

- Basic Spring Boot project and MySQL configuration
- Initial test endpoint: `GET /user`

## Planned

- User entity and repository
- Register and login endpoints
- Password hashing
- JWT generation and validation filter
