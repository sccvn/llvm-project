# Prompts — Onboarding Guide

This directory contains GitHub Copilot prompt files for invoking the LLVM multi-agent team.

## Available Prompts

| File | Agent Triggered | Use When |
|---|---|---|
| [architecture-analysis.prompt.md](architecture-analysis.prompt.md) | `senior-Solution_Architect` | You need architecture docs, UML diagrams, or DSA analysis for a component |
| [feature-planning-bdd.prompt.md](feature-planning-bdd.prompt.md) | `lead-Software_Team_Lead` | You have a raw requirement and need BDD scenarios + FR/NFR qualification |
| [system-design.prompt.md](system-design.prompt.md) | `principal-Software_Engineer` | You need HLD + LLD blueprints from a task template |
| [implementation-tdd.prompt.md](implementation-tdd.prompt.md) | `senior-Software_Developer` | You need to implement, test, review, or validate a feature |

## How to Use a Prompt

### Option 1 — From VS Code Copilot Chat
1. Open GitHub Copilot Chat (Ctrl+Shift+I)
2. Type `/` to open the prompt picker
3. Select the prompt file
4. Fill in the `[FILL IN]` placeholders
5. Send

### Option 2 — From the Prompts Panel
1. Open the VS Code Command Palette (Ctrl+Shift+P)
2. Run: `GitHub Copilot: Open Prompt`
3. Select the prompt from this directory

### Option 3 — Reference in Chat
```
Use @workspace /architecture-analysis to analyse llvm/lib/Analysis/MemorySSA.cpp
with c4-component and class diagrams.
```

## Prompt Chaining — Full Feature Workflow

```
Step 1: Run architecture-analysis.prompt.md
        → Produces: /docs/architecture/<component>/*.puml

Step 2: Run feature-planning-bdd.prompt.md  
        → Input: requirement brief
        → Produces: /docs/features/<component>/<feature>.feature
                    /docs/tasks/<feature>-task.md

Step 3: Run system-design.prompt.md
        → Input: /docs/tasks/<feature>-task.md
        → Produces: /docs/design/<feature>-hld.md
                    /docs/design/<feature>-lld.md
                    /docs/design/<feature>-impl-sequence.md

Step 4: Run implementation-tdd.prompt.md (once per phase)
        → Input: /docs/design/<feature>-impl-sequence.md
        → Produces: source code, tests, review notes, perf results
```

## Writing New Prompts

1. Create a new `.prompt.md` file here
2. Add frontmatter:
   ```yaml
   ---
   description: 'One-line description of what this prompt does and when to invoke it'
   ---
   ```
3. Structure the prompt with:
   - **Task** — one-paragraph role assignment
   - **Input** — template variables for the user to fill in
   - **Execution Steps** — numbered, actionable instructions
   - **Output Checklist** — checkboxes for every deliverable
