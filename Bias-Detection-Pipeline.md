# Bias Detection Pipeline

## Overview

The bias detection pipeline (`src/pipeline/runBiasDetection.ts`) orchestrates the complete flow from URLs to structured bias reports. It coordinates document loading, similarity analysis, multi-agent fact-checking, and knowledge asset creation.

This document explains the six-stage pipeline, claim research methodology, and evidence evaluation system.

---

## Six-Stage Pipeline

```mermaid
graph TD
    A[Stage 1: Load Articles] --> B[Stage 2: Calculate Metrics]
    B --> C[Stage 3: Research Claims]
    C --> D[Stage 4: Fact-Check Claims]
    D --> E[Stage 5: Structure Results]
    E --> F[Stage 6: Create Knowledge Asset]

    style A fill:#e1f5ff
    style B fill:#fff4e1
    style C fill:#ffe1f5
    style D fill:#f5e1ff
    style E fill:#e1fff4
    style F fill:#f5ffe1
```

### Stage 1: Load Articles

**Parallel Loading** (`src/pipeline/runBiasDetection.ts:43-49`)

```typescript
const [grokDocs, wikiDocs] = await Promise.all([
  grokipediaLoader.loadPage(grokipediaUrl),
  wikipediaLoader.loadPage(wikipediaUrl)
]);
```

**Process**:
1. GrokipediaLoader fetches HTML from `grokipedia.com`
2. WikipediaLoader fetches HTML from `en.wikipedia.org`
3. Both convert to Markdown in parallel
4. Citations normalized to `[[n]]` format
5. UUID assigned to each document

**Output**:
- `grokDocs`: `GrokipediaDocument[]` with metadata `{ source, title }`
- `wikiDocs`: `WikipediaDocument[]` with metadata `{ source }`

**Why Parallel?**
- Fetching is I/O-bound (network latency dominates)
- 2x faster than sequential loading
- No dependency between sources

### Stage 2: Calculate Metrics

**Parallel Metrics** (`src/pipeline/runBiasDetection.ts:79-85`)

```typescript
const [similarity, sourceVersions] = await Promise.all([
  calculateArticleSimilarity(grokText, wikiText),
  generateSourceVersions(grokipediaUrl, wikipediaUrl)
]);
```

**Semantic Similarity** (`src/utils/similarity.ts`):
1. Split articles into 6000-char chunks
2. Generate embeddings (OpenAI text-embedding-3-large)
3. Average embeddings for each article
4. Compute cosine similarity: `dot(A, B) / (norm(A) × norm(B))`

**Result**:
```typescript
{
  semanticSimilarity: 0.82,  // 0.0-1.0 (higher = more similar)
  lengthRatio: 1.05,         // Grok length / Wiki length
  grokipediaLength: 12500,
  wikipediaLength: 11900
}
```

**Content Provenance** (`src/utils/hash.ts`):
1. Fetch raw HTML from both URLs
2. Calculate SHA-256 hash of HTML content
3. Query Wikipedia API for exact revision ID
4. Capture single timestamp for both

**Result**:
```typescript
{
  grokipedia: {
    url: string,
    accessedAt: "2025-01-15T10:30:00Z",
    pageHash: "sha256:abc123..."
  },
  wikipedia: {
    url: string,
    accessedAt: "2025-01-15T10:30:00Z",
    pageHash: "sha256:def456...",
    revisionId: "1234567890"
  }
}
```

**Why Hash + Revision ID?**
- **SHA-256**: Verifies content hasn't changed
- **Revision ID**: Enables re-fetching exact Wikipedia version
- **Timestamp**: Proves simultaneous capture
- **Audit trail**: Anyone can re-verify findings months later

### Stage 3: Research Claims

**Bias Detector Agent** (`src/agents/bias-detector/agent.ts`)

**Model**: GPT-4.1 with structured output

**System Prompt** (simplified):
```
You are analyzing a Grokipedia article against its Wikipedia baseline.

Task: Identify claims in Grokipedia that diverge from Wikipedia.

Divergence Types:
- contradiction: Grok says X, Wiki says not-X
- unsupported-addition: Claim not found in Wikipedia
- omitted-context: Wikipedia provides context Grok lacks
- framing-difference: Same facts, different emphasis

For each divergence, call the research_claim tool with:
- Exact verbatim quote from Grokipedia
- Section where claim appears
- Divergence type
- Verification task for claim researcher

Extract up to {maxClaims} claims (based on analysis depth).
```

**Tool: research_claim**

```typescript
{
  claim: "Climate scientists disagree on human-caused warming",
  section: "Scientific Consensus",
  divergenceType: "contradiction",
  verificationTask: "Verify the level of scientific consensus on anthropogenic climate change"
}
```

**Execution**:
1. Agent reads both articles
2. Identifies suspicious claims (contradictions, unsupported additions, etc.)
3. Calls `research_claim` tool iteratively (up to `maxClaims`)
4. Each call delegates to Claim Researcher Agent
5. Aggregates responses into structured output

**Why Iterative Tool Calling?**
- Agent decides which claims to check (not pre-scripted)
- Can stop early if no major issues found
- Focuses on most egregious divergences first

### Stage 4: Fact-Check Claims

**Claim Researcher Agent** (`src/agents/claim-researcher/agent.ts`)

**Model**: GPT-4o-mini (cost-effective for repetitive tasks)

**System Prompt** (simplified):
```
You are a fact-checker verifying a single claim from Grokipedia.

Tools available:
1. google_scholar_search - Peer-reviewed papers, academic consensus
2. web_search - Recent news, events, quotes, trends
3. wikipedia_query - Structured encyclopedia facts (dates, populations, etc.)

Selection Rules:
- Scientific/medical/statistical claims → MUST use google_scholar_search
- Claims citing specific studies → MUST use google_scholar_search
- Encyclopedia facts (dates, locations, etc.) → MUST use wikipedia_query
- Recent events/news/quotes → Use web_search
- Fallback: web_search if Scholar returns no results

Evaluate source credibility:
- peer-reviewed > government > academic > news > blog

Return:
- issue: "false" | "misleading" | "omitted" | "cherry-picked" | "none"
- confidence: 0.0-1.0
- sources: Evidence with credibility tiers
```

**Tool Selection Examples**:

**Example 1: Scientific Claim**
```
Claim: "Studies show vaccines cause autism"
Tool: google_scholar_search
Query: "vaccines autism systematic review"
Result: Multiple systematic reviews find no link
Issue: "false"
Confidence: 0.95 (peer-reviewed evidence)
```

**Example 2: Recent Event**
```
Claim: "President announced climate policy yesterday"
Tool: web_search
Query: "president climate policy announcement [date]"
Result: Major news outlets confirm announcement
Issue: "none"
Confidence: 0.7 (major news outlets)
```

**Example 3: Encyclopedia Fact**
```
Claim: "Paris population is 12 million"
Tool: wikipedia_query
Query: P1082 (population) for Paris (Q90)
Result: ~2.2 million (city proper)
Issue: "misleading" (confusing city vs metro area)
Confidence: 0.8 (Wikidata)
```

**Parallel Execution** (Current: Sequential, Future: Parallel):
```
Claim 1 → Researcher Agent → Evidence 1
Claim 2 → Researcher Agent → Evidence 2
Claim 3 → Researcher Agent → Evidence 3
...
```

Currently sequential to avoid rate limits. Future optimization: parallel with rate limiting.

### Stage 5: Structure Results

**LLM Structured Output** (`src/agents/bias-detector/llm-schema.ts`)

```typescript
{
  summary: {
    biasLevel: "none"|"low"|"moderate"|"high"|"severe",
    overview: "2-3 sentence summary",
    keyPatterns: ["pattern1", "pattern2"],
    negativeNotesDescription: "3 factual errors, 2 missing context"
  },
  claimReviews: [
    {
      claimReviewed: "exact Grokipedia quote",
      reviewBody: "detailed explanation of issue",
      reviewRating: {
        ratingValue: 2,  // 1-5
        ratingExplanation: "Low confidence - contradicted by peer-reviewed sources"
      },
      itemReviewed: {
        text: "claim being reviewed"
      },
      articleSection: "Introduction",
      citation: [
        {
          type: "ScholarlyArticle",
          name: "Source Title",
          url: "https://...",
          author: "Smith et al.",
          abstract: "Brief summary",
          citationCount: 1234,
          credibilityTier: "peer-reviewed"
        }
      ],
      reviewAspect: "factualError"|"missingContext"|"sourceProblem"|"mediaIssue"
    }
  ],
  similarity: {
    analysis: "Semantic similarity is high (82%)...",
    lengthAnalysis: "Grokipedia is 5% longer than Wikipedia...",
    structuralComparison: "Section organization matches closely..."
  }
}
```

**OpenAI Structured Output** enforces this schema at API level (not post-processing).

### Stage 6: Create Knowledge Asset

**Schema Generation** (`src/utils/createKnowledgeAsset.ts`)

```typescript
createKnowledgeAsset({
  llmResponse,      // From Stage 5
  similarity,       // From Stage 2
  sourceVersions,   // From Stage 2
  grokipediaUrl,
  wikipediaUrl,
  articleTitle,
  metrics: { costUSD, tokenUsage }
})
```

**Process**:
1. Generate report IRI: `urn:dkg:bias-report:{uuid}`
2. Convert LLMResponse to Schema.org JSON-LD
3. Split public (summary) vs private (detailed reviews)
4. Calculate USDC pricing (cost × 2.0)
5. Add provenance (hashes, revision IDs)
6. Return `BiasReportKnowledgeAsset`

**Output**: See [Knowledge Asset Schema](./07-knowledge-asset-schema.md) for details.

---

## Agent Interaction Flow

```mermaid
sequenceDiagram
    participant Pipeline as runBiasDetection
    participant BD as Bias Detector Agent
    participant CR as Claim Researcher
    participant Scholar as Google Scholar API
    participant Web as Tavily Web Search
    participant Wiki as Wikidata SPARQL

    Pipeline->>BD: Analyze(grokArticle, wikiArticle, depth)
    BD->>BD: Read both articles
    BD->>BD: Identify claim 1 (contradiction)

    BD->>CR: research_claim(claim1, ...)
    CR->>CR: Classify: Scientific claim
    CR->>Scholar: Search for peer-reviewed evidence
    Scholar-->>CR: Papers + citations
    CR->>CR: Evaluate credibility
    CR-->>BD: ClaimResearchResponse (issue, confidence, sources)

    BD->>BD: Identify claim 2 (unsupported-addition)
    BD->>CR: research_claim(claim2, ...)
    CR->>CR: Classify: Recent event
    CR->>Web: Search news
    Web-->>CR: Articles
    CR-->>BD: ClaimResearchResponse

    BD->>BD: Identify claim 3 (encyclopedia fact)
    BD->>CR: research_claim(claim3, ...)
    CR->>CR: Classify: Factual claim
    CR->>Wiki: SPARQL query
    Wiki-->>CR: Structured data
    CR-->>BD: ClaimResearchResponse

    BD->>BD: Aggregate all findings
    BD-->>Pipeline: LLMResponse (structured)
```

---

## Evidence Hierarchy & Credibility

### Source Credibility Tiers

```mermaid
graph TB
    A[Evidence Source] --> B{Type?}

    B -->|Academic| C[Peer-Reviewed Paper]
    B -->|Academic| D[Systematic Review]
    B -->|Government| E[CDC/WHO Report]
    B -->|Academic| F[University Institution]
    B -->|Media| G[Major News Outlet]
    B -->|Research| H[Think Tank Study]
    B -->|Opinion| I[Blog/Editorial]

    C --> J[Credibility: 0.9]
    D --> K[Credibility: 0.95]
    E --> L[Credibility: 0.7]
    F --> M[Credibility: 0.65]
    G --> N[Credibility: 0.6]
    H --> O[Credibility: 0.4]
    I --> P[Credibility: 0.2]

    style C fill:#90EE90
    style D fill:#7FFF7F
    style E fill:#98FB98
    style F fill:#AFEEEE
    style G fill:#FFD700
    style H fill:#FFA500
    style I fill:#FF6347
```

### Confidence Calculation

```
Base Confidence = Average(source credibilities)

Adjustments:
- Multiple agreeing sources (3+): +0.1
- Conflicting sources: -0.2
- Recent publication (< 1 year): +0.05
- High citation count (500+): +0.05
- Low-quality source mix: Cap at 0.5

Final Confidence = clamp(adjusted, 0.0, 1.0)
```

**Examples**:
- 3 peer-reviewed papers agreeing: 0.9 + 0.1 = **1.0 confidence**
- 1 news article, 1 blog: (0.6 + 0.2) / 2 = **0.4 confidence**
- Government report + systematic review: (0.7 + 0.95) / 2 = **0.825 confidence**

---

## Tool Selection Decision Tree

```mermaid
graph TD
    A[Claim to Verify] --> B{Claim Type?}

    B -->|Scientific/Medical| C[Contains keywords:<br/>study, research, data, %]
    B -->|Factual| D[Contains numbers,<br/>dates, populations]
    B -->|Event-based| E[Recent, news,<br/>announcement, quote]

    C --> F[google_scholar_search]
    D --> G{Structured fact?}
    E --> H[web_search]

    G -->|Yes: Date, population, location| I[wikipedia_query]
    G -->|No: Complex claim| J[web_search fallback]

    F --> K[Result: Peer-reviewed papers]
    I --> L[Result: Wikidata triples]
    H --> M[Result: News articles]
    J --> N[Result: General sources]

    style F fill:#90EE90
    style I fill:#87CEEB
    style H fill:#FFD700
    style J fill:#FFA500
```

---

## Analysis Depth Configuration

**File**: `src/types/depth.ts`

| Depth | Max Claims | Tool Calls Per API | Estimated Time | Use Case |
|-------|------------|---------------------|----------------|----------|
| **low** | 5 | 1 | ~30 seconds | Quick scan, demos, testing |
| **medium** | 15 | 2 | ~90 seconds | Default analysis (balanced) |
| **high** | 25 | 3 | ~3 minutes | Comprehensive fact-check |

**Trade-offs**:
- **Low**: Catches obvious errors, misses nuanced bias
- **Medium**: Good coverage, reasonable cost
- **High**: Exhaustive, expensive (3x cost of low)

**Cost Breakdown** (Medium depth, typical article):
```
OpenAI GPT-4 (bias detector):     $0.15
OpenAI GPT-4o-mini (15 claims):   $0.05
OpenAI embeddings:                $0.01
SERPAPI (2 calls):                $0.02
Tavily (2 calls):                 $0.02
Wikipedia API:                     Free
────────────────────────────────────
Total:                            ~$0.25
Private access fee (2x):          ~$0.50 USDC
```

---

## Progress Tracking

**MCP Progress Notifications** (`src/pipeline/runBiasDetection.ts`)

```typescript
progressReporter.update({
  stage: "loading_articles" | "calculating_similarity" | "researching_claims" | "analyzing" | "complete",
  progressPercent: 0-100,
  message: "Stage description",
  data: { costUsd, costTrac }
});
```

**Stages**:
1. `loading_articles` (0-20%): Fetching and converting HTML
2. `calculating_similarity` (20-30%): Embeddings and metrics
3. `researching_claims` (30-80%): Multi-agent fact-checking
4. `analyzing` (80-95%): Structuring results
5. `complete` (100%): Knowledge asset created

**Why Progress Tracking?**
- Users see real-time updates (not black box)
- Helps debug where pipeline stalls
- Shows cost accumulation live
- Improves UX for long-running analyses

---

## Critical Design Patterns

### 1. Verbatim Quote Extraction

**Why**: Enables UI to highlight exact text in Grokipedia

```typescript
claimReviewed: "Climate scientists disagree on human-caused warming"
// Not: "The article claims there's disagreement among scientists"
```

Users can Ctrl+F to find the claim in original article.

### 2. Section Awareness

**Why**: Context matters for interpretation

```typescript
articleSection: "Introduction" | "History" | "Controversy" | ...
```

A claim in "Controversy" section is different from one in "Scientific Consensus".

### 3. Divergence Classification

**Why**: Different issues require different responses

- **contradiction**: Requires fact-checking (Scholar/web search)
- **unsupported-addition**: Check if claim exists elsewhere (Scholar)
- **omitted-context**: Verify Wikipedia's context is legitimate (Scholar)
- **framing-difference**: Subjective analysis (less fact-checking needed)

### 4. Tool Call Limits

**Why**: Prevents runaway costs

```
Medium depth: 2 calls per tool per claim
- If Scholar search 1 fails → Try Scholar search 2
- If still no results → Fallback to web search
- Max 2 web searches
```

Without limits, agent might make 50+ API calls for a single claim.

---

## File References

- **Pipeline**: `src/pipeline/runBiasDetection.ts`
- **Bias Detector**: `src/agents/bias-detector/agent.ts`
- **Claim Researcher**: `src/agents/claim-researcher/agent.ts`
- **Tools**: `src/agents/claim-researcher/tools/`
- **Schemas**: `src/agents/bias-detector/llm-schema.ts`, `src/agents/bias-detector/schema.ts`
- **Similarity**: `src/utils/similarity.ts`
- **Provenance**: `src/utils/hash.ts`
- **Knowledge Asset**: `src/utils/createKnowledgeAsset.ts`

---

## Summary

The bias detection pipeline delivers:
- **Automated fact-checking**: Multi-agent verification with specialized tools
- **Evidence-based scoring**: Credibility hierarchy ensures source quality
- **Provenance tracking**: SHA-256 + revision IDs enable re-verification
- **Configurable depth**: Balance cost/thoroughness for different use cases
- **Transparent progress**: Real-time updates show what's happening

**Next**: See [DKG Integration](./04-dkg-integration.md) for how reports are published.
