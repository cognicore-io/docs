# Service Standards

All services in CogniCore must follow these standards to ensure consistency, maintainability, and interoperability.

## Required Documentation

### 1. README.md

Every service MUST have a comprehensive README.md with:

**Required Sections:**
- **Title & Description**: What the service does in 1-2 sentences
- **Features**: Bullet list of key capabilities
- **Architecture**: High-level component diagram
- **Quick Start**: Installation and basic usage
- **Configuration**: Environment variables and config files
- **API Reference**:
  - REST endpoints (if applicable)
  - NATS subjects (if applicable)
  - Request/response examples
- **Examples**: Common use cases with code
- **Development**: Building, testing, running locally
- **Deployment**: Production deployment guide
- **Troubleshooting**: Common issues and solutions
- **License**: Copyright notice (Sistemica GmbH)

**Optional But Recommended:**
- Performance benchmarks
- Integration patterns
- Migration guides
- FAQ section

### 2. Internal Documentation

Each service should have:
- `/docs` folder with detailed architecture
- API specification (OpenAPI for REST, schema for NATS)
- Sequence diagrams for complex flows
- Data model documentation

## Architecture Requirements

### Layered Architecture (MANDATORY)

All services MUST follow this pattern:

```
┌─────────────────────────────────────────┐
│            Handler Layer                │  ← HTTP/NATS only
│  • Input validation                     │
│  • Request binding                      │
│  • Response formatting                  │
│  • NO business logic                    │
│  • NO database access                   │
└─────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────┐
│            Service Layer                │  ← Business logic only
│  • Domain logic                         │
│  • Orchestration                        │
│  • External service calls               │
│  • Repository interface calls           │
│  • NO direct database access            │
└─────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────┐
│          Repository Layer               │  ← Data access only
│  • CRUD operations                      │
│  • Query building                       │
│  • Transaction management               │
│  • NO business logic                    │
└─────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────┐
│            Database Layer               │  ← Persistence
└─────────────────────────────────────────┘
```

**Violations:**
- ❌ Handlers accessing database directly
- ❌ Handlers containing business logic
- ❌ Services accessing database directly
- ❌ Repositories containing business logic

**Correct:**
- ✅ Handler validates → calls Service
- ✅ Service orchestrates → calls Repository
- ✅ Repository queries → returns data
- ✅ Clear separation of concerns

### Dependency Injection

All services MUST use dependency injection:

```go
// ✅ CORRECT - Interface-based injection
type ChatHandler struct {
    chatService      *services.ChatService
    toolService      *services.ToolService
    repo             storage.Repository  // Interface
}

// ❌ WRONG - Direct database dependency
type BadHandler struct {
    db *gorm.DB  // Never do this
}
```

### Project Structure

```
service-name/
├── cmd/
│   └── server/
│       └── main.go           # Entry point
├── internal/
│   ├── config/               # Configuration management
│   ├── handlers/             # HTTP/NATS handlers
│   │   ├── http_handler.go
│   │   └── nats_handler.go
│   ├── services/             # Business logic
│   │   └── service.go
│   ├── repository/           # Data access interfaces
│   │   ├── interface.go
│   │   └── sqlite/           # Implementation
│   │       └── repository.go
│   ├── models/               # Domain models
│   │   └── models.go
│   └── transport/            # Transport layers
│       ├── http/
│       └── nats/
├── pkg/                      # Exported packages (optional)
├── docs/                     # Documentation
├── examples/                 # Example code
├── tests/                    # Integration tests
├── scripts/                  # Helper scripts
├── envs/                     # Environment configs
├── Makefile                  # Build automation
├── README.md                 # Service documentation
├── go.mod
└── go.sum
```

## API Requirements

### Dual API Support

Every service MUST expose:
1. **REST API** (HTTP) - for human operators and external systems
2. **NATS API** (messaging) - for service-to-service communication

### REST API Standards

**Endpoints:**
```
GET    /health                    # Health check
GET    /api/v1/{resource}         # List
POST   /api/v1/{resource}         # Create
GET    /api/v1/{resource}/{id}    # Get
PUT    /api/v1/{resource}/{id}    # Update
DELETE /api/v1/{resource}/{id}    # Delete
```

**Response Format:**
```json
{
  "data": { ... },           // Successful response data
  "error": "message",        // Error message if failed
  "meta": {                  // Metadata
    "request_id": "...",
    "timestamp": "..."
  }
}
```

**Status Codes:**
- `200 OK` - Success
- `201 Created` - Resource created
- `400 Bad Request` - Validation error
- `404 Not Found` - Resource not found
- `500 Internal Server Error` - Server error

### NATS API Standards

**Subject Naming:**
```
{service}.{resource}.{action}[.{id}]

Examples:
memory.sessions.create
memory.sessions.get.abc123
memory.messages.list
functions.execute.function-id
```

**Request Format:**
```json
{
  "req_id": "unique-request-id",
  "data": { ... },
  "reply_to": "optional.reply.subject"
}
```

**Response Format:**
```json
{
  "req_id": "unique-request-id",
  "success": true,
  "data": { ... },
  "error": "error message if failed",
  "timestamp": "2025-01-01T12:00:00Z"
}
```

### Self-Describing APIs

Services SHOULD expose an API description endpoint:

**NATS:**
```
{service}.api.describe
```

**Response:**
```json
{
  "service": {
    "name": "service-name",
    "version": "1.0.0",
    "description": "Service description"
  },
  "endpoints": {
    "rest": [ ... ],
    "nats": [ ... ]
  },
  "examples": { ... }
}
```

## Configuration Requirements

### Environment Variables

All configuration via environment variables:

```bash
# Service Configuration
SERVICE_NAME=service-name
HTTP_ADDR=:5700
LOG_LEVEL=info

# NATS Configuration
NATS_URL=nats://127.0.0.1:5700
NATS_PREFIX=                    # Optional: tenant prefix

# Database Configuration
DB_PATH=data/service.db         # SQLite
DB_URL=postgres://...           # PostgreSQL (if applicable)

# Service-Specific Configuration
SPECIFIC_CONFIG=value
```

### Configuration Files

Optional `.env` files in `envs/` directory:
```
envs/
├── default.env
├── development.env
├── staging.env
└── production.env
```

## Logging Requirements

### Structured Logging

Use `slog` for structured JSON logging:

```go
logger.Info("Request processed",
    "request_id", reqID,
    "method", method,
    "path", path,
    "duration_ms", duration,
    "status", status,
)
```

### Log Levels

- **DEBUG**: Detailed diagnostic information
- **INFO**: General informational messages
- **WARN**: Warning messages (recoverable errors)
- **ERROR**: Error messages (unrecoverable errors)

### Required Log Fields

Every log entry should include:
- `timestamp` - ISO 8601 format
- `level` - Log level
- `service` - Service name
- `request_id` - Request correlation ID (if applicable)
- `message` - Human-readable message

## Error Handling

### Error Types

```go
// Domain errors
var (
    ErrNotFound         = errors.New("resource not found")
    ErrInvalidInput     = errors.New("invalid input")
    ErrUnauthorized     = errors.New("unauthorized")
    ErrConflict         = errors.New("resource conflict")
    ErrServiceUnavailable = errors.New("service unavailable")
)
```

### Error Wrapping

```go
if err := repo.Create(ctx, entity); err != nil {
    logger.Error("Failed to create entity", "error", err)
    return fmt.Errorf("create entity: %w", err)
}
```

### Error Responses

```json
{
  "error": "Resource not found",
  "details": "Entity with id 'abc123' does not exist",
  "code": "NOT_FOUND",
  "request_id": "req-123"
}
```

## Testing Requirements

### Unit Tests

- Test coverage: minimum 70%
- Test files: `{file}_test.go`
- Table-driven tests preferred

```go
func TestServiceMethod(t *testing.T) {
    tests := []struct {
        name    string
        input   Input
        want    Output
        wantErr bool
    }{
        // Test cases
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            // Test logic
        })
    }
}
```

### Integration Tests

- Test with real dependencies (database, NATS)
- Use Docker for external dependencies
- Tag with `// +build integration`

### Example Tests

Every service should have:
- Example code in `examples/` directory
- Runnable examples
- Documentation for each example

## Monitoring Requirements

### Health Checks

**HTTP:**
```
GET /health
Response: {"status": "healthy", "service": "name", "version": "1.0.0"}
```

**NATS:**
```
Subject: {service}.health
Response: Same as HTTP
```

### Metrics

Expose Prometheus metrics (optional but recommended):
```
GET /metrics
```

**Standard Metrics:**
- Request count
- Request duration
- Error rate
- Active connections

### Heartbeats

Services should send periodic heartbeats:

```
Subject: {service}.heartbeat
Interval: 30 seconds
```

## Performance Requirements

### Response Time

- REST API: < 100ms (p95)
- NATS API: < 50ms (p95)
- Health checks: < 10ms

### Throughput

- Minimum: 100 requests/second
- Target: 1000 requests/second

### Resource Usage

- Memory: < 500MB baseline
- CPU: < 10% idle, < 80% under load

## Security Requirements

### Input Validation

- Validate all inputs
- Sanitize user-provided data
- Use strong typing

### Authentication

- API keys for REST endpoints
- NATS tokens for messaging
- Service-to-service authentication

### Data Protection

- Encrypt sensitive data at rest
- Use secure connections (TLS)
- Implement rate limiting

## Example Service Checklist

When creating a new service, ensure:

- [ ] README.md with all required sections
- [ ] Layered architecture (Handler → Service → Repository)
- [ ] Dual APIs (REST + NATS)
- [ ] Structured logging with slog
- [ ] Environment-based configuration
- [ ] Health check endpoints
- [ ] Unit tests (>70% coverage)
- [ ] Integration tests
- [ ] Example code
- [ ] Error handling
- [ ] Makefile for common operations
- [ ] Docker support
- [ ] Copyright notice (Sistemica GmbH)

## Service Template

See [service-template/](../../service-template/) for a starter template that follows all standards.

---

**These standards ensure consistency, maintainability, and interoperability across all CogniCore services.**