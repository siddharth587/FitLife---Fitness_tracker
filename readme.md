# Fitness Tracker – Monolithic Backend

A RESTful backend for tracking workouts, built as a layered Spring Boot monolith. Users can register, log in with JWT authentication, record fitness activities, and attach recommendations (suggestions, improvements, safety tips) to those activities.

## Tech Stack

| Area | Technology |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot 4.1.1 (Spring MVC) |
| Build tool | Maven (with Maven Wrapper) |
| Database | MySQL |
| Persistence | Spring Data JPA, Hibernate ORM |
| Security | Spring Security, JWT (jjwt 0.13.0), BCrypt |
| Validation | Jakarta Bean Validation |
| API docs | springdoc-openapi (Swagger UI) |
| Utilities | Lombok |

## Features

- User registration with Bean Validation and BCrypt password hashing
- Login that returns a signed JWT
- Stateless JWT authentication through a custom `OncePerRequestFilter`
- Activity tracking (type, duration, calories burned, start time, flexible JSON metrics)
- Recommendations linked to a user and an activity (stored as JSON lists)
- Global handling of validation errors
- Swagger / OpenAPI documentation

## Architecture

```
Client
  │
  ▼
Security Filter Chain (AuthTokenFilter validates JWT)
  │
  ▼
Controller  ──►  Service  ──►  Repository  ──►  Hibernate  ──►  MySQL
(REST + DTOs)    (business     (Spring Data
                  logic)        JPA)
```

### Project Structure

```
src/main/java/com/project/Fitness_Tracker_Monolith_Architecture
├── Config/          OpenAPI configuration
├── Controller/      AuthController, ActivityController, RecommendationController
├── Dtos/            Request and response objects
├── Entity/          User, Activity, Recommendation, UserRole, Activity_type
├── Exceptions/      GlobalExceptionHandler
├── Repository/      UserRepository, ActivityRepository, RecommendationRepository
├── Security/        SecurityConfig, AuthTokenFilter, JwtUtils, CustomUserDetailsService
└── Service/         UserService, ActivityService, RecommendationService
```

### Data Model

- **User** 1 → N **Activity**
- **User** 1 → N **Recommendation**
- **Activity** 1 → N **Recommendation**

IDs are UUID strings. `createdAt` / `updatedAt` are managed automatically by Hibernate. Activity metrics and recommendation lists are stored in MySQL `JSON` columns.

## Getting Started

### Prerequisites

- JDK 17+
- MySQL 8+
- Maven (or use the included `mvnw` wrapper)

### 1. Create the database

```sql
CREATE DATABASE Fitness_tracker;
```

Hibernate creates and updates the tables on startup (`ddl-auto=update`).

### 2. Set environment variables

The application reads its database settings from the environment:

| Variable | Example |
|---|---|
| `DB_URL` | `jdbc:mysql://localhost:3306/Fitness_tracker` |
| `DB_USERNAME` | `fitness_user` |
| `DB_PASSWORD` | `your_password` |

Spring Boot does **not** load `.env` files on its own. Export the variables in your shell, or configure them in your IDE's run configuration.

```bash
export DB_URL=jdbc:mysql://localhost:3306/Fitness_tracker
export DB_USERNAME=fitness_user
export DB_PASSWORD=your_password
```

> Never commit `.env` or real credentials. Use a dedicated database user rather than `root`.

### 3. Run the application

```bash
./mvnw spring-boot:run
```

The API starts on `http://localhost:8080`.

### 4. Open Swagger UI

```
http://localhost:8080/swagger-ui/index.html
```

## API Reference

### Authentication (public)

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Log in and receive a JWT |

**Register**
```json
{
  "email": "user@example.com",
  "password": "your_password",
  "firstName": "John",
  "lastName": "Doe"
}
```

**Login**
```json
{
  "email": "user@example.com",
  "password": "your_password"
}
```

Send the returned token on every protected request:

```
Authorization: Bearer <token>
```

### Activities (authenticated)

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/activities` | Track a new activity |
| GET | `/api/activities` | List a user's activities (`X-User-ID` header) |

**Track activity**
```json
{
  "user_id": "<user-uuid>",
  "type": "RUNNING",
  "duration": 30,
  "caloriesBurned": 300,
  "startTime": "2026-01-15T07:30:00",
  "additional_metrics": { "distanceKm": 5.2 }
}
```

Supported activity types: `WALK`, `RUNNING`, `CYCLING`, `SWIMMING`, `WEIGHT_TRAINING`, `YOGA`, `DANCING`, `CARDIO`, `STRETCHING`, `OTHER`.

### Recommendations (authenticated)

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/recommendation/generate` | Create a recommendation for an activity |
| GET | `/api/recommendation/user/{userId}` | Recommendations for a user |
| GET | `/api/recommendation/activity/{activityId}` | Recommendations for an activity |

**Create recommendation**
```json
{
  "userId": "<user-uuid>",
  "activityId": "<activity-uuid>",
  "suggestions": ["Try interval training"],
  "improvements": ["Increase pace gradually"],
  "safety": ["Stay hydrated"]
}
```

### Error format

Validation failures return `400 Bad Request` with a field-to-message map:

```json
{
  "email": "Invalid email",
  "password": "Password should not be blank"
}
```

## Security Overview

- Passwords are hashed with BCrypt.
- `/api/auth/**` and the Swagger endpoints are public. All other endpoints require a valid JWT.
- `/api/admin/**` is reserved for the `ADMIN` role.
- CSRF is disabled because authentication uses a bearer token rather than cookies.
- Tokens are HMAC-signed and expire after 48 hours.

## Known Limitations and Roadmap

These are honest gaps in the current implementation and are the next things to improve:

- [ ] Move the JWT secret and expiry out of source code into environment variables
- [ ] Remove `password` from `UserResponse`
- [ ] Stop accepting `role` in the public registration request
- [ ] Derive the acting user from the authenticated principal instead of the request body or `X-User-ID` header
- [ ] Align role names between the JWT and Spring Security (`ROLE_` prefix) so the ADMIN rule works
- [ ] Use `AuthenticationManager` for login and return proper 401 responses
- [ ] Add custom exceptions and handle more than validation errors
- [ ] Add validation to the login, activity and recommendation requests
- [ ] Return a response DTO for recommendations instead of the entity
- [ ] Add `@Transactional` boundaries and review entity `equals`/`hashCode`
- [ ] Replace `System.out` with proper logging
- [ ] Add Swagger bearer-token configuration
- [ ] Add unit and integration tests
- [ ] Add a Dockerfile / docker-compose setup
- [ ] Add update, delete and pagination endpoints

## Author

Siddharth