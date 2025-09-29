# Service Catalog

Complete listing of all CogniCore services with their purposes, ports, and capabilities.

## Service Overview

| Service | Port(s) | Category | Status | Purpose |
|---------|---------|----------|--------|---------|
| [Inference Service](#inference-service) | 5770-5779 | Core Intelligence | ✅ Implemented | GPU-accelerated AI model serving |
| [Reasoning Service](#reasoning-service) | 5781 | Core Intelligence | ✅ Implemented | Multi-step reasoning engine |
| [Memory Service](#memory-service) | 5760 | Memory & Knowledge | ✅ Implemented | Working memory and context |
| [Knowledge Service](#knowledge-service) | 5761 | Memory & Knowledge | 🚧 Planned | Large-scale knowledge base |
| [Functions Service](#functions-service) | 5714 | Self-Modification | ✅ Implemented | Dynamic JavaScript execution |
| [Rule Service](#rule-service) | 5715 | Self-Modification | ✅ Implemented | Business rules engine |
| [Tool Service](#tool-service) | 5716 | Self-Modification | 🚧 Planned | Dynamic tool registration |
| [Prompt Library Service](#prompt-library-service) | 5717 | Self-Modification | 🚧 Planned | Prompt optimization |
| [Routing Service](#routing-service) | 5711 | Communication | ✅ Implemented | Message routing & transformation |
| [Messaging Service](#messaging-service) | 5712 | Communication | ✅ Implemented | External system integration |
| [MessageLog Service](#messagelog-service) | 5713 | Communication | ✅ Implemented | NATS message archival |
| [Audio Streaming Service](#audio-streaming-service) | 5780/5779 | Specialized | ✅ Implemented | Voice processing |

**Status Legend:**
- ✅ Implemented - Fully functional
- 🚧 Planned - Specified but not yet implemented
- 🔄 In Progress - Currently being developed

---

## Core Intelligence Services

### Inference Service

**Purpose**: GPU-accelerated AI model serving with multiple models

**Ports:**
- 5770: Gemma3-270M (fast, lightweight)
- 5771: Qwen3-4B (balanced)
- 5772: GPT-OSS-20B (advanced reasoning)
- 5774: LFM2-350M-Extract (data extraction)
- 5775: LFM2-1.2B-Tool (tool calling)
- 5778: Nomic-Embed-v1.5 (English embeddings)
- 5779: Nomic-Embed-v2-MoE (multilingual embeddings)

**Key Features:**
- GPU acceleration (Metal/CUDA)
- Multiple model support
- Raw & formatted modes
- Real-time health monitoring
- NATS messaging integration

**Use Cases:**
- Text generation
- Embeddings generation
- Data extraction from unstructured text
- Tool calling and function execution

**Documentation**: [inference-service/README.md](../../inference-service/README.md)

---

### Reasoning Service

**Purpose**: Execute multi-step reasoning loops for complex problem-solving

**Port**: 5781

**Key Features:**
- ReAct, Plan-Execute, Chain-of-Thought patterns
- Format handling (Template, Harmony, ChatML)
- Model health checking
- Distributed tracing

**Use Cases:**
- Complex multi-step reasoning
- Tool orchestration
- Planning and execution
- Autonomous task completion

**Documentation**: [reasoning-service/README.md](../../reasoning-service/README.md)

---

## Memory & Knowledge Services

### Memory Service

**Purpose**: Working memory and active context management

**Port**: 5760

**Key Features:**
- 5 memory types (working, episodic, semantic, procedural, declarative)
- Vector search with pgvector
- Automatic compaction and summarization
- Session and agent scoping

**Use Cases:**
- Current conversation context
- Recent task history
- Active goals and state
- Temporary learnings

**Documentation**: [memory-service/README.md](../../memory-service/README.md)

**See Also**: [Knowledge vs Memory Comparison](knowledge-vs-memory.md)

---

### Knowledge Service

**Purpose**: Large-scale persistent knowledge base

**Port**: 5761

**Status**: 🚧 Planned

**Key Features:**
- Multiple indexing strategies (vector, graph, full-text, hybrid)
- Version-controlled knowledge bases
- Organization-wide sharing
- GBs to TBs scale

**Use Cases:**
- Documentation repositories
- Historical data analysis
- Corporate knowledge base
- Cross-agent knowledge sharing

**Specification**: [services/knowledge-service.md](knowledge-service.md)

---

## Self-Modification Services

### Functions Service

**Purpose**: Dynamic JavaScript function execution

**Port**: 5714

**Key Features:**
- Create functions at runtime
- Per-function NATS listeners
- Sandboxed execution (Otto JS)
- Dynamic lifecycle management

**Use Cases:**
- Custom data transformations
- Helper utilities
- Domain-specific parsers
- Repetitive task automation

**Documentation**: [functions-service/README.md](../../functions-service/README.md)

---

### Rule Service

**Purpose**: Dynamic business rules engine

**Port**: 5715

**Key Features:**
- JSON Decision Models (GoRules ZEN)
- Agent/session scoping
- Sub-millisecond evaluation
- Self-describing API

**Use Cases:**
- Data validation
- Conditional routing
- Decision trees
- Policy enforcement

**Documentation**: [rule-service/README.md](../../rule-service/README.md)

---

### Tool Service

**Purpose**: Dynamic tool registration and discovery

**Port**: 5716

**Status**: 🚧 Planned

**Key Features:**
- Runtime tool registration
- Capability-based matching
- Tool composition
- Discovery and search

**Use Cases:**
- API integrations discovered at runtime
- Multi-step tool workflows
- Dynamic capability expansion
- Tool marketplace

**Specification**: [services/tool-service.md](tool-service.md)

---

### Prompt Library Service

**Purpose**: Prompt storage, versioning, and optimization

**Port**: 5717

**Status**: 🚧 Planned

**Key Features:**
- Prompt versioning
- A/B testing
- DSPy-style bootstrapping
- Template composition
- Effectiveness metrics

**Use Cases:**
- Optimizing prompts over time
- Sharing best prompts across agents
- Learning from failures
- Domain-specific prompt tuning

**Specification**: [services/prompt-library-service.md](prompt-library-service.md)

---

## Communication & Integration Services

### Routing Service

**Purpose**: Dynamic message routing and transformation

**Port**: 5711

**Key Features:**
- Dynamic route creation
- Parallel routing (race, failover, merge)
- Message transformation
- Sub-millisecond routing

**Use Cases:**
- Load balancing
- High availability
- Message filtering and transformation
- Performance optimization

**Documentation**: [routing-service/README.md](../../routing-service/README.md)

---

### Messaging Service

**Purpose**: Bridge NATS to external systems

**Port**: 5712

**Key Features:**
- Multiple channel types (webhook, Telegram, email)
- Individual connector topics
- Signature authentication
- Request/reply patterns

**Use Cases:**
- Webhook integrations
- Telegram bots
- Email automation
- External API connections

**Documentation**: [messaging-service/README.md](../../messaging-service/README.md)

---

### MessageLog Service

**Purpose**: NATS message archival and debugging

**Port**: 5713

**Key Features:**
- Captures all NATS messages
- Full-text search (SQLite FTS5)
- Configurable retention
- Message replay

**Use Cases:**
- Debugging
- Audit trails
- Pattern analysis
- Error investigation

**Documentation**: [messagelog-service/README.md](../../messagelog-service/README.md)

---

## Specialized Services

### Audio Streaming Service

**Purpose**: Real-time voice processing and transcription

**Ports**:
- 5780: HTTP API
- 5779: WebSocket

**Key Features:**
- Silero VAD with GPU acceleration
- Real-time audio streaming
- Whisper integration via NATS
- Smart audio chunking

**Use Cases:**
- Voice-based AI interaction
- Speech-to-text transcription
- Voice activity detection
- Real-time audio processing

**Documentation**: [audio-streaming-service/README.md](../../audio-streaming-service/README.md)

---

## Service Dependencies

### Core Dependencies

**NATS Server** (Port 5700)
- Message backbone for all services
- JetStream for persistent messaging
- Service discovery via heartbeats

**PostgreSQL** (Port 5702)
- Used by: Memory Service, Knowledge Service
- Relational data storage
- pgvector for vector search

### Optional Dependencies

**Redis** (Optional)
- Caching layer
- Pub/sub alternative
- Session storage

---

## Service Communication Patterns

### Request/Reply Pattern

```
Service A                Service B
    │                        │
    ├─ Request ─────────────▶│
    │  (inference.request)   │
    │                        │ Process
    │                        │
    │◀──── Reply ────────────┤
    │  (result)              │
```

**Used by:**
- Inference Service
- Reasoning Service
- Functions Service
- Rule Service

### Pub/Sub Pattern

```
Service A
    │
    ├─ Publish ──────┐
    │ (event)        │
                     ▼
              ┌─────────────┐
              │ NATS Topic  │
              └─────────────┘
                     │
        ┌────────────┼────────────┐
        ▼            ▼            ▼
    Service B    Service C    Service D
   (subscriber) (subscriber) (subscriber)
```

**Used by:**
- Monitoring events
- Status updates
- Logging
- Notifications

### Stream Processing

```
Client ──WebSocket──▶ Service ──Process──▶ NATS ──▶ Subscribers
                      (Audio)              (chunks)
```

**Used by:**
- Audio Streaming Service
- Long-running operations
- Real-time data processing

---

## Service Startup Order

**For optimal startup:**

1. **Infrastructure** (external dependencies)
   - NATS Server
   - PostgreSQL

2. **Core Services** (foundational)
   - Inference Service
   - Memory Service

3. **Integration Services**
   - Routing Service
   - MessageLog Service

4. **Higher-Level Services**
   - Reasoning Service
   - Functions Service
   - Rule Service
   - Messaging Service

5. **Specialized Services**
   - Audio Streaming Service

**Note**: Services are designed to be resilient to startup order. They will reconnect to dependencies automatically.

---

## Scaling Guidelines

### Horizontal Scaling

**Can scale horizontally** (multiple instances):
- ✅ Inference Service (per model)
- ✅ Reasoning Service
- ✅ Functions Service
- ✅ Routing Service
- ✅ MessageLog Service

**Single instance recommended**:
- ⚠️ Memory Service (use database clustering if needed)
- ⚠️ Knowledge Service (use distributed search if needed)

### Vertical Scaling

**Benefits from more resources**:
- Inference Service (GPU, RAM)
- Reasoning Service (CPU, RAM)
- Knowledge Service (RAM, Storage)

---

## Quick Reference

### All Service Ports

```
5700  NATS Server (backbone)
5702  PostgreSQL (database)

5760  Memory Service
5761  Knowledge Service (planned)

5770  Inference: Gemma3-270M
5771  Inference: Qwen3-4B
5772  Inference: GPT-OSS-20B
5774  Inference: LFM2-Extract
5775  Inference: LFM2-Tool
5778  Inference: Nomic-Embed-v1.5
5779  Inference: Nomic-Embed-v2-MoE

5780  Audio Streaming (HTTP)
5779  Audio Streaming (WebSocket)
5781  Reasoning Service

5711  Routing Service
5712  Messaging Service
5713  MessageLog Service
5714  Functions Service
5715  Rule Service
5716  Tool Service (planned)
5717  Prompt Library (planned)
```

### Service Health Checks

```bash
# Check all services
for port in 5760 5770 5771 5772 5711 5712 5713 5714 5715 5780 5781; do
  curl -s http://localhost:$port/health | jq -r '.status' || echo "Port $port: down"
done
```

---

**For detailed documentation on each service, see their respective README files in the service directories.**