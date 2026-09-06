# Task Plan: Upstream baseline → bridge rework analysis

## Goal
Produce an evidence-backed review of the rework from upstream commit `79e2f735391000b14bcb45e1c533073092befecc` to the current parent source tree.

## Next Step
Implement the confirmed L1 defects in isolated workstreams; gate the public-name migration on the CLI contract workstream.

## Current Phase
Phase 8

## Phases

### Phase 1: Requirements & Discovery
- [ ] Understand user intent
- [ ] Identify constraints
- [ ] Document in findings.md
- **Status:** in_progress

### Phase 2: Planning & Structure
- [ ] Define approach
- [ ] Create project structure
- **Status:** pending

### Phase 3: Implementation
- [ ] Execute the plan
- [ ] Write to files before executing
- **Status:** pending

### Phase 4: Testing & Verification
- [x] Verify requirements met
- [x] Document test results
- **Status:** complete

### Phase 5: Delivery
- [x] Review outputs
- [x] Deliver to user
- **Status:** complete

### Phase 6: Name-agreement research
- [x] Map current naming faults
- [x] Study MCP and CLI naming guidance
- [x] Compare three conventions for this bridge
- [x] Deliver recommendation
- **Status:** complete

### Phase 7: Document chosen naming agreement
- [x] Write canonical MCP/CLI name agreement
- [x] Add baseline-to-canonical mapping to provenance
- [x] Verify documentation consistency
- **Status:** complete

### Phase 8: Reality check and remediation
- [x] Reproduce audit claims from source and executable artifacts
- [x] Classify claims as defects, planned migration, or not reproduced
- [ ] Run independent L1 remediation tasks
- [ ] Implement the name migration after CLI contract work
- [ ] Run the full quality gate and reconcile the audit
- **Status:** in_progress

## Remediation Workstreams

| ID | Scope | Plan | Dependency |
|---|---|---|---|
| R1 | MCP runtime and test gate | Use the package's exported stdio entrypoint, add a start smoke test, and make root Vitest ignore the retained upstream checkout. | none |
| R2 | CLI contract | Detect Zod 4 primitives correctly, preserve typed flag values, remove premature `process.exit()` so cleanup always executes, and test it. | none |
| R3 | Core reliability and truthful operation results | Clear evaluation timers, represent operational errors as failures, align the E2E CDP default, and correct local-processing/network disclosure. | none |
| R4 | Public naming migration | Apply `docs/naming-agreement.md` to every action plus MCP/CLI adapters and contract tests; do not retain compatibility aliases. | R2 |

## Decisions Made
| Decision | Rationale |
|----------|-----------|

## Errors Encountered
| Error | Resolution |
|-------|------------|
