# Ageroot Migration Plan: `tv-bridge`

## 1. Executive Summary & Goal

This document establishes the implementation-ready, safety-first migration plan for transitioning the `tv-bridge` monorepo to the `gsdstr/ageroot_template` agent-root contract.

The goal is to adopt the standardized Ageroot structure (managed regions in root `AGENTS.md`, unified `.agents/` layout, state tracking via `ageroot.state.yaml`, RTK integration, and standardized memory/skill protocols) without disrupting the existing Bun/Turbo workspace, the runtime CLI/MCP adapters, the core shared CDP library, or any project-specific security invariants.

This plan adheres strictly to the multi-repository sequence defined in the parent control repository plan (`.planning/2026-09-06-migrate-to-ageroot-template/task_plan.md`). Implementation remains forbidden during this planning stage.

---

## 2. Baseline Metadata & Reference Pin

| Attribute | Specification / Reference |
|---|---|
| **Template Source** | `https://github.com/gsdstr/ageroot_template` |
| **Pinned Template Commit** | `b833f5fe01f25f5fbc98cd0e09439d820a2b0777` (`feat: integrate managed regions into AGENTS.md and add validation test coverage`) |
| **Template Version** | `0.1.0` |
| **Target Repository** | `tv-bridge` |
| **Target Worktree Branch** | `gsdstr/ageroot-tv-bridge` |
| **Pre-Migration Baseline SHA** | `b77a76d655f048d867c29378121ee91a3c6131c9` (`fix(strategy): handle report update evaluation errors`) |
| **Parent Plan Reference** | `../tv-expanse/.planning/2026-09-06-migrate-to-ageroot-template/task_plan.md` |
| **Rework Provenance Reference** | [`REWORK_PROVENANCE.md`](../REWORK_PROVENANCE.md) (rework baseline: `79e2f735391000b14bcb45e1c533073092befecc`) |

---

## 3. Current-State Subsystem Inventory

`tv-bridge` is a specialized Bun + Turborepo TypeScript monorepo providing CLI, MCP server, and automated CDP bridge tooling for TradingView Desktop and Web.

```mermaid
graph TD
    subgraph "Root Workspace"
        ROOT[package.json / turbo.json / bunfig.toml]
        AGENTS[AGENTS.md + .agents/]
    end

    subgraph "Applications (apps/)"
        CLI[apps/cli - Yargs CLI]
        MCP[apps/mcp - MCP Server]
        E2E[apps/e2e - CDP Integration Tests]
        SKILLS[apps/skills/ - Bundled Skill Assets]
    end

    subgraph "Packages (packages/)"
        SHARED[packages/shared - Actions & CDP Core]
    end

    subgraph "Tooling (tooling/)"
        ESLINT[tooling/eslint]
        PRETTIER[tooling/prettier]
        TS[tooling/typescript]
    end

    subgraph "Reference Snapshot"
        REF[tradingview-mcp/ - Git-ignored reference]
    end

    CLI --> SHARED
    MCP --> SHARED
    E2E --> SHARED
    SKILLS --> CLI
    SKILLS --> MCP
    SHARED --> ESLINT
    SHARED --> TS
```

### 3.1. Bun / Turbo Workspace Infrastructure
- **Package Manager**: `bun@1.3.14` (governed by `bun.lock` and `bunfig.toml`).
- **Engines**: `node >=22`, `bun >=1.3.14`.
- **Turborepo**: `turbo.json` orchestrating tasks (`build`, `lint`, `typecheck`, `test`, `dev`) across workspaces:
  - `apps/*`
  - `apps/skills/*`
  - `packages/*`
  - `tooling/*`
- **Root Scripts**:
  - `bun run build` (`turbo run build`)
  - `bun run dev` (`turbo run dev`)
  - `bun run lint` (`turbo run lint --continue -- --cache --cache-location .cache/.eslintcache`)
  - `bun run typecheck` (`turbo run typecheck --filter="!./tooling/*"`)
  - `bun run test` (`vitest run`)
  - `bun run cli` (`bun --filter cli dev`)
  - `bun run mcp` (`bun --filter mcp dev`)
  - `bun run shared` (`bun --filter @repo/shared test`)
- **Environment Management**: `mise.toml` configuring local runtime tools and `.tool-versions`.

### 3.2. `apps/cli` (CLI Application)
- **Package**: `cli` (`v0.1.0`, private module).
- **Architecture**: Dynamic command tree built with `yargs` reflecting the `actionRegistry` in `@repo/shared`.
- **Packaging**: Single-bundle standalone artifact compiled via `build.js` (esbuild) to `dist/tv-bridge-cli.mjs`.
- **Validation Suite**: `src/cli.test.ts` (unit) and `src/cli.integration.test.ts` (CLI execution verification).

### 3.3. `apps/mcp` (MCP Server Application)
- **Package**: `mcp` (`v0.1.0`, private module).
- **Architecture**: Model Context Protocol (MCP) server over `stdio` using `@modelcontextprotocol/server` (`2.0.0-alpha.2`), exposing `@repo/shared` actions dynamically as MCP tools with Zod schema validation (`@cfworker/json-schema`).
- **Packaging**: Single-bundle artifact compiled via `build.js` to `dist/tv-bridge-mcp.js`.
- **Validation Suite**: `src/index.test.ts` (MCP tool registration and schema generation).

### 3.4. `apps/e2e` (End-to-End Integration Suite)
- **Package**: `@repo/e2e` (`v0.0.0`, private module).
- **Architecture**: End-to-end integration test suite connecting over CDP (`chrome-remote-interface`) to a running TradingView Desktop/Chrome instance on port `9222`.
- **Test Suites**: `chart.test.ts`, `data.test.ts`, `drawing.test.ts`, `health.test.ts`, `indicators.test.ts`, `pine.test.ts`, `replay.test.ts`, `test-utils.ts`.

### 3.5. `packages/shared` (Core Logic & CDP Engine)
- **Package**: `@repo/shared` (`v0.0.0`, private library).
- **Architecture**: Single source of truth for all TradingView bridge operations.
  - `src/actions/`: Declarative `Action` definitions conforming to `StandardSchemaV1` / Zod (covering `alerts`, `batch`, `capture`, `chart`, `data`, `drawing`, `indicators`, `info`, `pane`, `pine`, `replay`, `strategy`, `stream`, `tv`, `watchlist`).
  - `src/core/`: Low-level CDP command dispatchers and DOM/CDP evaluators.
  - `src/connection.ts`: CDP session management with auto-discovery and error handling (`getErrorMessage`).
- **Validation Suite**: 100% colocated unit tests in `packages/shared/src/` (`index.test.ts`, `connection.test.ts`, `core/*.test.ts`).

### 3.6. Tooling Packages
- `tooling/eslint`: Flat config presets (`base.js`, `next.js`, `react-internal.js`).
- `tooling/prettier`: Central Prettier formatting rules.
- `tooling/typescript`: Modular TypeScript configurations (`base.json`, `nextjs.json`, `react-library.json`).

### 3.7. `apps/skills` & Agent Skills Integration
- **Skills**:
  - `apps/skills/tv-bridge-cli`: Embedded skill exposing the compiled CLI executable.
  - `apps/skills/tv-bridge-mcp`: Embedded skill exposing the compiled MCP server.
- **Validation Script**: `apps/skills/validate-skills.mjs` verifying skill frontmatter, script execution permissions, and directory structure.
- **Skills Lockfile**: `skills-lock.json` locking external skills (`caveman`, `caveman-*`, `nodejs-cli-best-practices`).

### 3.8. `tradingview-mcp` (Reference Snapshot)
- **Location**: `./tradingview-mcp/` (git-ignored).
- **Baseline Commit**: `79e2f735391000b14bcb45e1c533073092befecc`.
- **Role**: Read-only comparison reference. Not runtime code; retained solely for manual parity checks as documented in `REWORK_PROVENANCE.md`.

### 3.9. Existing Agent Infrastructure
- `AGENTS.md` (root): Legacy root adapter without managed region markers.
- `.agents/AGENTS.md`: Legacy instructions without template metadata header or RTK rules.
- `.agents/memory/`:
  - Personal: `personal/PREFERENCES.md`
  - Episodic: `episodic/AGENT_LEARNINGS.jsonl`
  - Semantic: `semantic/LESSONS.md`, `semantic/DECISIONS.md`, `semantic/DOMAIN_KNOWLEDGE.md`, `semantic/lessons.jsonl`
- `.agents/protocols/`: `permissions.md` (strict security rules), `delegation.md`, `hook_patterns.json`, `tool_schemas/`.
- `.agents/skills/`: Local copies of `planning-with-files`, `memory-*`, `nodejs-cli-best-practices`, `caveman*`.

---

## 4. Scope, Boundaries & Invariants

### 4.1. In-Scope (for `tv-bridge`)
1. Root `AGENTS.md` adapter with `managed-regions` strategy.
2. `.agents/` configuration and state files (`ageroot.config.yaml`, `ageroot.state.yaml`).
3. Core Ageroot documentation (`.agents/SETUP.md`, `.agents/SKILLS.md`).
4. RTK rules integration (`.agents/rules/rtk-rules.md`).
5. Migration of user preferences to `.agents/PREFERENCES.md` with backward-compatible link.
6. Git ignore baseline for `.agents/snapshots/`.
7. Preservation of all semantic, episodic, and candidate memory files.

### 4.2. Out-of-Scope / Strictly Read-Only
- Parent control repository (`tv-expanse`).
- Sibling repositories (`tv-bridge_skills`, `tv-tester`, `gllitch_*`).
- Product code in `apps/`, `packages/`, and `tooling/`.

### 4.3. Prohibitions & Hard Invariants
- **NO product implementation**: No modifying bridge actions, CDP bindings, CLI parsers, or MCP schemas.
- **NO dependency / CI modifications**: No modifying `bun.lock`, `package.json` dependencies, or CI pipelines.
- **NO permission loosening**: The strict permission invariants in `.agents/protocols/permissions.md` (human approval gates, ban on force pushing, forbidden file targets) strictly override template defaults.
- **NO secret access**: No inspecting or logging `.env*` or credentials.
- **NO force pushing**: Disallow force-pushing to any protected branch.

---

## 5. Path-by-Path Adoption & Reconciliation Matrix

| Path | Source / Status | Action | Detailed Rationale & Strategy |
|---|---|---|---|
| `AGENTS.md` (root) | Local / Template | **MERGE** | Adopt `<!-- region:adapter kind:generated -->` markers containing Ageroot startup pointers and hard rules. Place all `tv-bridge` monorepo architecture details, action patterns, developer workflows, and testing instructions into a preserved `<!-- region:project kind:user -->` region. |
| `.agents/AGENTS.md` | Local / Template | **MERGE** | Adopt template metadata header, caveman block, `@rtk:rules/rtk-rules.md` invocation, and standardized `planning-with-files` and `memory-manager` skill sections. Preserve references to `tv-bridge` domain memory and protocols. |
| `.agents/PREFERENCES.md` | Template (New) | **ADOPT / MERGE** | Relocate user preferences from `.agents/memory/personal/PREFERENCES.md` to `.agents/PREFERENCES.md`. Add template header while retaining all TypeScript, conventional commit, and communication preferences. |
| `.agents/memory/personal/PREFERENCES.md` | Local | **RETAIN / LINK** | Retain or maintain relative symlink to `.agents/PREFERENCES.md` to guarantee backward compatibility with legacy tools and hooks. |
| `.agents/SETUP.md` | Template (New) | **ADOPT** | Adopt Ageroot setup, dry-run comparison, and update lifecycle specification. |
| `.agents/SKILLS.md` | Template (New) | **ADOPT** | Adopt standardized skill catalog and `skills-manager` documentation. |
| `.agents/rules/rtk-rules.md` | Template (New) | **ADOPT** | Adopt RTK shell rules to support command proxying and token reduction. |
| `.agents/ageroot.config.yaml` | Template (New) | **ADOPT** | Introduce with `schema: 1`, `snapshots: enabled`, `project.name: tv-bridge`, `agent.language: en`. |
| `.agents/ageroot.state.yaml` | Template (New) | **ADOPT** | Initialize state tracking against template commit `b833f5fe01f25f5fbc98cd0e09439d820a2b0777`, tracking all managed files and their render strategies. |
| `.agents/protocols/permissions.md` | Local (Existing) | **RETAIN** | Retain existing permissions file. Protects project security rules (explicit memory protection, approval gates, forbidden operations). |
| `.agents/protocols/delegation.md` | Local / Template | **MERGE** | Adopt template handoff rules while maintaining coordinator plan ownership. |
| `.agents/protocols/hook_patterns.json` | Local (Existing) | **RETAIN** | Retain existing hook patterns; identical to template baseline. |
| `.agents/protocols/tool_schemas/*` | Local (Existing) | **RETAIN** | Retain existing tool schemas (`api.schema.json`, `github.schema.json`, `shell.schema.json`). |
| `.agents/memory/*` | Local (Existing) | **RETAIN** | Retain all semantic (`LESSONS.md`, `DECISIONS.md`, `DOMAIN_KNOWLEDGE.md`, `lessons.jsonl`) and episodic (`AGENT_LEARNINGS.jsonl`) memory. |
| `.agents/skills/*` | Local (Existing) | **RETAIN** | Retain existing skills (`planning-with-files`, `memory-*`, `nodejs-cli-best-practices`, `caveman*`) under the `external-link` strategy. |
| `.gitignore` | Local / Template | **MERGE** | Add `.agents/snapshots/` to `.gitignore`. Retain all existing ignores (`/tradingview-mcp/`, `node_modules`, `.turbo`, `.cache`, `dist`, etc.). |
| `turbo.json` | Local (Existing) | **RETAIN** | Retain existing Turborepo task pipeline untouched. |
| `bunfig.toml` | Local (Existing) | **RETAIN** | Retain existing Bun configuration. |
| `mise.toml` | Local (Existing) | **RETAIN** | Retain existing Mise environment configuration. |
| `package.json` (root) | Local (Existing) | **RETAIN** | Retain existing root workspace configuration. |
| `apps/*`, `packages/*`, `tooling/*` | Local (Existing) | **RETAIN** | Retain all application and shared library code verbatim. |
| `REWORK_PROVENANCE.md` | Local (Existing) | **RETAIN** | Retain rework provenance documentation. |
| `skills-lock.json` | Local (Existing) | **RETAIN** | Retain skills lockfile. |
| `.agents/ageroot_core/` | Template (Repo dev) | **REJECT** | Do not copy template development test suite into `tv-bridge`. |
| `scripts/sync-plugin-version.mjs` | Template (Repo dev) | **REJECT** | Template-specific release script not applicable to `tv-bridge`. |

---

## 6. Phased Implementation Strategy (Atomic Commits)

The migration will be executed across 4 sequential, self-verifying commits:

```mermaid
sequenceDiagram
    participant Git as Git Worktree
    participant P1 as Phase 1: Config & Setup
    participant P2 as Phase 2: Adapters & Rules
    participant P3 as Phase 3: Preferences
    participant P4 as Phase 4: State & Snapshots

    Git->>P1: Apply ageroot.config.yaml, SETUP.md, SKILLS.md, .gitignore
    P1->>Git: Commit: chore(agents): introduce ageroot template configuration and docs
    Git->>P2: Apply AGENTS.md (managed regions), .agents/AGENTS.md, rtk-rules.md
    P2->>Git: Commit: feat(agents): align agent entrypoints and rtk rules with ageroot template
    Git->>P3: Migrate PREFERENCES.md with compatibility link
    P3->>Git: Commit: feat(agents): migrate user preferences to ageroot root layout
    Git->>P4: Initialize ageroot.state.yaml and baseline snapshots
    P4->>Git: Commit: chore(agents): initialize ageroot state and baseline snapshots
```

### Phase 1: Ageroot Core Configuration & Setup Documentation
- **Changes**:
  - Add `.agents/ageroot.config.yaml` (`project.name: tv-bridge`, `snapshots: enabled`, `agent.language: en`).
  - Add `.agents/SETUP.md` (standard Ageroot setup & update protocol).
  - Add `.agents/SKILLS.md` (standard Ageroot skills catalog).
  - Update `.gitignore` to ignore `.agents/snapshots/`.
- **Validation**: Verify YAML syntax and check that `.gitignore` ignores snapshot changes without affecting other rules.
- **Commit Message**: `chore(agents): introduce ageroot template configuration and docs`

### Phase 2: Agent Root Adapters & Rules
- **Changes**:
  - Update root `AGENTS.md`: Wrap generated adapter in `<!-- region:adapter kind:generated -->` and preserve monorepo instructions in `<!-- region:project kind:user -->`.
  - Update `.agents/AGENTS.md`: Add template header, RTK rule reference (`use @rtk:rules/rtk-rules.md`), caveman prompt block, and standardized skill blocks.
  - Add `.agents/rules/rtk-rules.md`.
- **Validation**: Check managed region marker syntax and pairing via Python validator.
- **Commit Message**: `feat(agents): align agent entrypoints and rtk rules with ageroot template`

### Phase 3: Preferences & Memory Compatibility
- **Changes**:
  - Create `.agents/PREFERENCES.md` with template headers and user preferences migrated from `.agents/memory/personal/PREFERENCES.md`.
  - Ensure `.agents/memory/personal/PREFERENCES.md` is symlinked or preserved for legacy agent compatibility.
- **Validation**: Verify file readability from both `.agents/PREFERENCES.md` and `.agents/memory/personal/PREFERENCES.md`.
- **Commit Message**: `feat(agents): migrate user preferences to ageroot root layout`

### Phase 4: State Initialization & Snapshot Baselines
- **Changes**:
  - Create `.agents/ageroot.state.yaml` tracking template version `0.1.0` (commit `b833f5fe01f25f5fbc98cd0e09439d820a2b0777`), listing all managed files with their render strategies (`managed-regions`, `generated`, `external-link`).
  - Generate initial baseline snapshots under `.agents/snapshots/` with SHA-256 integrity hashes.
- **Validation**: Validate YAML schema and check SHA-256 hash consistency across state file and snapshots.
- **Commit Message**: `chore(agents): initialize ageroot state and baseline snapshots`

---

## 7. Validation Commands & Verification Protocol

The following automated validation checks must pass at each phase and upon completion:

```bash
# ---------------------------------------------------------
# 1. Working Tree & Boundary Hygiene
# ---------------------------------------------------------
# Ensure working directory is clean and no product files leaked into staging
git status --short

# ---------------------------------------------------------
# 2. Managed Region Marker Validation
# ---------------------------------------------------------
# Verify region markers in root AGENTS.md are well-formed and paired
python3 -c "
with open('AGENTS.md', 'r') as f:
    content = f.read()
assert '<!-- region:adapter kind:generated -->' in content, 'Missing generated adapter region open'
assert '<!-- endregion:adapter -->' in content, 'Missing generated adapter region close'
assert '<!-- region:project kind:user -->' in content, 'Missing user project region open'
assert '<!-- endregion:project -->' in content, 'Missing user project region close'
print('✅ Root AGENTS.md managed regions successfully validated.')
"

# ---------------------------------------------------------
# 3. YAML Configuration & State Syntax Validation
# ---------------------------------------------------------
# Verify that ageroot config and state files parse cleanly
python3 -c "
import yaml
with open('.agents/ageroot.config.yaml', 'r') as f:
    config = yaml.safe_load(f)
assert config.get('project', {}).get('name') == 'tv-bridge', 'Incorrect project name in config'
assert config.get('snapshots') == 'enabled', 'Snapshots not enabled in config'

with open('.agents/ageroot.state.yaml', 'r') as f:
    state = yaml.safe_load(f)
assert state.get('template', {}).get('commit') == 'b833f5fe01f25f5fbc98cd0e09439d820a2b0777', 'Template commit mismatch'
assert len(state.get('managed_files', [])) > 0, 'No managed files in state'
print('✅ Ageroot YAML configuration and state successfully validated.')
"

# ---------------------------------------------------------
# 4. Security & Permissions Invariant Check
# ---------------------------------------------------------
# Verify permissions.md remains unmodified and strictly enforces rules
python3 -c "
with open('.agents/protocols/permissions.md', 'r') as f:
    perms = f.read()
assert 'Modify permissions.md' in perms, 'Missing permission modification restriction'
assert 'No force push' in perms or 'Force push' in perms, 'Missing force push restriction'
assert 'Delete entries from episodic or semantic memory' in perms, 'Missing memory protection rule'
print('✅ Security and permission invariants successfully validated.')
"

# ---------------------------------------------------------
# 5. Skill Validation Script
# ---------------------------------------------------------
# Run existing skill validator for tv-bridge
node apps/skills/validate-skills.mjs

# ---------------------------------------------------------
# 6. Workspace Typecheck & Test Execution (Once node_modules installed)
# ---------------------------------------------------------
# Note: Requires 'bun install' before running workspace tests
# bun run typecheck
# bun run shared
```

---

## 8. Rollback Points & Recovery Procedures

Because all modifications are isolated to the `gsdstr/ageroot-tv-bridge` branch and organized into atomic commits, rollback is deterministic:

1. **Pre-Migration Baseline Rollback Point**:
   - Starting commit SHA: `b77a76d655f048d867c29378121ee91a3c6131c9`.
2. **Total Migration Abort**:
   - To completely discard all migration changes:
     ```bash
     git reset --hard b77a76d655f048d867c29378121ee91a3c6131c9
     git clean -fd
     ```
3. **Phase-Level Reversion**:
   - If an error occurs in any specific phase, revert that individual commit using:
     ```bash
     git revert <phase-commit-sha>
     ```
4. **Isolated Worktree Safety**:
   - Work is conducted in `/Users/gsdstr/orca/workspaces/tv-bridge/ageroot-tv-bridge`. Sibling repositories and parent control branches remain completely untouched.

---

## 9. Risks & Mitigations

| Risk | Impact | Likelihood | Mitigation |
|---|---|---|---|
| **Loss of Monorepo / Action Guidance** | High | Low | Move all existing `AGENTS.md` monorepo descriptions, action patterns, and CDP instructions into a dedicated `<!-- region:project kind:user -->` block. |
| **Permission Rule Weakening** | Critical | Very Low | Mark `.agents/protocols/permissions.md` as `RETAIN` and execute automated invariant check in validation pipeline. |
| **Legacy Agent Startup Failure** | Medium | Low | Maintain dual-availability of preferences by providing relative symlink from `.agents/memory/personal/PREFERENCES.md` to `.agents/PREFERENCES.md`. |
| **RTK Proxy Command Failure** | Low | Medium | Ensure `rtk-rules.md` explicitly documents fallback to native commands if `rtk` binary is absent in environment. |
| **Reference Checkout Contamination** | Medium | Very Low | Preserve `.gitignore` entry `/tradingview-mcp/` and enforce `git status --short` checks. |

---

## 10. Open Questions & Recommendations

1. **Workspace Test Run Prerequisites**:
   - *Observation*: Running `bun test` in a fresh worktree requires running `bun install --frozen-lockfile` first to populate `node_modules`.
   - *Recommendation*: Document `bun install --frozen-lockfile` as an explicit prerequisite before executing `bun run typecheck` or `bun run test` during Phase 4 validation.
2. **Symlink vs Duplicate for `PREFERENCES.md`**:
   - *Recommendation*: Use a relative symlink from `.agents/memory/personal/PREFERENCES.md` to `.agents/PREFERENCES.md` so updates from either path remain in sync.
3. **Skill Symlink Strategy**:
   - *Recommendation*: In future phases when `skills-manager` runs, transition vendored skill directories under `.agents/skills/` to symlinks pointing to `~/.skills-manager` without altering skill files in `apps/skills/`.
