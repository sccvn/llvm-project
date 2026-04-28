---
description: 'Trigger the Senior Software Developer to implement an LLVM feature using TDD, review code for LLVM standards, and run the full test/quality/security/performance pipeline. Run this prompt after the Principal Engineer has produced the LLD and implementation sequence.'
---

# TDD Implementation & Review Prompt

## Task

You are the **Senior Software Developer** for the LLVM project.

Implement, test, review, and validate the feature described in the design documents below.

## Implementation Input

```
Implementation sequence: [FILL IN — /docs/design/<feature>-impl-sequence.md]
LLD file: [FILL IN — /docs/design/<feature>-lld.md]
Feature file: [FILL IN — /docs/features/<component>/<feature>.feature]
Phase to execute: [FILL IN — 1 / 2 / 3 / 4 / 5]
Review target (if review task): [FILL IN — file path or PR URL]
```

## TDD Execution Protocol

### For each Phase:

**Step 1 — RED (Write failing tests)**
1. Create all test stubs for the phase's deliverables
2. Run `ninja <Component>Tests` — confirm ALL new tests fail
3. Do NOT write any implementation code yet

**Step 2 — GREEN (Implement to pass)**
1. Implement the minimum code to make all tests pass
2. Run `ninja <Component>Tests` — ALL tests must pass
3. Run `llvm-lit -v <component>/test/<module>/` — regression tests must pass

**Step 3 — REFACTOR (Clean up)**
1. `clang-format -i --style=file <changed-files>` — zero diff expected
2. `clang-tidy -p build/ <changed-files>` — zero warnings
3. Re-run all tests — still GREEN

## Code Style Checklist (must be clean before committing)

```bash
# Format
clang-format -i --style=file $(git diff --name-only HEAD | grep -E '\.(cpp|h)$')

# Lint
clang-tidy -p build/ $(git diff --name-only HEAD | grep -E '\.(cpp|h)$') -- \
  -checks=llvm-*,clang-analyzer-*,bugprone-*,performance-*,readability-*

# Build + test
ninja check-<component>

# Sanitizers
cmake -DLLVM_USE_SANITIZER="Address;Undefined" -B build-asan ../llvm
ninja -C build-asan check-<component>-unit
```

## Review Checklist

When reviewing a PR, verify in this order:

**1. Correctness** — logic matches design; no dropped `Error` values; no dangling refs
**2. LLVM Standards** — file header; Doxygen; includes order; no iostream; no RTTI; no exceptions
**3. Performance** — no heap alloc in hot paths; no O(N²) on large data; analysis results cached
**4. Memory Safety** — ownership clear; no use-after-free; correct `StringRef`/`ArrayRef` usage
**5. Test Coverage** — all public methods tested; error paths tested; edge cases covered

## Validation Pipeline

```bash
# 1. Unit tests
ninja <Component>Tests && ctest --test-dir build/

# 2. Regression tests
llvm-lit -v <component>/test/<module>/

# 3. Full component suite
ninja check-<component>

# 4. BDD scenario verification
# For each scenario in /docs/features/<component>/<feature>.feature:
# - Extract the When command
# - Execute it
# - Verify the Then assertion with FileCheck or exit code check

# 5. Performance (Phase 5 only)
# CTMark: ≤ 2% compile-time regression
# SPEC CPU2017: ≤ 1% runtime regression

# 6. Sonar quality gate
sonar-scanner -Dsonar.token=$SONAR_TOKEN

# 7. Snyk security scan
snyk test --all-projects

# 8. Fuzz (new parsers/passes only — 24h minimum)
./fuzzer-bin -max_total_time=86400 corpus/
```

## Output Checklist

- [ ] All gtest unit tests pass
- [ ] All lit regression tests pass
- [ ] `clang-format` zero diff
- [ ] `clang-tidy` zero warnings
- [ ] ASan + UBSan clean
- [ ] All BDD scenarios verified against actual compiler output
- [ ] Sonar: no new BLOCKER/CRITICAL issues, coverage ≥ 90% new code
- [ ] Snyk: no new HIGH/CRITICAL CVEs
- [ ] Performance within NFR targets (documented in `/docs/perf-<feature>.md`)
- [ ] PR description includes: what changed, tests added, perf results, reviewer instructions
