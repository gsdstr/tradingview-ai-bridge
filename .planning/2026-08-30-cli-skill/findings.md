# Findings

## Initial topology

- `tv_ai-bridge` is a Bun/Turbo monorepo.
- `apps/cli` provides the dynamic CLI; `packages/shared` provides action implementations and CDP connectivity.
- `apps/mcp` automatically exposes shared actions as MCP tools.

## Live environment

- Orca runtime is reachable and ready.

## CLI surface

- Root command: `bun run cli --help`.
- Relevant actions: `bun run cli tv launch`, `bun run cli tv health`, and `bun run cli chart get-state`.
- Commands are generated dynamically from `packages/shared/src/actions/index.ts`.

## Live smoke test

- `tv launch` found and started `/Applications/TradingView.app/.../TradingView` on CDP port 9223.
- Once the app reached its chart page, `tv health` reported CDP connected and API available.
- `chart get-state` returned `BINANCE:CLUSDT.P`, resolution `3`, type `1`, and seven studies.
- CLI unit suite: 4 files / 16 tests passed.

## Skill handoff

- Orca handoff: independent worktree `cli-operation-skill`, terminal `agy-cli-skill`.
- Worker: `agy --model gemini-3.7-flash-medium --dangerously-skip-permissions`.
- Scope: only a new skill under `apps/skills/`; it owns completion and must return its own validation.
