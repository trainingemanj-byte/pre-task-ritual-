# AI Agent Evidence Guard Kit

Free, open-source guardrails for AI agents that research companies, jobs, products, markets, or other real-world topics where stale or unsupported claims can cause bad decisions.

This repository provides a reusable `SKILL.md` workflow that forces an agent to:

- separate claims from evidence
- assign source tiers
- record dates
- label uncertainty
- reject fake sources
- avoid filling quotas with weak results
- show red flags instead of hiding them

The goal is simple: fewer confident guesses, more auditable research.

## Why This Exists

AI agents often produce research that looks useful but has quiet failure modes:

- a company funding claim has no source
- a hiring claim comes from an expired job mirror
- a market signal is several years old
- two subsidiaries are counted as separate companies
- a social post is treated like proof
- a shortlist is padded to meet a requested count

This kit turns those failures into explicit checks before the agent writes a final answer.

## What Is Included

```text
.
+-- SKILL.md
+-- examples/
|   +-- company-shortlist-check.md
|   +-- job-research.md
+-- CHANGELOG.md
+-- CONTRIBUTING.md
+-- LICENSE
```

## Quick Start

Copy `SKILL.md` into an agent environment that supports skill-style instruction files, or paste the workflow into your agent's persistent instructions.

Then ask the agent to run a research task, for example:

```text
Find five companies worth researching for a remote data analyst job search.
Use the Evidence Guard workflow before making the shortlist.
```

The agent should produce a result with:

- scope
- claim ledger
- evidence table
- shortlist
- excluded or deferred candidates
- missing evidence

## Core Workflow

1. Define the user's scope.
2. Break the task into claims.
3. Assign a source tier to each claim.
4. Record the source date or checked date.
5. Label unsupported, stale, or speculative claims.
6. Output fewer items when evidence is weak.
7. Keep red flags visible.

## Source Tiers

| Tier | Source Type | Examples | Allowed Use |
| --- | --- | --- | --- |
| Tier 0 | Official or legal source | official site, careers page, government filing, securities filing, legal registry | identity, official claims, official roles |
| Tier 1 | Established dated source | reputable business press, industry report, partner announcement | business context, dated activity |
| Tier 2 | Corroborating source | job board mirror, company profile database, review site | secondary signal only |
| Tier 3 | Lead only | forum, anonymous post, unsourced social post, scraped snippet | investigation prompt only |

Tier 3 is never proof. If an important claim lacks Tier 0 or Tier 1 support, the agent must label it instead of presenting it as fact.

## Labels

| Label | Meaning |
| --- | --- |
| `[VERIFIED]` | Supported by an acceptable source with a date |
| `[SOURCE_NEEDED]` | Useful claim, but source is missing |
| `[STALE_DATA]` | Source is too old for the requested context |
| `[IDENTITY_UNCONFIRMED]` | Entity identity, parent, or duplicate status is unclear |
| `[CURRENT_STATUS_UNCONFIRMED]` | Current state cannot be verified |
| `[RED_FLAG]` | Risk signal found and shown to the user |
| `[SPECULATION]` | Hypothesis only; not a factual conclusion |

## Example

See:

- [examples/job-research.md](examples/job-research.md)
- [examples/company-shortlist-check.md](examples/company-shortlist-check.md)

## Not Advice

This project provides an evidence-quality workflow. It does not provide legal, financial, medical, employment, investment, immigration, or career outcome advice. Users remain responsible for checking sources and making real-world decisions.

## Relationship To Commercial Packages

This repository is the free open-source core. Commercial packages may add convenience packaging, domain-specific tuning, examples, release support, or marketplace distribution, but the core evidence workflow here remains free to use under the license.

## License

MIT License. See [LICENSE](LICENSE).
