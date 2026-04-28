---
description: 'Trigger the Lead Software Team Lead to plan a new LLVM feature using BDD, SOLID/KISS, and rigorous FR/NFR qualification. Paste your raw requirement into the Task section and run this prompt.'
---

# Feature Planning with BDD Prompt

## Task

You are the **Lead Software Team Lead** for the LLVM project.

Plan the feature described below using BDD, SOLID/KISS principles, and full FR/NFR qualification.

## Requirement Input

```
Feature Title: [FILL IN — e.g. "Add C++23 std::expected support in Clang"]
Raw Requirement: [FILL IN — paste the GitHub issue, RFC, or requirement brief here]
Affected Component: [FILL IN — clang / llvm / lldb / lld / mlir / flang]
Priority: [FILL IN — P0-critical / P1-high / P2-medium / P3-low]
Target Milestone: [FILL IN — e.g. LLVM 20.0 / Sprint 42]
Constraints: [FILL IN — any known technical constraints]
```

## Execution Steps

1. **Decompose** the requirement into 3–7 atomic user stories
   - Each story must be independently testable
   - Each story ≤ 5 days engineering effort
   - Stories spanning components must be split at component boundaries

2. **Write BDD scenarios** for each story using Gherkin syntax:
   - Happy path scenario
   - At least 2 edge case scenarios
   - At least 1 negative / error scenario
   - All `When` steps must reference actual LLVM CLI commands with exact flags
   - All `Then` steps must reference `FileCheck` patterns or exit codes

3. **Qualify FRs**: populate the FR checklist — reject vague FRs without testable criteria

4. **Qualify NFRs**: populate the NFR table — every NFR must have a numeric target and measurement method

5. **SOLID/KISS review**: explicitly check each SOLID principle against the proposed design

6. **Produce the task template** for `principal-Software_Engineer`

## Example BDD Scenario (LLVM-specific)

```gherkin
Feature: C++23 std::expected support in Clang
  As a C++ developer
  I want to use std::expected<T, E> in C++23 mode
  So that I can write error-handling code without exceptions

  Background:
    Given the LLVM toolchain is built at HEAD with C++23 support enabled

  Scenario: Basic expected type usage compiles without error
    Given a source file containing:
      """
      #include <expected>
      std::expected<int, std::string> divide(int a, int b) {
        if (b == 0) return std::unexpected("division by zero");
        return a / b;
      }
      """
    When I run: clang++ -std=c++23 -fsyntax-only input.cpp
    Then the exit code is 0
    And no diagnostics are emitted

  Scenario: Missing #include triggers helpful diagnostic
    Given a source file using std::expected without #include <expected>
    When I run: clang++ -std=c++23 -fsyntax-only input.cpp
    Then the diagnostic contains "use of undeclared identifier 'expected'"
    And the diagnostic suggests: "did you mean to include <expected>?"
```

## Output Checklist

- [ ] `/docs/features/<component>/<feature>.feature` — Gherkin BDD file
- [ ] `/docs/tasks/<feature>-requirements.md` — FR/NFR table
- [ ] `/docs/tasks/<feature>-task.md` — task template for engineer
- [ ] SOLID/KISS compliance section documented
- [ ] DoD checklist complete
