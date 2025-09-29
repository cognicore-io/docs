# Architecture Overview

CogniCore is a microservices-based platform designed for autonomous, self-improving AI agents.

## Core Design Philosophy

### 1. Self-Improvement as a First-Class Feature

The platform itself is designed to be **modified by AI agents at runtime**. Every capability that enables AI self-improvement is exposed as a service:

- **Runtime modification**: AI creates functions, rules, and tools
- **Self-debugging**: AI analyzes its own logs and messages
- **Learning**: AI builds and refines its knowledge base
- **Integration**: AI connects to external systems as needed

### 2. Microservices Architecture

Each service is:
- **Independent**: Can be deployed, scaled, and updated separately
- **Focused**: Single responsibility principle
- **Composable**: Services work together via messaging
- **Resilient**: Failure in one service doesn't cascade

### 3. Message-Driven Communication

**NATS** serves as the nervous system:
- **Pub/Sub**: Broadcast events to interested subscribers
- **Request/Reply**: Synchronous communication when needed
- **Queue Groups**: Load balancing across service instances
- **JetStream**: Persistent messaging and replay

### 4. Dual API Pattern

Every service exposes **two APIs**:
- **REST/HTTP**: Traditional web API for human operators and external systems
- **NATS**: High-performance messaging for service-to-service communication

This enables:
- Human operators to configure and monitor via REST
- AI agents to operate at high speed via NATS
- External systems to integrate via their preferred protocol

## Layered Architecture Pattern

All services follow a strict layered architecture:

```
┌─────────────────────────────────────────┐
│            Handler Layer                │  ← HTTP/NATS request handling
│  • Input validation                     │
│  • Request binding                      │
│  • Response formatting                  │
└─────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────┐
│            Service Layer                │  ← Business logic
│  • Domain logic                         │
│  • Orchestration                        │
│  • External service calls               │
└─────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────┐
│          Repository Layer               │  ← Data access
│  • CRUD operations                      │
│  • Query building                       │
│  • Transaction management               │
└─────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────┐
│            Database Layer               │  ← Persistence
│  • SQLite / PostgreSQL                  │
│  • Vector stores                        │
│  • Graph databases                      │
└─────────────────────────────────────────┘
```

**Rules:**
- ❌ Handlers NEVER access the database directly
- ❌ Handlers NEVER contain business logic
- ✅ All business logic lives in the Service layer
- ✅ All database access goes through Repository interfaces
- ✅ Services can call other services
- ✅ Repositories can only access databases

## Service Categories

### Core Intelligence Services

**Inference Service** - The "brain"
- GPU-accelerated AI model serving
- Multiple models (small, medium, large)
- Text generation and embeddings
- Specialized models (extraction, tool-calling)

**Reasoning Service** - The "executive function"
- Multi-step reasoning loops (ReAct, Plan-Execute, CoT)
- Tool orchestration
- Format handling (Template, Harmony, ChatML)
- Model health checking

### Memory & Knowledge Services

**Memory Service** - The "working memory"
- Session-scoped, agent-scoped context
- 5 types: working, episodic, semantic, procedural, declarative
- Recent conversations and active tasks
- Vector search for semantic retrieval
- Automatic compaction and summarization

**Knowledge Service** - The "long-term memory"
- Large-scale document repositories
- Multiple indexing strategies (vector, graph, full-text, hybrid)
- Version-controlled knowledge bases
- Different retrieval strategies per use case
- Handles GBs to TBs of data

**Key Distinction:**
- **Memory**: What am I doing *right now*? What did I *just* learn?
- **Knowledge**: What do I *know* about the world? What are the *facts*?

### Runtime Self-Modification Services

**Functions Service** - Dynamic code execution
- Create custom JavaScript functions at runtime
- Per-function NATS listeners
- Sandboxed execution (Otto JS engine)
- Use case: AI creates helper functions for repetitive tasks

**Rule Service** - Dynamic business logic
- JSON Decision Models (GoRules ZEN)
- Agent/session scoping
- Sub-millisecond evaluation
- Use case: AI defines validation, routing, and decision rules

**Tool Service** - Dynamic capability registration
- Tool discovery and registration
- Capability-based matching
- Tool composition
- Use case: AI creates new tools when encountering novel problems

**Prompt Library Service** - Prompt optimization
- Store and version prompts
- A/B testing and metrics
- DSPy-style bootstrapping
- Template composition
- Use case: AI improves its own instructions

### Communication & Integration Services

**Routing Service** - Message routing
- Dynamic route creation/modification
- Parallel routing (race, failover, merge)
- Message transformation
- Use case: AI optimizes message flows for performance

**Messaging Service** - External system bridge
- Webhooks, Telegram, Email, etc.
- Individual connector topics
- Signature authentication
- Use case: AI integrates external APIs as needed

**MessageLog Service** - Audit and debugging
- Captures all NATS messages
- Full-text search
- Configurable retention
- Message replay
- Use case: AI debugs itself by analyzing past messages

### Specialized Services

**Audio Streaming Service** - Voice processing
- Real-time audio streaming via WebSocket
- Silero VAD with GPU acceleration
- Integration with Whisper inference
- Use case: Voice-based AI interaction

## Data Flow Patterns

### Synchronous Request/Reply

```
Client → NATS → Service → Process → NATS → Client
         (req)          (logic)    (reply)
```

**Used for:**
- API calls requiring immediate response
- Tool execution
- Query operations

### Asynchronous Event-Driven

```
Service A → NATS → Service B
           (event)  (subscriber)
              ↓
         Service C
         (subscriber)
```

**Used for:**
- Broadcasting state changes
- Triggering multiple workflows
- Loose coupling

### Streaming/Long-Running

```
Client → WebSocket → Service → Background Process
                                    ↓
                               NATS Events
                                    ↓
                     Multiple Subscribers
```

**Used for:**
- Audio/video streaming
- Large file processing
- Long-running inference

## Scaling & Deployment

### Horizontal Scaling

Each service can be scaled independently:

```
Load Balancer
     │
     ├─→ Service Instance 1 ─┐
     ├─→ Service Instance 2 ─┼─→ NATS (Queue Groups)
     └─→ Service Instance 3 ─┘
```

### Service Discovery

Services announce themselves via NATS:

```
models.{model-name}.health      # Health checks
models.{model-name}.heartbeat   # Periodic announcements
monitoring.{service}.{instance} # Load reporting
```

### Data Persistence

**SQLite**: Used for:
- Development and testing
- Single-instance deployments
- Services with low data volume

**PostgreSQL**: Used for:
- Production deployments
- Multi-instance services
- Services requiring complex queries
- High-volume data

**Vector Stores**: Used for:
- Semantic search (pgvector, Qdrant)
- Embedding storage
- Similarity matching

**Graph Databases**: Used for:
- Knowledge graphs
- Relationship queries
- Complex entity linking

## Security & Isolation

### Service Isolation
- Each service runs in its own process/container
- Resource limits enforced
- Failure isolation via circuit breakers

### Authentication & Authorization
- API keys for REST endpoints
- NATS authentication tokens
- Service-to-service mutual TLS
- Role-based access control

### Data Isolation
- Agent-scoped data (per agent)
- Session-scoped data (per conversation)
- Tenant-scoped data (multi-tenancy)
- Encryption at rest

## Observability

### Logging
- Structured JSON logs
- Request/correlation IDs
- Performance metrics
- Error tracking

### Monitoring
- Prometheus metrics
- Health check endpoints
- NATS monitoring subjects
- Real-time dashboards

### Tracing
- Distributed tracing (OpenTelemetry)
- Request flow visualization
- Performance bottleneck identification

## Next Steps

- [Self-Improvement System](01-self-improvement.md) - How AI agents evolve
- [Service Communication](02-communication.md) - NATS patterns in detail
- [Data Flow](03-data-flow.md) - Information movement patterns
- [Service Standards](../services/00-standards.md) - Development guidelines