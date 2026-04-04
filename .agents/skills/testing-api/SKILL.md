# Testing mercadolivro REST API

## Overview
This is a Spring Boot Kotlin REST API for managing customers ("Mercado Livro" — book marketplace). It uses an in-memory list for storage (no database), so data resets on each restart.

## Prerequisites
- Java 17 (required by build.gradle.kts toolchain)
- Gradle wrapper (`./gradlew`) — may need `chmod +x gradlew` first

## Build & Test
```bash
# Build and run unit tests
./gradlew build

# Run just tests
./gradlew test
```

## Running the App
```bash
# Start on port 8080 (default Spring Boot port)
./gradlew bootRun
```

## API Endpoints
All endpoints are under `/customer`:

| Method | Path | Description | Status Code |
|--------|------|-------------|-------------|
| GET | `/customer` | List all customers (optional `?name=` filter) | 200 |
| POST | `/customer` | Create customer (`{"name":"...","email":"..."}`) | 201 |
| GET | `/customer/{id}` | Get customer by ID | 200 |
| PUT | `/customer/{id}` | Update customer | 204 |
| DELETE | `/customer/{id}` | Delete customer | 204 |

## Testing Approach
Since this is a REST API with no UI, test via curl:

```bash
# Create
curl -s -o /dev/null -w "%{http_code}" -X POST http://localhost:8080/customer \
  -H "Content-Type: application/json" -d '{"name":"Alice","email":"alice@test.com"}'
# Expected: 201

# List
curl -s http://localhost:8080/customer
# Expected: JSON array with created customer

# Get by ID
curl -s http://localhost:8080/customer/1
# Expected: JSON object for customer with id 1

# Update
curl -s -o /dev/null -w "%{http_code}" -X PUT http://localhost:8080/customer/1 \
  -H "Content-Type: application/json" -d '{"name":"Updated","email":"updated@test.com"}'
# Expected: 204

# Delete
curl -s -o /dev/null -w "%{http_code}" -X DELETE http://localhost:8080/customer/1
# Expected: 204
```

## Known Gotchas
- **Kotlin local functions**: If a method in a controller is missing its closing `}`, subsequent methods may be parsed as local functions. The code compiles fine but those endpoints won't be registered by Spring. Always verify brace matching in controllers.
- **In-memory storage**: Data is lost on restart. IDs are assigned sequentially starting from 1.
- **No error handling**: `getCustomer` and `update` throw `NoSuchElementException` if the ID doesn't exist (no 404 response mapping).
- **gradlew permissions**: The Gradle wrapper script may not have execute permission after cloning. Run `chmod +x gradlew` if needed.

## Devin Secrets Needed
None — no authentication or external services required.
