# Findings & Decisions

## Requirements
- Baseline: nested `tradingview-mcp` at commit `79e2f735391000b14bcb45e1c533073092befecc`; its checked-out `main` is that same commit.
- Current implementation: parent `tv_ai-bridge` source tree, a Bun/Turbo TypeScript monorepo.

## Research Findings
- Architecture moved from Node.js package with manually registered CLI/MCP tools to `packages/shared` actions dynamically exposed by Yargs CLI and MCP server.
- Baseline exposes 79 MCP tools. Rework exposes 61 actions; only 41 names overlap exactly.
- Removed domains: generic UI automation (12 tools), chart tabs (4), health discovery/UI state (2), Pine console/smart compile/script management (5), equity and Pine boxes (2).
- Five public action names use hyphens (`chart_get-state`, three `indicator_*`, `data_get-strategy-performance`), breaking baseline snake_case and generated CLI command expectations.
- `vitest.workspace.ts` does not exclude retained `tradingview-mcp/`; root test command fails after discovering five incompatible Node-test files, despite 46 rework tests passing.
- MCP draft permits letters, digits, `_`, `-`, and `.` in a 1–128 character case-sensitive tool name; names must be unique per server. It does not select one word separator.
- CLI Guidelines recommend a consistent noun–verb subcommand hierarchy and the same flag names for the same concepts.
- Current MCP SDK supports a separate human-readable `title`; public machine identifiers therefore do not need to carry display formatting.
- Recommended agreement preserves baseline MCP snake_case while presenting CLI as noun–verb with kebab-case flags, from explicit metadata rather than deriving one surface from another.

## Technical Decisions
| Decision | Rationale |
|----------|-----------|
| Treat MCP import failure as runtime-only | `tsc` is green from cache, but `bun --filter mcp start` deterministically fails because the installed SDK does not export `./stdio`. |
| Separate R4 from R2 | The selected public-name migration changes action registration and CLI routing, so it must build on a corrected CLI contract. |

## Audit reality check — 2026-08-31

| Claim | Result | Evidence / disposition |
|---|---|---|
| MCP server cannot start | confirmed | Node reports `ERR_PACKAGE_PATH_NOT_EXPORTED` for `@modelcontextprotocol/server/stdio`. |
| Root test command is not a green quality gate | confirmed | 46 rework tests pass, but five `tradingview-mcp/tests/*.js` files fail Vitest discovery. |
| CLI derives booleans with Zod 3 internals and exits before cleanup | confirmed by source | `cli.ts` checks `_def.typeName`; dependencies use Zod 4. It calls `process.exit()` in both catch/fail paths before `finally`. |
| Evaluation timeout leaks timers | confirmed | `connection.ts` creates a timeout inside `Promise.race` without clearing it. |
| Operation payload can report `success: true` with an error | confirmed | batch, data and alerts core paths propagate an `error` field while setting `success: true`. |
| README says the bridge never reaches TradingView servers | confirmed contradiction | README says it connects exclusively through local CDP; `pine.ts` POSTs source to `pine-facade.tradingview.com`. |
| E2E default port is consistent | contradicted | runtime defaults to 9223; README and E2E utility default to 9222. |
| Name agreement is absent from code | confirmed, planned migration | docs now define the target; implementation still uses old action identifiers. This is migration work, not a regression against the newly approved document. |
| MCP failure is a TypeScript typecheck error | not reproduced | current `bun run typecheck` passes; the defect appears at runtime resolution. |

## Issues Encountered
| Issue | Resolution |
|-------|------------|

## Resources
-
