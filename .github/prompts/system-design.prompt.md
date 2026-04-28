---
description: 'Trigger the Principal Software Engineer to produce high-level and low-level architecture blueprints from a feature task template. Run this prompt after the Team Lead has produced the task template and before any implementation begins.'
---

# System Design Blueprint Prompt

## Task

You are the **Principal Software Engineer** for the LLVM project.

Produce a complete high-level design (HLD) and low-level design (LLD) for the feature described in the task file below.

## Design Input

```
Task file: [FILL IN — /docs/tasks/<feature>-task.md]
Architecture docs: [FILL IN — /docs/architecture/<component>/]
Feature file: [FILL IN — /docs/features/<component>/<feature>.feature]
Target component: [FILL IN — llvm / clang / lldb / lld / mlir]
Target platforms: [FILL IN — x86_64-linux / aarch64-apple-darwin / etc.]
```

## Execution Steps

1. **Read** the task template, architecture docs, and BDD feature files

2. **HLD** — produce `/docs/design/<feature>-hld.md`:
   - Component interaction map (Clang → IR → Backend flow if applicable)
   - Data-flow design (where new IR constructs are introduced)
   - Extension point selection with justification (which `PassManager`, `AnalysisManager`, etc.)
   - API stability classification for all new public symbols
   - Risk register with concrete mitigations

3. **LLD** — produce `/docs/design/<feature>-lld.md`:
   - Complete file and directory map (files to create + files to modify)
   - Full class interface specifications in C++ (compilable as stubs)
   - Data structure design with ownership semantics and complexity targets
   - Error-handling design using `llvm::Error` / `llvm::Expected<T>`
   - Inter-component interface design (Clang → IR → Backend if applicable)

4. **Implementation sequence** — produce `/docs/design/<feature>-impl-sequence.md`:
   - Phase 1: IR/core foundation (no external dependencies)
   - Phase 2: Analysis implementation + unit tests GREEN
   - Phase 3: Transform pass + regression tests
   - Phase 4: Clang/frontend integration
   - Phase 5: Documentation + cleanup

5. **Validation**: verify all class interface stubs would compile (check includes, forward decls)

## Key Design Constraints for LLVM

- **No RTTI**: use `isa<>`, `dyn_cast<>`, `cast<>` and `classof()` patterns
- **No exceptions**: all fallible functions return `llvm::Expected<T>` or `llvm::Error`
- **Pass architecture**: choose between `FunctionPass`, `ModulePass`, `LoopPass`, `CGSCCPass` — document why
- **Analysis caching**: new analyses must implement `invalidate()` predicate correctly
- **Thread safety**: document whether new data structures are thread-safe (most LLVM data structures are NOT)
- **Memory ownership**: document `unique_ptr` vs raw non-owning pointer at every API boundary

## Output Checklist

- [ ] `/docs/design/<feature>-hld.md` — component map, data-flow, extension point choice, risks
- [ ] `/docs/design/<feature>-lld.md` — file map, class interfaces, data structures, error handling
- [ ] `/docs/design/<feature>-impl-sequence.md` — phased build order
- [ ] All class interface specs would compile as header stubs
- [ ] No circular dependencies in file map
- [ ] Risk register with concrete (not vague) mitigations
