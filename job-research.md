# Example: Job Research

## User Request

```text
Find companies worth researching for a remote data analyst role.
```

## Guarded Output Pattern

```text
## Scope
- Goal: identify companies worth further research
- Domain: job search / company research
- Geography / market: remote-friendly
- Time window: 24 months
- Exclusions: previously researched companies
- Requested count: five, unless evidence is weak

## Claim Ledger
| Claim | Tier | Source | Date / checked date | Label | Risk |
| --- | --- | --- | --- | --- | --- |
| ExampleCorp has an official careers page | Tier 0 | official careers page | checked 2026-06-28 | [VERIFIED] | none found |
| ExampleCorp has a remote data analyst posting | Tier 0 | official job posting | posted 2026-06-12 | [VERIFIED] | posting may close |
| ExampleCorp recently expanded analytics team | Tier 1 | dated business article | 2026-05-20 | [VERIFIED] | article is context, not official hiring proof |

## Findings
### ExampleCorp
- Verified identity: official domain and company name match.
- Supported claims: official careers page, current remote analyst posting.
- Current activity: dated expansion article within 24 months.
- Red flags: none found in checked sources.
- Missing evidence: compensation range not verified.
- Confidence: Medium

## Excluded Or Deferred
| Item | Reason |
| --- | --- |
| OldDataCo | Most recent relevant source was older than 24 months. |
| MirrorJobs LLC | Role appeared only on a third-party job mirror. |

## Missing Evidence
- Compensation range needs an official or high-quality source.
- Team size claim needs a dated source.
```

## Notes

The agent should not output five companies if only two have acceptable evidence. It should say that the evidence only supports two candidates and list the missing evidence required to expand the shortlist.

