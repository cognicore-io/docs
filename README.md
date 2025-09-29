# CogniCore Documentation

Welcome to CogniCore - a self-improving AI platform built on microservices architecture.

## 📚 Documentation Structure

### Core Concepts
- [**Architecture Overview**](architecture/00-overview.md) - System design and philosophy
- [**Self-Improvement System**](architecture/01-self-improvement.md) - How AI agents evolve themselves
- [**Service Communication**](architecture/02-communication.md) - NATS messaging patterns
- [**Data Flow**](architecture/03-data-flow.md) - How information moves through the system

### Service Documentation
- [**Service Standards**](services/00-standards.md) - Requirements for all services
- [**Service Catalog**](services/01-catalog.md) - Complete service listing
- [**Service Comparison**](services/02-comparison.md) - When to use which service

### Individual Services
#### Core Intelligence
- [**Inference Service**](services/inference-service.md) - GPU-accelerated AI model serving
- [**Reasoning Service**](services/reasoning-service.md) - Multi-step reasoning engine
- [**Memory Service**](services/memory-service.md) - Working memory and context
- [**Knowledge Service**](services/knowledge-service.md) - Large-scale knowledge base

#### Runtime Self-Modification
- [**Functions Service**](services/functions-service.md) - Dynamic JavaScript execution
- [**Rule Service**](services/rule-service.md) - Business rules engine
- [**Tool Service**](services/tool-service.md) - Dynamic tool registration
- [**Prompt Library Service**](services/prompt-library-service.md) - Prompt optimization

#### Communication & Integration
- [**Routing Service**](services/routing-service.md) - Message routing and transformation
- [**Messaging Service**](services/messaging-service.md) - External system integration
- [**MessageLog Service**](services/messagelog-service.md) - NATS message archival

#### Specialized Capabilities
- [**Audio Streaming Service**](services/audio-streaming-service.md) - Voice processing and transcription

### Guides
- [**Getting Started**](guides/getting-started.md) - First steps with the platform
- [**Building Self-Improving Agents**](guides/self-improving-agents.md) - Create autonomous AI
- [**Service Development**](guides/service-development.md) - Build new services
- [**Deployment**](guides/deployment.md) - Production deployment strategies
- [**Monitoring & Observability**](guides/monitoring.md) - Platform monitoring

### Examples
- [**Basic Agent**](examples/basic-agent.md) - Simple AI agent
- [**Self-Modifying Agent**](examples/self-modifying-agent.md) - Agent that improves itself
- [**Multi-Service Workflow**](examples/multi-service-workflow.md) - Orchestrating services
- [**Knowledge Extraction**](examples/knowledge-extraction.md) - Building knowledge bases

### API Reference
- [**REST API Reference**](api-reference/rest-api.md) - HTTP endpoints
- [**NATS API Reference**](api-reference/nats-api.md) - Message patterns
- [**Service Discovery**](api-reference/service-discovery.md) - Finding and using services

## 🎯 Quick Links

**For New Users:**
1. Start with [Architecture Overview](architecture/00-overview.md)
2. Read [Getting Started Guide](guides/getting-started.md)
3. Try the [Basic Agent Example](examples/basic-agent.md)

**For Developers:**
1. Review [Service Standards](services/00-standards.md)
2. Study [Service Development Guide](guides/service-development.md)
3. Check existing services for patterns

**For System Architects:**
1. Understand [Self-Improvement System](architecture/01-self-improvement.md)
2. Review [Service Communication](architecture/02-communication.md)
3. Plan with [Service Comparison](services/02-comparison.md)

## 🚀 Core Principles

### 1. Self-Improvement First
The platform itself is a tool that AI agents use to improve themselves at runtime.

### 2. Clean Architecture
Every service follows Handler → Service → Repository → Database pattern.

### 3. Dual APIs
All services expose both REST and NATS APIs for flexibility.

### 4. Message-Driven
NATS messaging backbone enables loose coupling and scalability.

### 5. Observable
Comprehensive monitoring, logging, error handling, and testing.

## 🏗️ Platform Capabilities

### What AI Agents Can Do

**Modify Themselves:**
- Create custom functions on-the-fly (Functions Service)
- Define new business rules (Rule Service)
- Register new tools (Tool Service)
- Optimize their own prompts (Prompt Library Service)

**Learn & Remember:**
- Build working memory (Memory Service)
- Store long-term knowledge (Knowledge Service)
- Learn from past interactions (MessageLog Service)

**Integrate & Communicate:**
- Connect to external APIs (Messaging Service)
- Optimize message routing (Routing Service)
- Process voice input (Audio Streaming Service)

**Think & Reason:**
- Execute multi-step reasoning (Reasoning Service)
- Use multiple AI models (Inference Service)
- Apply business logic (Rule Service)

## 📊 Service Port Allocation

| Service | HTTP Port | WebSocket | Purpose |
|---------|-----------|-----------|---------|
| Inference (Gemma3) | 5770 | - | Fast text generation |
| Inference (Qwen3) | 5771 | - | Balanced reasoning |
| Inference (GPT-OSS) | 5772 | - | Advanced reasoning |
| Inference (LFM2-Extract) | 5774 | - | Data extraction |
| Inference (LFM2-Tool) | 5775 | - | Tool calling |
| Inference (Nomic v1.5) | 5778 | - | English embeddings |
| Inference (Nomic v2 MoE) | 5779 | - | Multilingual embeddings |
| Reasoning Service | 5781 | - | Multi-step reasoning |
| Audio Streaming | 5780 | 5782 | Voice processing |
| Memory Service | 5760 | - | Working memory |
| Knowledge Service | 5761 | - | Large-scale knowledge |
| Routing Service | 5711 | - | Message routing |
| Messaging Service | 5712 | - | External integration |
| MessageLog Service | 5713 | - | Message archival |
| Functions Service | 5714 | - | JS execution |
| Rule Service | 5715 | - | Business rules |
| Tool Service | 5716 | - | Tool registry |
| Prompt Library Service | 5717 | - | Prompt optimization |

## 🔗 External Dependencies

- **NATS Server**: Port 5700 (messaging backbone)
- **PostgreSQL**: Port 5702 (for services needing relational storage)
- **Redis**: Optional (for caching and pub/sub)

## 🤝 Contributing

See [CONTRIBUTING.md](../CONTRIBUTING.md) for guidelines on:
- Adding new services
- Improving existing services
- Documentation standards
- Testing requirements

## 📄 License

Copyright (c) 2025 Sistemica GmbH
See [LICENSE](../LICENSE) for details.

---

**Built for AI agents that improve themselves** 🚀