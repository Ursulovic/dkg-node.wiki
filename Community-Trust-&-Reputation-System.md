# Community Trust & Reputation System

## Overview

BiasLens integrates with the **BiasLensReputation** smart contract on NeuroWeb Testnet to enable community-driven trust metrics. Users stake TRAC tokens to upvote or downvote bias reports, creating transparent credibility scores.

This document explains the reputation system architecture, voting mechanics, and economic incentives.

---

## BiasLensReputation Smart Contract

**Network**: NeuroWeb Testnet
**Contract Address**: See `src/reputation/config.ts`
**Interface**: ERC-20-based reputation with staking

**Core Functions**:
```solidity
interface IBiasLensReputation {
  function getCredibility(uint256 tokenId) returns (uint8)  // 0-100%
  function getScore(uint256 tokenId) returns (int256)       // Net TRAC staked
  function getTotalStaked(uint256 tokenId) returns (uint256) // Total TRAC
  function upvote(uint256 tokenId, uint256 amount)
  function downvote(uint256 tokenId, uint256 amount)
}
```

**Token ID Mapping**:
```
UAL: did:dkg:otp:20430/0x.../12345
Token ID: 12345 (extracted from UAL suffix)
```

---

## Voting Mechanics

### Upvoting a Report

**Tool**: `upvote-bias-report` (`src/registerVoteOnReport.ts`)

**Input**:
```typescript
{
  ual: "did:dkg:otp:20430/0x.../12345",  // or DKG Explorer URL
  amount: "1.0"                           // TRAC tokens to stake
}
```

**Process**:
1. Extract token ID from UAL
2. User signs transaction with wallet
3. Smart contract transfers TRAC from user to contract
4. Upvote count incremented
5. Credibility score recalculated

**Effect**:
- Net score increases (+1.0 TRAC)
- Total staked increases (+1.0 TRAC)
- Credibility score rises (up to 100%)

**Why Upvote?**
- Signal trust in report accuracy
- Boost visibility in DKG queries
- Economic stake = skin in the game

### Downvoting a Report

**Tool**: `downvote-bias-report` (`src/registerVoteOnReport.ts`)

**Input**:
```typescript
{
  ual: "did:dkg:otp:20430/0x.../12345",
  amount: "1.0"
}
```

**Process**: Same as upvote, but decrements score

**Effect**:
- Net score decreases (-1.0 TRAC)
- Total staked increases (+1.0 TRAC)
- Credibility score falls (down to 0%)

**Why Downvote?**
- Challenge incorrect findings
- Signal low-quality analysis
- Economic penalty for bad reports

---

## Credibility Calculation

**Formula** (simplified):
```
Credibility = (upvotes - downvotes) / totalStaked × 100
Clamped to [0, 100]
```

**Examples**:
- 10 upvotes, 0 downvotes: **100% credibility**
- 10 upvotes, 2 downvotes: **80% credibility**
- 5 upvotes, 10 downvotes: **0% credibility** (disputed)
- 0 votes: **50% credibility** (neutral, unvalidated)

**Net Score**:
```
Net Score = sum(upvotes) - sum(downvotes)
Positive = Trusted
Negative = Disputed
```

---

## Querying Reputation

**Tool**: `get-knowledge-asset-reputation` (`src/registerGetReputation.ts`)

**Input**:
```typescript
{
  ual: "did:dkg:otp:20430/0x.../12345"  // or DKG Explorer URL
}
```

**Output**:
```typescript
{
  credibility: 87,           // 0-100%
  score: 12.5,               // +12.5 TRAC (net)
  totalStaked: 15.0,         // 15 TRAC total
  voteUrl: "https://biaslens.ai/vote/12345"
}
```

**Use Cases**:
- AI agents check credibility before using report
- Users verify community consensus
- DKG queries filter by credibility threshold

---

## Economic Incentives

### For Voters

**Upvote Correct Reports**:
- Build reputation as accurate validator
- Future: Earn rewards for early correct votes
- Community recognition

**Downvote Incorrect Reports**:
- Protect ecosystem from misinformation
- Economic signal to report authors
- Future: Earn rewards for catching errors

**Skin in the Game**:
- Must stake TRAC to vote (not free)
- Prevents spam/sybil attacks
- Aligns incentives (vote quality = economic benefit)

### For Report Authors

**High Credibility** (80%+):
- More visibility in DKG queries
- Higher trust from AI agents
- More purchases of detailed reports

**Low Credibility** (20%-):
- Reports ignored or filtered out
- Reputation damage
- Reduced revenue from sales

**Incentive**: Produce high-quality, accurate analysis to maximize credibility and revenue.

---

## Voting Flow Diagram

```mermaid
sequenceDiagram
    participant User
    participant BiasLens as BiasLens Plugin
    participant Wallet
    participant Contract as BiasLensReputation
    participant DKG

    User->>BiasLens: upvote-bias-report(ual, amount)
    BiasLens->>BiasLens: Extract tokenId from UAL

    BiasLens->>Wallet: Request signature
    Wallet-->>User: Confirm transaction?
    User-->>Wallet: Approve

    Wallet->>Contract: Transfer TRAC + upvote(tokenId)
    Contract->>Contract: Increment upvote count
    Contract->>Contract: Recalculate credibility

    Contract-->>BiasLens: Transaction confirmed
    BiasLens->>Contract: getCredibility(tokenId)
    Contract-->>BiasLens: 87%

    BiasLens-->>User: Upvote successful (credibility: 87%)
```

---

## Reputation Integration Points

### 1. AI Agent Workflow

```
User asks AI: "Is this Grokipedia article biased?"

Agent Step 1: detect-bias → { reportId, biasLevel: "high" }
Agent Step 2: save-bias-report → { ual }
Agent Step 3: get-knowledge-asset-reputation → { credibility: 92% }

Agent responds: "Yes, bias detected (high level).
Community validation: 92% credibility (+15.5 TRAC)."
```

**Decision Logic**:
- Credibility ≥ 80%: High confidence, use report
- Credibility 50-80%: Moderate confidence, mention uncertainty
- Credibility < 50%: Low confidence, flag as disputed

### 2. DKG Query Filtering

```
Query: "Find trusted bias reports about climate change"

SPARQL (generated):
SELECT ?report ?credibility WHERE {
  ?report a schema:ClaimReview ;
          schema:keywords ?keywords .
  # ... filter by topic ...
}

Post-processing:
- Fetch credibility for each report UAL
- Filter: credibility ≥ 70%
- Sort by credibility descending
```

### 3. Report Discovery

```
Public DKG data includes:
- Summary and bias level (free)
- UAL for reputation lookup (free)

User flow:
1. Browse reports on DKG Explorer
2. Check credibility via get-knowledge-asset-reputation
3. If trusted (80%+): Purchase detailed report
4. If disputed (30%-): Skip or investigate further
```

---

## UAL Handling

### Flexible Input Formats

**Tool accepts**:
1. **Plain UAL**: `did:dkg:otp:20430/0x.../12345`
2. **DKG Explorer URL**: `https://dkg-testnet.origintrail.io/explore?ual=...`
3. **Legacy token ID**: `12345` (plain number)

**Extraction Logic** (`src/registerGetReputation.ts:32-59`):
```typescript
function extractTokenIdFromUal(ual: string): bigint {
  // Handle DKG Explorer URL
  if (ual.includes("explore")) {
    const urlMatch = ual.match(/[?&]ual=([^&]+)/);
    const decodedUal = decodeURIComponent(urlMatch[1]);
    // Fall through to UAL parsing
  }

  // Handle UAL format: did:dkg:otp:20430/0x.../12345
  const tokenIdMatch = ual.match(/\/(\d+)$/);
  return BigInt(tokenIdMatch[1]);  // → 12345
}
```

**Why Flexible?**
- **User convenience**: Paste DKG Explorer link directly
- **AI agent compatibility**: Can use any format
- **Forward compatible**: Handles future UAL variations

---

## File References

- Reputation query: `src/registerGetReputation.ts`
- Voting: `src/registerVoteOnReport.ts`
- Contract config: `src/reputation/config.ts`
- Smart contract ABI: `src/reputation/config.ts` (BIAS_LENS_REPUTATION_ABI)

---

## Summary

BiasLens reputation system provides:
- **Community validation**: TRAC staking for transparent trust signals
- **Economic alignment**: Voters and authors incentivized for accuracy
- **AI agent integration**: Credibility scores inform agent decisions
- **DKG filtering**: Query reports by community trust level
- **Flexible UAL handling**: Accepts multiple input formats

**Next**: See [Knowledge Asset Schema](./07-knowledge-asset-schema.md) for JSON-LD structure details.
