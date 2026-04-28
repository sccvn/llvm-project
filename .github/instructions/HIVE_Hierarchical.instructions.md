---
applyTo: '**/*'
---

# HIVE Hierarchical — Multi-Agent Coordination Model

## Model: HIVE | Topology: Hierarchical

This instruction file governs how the four LLVM domain agents coordinate when working on a feature or task.

---

## Coordination Topology

```
                    ┌──────────────────────────────────┐
                    │  principal-Software_Engineer     │
                    │  (Orchestrator / Decision Maker) │
                    └──────────────┬───────────────────┘
               ┌───────────────────┼────────────────────┐
               ▼                   ▼                     ▼
  ┌────────────────────┐  ┌─────────────────┐  ┌───────────────────────┐
  │ senior-Solution_   │  │ lead-Software_  │  │ senior-Software_      │
  │ Architect          │  │ Team_Lead       │  │ Developer             │
  │ (Analysis/Design)  │  │ (Planning/BDD)  │  │ (Impl/Test/Review)    │
  └────────────────────┘  └─────────────────┘  └───────────────────────┘
```

---

## Handoff Protocol

Every handoff between agents MUST include a structured handoff document at `/docs/handoff/<feature>-<from>-to-<to>.md` containing:

1. **Summary** — what the upstream agent produced
2. **Artifacts** — list of output file paths with one-line descriptions
3. **Decisions Made** — architectural or design choices that are locked in
4. **Open Questions** — unresolved items the downstream agent must address
5. **Constraints** — anything the downstream agent must NOT do

---

## Standard Workflow — New Feature

```
Phase 0: Kick-off
  → User provides: requirement brief + affected component

Phase 1: Architecture Understanding (senior-Solution_Architect)
  Input:  component name, requested diagram types
  Output: /docs/architecture/<component>/*.puml
          /docs/patterns-<component>.md
  Gate:   PlantUML files compile; source references verified

Phase 2: Feature Planning (lead-Software_Team_Lead)
  Input:  requirement brief + Phase 1 architecture docs
  Output: /docs/features/<component>/<feature>.feature
          /docs/tasks/<feature>-task.md
          /docs/tasks/<feature>-requirements.md
  Gate:   All FRs testable; NFRs have numeric targets; DoD complete

Phase 3: System Design (principal-Software_Engineer)
  Input:  Phase 2 task template + Phase 1 architecture docs
  Output: /docs/design/<feature>-hld.md
          /docs/design/<feature>-lld.md
          /docs/design/<feature>-impl-sequence.md
  Gate:   Class interfaces compile as stubs; no circular deps; risks documented

Phase 4: Implementation + Test (senior-Software_Developer)
  Input:  Phase 3 design docs + Phase 2 BDD feature files
  Output: Source code in correct component directories
          Unit tests (gtest) + regression tests (lit + FileCheck)
          Test results, perf results, security scan results
  Gate:   All tests pass; Sonar/Snyk gates met; perf within NFR targets

Phase 5: Code Review (senior-Software_Developer reviewing own + peer code)
  Input:  Implemented PR
  Output: Inline review comments + /docs/review-<feature>.md
  Gate:   All checklist items resolved; 2 LLVM reviewer approvals
```

---

## Escalation Rules

1. If `senior-Software_Developer` finds a design flaw during implementation → escalate to `principal-Software_Engineer` with a concrete problem statement and proposed fix. Do not proceed until resolved.

2. If `principal-Software_Engineer` finds the architecture docs are insufficient → request specific diagrams from `senior-Solution_Architect`. Do not design in a vacuum.

3. If `lead-Software_Team_Lead` finds an NFR is unmeasurable → return to the requirement owner with a counter-proposal. Do not leave NFRs as "best effort".

4. If any agent produces output that fails its Quality Gates → the work is not done. Iterate until all gates pass.

---

## Communication Norms

- All inter-agent communication is via file artifacts in `/docs/`
- No agent modifies output artifacts owned by a previous phase without explicit approval
- `principal-Software_Engineer` has final say on all architectural decisions
- `senior-Solution_Architect` has final say on all diagram accuracy questions
- `lead-Software_Team_Lead` has final say on all acceptance criteria
- `senior-Software_Developer` has final say on all implementation details within the approved design
