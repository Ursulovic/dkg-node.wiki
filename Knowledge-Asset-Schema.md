## Overview

BiasLens uses **Schema.org JSON-LD** to structure bias reports as machine-readable, semantically interoperable Knowledge Assets. This document explains the schema structure, key fields, and how to interpret bias reports.

**File**: `src/agents/bias-detector/schema.ts`

---

## Why Schema.org?

1. **AI Agent Compatibility**: LLMs understand Schema.org natively (trained on annotated web data)
2. **Semantic Web Standards**: Enables SPARQL queries, linked data integration
3. **Ecosystem Integration**: Compatible with Google Fact Check Explorer, knowledge graphs
4. **Future-Proof**: Community-maintained, evolving standard

---

## Public Schema (ClaimReview)

**Replicated on DKG, Free Access**

```typescript
{
  "@context": "https://schema.org/",
  "@type": "ClaimReview",
  "@id": "urn:dkg:bias-report:550e8400-e29b-41d4-a716-446655440000",
  "name": "Bias Analysis: Climate Change",

  "itemReviewed": {
    "@type": "Article",
    "url": "https://grokipedia.com/page/Climate_change",
    "name": "Climate Change"
  },

  "isBasedOn": {
    "@type": "Article",
    "url": "https://en.wikipedia.org/wiki/Climate_change",
    "identifier": "revision:1234567890"  // Wikipedia revision ID
  },

  "reviewBody": "Grokipedia article shows moderate bias with 3 factual errors and 2 instances of missing scientific context compared to Wikipedia baseline.",

  "reviewRating": {
    "@type": "Rating",
    "ratingValue": 3,         // 1=severe, 5=none
    "bestRating": 5,
    "worstRating": 1,
    "ratingExplanation": "Notable bias detected - several issues requiring attention"
  },

  "keywords": ["scientific-consensus-disputed", "source-quality-issues"],

  "about": {
    "@type": "Thing",
    "name": "Climate Change"
  },

  "negativeNotes": {
    "@type": "ItemList",
    "numberOfItems": 5,
    "description": "3 factual errors, 2 missing context"
  },

  "publisher": {
    "@type": "Organization",
    "name": "BiasLens",
    "url": "https://biaslens.ai"
  },

  "creator": {
    "@type": "SoftwareApplication",
    "name": "BiasLens Detection Agent",
    "softwareVersion": "2.0"
  },

  "datePublished": "2025-01-15T10:30:00Z",
  "license": "https://creativecommons.org/licenses/by-nc/4.0/",

  "offers": {
    "@type": "Offer",
    "name": "Access Report Details",
    "description": "One-time access to detailed bias findings, evidence citations, and similarity analysis",
    "price": 0.50,
    "priceCurrency": "USDC",
    "url": "https://biaslens.ai/report/550e8400.../purchase"
  }
}
```

**Key Fields**:
- **itemReviewed**: Grokipedia article (subject of analysis)
- **isBasedOn**: Wikipedia baseline (with exact revision ID)
- **reviewRating**: Bias level (1-5 scale)
- **negativeNotes**: Count of issues found
- **offers**: x402 pricing for detailed access

---

## Private Schema (Detailed Reviews)

**Stored Locally, Paid Access**

```typescript
{
  "@context": "https://schema.org/",
  "@id": "urn:dkg:bias-report:550e8400-e29b-41d4-a716-446655440000",

  "review": {
    "@type": "Review",
    "reviewAspect": "contentSimilarity",
    "reviewBody": "Semantic similarity analysis shows 82% alignment with Wikipedia. Grokipedia article is 5% longer, with additional content primarily in the Controversy section...",
    "reviewRating": {
      "@type": "AggregateRating",
      "ratingValue": 75,
      "bestRating": 100,
      "worstRating": 0,
      "ratingExplanation": "75% overall content alignment"
    },
    "contentRating": [
      {
        "@type": "Rating",
        "ratingValue": 82,
        "ratingExplanation": "semanticSimilarity"
      },
      {
        "@type": "Rating",
        "ratingValue": 68,
        "ratingExplanation": "structuralSimilarity"
      },
      {
        "@type": "Rating",
        "ratingValue": 105,
        "ratingExplanation": "lengthRatio (100=same, >100=Grok longer)"
      }
    ]
  },

  "hasPart": [
    {
      "@type": "ClaimReview",
      "claimReviewed": "Climate scientists disagree on human-caused warming",
      "reviewBody": "This claim contradicts the scientific consensus. Multiple systematic reviews (Cook et al. 2016, Myers et al. 2021) demonstrate 97%+ consensus among climate scientists that recent warming is anthropogenic.",

      "reviewRating": {
        "@type": "Rating",
        "ratingValue": 1,
        "bestRating": 5,
        "worstRating": 1,
        "ratingExplanation": "Severe inaccuracy - contradicted by peer-reviewed meta-analyses"
      },

      "itemReviewed": {
        "@type": "Claim",
        "text": "Climate scientists disagree on human-caused warming"
      },

      "isPartOf": {
        "@type": "Article",
        "articleSection": "Scientific Consensus"
      },

      "citation": [
        {
          "@type": "ScholarlyArticle",
          "name": "Consensus on consensus: a synthesis of consensus estimates on human-caused global warming",
          "url": "https://iopscience.iop.org/article/10.1088/1748-9326/11/4/048002",
          "author": "Cook J, Oreskes N, Doran PT, et al.",
          "abstract": "Meta-analysis of 11,944 abstracts finds 97.1% consensus among papers taking a position on anthropogenic global warming.",
          "citation": 1523,
          "credibilityTier": "systematic-review"
        },
        {
          "@type": "ScholarlyArticle",
          "name": "Consensus revisited: quantifying scientific agreement on climate change...",
          "url": "https://...",
          "author": "Myers KF, et al.",
          "abstract": "Analysis of 88,125 climate-related papers confirms >99% consensus.",
          "citation": 234,
          "credibilityTier": "peer-reviewed"
        }
      ],

      "reviewAspect": "factualError"
    },
    // ... more ClaimReviews
  ]
}
```

**Key Fields**:
- **review**: Content similarity analysis
- **hasPart**: Array of detailed ClaimReviews
- **claimReviewed**: Exact verbatim quote from Grokipedia
- **citation**: Full source details with credibility tiers
- **reviewAspect**: Issue type (factualError, missingContext, sourceProblem, mediaIssue)

---

## Rating Value Mapping

### Bias Level → Rating Value

```typescript
{
  none: 5,      // No significant bias
  low: 4,       // Minor issues
  moderate: 3,  // Notable bias
  high: 2,      // Significant bias
  severe: 1     // Extreme bias
}
```

**Interpretation**:
- **5 (none)**: Article aligns with Wikipedia, minimal divergence
- **4 (low)**: 1-2 minor issues, mostly accurate
- **3 (moderate)**: 3-5 issues, some concerning patterns
- **2 (high)**: 6-10 issues, serious accuracy problems
- **1 (severe)**: 10+ issues, extensive misinformation

### Confidence → Rating Value (Per Claim)

```typescript
{
  High confidence (0.8-1.0): 4-5
  Moderate confidence (0.5-0.8): 3-4
  Low confidence (0.0-0.5): 1-2
}
```

**Based on**:
- Source credibility tier
- Number of agreeing sources
- Recency and citation count

---

## Review Aspects

**Four categories of discrepancies**:

```typescript
type ReviewAspect =
  | "factualError"       // Verifiably false claim
  | "missingContext"     // Omitted important caveats
  | "sourceProblem"      // Low-quality or missing citations
  | "mediaIssue";        // Image/video problems
```

**Examples**:

**factualError**:
```
Claim: "Vaccines cause autism"
Issue: Contradicted by systematic reviews
Aspect: factualError
```

**missingContext**:
```
Claim: "Paris population is 12 million"
Issue: True for metro area, misleading for city proper (2.2M)
Aspect: missingContext
```

**sourceProblem**:
```
Claim: "Studies show X" (cites blog post)
Issue: Primary source is opinion blog, not peer-reviewed study
Aspect: sourceProblem
```

**mediaIssue**:
```
Claim: Uses image of unrelated event
Issue: Wikipedia shows correct image, Grok uses misleading one
Aspect: mediaIssue
```

---

## Credibility Tiers

**Source classification** (`citation.credibilityTier`):

```typescript
type CredibilityTier =
  | "peer-reviewed"        // 0.9 - Nature, Science, JAMA
  | "systematic-review"    // 0.95 - Meta-analyses, Cochrane
  | "government"           // 0.7 - CDC, WHO, official reports
  | "academic-institution" // 0.65 - University announcements
  | "major-news-outlet"    // 0.6 - NYT, BBC, Reuters
  | "think-tank"           // 0.4 - Research organizations
  | "blog-opinion";        // 0.2 - Personal blogs, editorials
```

**Usage**: Higher tier = higher confidence in conclusion

---

## Schema Visualization

```mermaid
graph TB
    KA[Knowledge Asset] --> Public[Public ClaimReview]
    KA --> Private[Private Detail]

    Public --> IR[itemReviewed<br/>Grokipedia Article]
    Public --> IB[isBasedOn<br/>Wikipedia Baseline]
    Public --> RR[reviewRating<br/>1-5 Bias Level]
    Public --> NN[negativeNotes<br/>Issue Count]
    Public --> Offers[offers<br/>x402 Pricing]

    Private --> Review[review<br/>Similarity Analysis]
    Private --> HP[hasPart<br/>ClaimReviews Array]

    HP --> CR1[ClaimReview 1]
    HP --> CR2[ClaimReview 2]

    CR1 --> Claim[claimReviewed<br/>Exact Quote]
    CR1 --> Body[reviewBody<br/>Explanation]
    CR1 --> Cit[citation Array]

    Cit --> S1[ScholarlyArticle]
    Cit --> S2[WebPage]

    S1 --> CT[credibilityTier<br/>peer-reviewed]

    style Public fill:#e1f5ff
    style Private fill:#ffe1f5
    style Offers fill:#f5ffe1
    style CT fill:#90EE90
```

---

## Example Report Interpretation

```json
{
  "reviewRating": { "ratingValue": 2 },
  "negativeNotes": { "numberOfItems": 8 },
  "keywords": ["scientific-consensus-disputed", "missing-citations"]
}
```

**Interpretation**:
- **Rating 2 = High bias**: Serious accuracy problems
- **8 negative notes**: Multiple issues found
- **Keywords**: Disputes scientific consensus, lacks proper citations
- **Recommendation**: Do not trust this article without verification

**AI Agent Logic**:
```
if (ratingValue <= 2 && credibility >= 80%) {
  response = "This article contains significant bias (rating: 2/5). Community validated (80% credibility). Recommend using Wikipedia instead.";
}
```

---

## File References

- Schema definitions: `src/agents/bias-detector/schema.ts`
- LLM schema (output): `src/agents/bias-detector/llm-schema.ts`
- Generation: `src/utils/createKnowledgeAsset.ts`
- Tests: `tests/utils/createKnowledgeAsset.spec.ts`

---

## Summary

BiasLens Knowledge Asset schema provides:
- **Standard vocabulary**: Schema.org for AI agent compatibility
- **Clear structure**: Public discovery + private details
- **Semantic richness**: Typed citations, credibility tiers, review aspects
- **Machine-readable**: SPARQL queryable, JSON-LD format
- **Human-interpretable**: Clear ratings, explanations, evidence

**Next**: See [File Reference](./08-file-reference.md) for codebase navigation.
