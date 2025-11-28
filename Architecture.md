# Architecture

## Overview

BiasLens is built as a **DKG plugin** using the `@dkg/plugins` SDK. It follows a modular architecture with clear separation of concerns: document loading, content analysis, fact-checking, knowledge asset creation, and DKG publishing.

This document explains the system design, focusing on how components interact and why we made specific architectural choices.

---

## Dual-Channel Plugin Pattern

### Design Philosophy

BiasLens exposes **two interfaces** for the same functionality:

1. **MCP Tools**: AI agents (Claude Code, custom LLM systems) call via Model Context Protocol
2. **HTTP REST Endpoints**: Programmatic access via standard HTTP requests

**Why Both?**
- **MCP**: Native integration with AI agent frameworks, progress notifications, structured tool calling
- **HTTP**: Traditional API access, curl/Postman testing, web app integration, monitoring

**Shared Business Logic**:
```
src/index.ts (plugin entry)
├─ registerBiasDetector(ctx, mcp, api)
│  ├─ mcp.registerTool("detect-bias", schema, handler)
│  └─ api.get("/detect-bias", openAPIRoute(schema, handler))
│
└─ Both channels invoke runBiasDetection() in src/pipeline/
```

This architecture ensures **consistency**—whether called via MCP or HTTP, the same code executes.

### Plugin Entry Point

**File**: `src/index.ts`

```typescript
import { defineDkgPlugin } from "@dkg/plugins";

export default defineDkgPlugin((ctx, mcp, api) => {
  // ctx: { dkg: DKG client, blob: BlobStorage }
  // mcp: McpServer for AI agent tools
  // api: Express router for HTTP endpoints

  registerResearchTopic(ctx, mcp, api);       // 1. Find URL pairs
  registerBiasDetector(ctx, mcp, api);        // 2. Core analysis
  registerSaveBiasReport(ctx, mcp, api);      // 3. Publish to DKG
  registerAssociateUal(ctx, mcp, api);        // 4. Link external UALs
  registerListReports(ctx, mcp, api);         // 5. Session inventory
  registerGetReport(ctx, mcp, api);           // 6. Retrieve by IRI/UAL
  registerGetReputation(ctx, mcp, api);       // 7. Query credibility
  registerVoteOnReport(ctx, mcp, api);        // 8. Upvote/downvote
  registerDkgQuery(ctx, mcp, api);            // 9. SPARQL queries
});
```

---

## System Architecture

```mermaid
graph TB
    subgraph "External Input"
        A[Grokipedia URL]
        B[Wikipedia URL]
    end

    subgraph "Document Loading Layer"
        C[GrokipediaLoader]
        D[WikipediaLoader]
        E[ExternalAssetsLoader]
    end

    subgraph "Analysis Layer"
        F[Similarity Calculator]
        G[Content Hash Generator]
        H[Bias Detector Agent]
        I[Claim Researcher Agent]
    end

    subgraph "External Services"
        J[OpenAI GPT-4]
        K[Google Scholar API]
        L[Tavily Web Search]
        M[Wikidata SPARQL]
    end

    subgraph "Knowledge Asset Layer"
        N[createKnowledgeAsset]
        O[Cost Tracker]
        P[Schema Generator]
    end

    subgraph "Storage Layer"
        Q[FileStore]
        R[ReportMetadata]
    end

    subgraph "DKG Infrastructure"
        S[ctx.dkg.asset.create]
        T[NeuroWeb Testnet]
        U[BiasLensReputation Contract]
    end

    subgraph "Consumer Layer"
        V[MCP Tools]
        W[HTTP REST API]
        X[DKG Explorer]
    end

    A --> C
    B --> D
    C --> F
    D --> F
    C --> G
    D --> G
    C --> H
    D --> H
    H --> I
    I --> J
    I --> K
    I --> L
    I --> M
    F --> N
    G --> N
    H --> N
    N --> O
    N --> P
    N --> Q
    Q --> R
    N --> S
    S --> T
    S --> U
    S --> V
    S --> W
    S --> X
```

---

## Document Loaders

### Purpose
Transform HTML from Grokipedia and Wikipedia into consistent Markdown format for LLM consumption.

### GrokipediaLoader

**File**: `src/loaders/grokipedia.ts`

**Responsibilities**:
- URL validation (must be `grokipedia.com`)
- HTML fetching with CheerioWebBaseLoader
- Content extraction from `body > article`
- Markdown conversion with Turndown
- Citation normalization to `[[n]]` format
- UUID id generation for each document

**Output**:
```typescript
type GrokipediaDocument = Document<{
  source: string;  // Original URL
  title: string;   // Article title
}> & { id: string };
```

**Why Markdown?**
- LLMs process Markdown better than HTML
- Preserves structure (headings, lists, tables)
- Smaller token count than raw HTML
- Easier to extract quoted claims

### WikipediaLoader

**File**: `src/loaders/wikipedia.ts`

**Responsibilities**:
- Flexible URL parsing (accepts various Wikipedia formats)
- Content extraction from `#mw-content-text .mw-parser-output`
- Navigation element removal (navboxes, metadata)
- Table structure flattening
- Citation conversion to `[[n]]` format
- Markdown conversion with Turndown

**Output**:
```typescript
type WikipediaDocument = Document<{
  source: string;  // Original URL
}> & { id: string };
```

**Key Difference from Grokipedia**:
- No strict URL validation (accepts multiple formats)
- More aggressive preprocessing (Wikipedia has complex templates)
- Metadata includes less info (no separate title field)

### Preprocessing Pipeline (Both Loaders)

```
Raw HTML
  ↓
1. Select content region (article/mw-parser-output)
  ↓
2. Remove navigation (navboxes, menus)
  ↓
3. Convert relative URLs to absolute
  ↓
4. Convert protocol-relative URLs (//cdn → https://cdn)
  ↓
5. Flatten table structures
  ↓
6. Convert citations to [[n]] format
  ↓
7. Remove Wikipedia metadata (sortkeys, hidden elements)
  ↓
8. Turndown → Markdown
  ↓
9. Add UUID id
  ↓
Typed Document[]
```

**Why This Pipeline?**
- **Consistent output**: Both loaders produce comparable Markdown
- **Clean data**: Removes cruft that confuses LLMs
- **Preserve links**: Absolute URLs enable link extraction
- **Citation format**: `[[n]]` is universal across encyclopedias

### ExternalAssetsLoader

**File**: `src/loaders/external.ts`

**Purpose**: Load content from external links (PDFs, HTML pages) found in articles.

**Capabilities**:
- PDF text extraction using LangChain's PDFLoader
- HTML scraping with Turndown (preserves links)
- Batching for efficient processing
- Error isolation (one link failing doesn't break others)

**Output**:
```typescript
type PdfDocument = Document<{
  source: string;       // Article URL
  assetSource: string;  // PDF URL
  assetType: "pdf";
}> & { id: string };

type HtmlDocument = Document<{
  source: string;       // Article URL
  assetSource: string;  // Page URL
  assetType: "html";
}> & { id: string };
```

**Use Case**: Future enhancement for deep source verification (currently not used in main pipeline).

---

## Agent Architecture

### Two-Agent System

BiasLens uses a **hierarchical agent architecture**:

```
Bias Detector Agent (GPT-4.1)
├─ High-level: Identifies bias patterns
├─ Strategic: Decides which claims to fact-check
└─ Delegates to Claim Researcher Agent
   ↓
Claim Researcher Agent (GPT-4o-mini)
├─ Tactical: Verifies individual claims
├─ Tool selection: Chooses appropriate search API
└─ Returns evidence with credibility scores
```

**Why Two Agents?**
- **Cost efficiency**: GPT-4.1 for strategy (1M context lenght), GPT-4o-mini for execution
- **Specialization**: Each agent optimized for its task
- **Scalability**: Claim research can be parallelized (future work)
- **Clarity**: Clean separation between detection and verification

### Bias Detector Agent

**File**: `src/agents/bias-detector/agent.ts`

**Model**: GPT-4.1 with structured output (enforces JSON schema)

**Input**:
- Grokipedia article (Markdown)
- Wikipedia article (Markdown)
- Analysis depth config (low/medium/high)

**Process**:
1. Read both articles
2. Identify divergence patterns (contradictions, additions, omissions, framing)
3. Extract verbatim claims from Grokipedia
4. Call `research_claim` tool for each claim (up to `maxClaims`)
5. Aggregate findings into structured response

**Tool**: `research_claim`
```typescript
{
  claim: "exact quote from Grokipedia",
  section: "Introduction" | "History" | ...,
  divergenceType: "contradiction" | "unsupported-addition" | "omitted-context" | "framing-difference",
  verificationTask: "natural language task for claim researcher"
}
```

**Output**: LLMResponse (structured JSON with bias summary + claim reviews)

### Claim Researcher Agent

**File**: `src/agents/claim-researcher/agent.ts`

**Model**: GPT-4o-mini (fast, cost-effective)

**Input**:
- Single claim
- Divergence type
- Verification task
- Tool call limits (based on depth)

**Tools**:
1. **google_scholar_search** (`src/agents/claim-researcher/tools/google-scholar-search.ts`)
   - SERPAPI integration
   - Returns peer-reviewed papers with citation counts
   - Use for: Scientific claims, academic consensus, studies

2. **web_search** (`src/agents/claim-researcher/tools/web-search.ts`)
   - Tavily API integration
   - Returns recent news, events, quotes, trends
   - Use for: Current events, quotes, policy announcements

3. **wikipedia_query** (`src/agents/claim-researcher/tools/wikipedia-query.ts`)
   - Wikidata SPARQL endpoint
   - Returns structured encyclopedia facts
   - Use for: Dates, populations, locations, relationships

**Process**:
1. Classify claim type (scientific, factual, quote, etc.)
2. Select appropriate tool(s)
3. Execute searches (up to call limits)
4. Evaluate source credibility
5. Synthesize evidence into conclusion

**Output**: ClaimResearchResponse
```typescript
{
  issue: "false" | "misleading" | "omitted" | "cherry-picked" | "none",
  confidence: 0.0-1.0,
  sources: [
    {
      name: string,
      url: string,
      author?: string,
      abstract?: string,
      credibilityTier: "peer-reviewed" | "government" | ...,
      citationCount?: number
    }
  ]
}
```

### Tool Selection Rules

**System Prompt Enforces**:
- Scientific/medical/statistical claims → **MUST** use `google_scholar_search`
- Specific studies cited → **MUST** use `google_scholar_search`
- Encyclopedia facts (dates, populations) → **MUST** use `wikipedia_query`
- Recent events/news/quotes → Use `web_search`
- Fallback: `web_search` if Scholar returns empty

**Why Strict Rules?**
- Prevents tool misuse (using web search for scientific claims)
- Ensures evidence quality (peer review for science, not blog posts)
- Maximizes credibility scores (right tool = right source tier)

---

## Storage Layer

### FileStore

**File**: `src/store/fileStore.ts`

**Purpose**: Persist bias reports and metadata locally.

**Interface**:
```typescript
interface ReportStore {
  save(knowledgeAsset, metadata): Promise<void>
  get(id or ual): Promise<BiasReport | null>
  updateUal(id, ual, explorerUrl): Promise<void>
  list(): Promise<BiasReport[]>
  delete(id): Promise<void>
}
```

**Implementation**:
- File-based storage (JSON files)
- Indexed by IRI: `urn:dkg:bias-report:{uuid}`
- Metadata tracked separately for filtering/sorting
- UAL updated after DKG publishing

**Metadata Structure**:
```typescript
{
  id: "urn:dkg:bias-report:uuid",
  grokipediaUrl: string,
  wikipediaUrl: string,
  title: string,
  biasLevel: "none"|"low"|"moderate"|"high"|"severe",
  analysisDepth: "low"|"medium"|"high",
  costUsd: number,
  costTrac: number,
  privateAccessFee: number,
  createdAt: Date,
  ual: string | null,
  publishedAt: Date | null,
  explorerUrl: string | null
}
```

**Why File Storage?**
- Simple for hackathon/testnet deployment
- No database dependency
- Easy to inspect and debug
- Production would use PostgreSQL/MongoDB

---

## Technology Stack

### Core Frameworks
- **@dkg/plugins**: Plugin SDK (defineDkgPlugin, types, testing utilities)
- **@dkg/plugin-swagger**: OpenAPI route generation from Zod schemas
- **Express**: HTTP REST API routing
- **Zod**: Schema validation and type generation

### AI/LLM Components
- **@langchain/core**: Document types, agent base classes
- **@langchain/openai**: GPT-4, GPT-4o-mini, text-embedding-3-large
- **@langchain/community**: Cheerio loader, PDF loader
- **@langchain/tavily**: Web search integration

### Blockchain Integration
- **viem**: Ethereum client for NeuroWeb Testnet interactions
- **BiasLensReputation**: Custom ERC-20-based reputation contract

### Data Processing
- **cheerio**: HTML parsing and DOM manipulation
- **turndown**: HTML to Markdown conversion
- **@joplin/turndown-plugin-gfm**: GitHub Flavored Markdown tables

### Utilities
- **node:crypto**: UUID generation, SHA-256 hashing
- **axios**: HTTP requests for Wikipedia API
- **fuse.js**: Fuzzy search for Wikidata properties

---

## Configuration & Depth

### Analysis Depth

**File**: `src/types/depth.ts`

```typescript
type AnalysisDepth = "low" | "medium" | "high";

const config = {
  low: {
    maxClaims: 5,              // Extract 5 critical claims
    maxToolCallsPerApi: 1,     // 1 search per tool
    estimatedTime: "~30s"
  },
  medium: {
    maxClaims: 15,             // Extract 15 significant claims
    maxToolCallsPerApi: 2,     // 2 searches per tool
    estimatedTime: "~90s"
  },
  high: {
    maxClaims: 25,             // Extract 25 comprehensive claims
    maxToolCallsPerApi: 3,     // 3 searches per tool
    estimatedTime: "~3min"
  }
};
```

**Purpose**:
- **low**: Quick scan for obvious issues (demos, testing)
- **medium**: Default analysis (balanced cost/thoroughness)
- **high**: Comprehensive fact-check (high-stakes articles)

**Trade-offs**:
- More claims = higher cost (more LLM tokens, more API calls)
- More tool calls = better evidence (multiple sources confirm findings)
- Higher depth = longer runtime (waiting for API responses)

### Environment Variables

```bash
# Required
OPENAI_API_KEY=sk-...           # GPT-4, embeddings
SERPAPI_API_KEY=...             # Google Scholar
TAVILY_API_KEY=tvly-...         # Web search

# Optional: LangSmith observability
LANGSMITH_TRACING=true
LANGSMITH_API_KEY=...
LANGSMITH_PROJECT=plugin-bias-lens

# Optional: Customization
PUBLISHER_NAME=BiasLens         # Publisher name in reports
BIASLENS_APP_URL=https://...    # x402 payment URL
AGENT_VERSION=2.0               # Agent version in metadata
READ_COST_MULTIPLIER=2.0        # Private access pricing
```

---

## Plugin Registration Flow

```mermaid
sequenceDiagram
    participant DKG as DKG Edge Node
    participant Plugin as BiasLens Plugin
    participant MCP as MCP Server
    participant API as Express Router

    DKG->>Plugin: Load plugin (defineDkgPlugin)
    Plugin->>Plugin: Initialize (ctx, mcp, api)

    loop For each tool
        Plugin->>MCP: registerTool(name, schema, handler)
        Plugin->>API: route.get(path, openAPIRoute(...))
    end

    MCP->>MCP: Tool available for AI agents
    API->>API: Endpoint available at /bias-lens/*

    Plugin-->>DKG: Plugin ready
```

---

## Loader Pipeline Diagram

```mermaid
graph LR
    A[Raw HTML] --> B{Loader Type}
    B -->|Grokipedia| C[body > article]
    B -->|Wikipedia| D[#mw-content-text]

    C --> E[Preprocess]
    D --> E

    E --> F[Remove Navigation]
    F --> G[Normalize URLs]
    G --> H[Flatten Tables]
    H --> I[Convert Citations]
    I --> J[Turndown → Markdown]
    J --> K[Add UUID]
    K --> L[Typed Document]
```

---

## Key Architectural Decisions

### 1. Why Two Loaders (not one generic)?
- **Grokipedia**: Strict validation (prevents misuse), simpler structure
- **Wikipedia**: Flexible parsing (many URL formats), complex preprocessing
- **Separation**: Easier to maintain, test, and extend independently

### 2. Why LangChain?
- **Agent framework**: Built-in tool calling, structured output
- **Document types**: Standard format for loaders
- **Community tools**: Cheerio, PDF loaders already implemented
- **Observability**: LangSmith integration for free

### 3. Why GPT-4 vs GPT-4o-mini split?
- **Cost**: GPT-4o-mini is 15x cheaper than GPT-4
- **Performance**: GPT-4 better at high-level reasoning, 4o-mini sufficient for searches
- **Scalability**: Claim research dominates runtime (15-25 calls vs 1 detection call)

### 4. Why File Storage (not database)?
- **Simplicity**: No DB setup for hackathon
- **Debugging**: Easy to inspect JSON files
- **Portability**: Works on any machine
- **Production-ready alternative**: Swap `FileStore` for `PostgresStore` (same interface)

### 5. Why Dual-Channel (MCP + HTTP)?
- **AI-native**: MCP is the future for agent-to-agent communication
- **Traditional access**: HTTP REST is familiar, widely supported
- **No duplication**: Shared business logic ensures consistency

---

## Summary

BiasLens architecture prioritizes:
- **Modularity**: Clear separation (loaders, agents, storage, DKG)
- **Extensibility**: Easy to add new loaders, tools, or agents
- **Cost efficiency**: Smart model selection (GPT-4 vs 4o-mini)
- **Consistency**: Dual-channel design with shared logic
- **Transparency**: All decisions documented and testable

**Next**: See [Bias Detection Pipeline](./03-bias-detection-pipeline.md) for detailed methodology.
