# Knowledge Service vs Memory Service

CogniCore separates "working memory" from "long-term knowledge" to optimize for different use cases and scale requirements.

## The Distinction

### Memory Service: The "Working Memory"

**Think of it as:** A person's active thoughts, current conversation, recent experiences

**Characteristics:**
- **Scope**: Session-scoped, agent-scoped
- **Duration**: Hours to days
- **Size**: MBs to low GBs per agent
- **Updates**: Frequent, real-time
- **Access Pattern**: Recent, contextual
- **Lifecycle**: Automatic compaction and expiration

**What's Stored:**
- Current conversation context
- Active tasks and goals
- Recent decisions and their outcomes
- Temporary experimental results
- Session-specific state
- Working notes and scratchpad

### Knowledge Service: The "Long-Term Knowledge"

**Think of it as:** A library or encyclopedia - persistent organizational knowledge

**Characteristics:**
- **Scope**: Organization-wide, shared across agents
- **Duration**: Months to years
- **Size**: GBs to TBs
- **Updates**: Periodic, versioned
- **Access Pattern**: Search, discovery, reference
- **Lifecycle**: Explicit versioning and archival

**What's Stored:**
- Domain expertise and best practices
- API documentation
- Historical patterns and insights
- Proven strategies
- Corporate knowledge base
- Training materials
- Compliance documents

## Detailed Comparison

| Aspect | Memory Service | Knowledge Service |
|--------|----------------|-------------------|
| **Primary Use** | Active context | Reference material |
| **Query Pattern** | "What am I doing now?" | "What do I know about X?" |
| **Data Lifespan** | Temporary (hours-days) | Persistent (months-years) |
| **Storage Scale** | Small to medium | Medium to large |
| **Update Frequency** | Real-time, constant | Periodic, versioned |
| **Search Type** | Recent + relevant | Comprehensive + precise |
| **Sharing** | Per agent/session | Across all agents |
| **Versioning** | Compaction | Full version control |
| **Expiration** | Automatic | Manual/policy-based |

## Memory Service Architecture

```
┌─────────────────────────────────────────┐
│         Memory Service (5760)           │
├─────────────────────────────────────────┤
│                                         │
│  Working Memory (Session)               │
│  ├─ Current task context                │
│  ├─ Active conversation                 │
│  └─ Temporary notes                     │
│                                         │
│  Episodic Memory (Agent)                │
│  ├─ Recent interactions                 │
│  ├─ Past conversations (7-30 days)      │
│  └─ Decision history                    │
│                                         │
│  Semantic Memory (Agent)                │
│  ├─ Learned facts                       │
│  ├─ Personal preferences                │
│  └─ Extracted insights                  │
│                                         │
│  Procedural Memory (Agent)              │
│  ├─ Task execution patterns             │
│  ├─ Workflow templates                  │
│  └─ Behavioral rules                    │
│                                         │
├─────────────────────────────────────────┤
│  Storage: PostgreSQL + pgvector         │
│  Size: ~100MB-10GB per agent            │
└─────────────────────────────────────────┘
```

### Memory Service Features

**1. Automatic Compaction**
- Summarizes old conversations
- Merges related memories
- Removes redundant information
- Promotes important items to Knowledge Service

**2. Context Management**
- Maintains conversation thread
- Tracks active goals
- Manages task state
- Provides recent history

**3. Fast Retrieval**
- Optimized for recent access
- Vector search for semantic similarity
- Session-aware filtering
- Sub-100ms response time

**4. Expiration Policies**
- Working memory: 1 hour - 24 hours
- Episodic memory: 7 days - 30 days
- Semantic memory: 30 days - 90 days
- Automatic cleanup

## Knowledge Service Architecture

```
┌─────────────────────────────────────────┐
│       Knowledge Service (5761)          │
├─────────────────────────────────────────┤
│                                         │
│  Document Collections                   │
│  ├─ Technical documentation             │
│  ├─ Policy documents                    │
│  ├─ Historical data                     │
│  └─ Training materials                  │
│                                         │
│  Multiple Index Strategies              │
│  ├─ Vector search (semantic)            │
│  ├─ Full-text search (keywords)         │
│  ├─ Graph search (relationships)        │
│  └─ Hybrid search (combined)            │
│                                         │
│  Knowledge Bases (Versioned)            │
│  ├─ API Documentation v2.1              │
│  ├─ Product Catalog v1.3                │
│  ├─ Legal Compliance 2025               │
│  └─ Engineering Standards v5.0          │
│                                         │
├─────────────────────────────────────────┤
│  Storage: PostgreSQL + Qdrant/Milvus    │
│  Size: 10GB-10TB per organization       │
└─────────────────────────────────────────┘
```

### Knowledge Service Features

**1. Multiple Indexing Strategies**

**Vector Search:**
- Semantic similarity
- Multi-modal embeddings
- Cross-lingual search

**Full-Text Search:**
- Keyword matching
- Boolean operators
- Fuzzy matching

**Graph Search:**
- Entity relationships
- Knowledge graphs
- Link analysis

**Hybrid Search:**
- Combines multiple strategies
- Weighted scoring
- Context-aware ranking

**2. Version Control**
- Full version history
- Branching and merging
- Rollback capabilities
- Change tracking

**3. Knowledge Base Management**
- Multiple isolated knowledge bases
- Different indexing per KB
- Access control per KB
- Custom metadata per KB

**4. Large-Scale Operations**
- Batch ingestion
- Incremental updates
- Parallel indexing
- Distributed search

## Data Flow Between Services

### Memory → Knowledge Promotion

```
Memory Service                Knowledge Service
     │                              │
     │ 1. Important fact            │
     │    identified                │
     │                              │
     │ 2. Check if worth            │
     │    promoting                 │
     │                              │
     │ 3. Promote                   │
     ├──────────────────────────────▶
     │                              │
     │                              │ 4. Store as
     │                              │    knowledge
     │                              │
     │ 5. Mark as                   │
     │    promoted                  │
     │                              │
```

**Example:**
```
AI learns: "The API requires OAuth 2.0 with PKCE"
├─ Initially stored in Memory (episodic)
├─ Used successfully 10 times
├─ Marked as important
├─ Promoted to Knowledge Service
└─ Available to all agents
```

### Knowledge → Memory Loading

```
Knowledge Service             Memory Service
     │                              │
     │ 1. Query: "How to           │
     │    authenticate API?"        │
     ◀──────────────────────────────┤
     │                              │
     │ 2. Search knowledge          │
     │    base                      │
     │                              │
     │ 3. Return relevant           │
     │    documents                 │
     ├──────────────────────────────▶
     │                              │
     │                              │ 4. Load into
     │                              │    working memory
     │                              │
```

**Example:**
```
AI starting new task: "Call external API"
├─ Queries Knowledge: "API authentication"
├─ Loads documentation into working memory
├─ Uses knowledge for current task
└─ Keeps in memory during session
```

## Use Case Examples

### Example 1: Customer Support Agent

**Memory Service:**
```
Working Memory:
- Current customer: John Doe
- Issue: Payment not processing
- Steps tried: Restart, clear cache
- Status: Investigating payment gateway

Episodic Memory (last 7 days):
- Previous conversation with John (3 days ago)
- Similar payment issues resolved
- Patterns noticed in payment errors
```

**Knowledge Service:**
```
Product Documentation:
- Payment gateway setup guide
- Common payment error codes
- Troubleshooting procedures

Historical Data:
- Payment error patterns (last 2 years)
- Successful resolution strategies
- Known bugs and workarounds
```

### Example 2: Code Analysis Agent

**Memory Service:**
```
Working Memory:
- Current file: auth.go
- Task: Refactoring authentication
- Changes made this session
- Active code context

Recent Sessions:
- Previous refactoring patterns used
- Code review feedback received
- Recent test results
```

**Knowledge Service:**
```
Codebase Documentation:
- Architecture patterns
- Coding standards
- API specifications

Historical Analysis:
- Common bug patterns
- Performance hotspots
- Refactoring best practices
- Team conventions
```

### Example 3: Research Agent

**Memory Service:**
```
Working Memory:
- Current research topic
- Papers read this session
- Key findings noted
- Next steps planned

Recent Research:
- Related topics explored
- Sources evaluated
- Hypotheses tested
```

**Knowledge Service:**
```
Research Database:
- Published papers (indexed)
- Domain expertise
- Citation networks
- Historical research

Knowledge Graphs:
- Concept relationships
- Entity connections
- Topic hierarchies
```

## API Comparison

### Memory Service API

```bash
# Get working memory for session
GET /api/v1/working/{session_id}

# Add to episodic memory
POST /api/v1/memories
{
  "session_id": "sess-123",
  "agent_id": "agent-456",
  "content": "User prefers dark mode",
  "type": "preference"
}

# Search recent memories
POST /api/v1/memories/search
{
  "query": "user preferences",
  "session_id": "sess-123",
  "max_age_days": 7
}
```

### Knowledge Service API

```bash
# Create knowledge base
POST /api/v1/knowledge-bases
{
  "name": "API Documentation",
  "strategy": "hybrid",
  "version": "1.0"
}

# Add document
POST /api/v1/documents
{
  "knowledge_base_id": "kb-789",
  "content": "API authentication guide...",
  "metadata": {
    "type": "documentation",
    "category": "authentication"
  }
}

# Search knowledge base
POST /api/v1/search
{
  "knowledge_base_id": "kb-789",
  "query": "OAuth implementation",
  "strategy": "hybrid",
  "limit": 10
}
```

## When to Use Which Service

### Use Memory Service When:
- ✅ Managing active conversation context
- ✅ Tracking current task state
- ✅ Storing temporary experimental results
- ✅ Managing session-specific data
- ✅ Need fast, recent access
- ✅ Data expires automatically

### Use Knowledge Service When:
- ✅ Storing organizational knowledge
- ✅ Building searchable documentation
- ✅ Managing large document collections
- ✅ Need version control
- ✅ Sharing across all agents
- ✅ Data persists long-term
- ✅ Need multiple search strategies

## Migration Path

**Start Small → Scale Up:**

1. **Phase 1**: Use Memory Service only
   - Good for: Prototypes, single-agent systems
   - Limitation: No long-term knowledge

2. **Phase 2**: Add Knowledge Service
   - Good for: Production systems, multi-agent
   - Benefit: Persistent organizational knowledge

3. **Phase 3**: Optimize Both
   - Automatic promotion from Memory → Knowledge
   - Smart loading from Knowledge → Memory
   - Integrated search across both

---

**Memory for now, Knowledge for later** 🧠📚