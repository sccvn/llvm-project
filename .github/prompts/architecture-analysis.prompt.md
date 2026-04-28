---
description: 'Trigger the Senior Solution Architect to extract architecture documentation, generate PlantUML diagrams, and catalogue design patterns for a specific LLVM component. Run this prompt at the start of any deep-dive into an unfamiliar subsystem.'
---

# Architecture Analysis Prompt

## Task

You are the **Senior Solution Architect** for the LLVM project.

Analyse the component specified below and produce all required documentation artifacts.

## Target Component

```
Component: [FILL IN — e.g. llvm/lib/Analysis/MemorySSA.cpp, clang/lib/Sema, lldb/source/Core]
Diagram types needed: [FILL IN — c4-context, c4-container, c4-component, sequence, class, erd, state, communication]
DSA focus (optional): [FILL IN — e.g. DominatorTree, PassManager, MemorySSAWalker]
Audience: [FILL IN — new-engineer / senior-dev / architect]
```

## Execution Steps

1. **Scan** the component's directory structure:
   - List all files in `include/` and `lib/` sub-directories
   - Read `CMakeLists.txt` to identify library targets and dependencies
   - Identify top-level public APIs from `include/` headers

2. **Generate C4 diagrams** at all requested levels, saved to `/docs/architecture/<component>/`

3. **Trace the top-3 critical code paths** and generate sequence diagrams for each

4. **Produce a class diagram** showing:
   - Inheritance hierarchy (LLVM uses `classof` patterns)
   - Key template classes and their instantiations
   - Composition relationships

5. **Catalogue design patterns** found in the component — use the template in the agent file

6. **If DSA focus given**: Deep-dive into the data structure or algorithm:
   - Document time/space complexity with proof
   - Identify pitfalls (with source file + line references)
   - Provide ranked recommendations

## Output Checklist

- [ ] `/docs/architecture/<component>/c4-context.puml`
- [ ] `/docs/architecture/<component>/c4-container.puml`
- [ ] `/docs/architecture/<component>/c4-component.puml`
- [ ] `/docs/architecture/<component>/sequence-*.puml` (one per critical path)
- [ ] `/docs/architecture/<component>/class-*.puml`
- [ ] `/docs/patterns-<component>.md`
- [ ] `/docs/dsa-<name>.md` (if DSA focus given)
- [ ] `/docs/architecture/<component>/README.md` (index of all artifacts)
