# API Reference

All backend interactions occur via the `/api` boundary running on `localhost:8080` (or the Cloud Run endpoint).

## Authentication
Every request containing sensitive workflows relies on a Bearer token.
`Authorization: Bearer <JWT_TOKEN>`

## Swagger
Spring Boot Actuator and `springdoc-openapi` are enabled in local environments. You can view the live Swagger documentation and execute queries interactively by visiting:
**[http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)**

## Envelopes
All responses adhere to a standardized API format.
**Success**
```json
{ "data": {}, "message": "Success", "timestamp": "2024..." }
```
**Error**
```json
{ "error": "MISSING_AUTHORIZATION", "message": "Forbidden", "timestamp": "2024..." }
```
