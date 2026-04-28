# Agents — Onboarding Guide

This directory contains GitHub Copilot agent definitions for the LLVM Project multi-agent team.

## Agent Roster

| File | Role | Invoke When |
|---|---|---|
| [senior-Solution_Architect.agent.md](senior-Solution_Architect.agent.md) | Senior Solution Architect | You need architecture docs, UML diagrams, or DSA analysis |
| [lead-Software_Team_Lead.agent.md](lead-Software_Team_Lead.agent.md) | Lead Software Team Lead | You need to plan a feature with BDD, FR/NFR qualification |
| [principal-Software_Engineer.agent.md](principal-Software_Engineer.agent.md) | Principal Software Engineer | You need HLD/LLD blueprints before implementation |
| [senior-Software_Developer.agent.md](senior-Software_Developer.agent.md) | Senior Software Developer | You need to implement, test, review, or validate a feature |

## Typical Workflow

```
1. senior-Solution_Architect   →  Understand the codebase you're changing
2. lead-Software_Team_Lead     →  Plan the feature (BDD + FR/NFR)
3. principal-Software_Engineer →  Design the implementation (HLD + LLD)
4. senior-Software_Developer   →  Implement (TDD) + test + review
```

## How to Invoke an Agent

In a GitHub Copilot Chat window, use `@<agent-file-stem>`:

```
@senior-Solution_Architect Analyse the PassManager in llvm/lib/IR/PassManager.cpp. 
Generate C4 component and sequence diagrams.
```

Or open `.github/agents/<agent>.agent.md` and run the prompt from the **Prompts** panel.

## Coordination Model

**HIVE** (Hierarchical) — `principal-Software_Engineer` orchestrates all other agents.
See `.github/instructions/HIVE_Hierarchical.instructions.md` for the full handoff protocol.

## Output Conventions

All agent outputs go into `/docs/` with structured sub-directories:
- `/docs/architecture/<component>/` — PlantUML diagrams
- `/docs/features/<component>/` — BDD Gherkin feature files
- `/docs/tasks/` — feature task templates, FR/NFR tables, sprint plans
- `/docs/design/` — HLD, LLD, implementation sequences
- `/docs/handoff/` — inter-agent handoff documents

All PlantUML files (`.puml`) should be rendered with PlantUML server or the VS Code PlantUML extension.
