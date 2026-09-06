# Findings & Decisions

## Requirements
- Clear `evaluateRaw` timeout after either race participant settles.
- Do not return `success: true` alongside operation-level `error` values in batch, alerts, or data.
- Standardize E2E and README on runtime default port 9223; disclose Pine compile request exception.

## Research Findings
- `connection.ts` runtime default is 9223, but `apps/e2e/src/test-utils.ts` and README use 9222.
- Batch results currently mark returned `{ error }` payloads successful and always report overall success.
- Alert listing plus strategy performance/results/trades copy embedded errors into a result that remains successful.
- `core/pine.ts` sends submitted Pine source to TradingView's pine-facade endpoint.
- Action schemas need no changes: their `success` field is already boolean and no result field changed shape.

## Technical Decisions
| Decision | Rationale |
|----------|-----------|
| Keep successful payloads unchanged | Consumers retain result, metric, alert, and trade data; only embedded operation errors flip `success` false. |

## Issues Encountered
| Issue | Resolution |
|-------|------------|
| Shared lint crashes in `@typescript-eslint/typescript-estree` (`Cjs` undefined) | Typechecks and all scoped tests pass; issue is outside R3 scope. |

## Resources
-
