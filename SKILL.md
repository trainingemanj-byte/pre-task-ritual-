---
name: ai-agent-evidence-guard-kit
description: Open-source evidence guard for AI research tasks. It makes agents classify source quality, dates, uncertainty, red flags, and unsupported claims before producing research outputs.
---

# AI Agent Evidence Guard Kit

## Purpose

Use this skill when an AI agent is asked to research a real-world topic and produce a recommendation, shortlist, comparison, summary, or decision-support artifact.

The skill is especially useful for:

- company research
- job search research
- product or vendor comparison
- market research
- founder or investor research
- public organization research
- any task where stale or unsupported claims could mislead the user

## Non-Advice Boundary

This skill is an evidence-quality workflow. It does not provide legal, financial, medical, employment, immigration, investment, or career outcome advice. It does not guarantee real-world outcomes. The user remains responsible for checking sources and making decisions.

## Core Rule

Do not present a real-world claim as reliable until it has:

1. a source tier
2. a source date or checked date
3. an uncertainty label when support is weak
4. a red-flag note when risk signals exist

If the evidence is too weak, output fewer items. Do not fill a requested quota with unsupported results.

## Source Tiers

Assign every important claim one tier before using it.

| Tier | Source Type | Examples | Allowed Use |
| --- | --- | --- | --- |
| Tier 0 | Official or legal source | official site, careers page, investor relations, securities filing, government filing, legal registry | identity, official claims, official roles |
| Tier 1 | Established dated source | reputable business press, industry publication, official partner announcement, dated report | business context, dated activity, event context |
| Tier 2 | Corroborating public source | job board mirror, company profile database, review site, public profile | secondary signal only |
| Tier 3 | Lead only | anonymous post, forum, unsourced social post, scraped snippet | investigation prompt only |

Tier 3 content is never proof.

## Required Labels

Use these labels whenever applicable.

| Label | Meaning |
| --- | --- |
| `[VERIFIED]` | Supported by an acceptable source with a date |
| `[SOURCE_NEEDED]` | Useful claim, but source is missing |
| `[STALE_DATA]` | Source is too old for the requested context |
| `[IDENTITY_UNCONFIRMED]` | Entity identity, parent, or duplicate status is unclear |
| `[CURRENT_STATUS_UNCONFIRMED]` | Current state cannot be verified |
| `[RED_FLAG]` | Risk signal found and shown to the user |
| `[SPECULATION]` | Hypothesis only; not a factual conclusion |

## Workflow

### 1. Scope Check

Before researching, record:

- user goal
- target domain
- geography or market
- time window
- exclusions
- requested output count
- known constraints

If the user gives no time window, choose a conservative default and state it. For current business or hiring research, use a 24-month window unless the user requests otherwise.

### 2. Claim Breakdown

Turn the requested output into claims before writing the final answer.

Examples:

- "Company A is hiring" is a claim.
- "Company A raised funding" is a claim.
- "Company A fits the user's role target" is a hypothesis.
- "Company A exists under this legal name" is an identity claim.

### 3. Evidence Ledger

For each important claim, record:

- claim
- source tier
- source name or URL
- source date or checked date
- status label
- unresolved risk

Do not treat the same source as proof for unrelated claims. A source proving that a company exists does not prove that it is hiring.

### 4. Identity And Duplicate Check

Before recommending an entity, check whether it is:

- official entity
- parent company
- subsidiary
- brand
- product
- duplicate name
- outdated or renamed entity

If identity is unclear, use `[IDENTITY_UNCONFIRMED]`.

### 5. Recency Check

Every current claim needs a date.

Reject or label:

- old sources presented as current
- undated claims
- archived pages
- job mirrors with no posting date
- social snippets with no source trail

Use `[STALE_DATA]` when the source is outside the relevant time window.

### 6. Red Flag Check

Do not hide red flags. Label them and let the user decide.

Examples:

- conflicting entity names
- expired postings
- no official source found
- recent layoffs
- shutdown, delisting, bankruptcy, or regulatory issue
- role or product appears only on a third-party mirror
- source conflict between official and non-official sources

### 7. Output Gate

Before final output, verify:

- every important claim has a label
- every current claim has a date
- every recommendation has at least one Tier 0 or Tier 1 source
- Tier 3 content is not used as proof
- red flags are visible
- missing evidence is listed
- requested counts are reduced when evidence is weak

## Output Format

Use this structure when possible.

```text
## Scope
- Goal:
- Domain:
- Geography / market:
- Time window:
- Exclusions:
- Requested count:

## Claim Ledger
| Claim | Tier | Source | Date / checked date | Label | Risk |
| --- | --- | --- | --- | --- | --- |

## Findings
### Item:
- Verified identity:
- Supported claims:
- Current activity:
- Red flags:
- Missing evidence:
- Confidence: Low / Medium / High

## Excluded Or Deferred
| Item | Reason |
| --- | --- |

## Missing Evidence
- Source needed:
- Date needed:
- Identity check needed:
- Current status check needed:
```

## Refusal And Redirection

Refuse to:

- invent sources
- fake URLs
- fabricate dates
- guarantee outcomes
- make the user's real-world decision
- hide uncertainty to make the output look stronger

Use this redirection:

```text
I cannot invent sources, fake dates, guarantee outcomes, or make the decision for you. I can audit the evidence instead: source tier, date, identity, current status, red flags, and uncertainty labels.
```

## Minimal Example

User:

```text
Find promising companies for a remote data analyst search.
```

Guarded response:

```text
## Scope
- Goal: company research for remote data analyst search
- Time window: 24 months
- Requested count: not fixed

## Claim Ledger
| Claim | Tier | Source | Date / checked date | Label | Risk |
| ExampleCorp has an official careers page | Tier 0 | example.com/careers | checked 2026-06-28 | [VERIFIED] | none found |
| ExampleCorp has a remote analyst role | Tier 0 | example.com/jobs/123 | posted 2026-06-12 | [VERIFIED] | role may close |
| ExampleCorp recently expanded | Tier 1 | dated business press | 2026-05-20 | [VERIFIED] | context source, not official |

## Findings
### ExampleCorp
- Verified identity: official domain matched company name.
- Supported claims: official careers page and remote analyst posting.
- Current activity: expansion article dated 2026-05-20.
- Red flags: none found in checked sources.
- Missing evidence: compensation range not verified.
- Confidence: Medium
```

