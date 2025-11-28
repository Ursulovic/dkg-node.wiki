## Overview

This guide helps hackathon judges navigate the BiasLens codebase. Files are organized by functional area with descriptions of purpose and key logic.

---

## Entry Point

### `src/index.ts`
**Purpose**: Plugin registration and initialization

**Key Logic**:
- Exports `defineDkgPlugin()` wrapper
- Registers 8 tools (MCP + HTTP endpoints)
- Injects dependencies (`ctx`, `mcp`, `api`)

**Flow**:
```typescript
export default defineDkgPlugin((ctx, mcp, api) => {
  registerResearchTopic(ctx, mcp, api);
  registerBiasDetector(ctx, mcp, api);
  registerSaveBiasReport(ctx, mcp, api);
  // ... 6 more tools
});
```

---

## Tool Registration (src/register*.ts)

### `src/registerResearchTopic.ts`
**Purpose**: Find Grokipedia/Wikipedia URL pairs for a topic

**Tool**: `research-topic`
**Logic**: Uses Tavily web search to find matching articles

### `src/registerBiasDetector.ts`
**Purpose**: Core bias detection orchestrator

**Tool**: `detect-bias`
**Logic**: Calls `runBiasDetection()` pipeline, tracks progress, returns analysis

### `src/registerSaveBiasReport.ts`
**Purpose**: Publish bias report to DKG as Knowledge Asset

**Tool**: `save-bias-report`
**Logic**:
- Retrieves report from FileStore
- Calls `ctx.dkg.asset.create()`
- Stores UAL + Explorer URL
- Returns publishing result

### `src/registerAssociateUal.ts`
**Purpose**: Link external UAL to existing report

**Tool**: `associate-ual`
**Logic**: Updates report metadata with custom UAL

### `src/registerListReports.ts`
**Purpose**: List all bias reports in current session

**Tool**: `list-bias-reports`
**Logic**: Queries FileStore, returns array of reports with metadata

### `src/registerGetReport.ts`
**Purpose**: Retrieve specific bias report by IRI or UAL

**Tool**: `get-bias-report`
**Logic**: Looks up report in FileStore, returns full Knowledge Asset

### `src/registerGetReputation.ts`
**Purpose**: Query community credibility score for a report

**Tool**: `get-knowledge-asset-reputation`
**Logic**:
- Extracts token ID from UAL
- Calls BiasLensReputation smart contract
- Returns credibility%, net score, total staked

### `src/registerVoteOnReport.ts`
**Purpose**: Upvote or downvote a bias report

**Tool**: `upvote-bias-report`, `downvote-bias-report`
**Logic**:
- Extracts token ID from UAL
- Signs transaction with user wallet
- Calls contract's upvote/downvote function

### `src/registerDkgQuery.ts`
**Purpose**: Natural language SPARQL queries on DKG

**Tool**: `query-dkg`
**Logic**:
- Converts NL query to SPARQL using agent
- Uses 33 query examples with FAISS search
- Executes SPARQL, returns results

---

## Pipeline

### `src/pipeline/runBiasDetection.ts`
**Purpose**: Complete bias detection flow (6 stages)

**Key Functions**:
- `runBiasDetection(urls, depth)`: Main orchestrator
- Progress tracking via MCP notifications
- Cost tracking with CostTracker

**Flow**:
1. Load articles (parallel)
2. Calculate similarity + provenance
3. Bias Detector Agent (research claims)
4. Claim Researcher Agent (fact-check)
5. Structure LLM response
6. Create Knowledge Asset

---

## Agents

### `src/agents/bias-detector/agent.ts`
**Purpose**: High-level bias pattern identification

**Model**: GPT-4.1 with structured output
**Tool**: `research_claim` (delegates to Claim Researcher)
**Output**: LLMResponse with summary + claim reviews

### `src/agents/bias-detector/llm-schema.ts`
**Purpose**: Zod schema for LLM structured output

**Key Types**:
- `LLMResponse`: Complete analysis result
- `LLMClaimReview`: Single claim finding
- `BiasLevel`: none | low | moderate | high | severe

### `src/agents/bias-detector/schema.ts`
**Purpose**: Schema.org JSON-LD types for Knowledge Assets

**Key Types**:
- `BiasReportKnowledgeAsset`: Top-level structure
- `PublicBiasReport`: Free, replicated on DKG
- `PrivateBiasReport`: Paid, stored locally

### `src/agents/claim-researcher/agent.ts`
**Purpose**: Individual claim fact-checking

**Model**: GPT-4o-mini
**Tools**: google_scholar_search, web_search, wikipedia_query
**Output**: ClaimResearchResponse (issue, confidence, sources)

### `src/agents/claim-researcher/tools/`
**Files**:
- `google-scholar-search.ts`: SERPAPI integration for peer-reviewed papers
- `web-search.ts`: Tavily integration for news/events
- `wikipedia-query.ts`: Wikidata SPARQL for structured facts

---

## Loaders

### `src/loaders/grokipedia.ts`
**Purpose**: Fetch and convert Grokipedia HTML to Markdown

**Key Functions**:
- `loadPage(url)`: Validates URL, fetches, converts
- URL validation: Must be `grokipedia.com`
- CSS selector: `body > article`

### `src/loaders/wikipedia.ts`
**Purpose**: Fetch and convert Wikipedia HTML to Markdown

**Key Functions**:
- `loadPage(url)`: Flexible parsing, converts
- No strict validation (accepts various formats)
- CSS selector: `#mw-content-text .mw-parser-output`

### `src/loaders/external.ts`
**Purpose**: Load external assets (PDFs, HTML pages)

**Key Functions**:
- `loadLinks(links, sourceUrl)`: Unified interface
- `loadPDFs(urls, sourceUrl)`: PDF text extraction
- `loadHTML(urls, sourceUrl)`: HTML to Markdown conversion

---

## Utilities

### `src/utils/similarity.ts`
**Purpose**: Calculate semantic similarity between articles

**Key Function**: `calculateArticleSimilarity(grok, wiki)`
**Logic**:
- Chunking (6000 chars)
- OpenAI embeddings
- Cosine similarity calculation

### `src/utils/hash.ts`
**Purpose**: Generate content provenance hashes

**Key Function**: `generateSourceVersions(grokUrl, wikiUrl)`
**Logic**:
- Fetch raw HTML
- SHA-256 hash
- Wikipedia revision ID from API
- Single timestamp

### `src/utils/createKnowledgeAsset.ts`
**Purpose**: Transform LLM response to Schema.org JSON-LD

**Key Function**: `createKnowledgeAsset(input)`
**Logic**:
- Generate report IRI
- Split public/private data
- Calculate USDC pricing
- Add provenance

### `src/utils/costTracker.ts`
**Purpose**: Track analysis costs (OpenAI, SERPAPI, Tavily)

**Key Class**: `CostTracker`
**Methods**: `trackOpenAI()`, `trackSerpAPI()`, `trackTavily()`, `getTotalCostUSD()`

### `src/utils/priceManager.ts`
**Purpose**: Fetch real-time TRAC/USD exchange rate

**Key Function**: `getTracUsdRate()`
**Logic**: Queries CoinGecko API for current price

---

## Storage

### `src/store/fileStore.ts`
**Purpose**: Persist bias reports to local filesystem

**Key Class**: `FileStore implements ReportStore`
**Methods**:
- `save(asset, metadata)`
- `get(id or ual)`
- `updateUal(id, ual, explorerUrl)`
- `list()`
- `delete(id)`

### `src/store/types.ts`
**Purpose**: TypeScript types for storage layer

**Key Types**:
- `ReportStore`: Interface
- `ReportMetadata`: Metadata structure
- `BiasReport`: Complete report with metadata

---

## Reputation

### `src/reputation/config.ts`
**Purpose**: Smart contract configuration

**Exports**:
- `neurowebTestnet`: Chain config (viem)
- `BIAS_LENS_REPUTATION_ADDRESS`: Contract address
- `BIAS_LENS_REPUTATION_ABI`: Contract ABI
- `REPUTATION_UI_URL`: UI for voting

---

## DKG Query Tool

### `src/tools/dkg-query/agent/index.ts`
**Purpose**: Natural language to SPARQL conversion

**Key Logic**:
- Uses GPT-4o-mini
- FAISS semantic search over 33 examples
- Schema discovery on-demand

### `src/tools/dkg-query/examples/*.md`
**Purpose**: Example SPARQL queries for semantic search

**Examples** (33 files):
- `count-all-reports.md`
- `topic-search-by-name.md`
- `list-reports-sorted.md`
- `get-report-by-ual.md`
- etc.

### `src/tools/dkg-query/schema/store.ts`
**Purpose**: Schema.org class/property lookup

**Key Functions**:
- `searchSchema(query, filter)`: Fuzzy search ontology
- Uses Fuse.js for fuzzy matching
- Filters by namespace (schema, rdf, foaf, etc.)

---

## Types

### `src/types/depth.ts`
**Purpose**: Analysis depth configuration

**Export**: `AnalysisDepth = "low" | "medium" | "high"`
**Config**: maxClaims, maxToolCallsPerApi, estimated time

---

## Tests

### `tests/loaders/grokipedia.spec.ts`
**Purpose**: Integration tests for GrokipediaLoader

**Tests**:
- Real network requests to grokipedia.com
- URL validation (invalid formats, wrong domains)
- Markdown conversion verification

### `tests/loaders/wikipedia.spec.ts`
**Purpose**: Integration tests for WikipediaLoader

**Tests**:
- Real network requests to en.wikipedia.org
- UUID format validation
- Unique ID generation

### `tests/loaders/external.spec.ts`
**Purpose**: Unit tests for ExternalAssetsLoader

**Tests**:
- PDF loading (mocked)
- HTML scraping (mocked)
- Error handling, deduplication
- Timeout handling

### `tests/utils/hash.spec.ts`
**Purpose**: Integration tests for content hashing

**Tests**:
- SHA-256 calculation (deterministic)
- Wikipedia revision ID fetching
- Timestamp consistency

### `tests/utils/createKnowledgeAsset.spec.ts`
**Purpose**: Unit tests for Knowledge Asset creation

**Tests**:
- Public/private split
- Schema.org JSON-LD structure
- Pricing calculation

---

## Configuration Files

### `package.json`
**Scripts**:
- `npm run dev`: Watch mode rebuild
- `npm test`: Run all tests
- `npm run check-types`: TypeScript validation
- `npm run build`: Production build

### `tsconfig.json`
**Config**: TypeScript compiler options (ES modules, strict mode)

### `.env.example`
**Required Variables**:
```bash
OPENAI_API_KEY=...
SERPAPI_API_KEY=...
TAVILY_API_KEY=...
```

---

## Directory Structure

```
plugin-bias-lens/
├── src/
│   ├── index.ts                    # Plugin entry
│   ├── register*.ts                # Tool registrations (8 files)
│   ├── pipeline/
│   │   └── runBiasDetection.ts     # Main pipeline
│   ├── agents/
│   │   ├── bias-detector/          # GPT-4.1 agent
│   │   └── claim-researcher/       # GPT-4o-mini agent
│   ├── loaders/                    # Grokipedia, Wikipedia, External
│   ├── utils/                      # Similarity, hash, cost tracking
│   ├── store/                      # FileStore persistence
│   ├── reputation/                 # Smart contract config
│   ├── tools/
│   │   └── dkg-query/              # SPARQL query agent
│   └── types/                      # TypeScript types
├── tests/                          # Test files (mirrors src/)
├── docs/                           # This documentation
├── package.json
└── tsconfig.json
```

---

## Recommended Reading Order (For Judges)

1. **`src/index.ts`** - Understand tool registration
2. **`src/pipeline/runBiasDetection.ts`** - See complete flow
3. **`src/agents/bias-detector/agent.ts`** - High-level detection logic
4. **`src/agents/claim-researcher/agent.ts`** - Fact-checking logic
5. **`src/utils/createKnowledgeAsset.ts`** - Schema generation
6. **`src/registerSaveBiasReport.ts`** - DKG publishing
7. **`src/registerVoteOnReport.ts`** - Reputation integration
8. **`tests/` folder** - Verify test coverage

---

## Summary

BiasLens codebase is organized into clear functional areas:
- **Entry**: `src/index.ts` (tool registration)
- **Pipeline**: `src/pipeline/` (6-stage flow)
- **Agents**: `src/agents/` (bias detection + claim research)
- **Loaders**: `src/loaders/` (HTML → Markdown)
- **Utils**: `src/utils/` (similarity, hashing, cost tracking)
- **Storage**: `src/store/` (FileStore persistence)
- **Reputation**: `src/reputation/` (smart contract integration)
- **DKG Query**: `src/tools/dkg-query/` (SPARQL generation)
- **Tests**: `tests/` (comprehensive coverage)

All code follows BiasLens standards: no comments, no `any` type, zero TypeScript errors, full test coverage.
