# Advanced Copilot/LLM Prompts for Enterprise Spring Boot

## 1. OAuth2/JWT Authentication with Role-Based Access

"""
Create a complete OAuth2 resource server configuration in Spring Boot for [ENTITY_NAME] API.  
Requirements:
- Use JWT tokens issued by [IDP_PROVIDER] (e.g., Keycloak, Auth0)
- Implement RBAC with roles: [ROLE_LIST] (e.g., ADMIN, USER, ANALYST)
- Secure endpoints using `@PreAuthorize` annotations
- Include JWT validation, audience checks, and issuer verification
- Add comprehensive error handling for authentication failures
- Connect to [DATABASE_TYPE] using Spring Data JPA with audit logging
"""

## 2. Microservices API Gateway Configuration

"""
Design an API Gateway using Spring Cloud Gateway for a microservices architecture.  
Requirements:
- Route requests to services: [SERVICE_LIST] (e.g., user-service, order-service, payment-service)
- Implement rate limiting: [RATE_LIMIT] requests per [TIME_WINDOW]
- Add JWT authentication filter
- Enable CORS for origins: [ALLOWED_ORIGINS]
- Implement request/response logging with correlation IDs
- Add circuit breaker for downstream service failures
"""

## 3. Distributed Transaction with Saga Pattern

"""
Implement Saga pattern for distributed transaction across [SERVICE_A] and [SERVICE_B].  
Use case: [BUSINESS_PROCESS] (e.g., order placement with payment and inventory)
Requirements:
- Design choreography-based Saga with event-driven communication
- Use [MESSAGE_BROKER] (Kafka/RabbitMQ) for event publishing
- Implement compensating transactions for rollback scenarios
- Add idempotency checks using transaction IDs
- Include detailed logging for saga state transitions
- Handle timeout and failure scenarios with dead letter queues
"""

## 4. Resilience4j Circuit Breaker Integration

"""
Integrate Resilience4j circuit breaker for external service calls to [EXTERNAL_SERVICE].  
Requirements:
- Configure circuit breaker with:
  - Failure rate threshold: [PERCENTAGE]%
  - Slow call threshold: [DURATION]ms
  - Wait duration in open state: [WAIT_TIME]s
- Implement fallback method returning [FALLBACK_RESPONSE]
- Add retry mechanism with exponential backoff
- Include bulkhead pattern for thread isolation
- Log circuit state transitions
"""

## 5. Multi-Database Configuration (Polyglot Persistence)

"""
Configure Spring Boot application to connect to multiple databases:
- Primary relational DB: [DATABASE_TYPE_1] (e.g., PostgreSQL) for transactional data
- Secondary NoSQL DB: [DATABASE_TYPE_2] (e.g., MongoDB) for document storage
Requirements:
- Separate connection pools with HikariCP
- Configure transaction managers for each datasource
- Implement repository interfaces for both databases
- Add health checks for both connections
- Externalize credentials using Spring Cloud Config or Vault
"""

## 6. Secure CI/CD Pipeline with Security Gates

"""
Create a comprehensive CI/CD pipeline definition for Spring Boot application.  
Platform: [CI_TOOL] (e.g., GitHub Actions, GitLab CI, Jenkins)
Requirements:
- Build stage: Compile with Maven/Gradle
- Test stage: Run unit and integration tests with coverage threshold [PERCENTAGE]%
- Security scanning:
  - SAST with [SAST_TOOL] (SonarQube, Checkmarx)
  - OWASP Dependency-Check
  - Secret scanning with [SECRET_SCANNER] (git-secrets, Gitleaks)
- Build Docker image and scan with [IMAGE_SCANNER] (Trivy, Clair)
- Deploy to [ENVIRONMENT] (staging/production) with approval gates
- Notify team on [NOTIFICATION_CHANNEL] for failures
"""

## 7. Observability Stack Integration

"""
Implement complete observability for Spring Boot microservice [SERVICE_NAME].  
Requirements:
- Structured JSON logging with SLF4J and Logback
- Include MDC context: correlation-id, user-id, service-name
- Integrate Spring Boot Actuator with custom health indicators
- Expose Prometheus metrics endpoint
- Implement OpenTelemetry for distributed tracing
- Configure spans for: HTTP requests, database queries, external API calls
- Forward logs to [LOG_AGGREGATOR] (ELK, CloudWatch)
- Create Grafana dashboard for key metrics: [METRIC_LIST]
"""

## 8. Field-Level Encryption for PII

"""
Implement field-level encryption for PII fields in [ENTITY_NAME].  
Database: [DATABASE_TYPE]
PII fields: [FIELD_LIST] (e.g., ssn, email, phone, address)
Requirements:
- Use envelope encryption with [KMS_PROVIDER] (AWS KMS, Azure Key Vault)
- Encrypt before persistence, decrypt after retrieval
- Implement custom JPA AttributeConverter (for relational DB) or codec (for MongoDB)
- Log encryption operations without exposing plaintext
- Handle key rotation scenarios
- Ensure compliance with [REGULATION] (GDPR, HIPAA, PCI-DSS)
"""

## 9. Advanced Caching with Redis

"""
Implement multi-layer caching strategy for [ENTITY_NAME] API.  
Requirements:
- Use Spring Cache abstraction with Redis as cache provider
- Cache layers:
  - L1: Local cache with Caffeine (TTL: [TIME_1]s)
  - L2: Distributed cache with Redis (TTL: [TIME_2]s)
- Implement cache-aside pattern
- Add cache eviction on entity updates/deletes
- Configure cache key with namespace: [NAMESPACE]:[ID]
- Enable cache metrics and monitoring
- Handle Redis connection failures gracefully with fallback to DB
"""

## 10. Database Migration with Flyway/Liquibase

"""
Set up database migration strategy for [DATABASE_TYPE] using [MIGRATION_TOOL] (Flyway/Liquibase).  
Requirements:
- Create versioned migration scripts for:
  - Schema: tables, indexes, constraints
  - Data: reference data, seed data
- Implement rollback scripts for critical changes
- Configure different migration locations for environments (dev, staging, prod)
- Add validation step in CI/CD to detect migration conflicts
- Enable migration history tracking
- Handle multi-tenant scenarios with separate schemas
"""

## 11. GraphQL API with Security

"""
Implement GraphQL API for [DOMAIN_MODEL] using Spring Boot GraphQL.  
Requirements:
- Define schema with types: [TYPE_LIST]
- Implement resolvers with N+1 query prevention using DataLoader
- Add authentication with JWT validation
- Implement field-level authorization based on user roles
- Enable query complexity analysis to prevent expensive queries
- Add pagination for list queries
- Integrate with [DATABASE_TYPE] repositories
- Include comprehensive error handling with custom error codes
"""

## 12. Event-Driven Architecture with Kafka

"""
Implement event-driven communication between [PRODUCER_SERVICE] and [CONSUMER_SERVICE] using Apache Kafka.  
Event type: [EVENT_NAME]
Requirements:
- Configure Kafka producer with:
  - Serialization: JSON/Avro
  - Acknowledgment: all replicas
  - Idempotent producer enabled
- Configure Kafka consumer with:
  - Consumer group: [GROUP_ID]
  - Auto-commit disabled (manual commit after processing)
  - Error handling with retry and DLQ
- Implement event schema versioning
- Add monitoring for lag and throughput
- Handle duplicate events with idempotency keys
"""

## 13. Advanced Error Handling & Exception Design

"""
Design comprehensive error handling strategy for [SERVICE_NAME] REST API.  
Requirements:
- Create custom exception hierarchy for domain errors
- Implement global `@ControllerAdvice` with error response format:
  {
    "timestamp": "ISO8601",
    "status": "HTTP_STATUS",
    "error": "ERROR_CODE",
    "message": "USER_FRIENDLY_MESSAGE",
    "path": "REQUEST_PATH",
    "traceId": "CORRELATION_ID"
  }
- Map exception types to HTTP status codes
- Sanitize error messages to prevent information leakage
- Log errors with full stack trace and context
- Handle validation errors with field-level details
- Implement circuit breaker exceptions with retry guidance
"""

## 14. Multi-Tenancy Implementation

"""
Implement multi-tenancy for [APPLICATION_NAME] supporting [TENANT_STRATEGY] approach.  
Strategy options: database-per-tenant, schema-per-tenant, shared-schema with tenant-id
Requirements:
- Tenant identification from: [IDENTIFIER_SOURCE] (JWT claim, header, subdomain)
- Configure tenant-aware datasource routing
- Implement tenant context with ThreadLocal for request scope
- Add tenant isolation in queries using Hibernate filters or query parameters
- Secure tenant data with row-level security policies
- Audit tenant access for compliance
- Handle tenant-specific configurations and feature flags
"""

## 15. Chaos Engineering Test Suite

"""
Create chaos engineering test suite for [SERVICE_NAME] to validate resilience.  
Test scenarios:
- Database connection pool exhaustion
- [EXTERNAL_SERVICE] API latency spike (2000ms+)
- Network partition between [SERVICE_A] and [SERVICE_B]
- Message broker ([KAFKA/RABBITMQ]) unavailability
- Pod/instance termination in Kubernetes
Requirements:
- Use [CHAOS_TOOL] (Chaos Monkey, Gremlin) or custom scripts
- Validate fallback mechanisms activate correctly
- Ensure circuit breakers open within [TIME_THRESHOLD]ms
- Verify no data loss or corruption
- Monitor SLA metrics during chaos events
- Generate report with recovery time objectives (RTO)
"""

---

**Customization Guide:**
Replace all placeholders in brackets with your specific requirements:
- [ENTITY_NAME], [SERVICE_NAME], [DATABASE_TYPE]
- [ROLE_LIST], [IDP_PROVIDER], [MESSAGE_BROKER]
- [PERCENTAGE], [DURATION], [TIME_WINDOW]
- [ENVIRONMENT], [REGULATION], [CHAOS_TOOL]

These prompts are production-ready and designed for Fortune 500 compliance standards.
