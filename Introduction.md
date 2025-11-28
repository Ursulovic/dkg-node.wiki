# Introduction to BiasLens

## What is BiasLens?

BiasLens is a **DKG plugin for detecting and documenting bias in AI-generated encyclopedia content**. Built for the OriginTrail Decentralized Knowledge Graph, it systematically compares Grokipedia articles against Wikipedia baselines to identify factual errors, missing context, biased framing, and source quality issues.

Unlike manual fact-checking or simple text comparison, BiasLens uses a sophisticated multi-agent AI system with access to peer-reviewed research (Google Scholar), recent news (web search), and structured knowledge (Wikidata) to verify claims and assess credibility.

## Why BiasLens Matters

**The Challenge:**
Grokipedia, xAI's AI-generated encyclopedia, contains over 885,000 articles—many adapted from Wikipedia under Creative Commons licensing. On non-controversial topics, content often replicates Wikipedia near-verbatim. But on politically charged or scientifically complex subjects (climate change, healthcare, social issues), Grokipedia can insert conservative-leaning viewpoints, omit scientific consensus, or cite lower-quality sources.

**The Problem:**
As AI-generated encyclopedias proliferate, users and AI agents consuming this content have no easy way to:
- Verify factual accuracy
- Detect systematic bias
- Understand what context has been omitted
- Trust the credibility of sources cited

**BiasLens Solution:**
Create a **verifiable, community-driven trust layer** on the Decentralized Knowledge Graph where every bias report is:
- **Provenance-tracked**: Every report references exact Wikipedia revision IDs and content hashes, enabling re-verification
- **Evidence-based**: Claims are fact-checked against peer-reviewed papers, major news outlets, and authoritative databases
- **Community-validated**: Users stake TRAC tokens to upvote/downvote reports, creating credibility scores
- **AI-accessible**: MCP (Model Context Protocol) tools let AI agents query the DKG for verified context before answering questions

## The Grokipedia vs Wikipedia Challenge

This project addresses the hackathon challenge: **"Content Comparison and Trust Annotation"**

Given a set of topics (published as Knowledge Assets on the OriginTrail DKG), participants must:
1. Retrieve content from both Grokipedia and Wikipedia
2. Analyze content similarity across modalities (text, media)
3. Identify discrepancies (factual errors, hallucinations, bias)
4. Create structured Community Notes
5. Publish findings to the DKG with trust metrics
6. Enable AI agents to use this verified context via MCP
7. Implement micropayment access (x402 protocol)

**BiasLens delivers a complete implementation of all seven objectives.**

## Key Innovations

### 1. Multi-Agent Fact-Checking Architecture

BiasLens doesn't just compare text similarity—it **verifies claims** using specialized tools:

```
Bias Detector Agent (GPT-4)
├─ Identifies suspicious claims in Grokipedia
└─ Delegates to Claim Researcher Agent (GPT-4o-mini)
   ├─ google_scholar_search → Peer-reviewed papers
   ├─ web_search → Recent news, events, quotes
   └─ wikipedia_query → Structured encyclopedia facts
```

### 2. Evidence Hierarchy & Credibility Scoring

Not all sources are equal. BiasLens uses a credibility tier system:

**peer-reviewed** (0.9) → **systematic-review** (0.85) → **government** (0.7) → **academic-institution** (0.65) → **major-news-outlet** (0.6) → **think-tank** (0.4) → **blog-opinion** (0.2)

This prevents "citation inflation" where news articles about research are mistaken for primary evidence.

### 3. Decentralized Provenance

Every bias report includes:
- **SHA-256 hashes** of both Grokipedia and Wikipedia HTML (at access time)
- **Wikipedia revision ID** from the MediaWiki API (exact version)
- **Timestamp** for both sources (ensures consistency)

This creates an **audit trail**—anyone can re-verify findings against the exact page versions months or years later.

### 4. Public/Private Knowledge Asset Design

BiasLens splits data strategically:

**Public (Free, Replicated on DKG)**:
- Bias summary and rating (1-5)
- Key patterns detected
- Negative notes count
- Grokipedia and Wikipedia URLs
- Pricing info for detailed access

**Private (Paid via x402, Stored Locally)**:
- Detailed claim-by-claim reviews
- Full source citations with abstracts
- Similarity analysis metrics
- Section-level issue mapping

This enables **free discovery** (users can find relevant reports) while **monetizing detailed analysis** to sustain the service.

### 5. Community Trust Layer

Integration with the **BiasLensReputation** smart contract (NeuroWeb Testnet):
- Users upvote/downvote reports by staking TRAC tokens
- Credibility scores calculated (0-100%)
- Net reputation (positive = trusted, negative = disputed)
- Economic incentives align quality reporting

### 6. AI Agent Integration via MCP

BiasLens exposes **8 tools** through the Model Context Protocol:
- `research-topic`: Find Grokipedia/Wikipedia URL pairs
- `detect-bias`: Run complete bias analysis
- `save-bias-report`: Publish to DKG as Knowledge Asset
- `list-bias-reports`: View session reports
- `get-bias-report`: Retrieve by IRI or UAL
- `get-knowledge-asset-reputation`: Check community trust score
- `upvote-bias-report` / `downvote-bias-report`: Community voting
- `query-dkg`: Natural language SPARQL queries on the DKG

AI systems (like Claude, GPT-4, or custom agents) can **self-correct** by querying BiasLens reports before responding to user questions about controversial topics.

## High-Level Architecture

```mermaid
graph TB
    subgraph "Input"
        A[Grokipedia URL]
        B[Wikipedia URL]
    end

    subgraph "BiasLens Plugin"
        C[Document Loaders]
        D[Similarity Analysis]
        E[Bias Detector Agent]
        F[Claim Researcher Agent]
        G[Knowledge Asset Creation]
    end

    subgraph "External Services"
        H[OpenAI GPT-4]
        I[Google Scholar API]
        J[Tavily Web Search]
        K[Wikidata SPARQL]
    end

    subgraph "DKG Infrastructure"
        L[OriginTrail DKG]
        M[NeuroWeb Testnet]
        N[BiasLensReputation Contract]
    end

    subgraph "Consumers"
        O[AI Agents via MCP]
        P[HTTP REST API]
        Q[DKG Explorer]
    end

    A --> C
    B --> C
    C --> D
    D --> E
    E --> F
    F --> H
    F --> I
    F --> J
    F --> K
    E --> G
    G --> L
    L --> M
    L --> N
    L --> O
    L --> P
    L --> Q
```

## Problem-Solution Flow

```mermaid
graph LR
    subgraph "Problem"
        P1[AI Encyclopedia<br/>885,000 articles]
        P2[Potential Bias<br/>Factual Errors<br/>Missing Context]
        P3[No Verification<br/>Layer]
    end

    subgraph "BiasLens Solution"
        S1[Automated<br/>Fact-Checking]
        S2[Evidence<br/>Hierarchy]
        S3[DKG<br/>Publishing]
        S4[Community<br/>Validation]
    end

    subgraph "Impact"
        I1[Trusted Context<br/>for AI Agents]
        I2[Transparent<br/>Provenance]
        I3[Self-Correcting<br/>Knowledge]
    end

    P1 --> P2
    P2 --> P3
    P3 --> S1
    S1 --> S2
    S2 --> S3
    S3 --> S4
    S4 --> I1
    I1 --> I2
    I2 --> I3
```

## Quick Start for Judges

### Prerequisites

```bash
# Required API keys (set in environment)
OPENAI_API_KEY=your_openai_key
SERPAPI_API_KEY=your_serpapi_key
TAVILY_API_KEY=your_tavily_key

# Optional: LangSmith tracing
LANGSMITH_TRACING=true
LANGSMITH_API_KEY=your_langsmith_key
```

### Installation

```bash
# From dkg-node root
npm install

# Build plugin
cd packages/plugin-bias-lens
npm run build
```

### Running Bias Detection

**Option 1: Via MCP Tools (Claude Code, AI Agents)**

```typescript
// Tool: detect-bias
{
  "grokipediaUrl": "https://grokipedia.com/page/Climate_change",
  "wikipediaUrl": "https://en.wikipedia.org/wiki/Climate_change",
  "depth": "medium"  // low | medium | high
}
```

**Option 2: Via HTTP REST API**

```bash
curl -X GET "http://localhost:8900/detect-bias?grokipediaUrl=https://grokipedia.com/page/Climate_change&wikipediaUrl=https://en.wikipedia.org/wiki/Climate_change&depth=medium"
```

### Publishing to DKG

```typescript
// Tool: save-bias-report
{
  "reportId": "uuid-from-detection"
}
// Returns: { ual: "did:dkg:otp:20430/0x.../12345", explorerUrl: "..." }
```

### Community Voting

```typescript
// Tool: upvote-bias-report
{
  "ual": "did:dkg:otp:20430/0x.../12345",
  "amount": "1.0"  // TRAC tokens to stake
}
```

### Querying the DKG

```typescript
// Tool: query-dkg
{
  "query": "Find all bias reports about climate change sorted by date"
}
// Returns: SPARQL results with report details
```

## What's Next?

For detailed technical documentation:
- **[Architecture](./02-architecture.md)** - System design, tools, loaders, agents
- **[Bias Detection Pipeline](./03-bias-detection-pipeline.md)** - How claims are identified and verified
- **[DKG Integration](./04-dkg-integration.md)** - Knowledge Assets, UALs, provenance
- **[Community Trust](./05-community-trust.md)** - Reputation system and voting
- **[Hackathon Challenge](./06-hackathon-challenge.md)** - Direct mapping to all objectives
- **[Knowledge Asset Schema](./07-knowledge-asset-schema.md)** - JSON-LD structure explained
- **[File Reference](./08-file-reference.md)** - Codebase navigation guide

## Project Status

**✅ Complete**:
- All 7 hackathon challenge objectives implemented
- 8 MCP tools + HTTP REST endpoints
- Multi-agent fact-checking with 3 specialized tools
- DKG publishing with provenance tracking
- Smart contract integration for reputation
- x402 monetization with USDC pricing
- Natural language DKG queries (33 SPARQL examples)

**🚧 Future Enhancements**:
- Batch processing for multiple articles
- UI for browsing reports (currently via DKG Explorer)
- Automated Grokipedia monitoring and alerts
- Multi-language support beyond English
- Video/image content verification (currently text-focused)

---

**Team**: BiasLens
**License**: See repository root
**Contact**: Via GitHub issues or hackathon Discord channel
