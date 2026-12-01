---
id: spec-ft-specs-domain-epics-and-skill-streamlining
type: spec
aico_skills_version: "0.1.2"
epic: "ec-specs"
order: 8
title: "Domain-Epic-First Routing, Consolidation Protocol & Streamlined 11-Skill Suite"
status: "Completed"
derives_from: ["brain-ec-specs", "spec-ft-specs-parallel-subagent-execution", "spec-ft-specs-migration-engine"]
created_at: "2026-12-01T19:30:00Z"
---

# Feature Specification: Domain-Epic-First Routing, Consolidation Protocol & Streamlined 11-Skill Suite

## 1. Problem Statement & User Value

Long-lived AICO projects accumulate structural entropy when multi-item user prompts cause agents to create one-off, request-scoped "grab-bag" epics (e.g., `ec-trailers-torbox-library-and-addon-filters`) instead of organizing specifications around permanent architectural components and domains (e.g., `ec-addons-and-streams`, `ec-desktop-ui`). At the same time, the `aico-skills` catalog has grown to 23 overlapping micro-skills where atomic workflow phases (`brainstorm`, `deep-dive`, `spec-creation`, `planning`, `test-scaffolding`, `implementation`, `review-loop`) duplicate instructions and bloat agent context.

This feature establishes domain-epic-first governance across AICO's orchestration skills, adds an explicit domain-epic consolidation and codebase relinking workflow to `aico-spec-migration`, and streamlines `aico-skills` from 23 skills down to 11 cohesive core skills.

---

## In-Scope
- Updating `aico-start`, `aico-epic`, `aico-feature`, `aico-spec-migration`, `aico-codebase-health`, `aico-code-to-spec`, `aico-verify`, and `README.md` / rule templates in `codebase/aico-skills` (and synced `.agents/skills`).
- Consolidating `aico-skills` from 23 skills to 11 core skills and relocating `subagent-model-router.mjs` into `scripts/subagent-model-router.mjs`.
- Updating `codebase/aico-skills/tests/*.test.mjs` so all automated CLI, sync, and parallel-subagent skill tests validate the streamlined 11-skill suite.

## Out-of-Scope
- Modifying `aico-mcp` binary server code or `aico-cli.mjs` core verification schema beyond preserving existing CLI commands and tests.
- Changing Blueprint v0.1.2 frontmatter fields or 3-segment `@implements`/`@verifies` annotation syntax.

---

## 2. User Stories

1. **US-01** (Priority: P1): As a developer starting new work via `/aico-start`, I want the agent to inspect existing domain epics first and split multi-domain prompts into features under their matching permanent epics instead of creating grab-bag epics, so my specs repository stays organized around system components over time.
2. **US-02** (Priority: P1): As a developer invoking AICO skills, I want a lean 11-skill catalog where `/aico-start`, `/aico-epic`, and `/aico-feature` own their full end-to-end lifecycles without forcing me or the agent to juggle 12 redundant micro-skills.
3. **US-03** (Priority: P1): As a developer reorganizing a fragmented specs repository via `/aico-spec-migration`, I want a documented, deterministic consolidation workflow for merging fragmented epics/features into domain epics and safely relinking `@implements`/`@verifies` annotations across the codebase.

---

## 3. Functional Requirements (EARS)

### Ubiquitous Requirements
- **REQ-001**: `aico-start/SKILL.md` SHALL enforce domain-epic-first and feature-cohesion-first triage by inspecting existing `epics/ec-*` and their child `features/ft-*` directories before proposing any new container, preferring to extend an existing cohesive `ft-*` spec/plan for refinements or incremental enhancements, splitting multi-domain requests across their respective domain epics, creating a new `ec-*` only for genuinely new subsystems, and absorbing the Socratic brainstorming (`search_hybrid`) and onboarding guidance previously split into `aico-brainstorm` and `aico-guide`.
- **REQ-002**: `aico-epic/SKILL.md` SHALL enforce permanent domain/component epic taxonomy (`ec-<domain>`) and SHALL explicitly prohibit creating prompt-scoped or multi-topic grab-bag epics when existing domain epics already cover the affected components.
- **REQ-003**: `aico-feature/SKILL.md` SHALL serve as the complete atomic feature lifecycle engine — absorbing deep-dive seam analysis (`query_lineage_graph`), EARS specification drafting, vertical DAG planning (`frontier`), mandatory Phase 2/Phase 3 gates, red `@verifies` test scaffolding, green `@implements` implementation (`task-status`), parallel subagent execution (`invoke_subagent`, `Seam Disjointness Check`, `Model: "flash"` / `Gemini 3.8 Flash` default vs `Gemini 4 Argon High` override, `.lock` safety), and two-axis review.
- **REQ-004**: The `aico-skills` catalog SHALL consist of exactly 11 core skills (`aico-start`, `aico-epic`, `aico-feature`, `aico-plan-amendment`, `aico-diagnosing-bugs`, `aico-spec-migration`, `aico-code-to-spec`, `aico-domain-modeling`, `aico-codebase-health`, `aico-verify`, `aico-git`), absorbing `aico-codebase-design` into `aico-codebase-health`, relocating `subagent-model-router.mjs` to `scripts/subagent-model-router.mjs`, removing the 12 retired skill folders, and keeping `.agents/skills` byte-identical to `codebase/aico-skills`.
- **REQ-005**: `aico-spec-migration/SKILL.md` SHALL define a deterministic Domain-Epic Consolidation & Codebase Relinking phase covering complete legacy-to-target feature mapping, lossless EARS/DAG consolidation, bulk `@implements`/`@verifies` annotation rewriting with deduplication, and full verification (`verify-artifacts.mjs` plus repository parity/test checks).

### Event-Driven Requirements
- **REQ-006**: When `node --test tests/*.test.mjs` is executed in `codebase/aico-skills`, all CLI, parallel-subagent, router, and `.agents/skills` sync tests SHALL pass against the streamlined 11-skill suite and relocated `scripts/subagent-model-router.mjs`.

---

## 4. Designated Public Test Seams
- `node d:/aico/codebase/aico-skills/aico-verify/scripts/verify-artifacts.mjs d:/aico/specs/aico-specs` verifies Blueprint v0.1.2 conformance for the new feature artifacts.
- `node --test d:/aico/codebase/aico-skills/tests/*.test.mjs` verifies CLI commands, parallel subagent protocol + `scripts/subagent-model-router.mjs`, and `.agents/skills` byte-sync parity across all 11 retained skills.
- Every skill folder under `d:/aico/.agents/skills/` matches `d:/aico/codebase/aico-skills/` with zero stale retired skill folders remaining.
