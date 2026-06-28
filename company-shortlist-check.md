# Example: Company Shortlist Check

## User Request

```text
Check this company shortlist and tell me which entries are safe to keep.
```

## Guarded Output Pattern

```text
## Scope
- Goal: audit an existing company shortlist
- Domain: company research
- Time window: 24 months
- Requested count: keep only evidence-supported entries

## Claim Ledger
| Company | Claim | Tier | Source | Date / checked date | Label | Risk |
| --- | --- | --- | --- | --- | --- | --- |
| ExampleCorp | official entity exists | Tier 0 | official website | checked 2026-06-28 | [VERIFIED] | none found |
| ExampleCorp | actively hiring | Tier 0 | official careers page | checked 2026-06-28 | [VERIFIED] | role status can change |
| StartupMirror | actively hiring | Tier 2 | job board mirror | checked 2026-06-28 | [CURRENT_STATUS_UNCONFIRMED] | no official posting found |
| OldSignal Inc. | growing quickly | Tier 1 | business article | 2021-04-03 | [STALE_DATA] | outside time window |

## Findings
### Keep
- ExampleCorp: identity and hiring signal are supported by official sources.

### Defer
- StartupMirror: current hiring claim appears only on a mirror. Needs official confirmation.
- OldSignal Inc.: growth claim is stale. Needs current source.

## Red Flags
- StartupMirror has no current official careers confirmation.
- OldSignal Inc. uses an old growth source outside the selected time window.

## Missing Evidence
- Official hiring source for StartupMirror.
- Current business activity source for OldSignal Inc.
```

## Notes

The guard should preserve uncertainty instead of converting weak entries into confident recommendations.

