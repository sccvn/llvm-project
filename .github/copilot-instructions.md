# GitHub Copilot Global Instructions — LLVM Project

## Repository Overview

The LLVM Project is a collection of modular and reusable compiler and toolchain technologies.
This mono-repo hosts: **LLVM core**, **Clang**, **LLDB**, **LLD**, **Flang**, **MLIR**, **libc**, **libcxx**, **compiler-rt**, **OpenMP**, **Offload**, and more.

- **Primary Language**: C++17 (no RTTI, no exceptions)
- **Build System**: CMake (with `cmake/Modules/` custom modules)
- **Test Frameworks**: `llvm-lit` (LLVM Integrated Tester), `FileCheck`, Google Test (`gtest`) for unit tests
- **CI/CD**: GitHub Actions (`.github/workflows/`)
- **Code Review**: Phabricator (legacy) + GitHub PRs
- **Style Guide**: LLVM Coding Standards — https://llvm.org/docs/CodingStandards.html

---

## Active Agents

| Agent | Role | When to Invoke |
|---|---|---|
| `senior-Solution_Architect` | Architecture extraction, UML diagrams, design-pattern & algorithm analysis | Understanding codebase structure, deep architecture dives, DSA pitfall analysis |
| `lead-Software_Team_Lead` | Feature planning (BDD, SOLID, KISS), FR/NFR qualification | Starting new features, planning sprints, writing acceptance criteria |
| `principal-Software_Engineer` | High-level + low-level system design, service/class/interface blueprints | Before implementation begins; architecture decisions |
| `senior-Software_Developer` | Implementation, TDD, code review, API & load testing | Writing code, reviewing PRs, running tests, security & quality checks |

**Invocation**: Tag the agent in a Copilot chat with `@<agent-name>` or open the relevant `.agent.md` file from `.github/agents/`.

---

## Global Coding Standards (All Agents Must Enforce)

### C++ Standards
- C++17; no vendor-specific extensions
- **No RTTI** (`dynamic_cast`, `typeid` prohibited)
- **No exceptions** — use `llvm::Expected<T>` / `llvm::Error` for error propagation
- No static constructors
- Prefer C++-style casts (`static_cast`, `llvm_cast<>`) over C-style casts
- Use `assert` liberally; `llvm_unreachable()` for truly unreachable states

### Naming Conventions (LLVM default)
- Types / Classes / Functions: `UpperCamelCase`
- Variables: `UpperCamelCase` for locals too (LLVM style)
- Private member variables: no prefix (unlike LLDB)
- **LLDB exception**: variables `snake_case`, functions `UpperCamelCase`, member prefix `m_`, static `s_`, global `g_`

### Headers & Includes
- Include order: module header → local/project headers → LLVM headers → system headers
- All headers must be self-contained (compile standalone)
- Use forward declarations; include minimally
- Header guards required; LLVM uses `#pragma once` internally via `#ifndef LLVM_...`
- Forbidden: `#include <iostream>` — use `llvm::raw_ostream`

### Control Flow
- Prefer early exits over deep nesting
- No `else` after `return` / `continue` / `break` / `goto`
- No default labels in fully-covered enum switches

### Documentation
- LLVM file header comment block in every source file
- Doxygen (`///`) for non-trivial classes and public methods
- Comments explain *what* and *why*, not *how* at micro level

### Testing
- Unit tests: `gtest` in `<component>/unittests/`
- Regression tests: `lit` + `FileCheck` in `<component>/test/`
- Test files must be runnable with `llvm-lit <test-dir>`
- TDD: write failing tests first, then implement to pass

### Security & Quality
- No undefined behavior; enable `-fsanitize=address,undefined` in CI
- Sonar-compatible: no duplications, cyclomatic complexity < 15 per function
- Snyk: no critical/high CVEs in dependencies

---

## Multi-Agent Coordination Model

**Model**: HIVE (Hierarchical orchestration)
**Topology**: Hierarchical — Principal Engineer coordinates Architect + Team Lead; Developer receives specs from both

```
                    ┌─────────────────────────┐
                    │  principal-Software_     │
                    │  Engineer (Orchestrator) │
                    └───────────┬─────────────┘
               ┌────────────────┼────────────────┐
               ▼                ▼                 ▼
  ┌────────────────────┐ ┌─────────────────┐ ┌──────────────────────┐
  │ senior-Solution_   │ │ lead-Software_  │ │ senior-Software_     │
  │ Architect          │ │ Team_Lead       │ │ Developer            │
  └────────────────────┘ └─────────────────┘ └──────────────────────┘
```

**Workflow sequence**:
1. `senior-Solution_Architect` → produces architecture docs + pattern analysis
2. `lead-Software_Team_Lead` → consumes architecture + writes BDD feature plan
3. `principal-Software_Engineer` → consumes plan + produces system design blueprint
4. `senior-Software_Developer` → consumes blueprint + implements + tests + reviews
