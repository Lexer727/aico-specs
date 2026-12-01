---
id: plan-ft-specs-domain-epics-and-skill-streamlining
type: plan
aico_skills_version: "0.1.2"
epic: "ec-specs"
order: 8
title: "Domain-Epic-First Routing, Consolidation Protocol & Streamlined 11-Skill Suite Implementation Plan"
status: "Completed"
repositories: ["aico-skills"]
derives_from: ["spec-ft-specs-domain-epics-and-skill-streamlining"]
created_at: "2026-12-01T19:30:00Z"
---

# Implementation Plan: Domain-Epic-First Routing, Consolidation Protocol & Streamlined 11-Skill Suite

## 1. Technical Architecture & Decisions

- **Target Repositories**: `codebase/aico-skills` (branch `rework/domain-epics`), mirrored byte-for-byte to workspace `.agents/skills`.
- **Retained 11 Core Skills**:
  1. `aico-start` (absorbs `aico-brainstorm`, `aico-guide`)
  2. `aico-epic`
  3. `aico-feature` (absorbs `aico-deep-dive`, `aico-spec-creation`, `aico-planning`, `aico-test-scaffolding`, `aico-implementation`, `aico-review-loop`)
  4. `aico-plan-amendment`
  5. `aico-diagnosing-bugs`
  6. `aico-spec-migration`
  7. `aico-code-to-spec`
  8. `aico-domain-modeling`
  9. `aico-codebase-health` (absorbs `aico-codebase-design`)
  10. `aico-verify`
  11. `aico-git`
- **Retired 12 Skills**: `aico-brainstorm`, `aico-guide`, `aico-deep-dive`, `aico-spec-creation`, `aico-planning`, `aico-test-scaffolding`, `aico-implementation`, `aico-review-loop`, `aico-codebase-design`, `aico-wayfinder`, `aico-prototype`, `aico-retro`.
- **Script Relocation**: Move `aico-planning/scripts/subagent-model-router.mjs` -> `scripts/subagent-model-router.mjs` so parallel subagent routing stays available after removing `aico-planning`.

---

## 2. Task Graph (DAG)

### Phase 1: Core Orchestration & Domain-Epic Routing Skills

- **TASK-SPECS-008-1**: Rewrite `aico-start/SKILL.md` and `aico-epic/SKILL.md` with domain-epic-first routing and anti-grab-bag governance
  - **Status**: Done
  - **Addresses**: `REQ-001`, `REQ-002`
  - **Blocked by**: None (Can start immediately)
  - **What it delivers**:
    - `aico-start` inspects existing `epics/ec-*` containers first, splits multi-domain requests into separate features under matching domain epics, documents `search_hybrid` + Socratic `ask_question` grilling, and absorbs `aico-brainstorm`/`aico-guide`.
    - `aico-epic` documents permanent component/domain epic rules and forbids grab-bag PR-shaped epics while preserving `scaffold-epic` and parallel subagent execution.

- **TASK-SPECS-008-2**: Consolidate atomic lifecycle into `aico-feature/SKILL.md` and relocate `subagent-model-router.mjs`
  - **Status**: Done
  - **Addresses**: `REQ-003`, `REQ-004`
  - **Blocked by**: None (Can start immediately)
  - **What it delivers**:
    - Moves `aico-planning/scripts/subagent-model-router.mjs` to `scripts/subagent-model-router.mjs`.
    - Updates `aico-feature/SKILL.md` to cover end-to-end deep-dive (`query_lineage_graph`), EARS spec drafting, vertical DAG planning (`frontier`), Phase 2/Phase 3 gates, red `@verifies` scaffolding, green `@implements` (`task-status`), parallel subagent execution (`invoke_subagent`, `Seam Disjointness Check`, `Model: "flash"` / `Gemini 3.8 Flash` vs `Gemini 4 Argon High`, `.lock`), and two-axis review.

### Phase 2: Migration Protocol, Health Skill & Catalog Cleanup

- **TASK-SPECS-008-3**: Update `aico-spec-migration`, `aico-codebase-health`, cross-references, and remove 12 retired skills
  - **Status**: Done
  - **Addresses**: `REQ-004`, `REQ-005`
  - **Blocked by**: `TASK-SPECS-008-1`, `TASK-SPECS-008-2`
  - **What it delivers**:
    - Adds the Domain-Epic Consolidation & Codebase Relinking workflow to `aico-spec-migration/SKILL.md`.
    - Folds `aico-codebase-design` vocabulary/principles into `aico-codebase-health/SKILL.md`.
    - Updates remaining skill cross-references (`aico-code-to-spec`, `aico-diagnosing-bugs`, `aico-plan-amendment`, `aico-domain-modeling`, `aico-verify`, `README.md`, `GEMINI.md`) to remove dead references to retired skills.
    - Deletes the 12 retired skill folders from `codebase/aico-skills` and syncs `.agents/skills` cleanly.

### Phase 3: Test Suite Alignment & Verification

- **TASK-SPECS-008-4**: Align `tests/aico-cli.test.mjs` and `tests/parallel-subagents-skill.test.mjs` and verify 100% pass
  - **Status**: Done
  - **Addresses**: `REQ-004`, `REQ-006`
  - **Blocked by**: `TASK-SPECS-008-3`
  - **What it delivers**:
    - Updates imports and skill assertions in `tests/aico-cli.test.mjs` and `tests/parallel-subagents-skill.test.mjs` to validate the 11 core skills and `scripts/subagent-model-router.mjs`.
    - Confirms `node --test tests/*.test.mjs` passes 100% and `.agents/skills` parity is verified.
