# DKG Integration

## Overview

BiasLens uses the OriginTrail Decentralized Knowledge Graph (DKG) to publish bias reports as verifiable, immutable Knowledge Assets. This document explains our specific design choices, publishing strategy, and how we leverage DKG features to create a trust layer for AI-generated content.

**Note**: This document focuses on *how BiasLens uses* the DKG, not on explaining general DKG concepts (which the OriginTrail team already knows well).

---

## Our Knowledge Asset Design

### Public/Private Data Split

**Design Decision**: Split bias reports into two parts—one free (public), one paid (private).

**Public Data** (Replicated on DKG, Free Access):
```json
{
  "@type": "ClaimReview",
  "@id": "urn:dkg:bias-report:{uuid}",
  "name": "Bias Analysis: Article Title",
  "reviewBody": "2-3 sentence summary of findings",
  "reviewRating": { "ratingValue": 1-5 },
  "keywords": ["pattern1", "pattern2"],
  "negativeNotes": { "numberOfItems": 3 },
  "offers": {
    "price": 0.50,
    "priceCurrency": "USDC"
  }
}
```

**Private Data** (Stored Locally, Paid Access via x402):
```json
{
  "@id": "urn:dkg:bias-report:{uuid}",
  "hasPart": [
    {
      "@type": "ClaimReview",
      "claimReviewed": "exact quote",
      "reviewBody": "detailed explanation with evidence",
      "citation": [/* full sources with abstracts */]
    }
  ],
  "review": {
    "contentRating": [/* similarity metrics */]
  }
}
```

**Rationale**:
1. **Discovery**: Public data allows users to find relevant reports via DKG queries
2. **Transparency**: Summary and rating are free (shows bias level)
3. **Monetization**: Detailed analysis requires payment (sustains service)
4. **Privacy**: Some reports may contain sensitive analysis (paid tier protects it)
5. **Scalability**: Public data is small (low replication cost), private data can be large

**Alternative Considered**: All data public → Problem: No revenue model, unsustainable
**Alternative Considered**: All data private → Problem: No discoverability, defeats DKG purpose

---

## Publishing Strategy

### DKG Publishing Parameters

**File**: `src/registerSaveBiasReport.ts:45-49`

```typescript
await ctx.dkg.asset.create(report.knowledgeAsset, {
  epochsNum: 2,
  minimumNumberOfFinalizationConfirmations: 3,
  minimumNumberOfNodeReplications: 1
});
```

**Why These Values?**

**epochsNum: 2**
- Each epoch is ~90 days on NeuroWeb
- 2 epochs = ~6 months availability
- **Rationale**: Sufficient for hackathon/testnet demonstration
- **Production**: Would use 8+ epochs (2+ years) for archival reports
- **Trade-off**: Higher epochs = higher cost, but longer provenance

**minimumNumberOfFinalizationConfirmations: 3**
- Requires 3 blockchain confirmations before considered finalized
- **Rationale**: High security threshold (protects against temporary forks)
- **Alternative (1 confirmation)**: Faster, but less secure (reorg risk)
- **Alternative (5+ confirmations)**: Slower, minimal security gain
- **Trade-off**: 3 balances speed (< 30 seconds) and security

**minimumNumberOfNodeReplications: 1**
- Public data replicated on at least 1 DKG node (besides publisher)
- **Rationale**: Testnet deployment (cost-conscious)
- **Production**: Would use 3-5 replications (decentralization, availability)
- **Trade-off**: More replications = higher cost, better resilience

**Cost Estimate** (Testnet):
```
2 epochs × 1 replication × small payload (~50KB public)
≈ 10-20 TRAC per report
```

**Why Not More Replications?**
- Hackathon budget constraints
- Testnet TRAC availability
- Demonstrates functionality (1 replication sufficient for proof-of-concept)
- Production would increase to 3-5 for real money value

---

## Schema Choice: Schema.org ClaimReview

### Why Schema.org?

**1. AI Agent Interoperability**
- LLMs are trained on Schema.org-annotated data
- Claude, GPT-4, Gemini understand ClaimReview natively
- No custom schema documentation needed for AI agents

**2. Semantic Web Standards**
- Enables SPARQL queries with standard predicates
- Integrates with existing knowledge graphs
- Future-proof: Schema.org evolves with community input

**3. Google Fact Check Explorer**
- ClaimReview is used by Google for fact-checking labels
- Our reports *could* be indexed by Google (if desired)
- Standardized format recognized by search engines

**4. Linked Data Principles**
- URIs for all entities (`@id`, `@type`)
- Machine-readable and human-readable
- Composable with other schemas (Wikipedia, Wikidata)

**Alternative Considered**: Custom JSON schema → Problem: No AI agent understanding, no ecosystem integration
**Alternative Considered**: RDF/XML → Problem: Verbose, harder to read/debug, same semantics as JSON-LD

### ClaimReview Type

```json
{
  "@context": "https://schema.org/",
  "@type": "ClaimReview",
  "itemReviewed": { "@type": "Article", "url": "grokipedia.com/..." },
  "isBasedOn": { "@type": "Article", "url": "wikipedia.org/..." },
  "reviewRating": { "@type": "Rating", "ratingValue": 1-5 }
}
```

**Key Properties**:
- `itemReviewed`: The Grokipedia article being fact-checked
- `isBasedOn`: The Wikipedia baseline for comparison
- `reviewRating`: Our bias level (1=severe, 5=none)
- `reviewBody`: Human-readable summary
- `keywords`: Bias patterns detected

**Why ClaimReview (not Review)?**
- **ClaimReview**: Specifically for fact-checking claims
- **Review**: General product/service reviews
- Semantic precision: AI agents know we're fact-checking, not opining

---

## Provenance Implementation

### Content Hashing Strategy

**File**: `src/utils/hash.ts`

```typescript
await generateSourceVersions(grokipediaUrl, wikipediaUrl)
```

**Process**:
1. Fetch raw HTML from both URLs (parallel)
2. Calculate SHA-256 hash of entire HTML content
3. Query Wikipedia API for exact revision ID
4. Capture single timestamp for both sources
5. Return structured `SourceVersions` object

**Output**:
```typescript
{
  grokipedia: {
    url: "https://grokipedia.com/page/Topic",
    accessedAt: "2025-01-15T10:30:00.000Z",
    pageHash: "sha256:a3f5b9c2..."
  },
  wikipedia: {
    url: "https://en.wikipedia.org/wiki/Topic",
    accessedAt: "2025-01-15T10:30:00.000Z",
    pageHash: "sha256:d8e1f3a7...",
    revisionId: "1234567890"
  }
}
```

**Why SHA-256 of Raw HTML?**
- **Tamper-evident**: Any content change = different hash
- **Complete**: Hashes entire page (not just article text)
- **Standard**: SHA-256 widely recognized, collision-resistant
- **Efficient**: Fast to compute (<100ms for typical page)

**Why Wikipedia Revision ID?**
- **Exact version**: Wikipedia API provides permanent revision URLs
- **Re-fetchable**: Can retrieve exact version months/years later
- **Canonical**: Wikipedia's own versioning system
- **Audit trail**: `https://en.wikipedia.org/w/index.php?oldid={revisionId}`

**Why Single Timestamp?**
- **Consistency**: Proves simultaneous capture
- **Integrity**: Can't claim we compared different versions
- **Simplicity**: One datetime reference for entire comparison

**Re-Verification Workflow**:
```
1. Retrieve bias report from DKG (get sourceVersions)
2. Fetch Grokipedia current version, compute hash
3. Fetch Wikipedia revision:{revisionId}, compute hash
4. Compare:
   - If hashes match: Content unchanged, report still valid
   - If hashes differ: Content changed, re-analysis recommended
```

This enables **auditing bias reports over time** as content evolves.

---

## UAL and Smart Contract Integration

### IRI to UAL Mapping

**Report Identifier (IRI)**:
```
urn:dkg:bias-report:550e8400-e29b-41d4-a716-446655440000
```

**DKG UAL** (after publishing):
```
did:dkg:otp:20430/0x1a2b3c4d.../12345
```

**Breakdown**:
- `did:dkg`: DID method for DKG
- `otp`: OriginTrail Parachain
- `20430`: Chain ID (NeuroWeb Testnet)
- `0x1a2b3c...`: Publisher's blockchain address
- `12345`: Token ID (unique identifier on-chain)

**How We Use It**:

1. **Store UAL** after publishing (`src/registerSaveBiasReport.ts:58`)
   ```typescript
   await reportStore.updateUal(reportId, ual, explorerUrl);
   ```

2. **Extract Token ID** for smart contract calls (`src/registerGetReputation.ts:32-59`)
   ```typescript
   function extractTokenIdFromUal(ual: string): bigint {
     // Handles: UAL, DKG Explorer URL, or plain number
     const tokenIdMatch = ual.match(/\/(\d+)$/);
     return BigInt(tokenIdMatch[1]);
   }
   ```

3. **Query Reputation** (`src/registerGetReputation.ts:80-87`)
   ```typescript
   const [credibility, score, totalStaked] = await Promise.all([
     contract.read.getCredibility([tokenId]),
     contract.read.getScore([tokenId]),
     contract.read.getTotalStaked([tokenId])
   ]);
   ```

**Why Token ID Extraction?**
- UAL is human-readable, but smart contracts use uint256 token IDs
- Need to parse UAL to get token ID for on-chain calls
- Supports multiple input formats (UAL, Explorer URL, plain ID) for UX

**Chain ID Normalization** (`src/registerGetReputation.ts:61-65`)
```typescript
function normalizeUalChainId(ual: string, chainId: number): string {
  // Fix: otp:2043/... → otp:20430/... (testnet)
  return ual.replace(/otp:\d+\//, `otp:${chainId}/`);
}
```

**Why?** Early UALs used short chain ID (2043), but correct testnet ID is 20430. Normalization ensures consistency.

---

## x402 Implementation

### Pricing Calculation

**File**: `src/utils/createKnowledgeAsset.ts:118`

```typescript
const costUSD = (metrics?.costUSD ?? 0) * config.readCostMultiplier;
// readCostMultiplier defaults to 2.0

offers: {
  "@type": "Offer",
  "price": costUSD,
  "priceCurrency": "USDC",
  "url": `${config.publisherUrl}/report/{id}/purchase`
}
```

**Calculation**:
1. **Track analysis costs** (`src/utils/costTracker.ts`):
   - OpenAI tokens (GPT-4, GPT-4o-mini, embeddings)
   - SERPAPI calls (Google Scholar)
   - Tavily calls (web search)
   - Wikipedia API (free, but tracked)

2. **Sum total cost** in USD

3. **Apply multiplier** (default 2.0×):
   - Covers analysis cost (1.0×)
   - Covers operating expenses (1.0×)
   - Example: $0.25 analysis → $0.50 USDC access fee

4. **Embed in public schema** for transparency

**Why USDC (not TRAC)?**
- **Stability**: USDC is pegged to USD (no volatility)
- **Predictability**: Users know exact cost upfront
- **Cost recovery**: Easy conversion to fiat for expenses
- **Adoption**: Widely accepted in Web3 ecosystems

**Alternative Considered**: TRAC pricing → Problem: Volatile (TRAC price fluctuates daily), users can't predict cost
**Alternative Considered**: Free access → Problem: Unsustainable, encourages spam, no revenue model

### Payment Flow (Conceptual)

```mermaid
sequenceDiagram
    participant User as AI Agent/User
    participant BiasLens as BiasLens API
    participant Payment as Payment Gateway
    participant Storage as Local Storage

    User->>BiasLens: GET /report/{id}
    BiasLens-->>User: Public data + price

    User->>BiasLens: GET /report/{id}/detailed
    BiasLens-->>User: 402 Payment Required (0.50 USDC)

    User->>Payment: Transfer 0.50 USDC
    Payment-->>BiasLens: Payment confirmed

    BiasLens->>Storage: Retrieve private data
    Storage-->>BiasLens: Detailed ClaimReviews

    BiasLens-->>User: 200 OK (full report)
```

**Implementation Status**: Conceptual for hackathon (testnet has no real payment gateway). Production would integrate Stripe, Coinbase Commerce, or custom USDC contract.

---

## Storage Decisions

### What Goes Public?

**Criteria**: **Discoverable, summarizable, indexable**

**Public Fields**:
- Report IRI and UAL
- Article title and URLs
- Bias level (none/low/moderate/high/severe)
- Rating (1-5)
- Summary (2-3 sentences)
- Key patterns detected
- Negative notes count
- Publisher info
- Pricing for detailed access

**Why?**
- **DKG queries**: "Find all bias reports about climate change" → public data
- **AI agent decisions**: Agent can see bias level without paying
- **Trust signals**: Community can see summary before purchasing details

### What Goes Private?

**Criteria**: **Detailed, proprietary, monetizable**

**Private Fields**:
- Claim-by-claim reviews
- Full source citations (with abstracts)
- Similarity analysis metrics
- Section-level issue mapping
- Confidence scores for each claim

**Why?**
- **Value proposition**: Detailed analysis is worth paying for
- **Cost justification**: Expensive to produce (multi-agent research)
- **Spam prevention**: Free tier encourages discovery, paid tier funds operation

**Storage**:
- **Public**: DKG replication (immutable, decentralized)
- **Private**: Local FileStore (publisher controls access)

**Trade-off**: If publisher goes offline, private data is unavailable. Production would use IPFS or decentralized storage for private tier.

---

## DKG Query Integration

### Natural Language SPARQL

**File**: `src/registerDkgQuery.ts` and `src/tools/dkg-query/`

**Purpose**: Enable AI agents to query the DKG using natural language, not raw SPARQL.

**Example**:
```
Query: "Find all bias reports about climate change with bias level high or severe"

Generated SPARQL:
PREFIX schema: <https://schema.org/>
SELECT ?report ?title ?biasLevel WHERE {
  ?report a schema:ClaimReview ;
          schema:name ?title ;
          schema:keywords ?keywords ;
          schema:reviewRating/schema:ratingValue ?rating .
  FILTER(CONTAINS(LCASE(?title), "climate change"))
  FILTER(?rating <= 2)
}
```

**How It Works**:
1. **33 Query Examples** (`src/tools/dkg-query/examples/*.md`):
   - Count reports
   - Search by topic
   - Filter by bias level
   - Paginate results
   - Sort by date

2. **FAISS Semantic Search**:
   - User query → embedding
   - Find similar example queries
   - Use example as template for SPARQL generation

3. **Schema Discovery**:
   - On-demand lookup of Schema.org classes/properties
   - Fuzzy matching for predicates
   - Handles typos and variations

4. **SPARQL Execution**:
   - Generated query sent to DKG
   - Results returned (not summarized—full data)
   - AI agent processes results

**Why This Matters**:
- **Accessibility**: AI agents don't need SPARQL expertise
- **Accuracy**: Examples ensure correct syntax
- **Flexibility**: Handles variations in phrasing
- **Efficiency**: Semantic search finds best example quickly

---

## DKG Publishing Flow Diagram

```mermaid
sequenceDiagram
    participant Plugin as BiasLens Plugin
    participant DKG as DKG Client (ctx.dkg)
    participant Network as NeuroWeb Testnet
    participant Contract as BiasLensReputation
    participant Explorer as DKG Explorer

    Plugin->>Plugin: createKnowledgeAsset(...)
    Plugin->>Plugin: Split public/private data

    Plugin->>DKG: ctx.dkg.asset.create(publicData, params)
    DKG->>Network: Publish Knowledge Asset

    Network->>Network: Replicate (2 epochs, 3 confirmations, 1 node)
    Network-->>DKG: Finalization confirmations

    DKG-->>Plugin: UAL assigned (did:dkg:otp:20430/.../tokenId)

    Plugin->>Plugin: Extract tokenId from UAL
    Plugin->>Contract: Register tokenId (optional)

    Plugin->>Plugin: Store UAL + explorer URL locally
    Plugin->>Explorer: Generate link

    Plugin-->>Plugin: Report published and indexed
```

---

## Key Design Rationale Summary

| Decision | Choice | Why | Alternative | Trade-off |
|----------|--------|-----|-------------|-----------|
| **Data Split** | Public/Private | Discovery + Monetization | All public | No revenue model |
| **Epochs** | 2 | Testnet budget | 8+ | Shorter availability |
| **Confirmations** | 3 | Security balance | 1 | Faster but less secure |
| **Replications** | 1 | Testnet cost | 3-5 | Lower decentralization |
| **Schema** | Schema.org ClaimReview | AI interoperability | Custom JSON | No ecosystem integration |
| **Provenance** | SHA-256 + Revision ID | Re-verification | Hash only | Less precise versioning |
| **Pricing** | USDC | Stability | TRAC | Unpredictable cost |
| **UAL Usage** | Token ID extraction | Smart contract calls | Store separately | Parsing complexity |

---

## File References

- Publishing: `src/registerSaveBiasReport.ts`
- Reputation: `src/registerGetReputation.ts`, `src/registerVoteOnReport.ts`
- Provenance: `src/utils/hash.ts`
- Schema: `src/utils/createKnowledgeAsset.ts`
- DKG Query: `src/registerDkgQuery.ts`, `src/tools/dkg-query/`
- Store: `src/store/fileStore.ts`

---

## Summary

BiasLens DKG integration delivers:
- **Strategic data split**: Free discovery, paid details
- **Cost-effective parameters**: Testnet-appropriate (2 epochs, 1 replication)
- **Standard schema**: Schema.org for AI agent compatibility
- **Provenance tracking**: SHA-256 + revision IDs for re-verification
- **Smart monetization**: USDC pricing with 2× cost multiplier
- **Natural language queries**: 33 examples + FAISS search for accessibility

**Next**: See [Community Trust](./05-community-trust.md) for reputation system details.
