# Instructions — Onboarding Guide

This directory contains GitHub Copilot instruction files that govern agent behaviour in the LLVM project.

## Files in This Directory

| File | Scope (`applyTo`) | Purpose |
|---|---|---|
| [HIVE_Hierarchical.instructions.md](HIVE_Hierarchical.instructions.md) | `**/*` | Defines the 4-agent coordination model, workflow phases, and handoff protocol |
| [llvm.instructions.md](llvm.instructions.md) | `llvm/**/*` | LLVM core code review rules (control flow, profile data, debug info) |
| [lldb.instructions.md](lldb.instructions.md) | `lldb/**/*` | LLDB-specific coding standards (snake_case vars, m_ prefix, etc.) |

## How Instruction Files Work

Instruction files are automatically applied to Copilot chat sessions when the user is working on a file matching the `applyTo` glob pattern in the frontmatter. They constrain or guide Copilot's behaviour for all agents in scope.

## Adding New Instructions

1. Create a new `.instructions.md` file in this directory
2. Add frontmatter:
   ```yaml
   ---
   applyTo: '<glob-pattern>'  # e.g. clang/**/* or mlir/**/*
   ---
   ```
3. Write rules in Markdown — keep them concise and actionable
4. Reference the relevant LLVM component documentation (e.g. `https://llvm.org/docs/CodingStandards.html`)

## Existing Component Coverage

| Component | Has Instructions? | Notes |
|---|---|---|
| `llvm/` | ✅ | `llvm.instructions.md` — focus on control flow & debug info |
| `lldb/` | ✅ | `lldb.instructions.md` — full coding standards |
| `clang/` | ❌ | Add `clang.instructions.md` if needed |
| `mlir/` | ❌ | Add `mlir.instructions.md` if needed |
| `lld/` | ❌ | Add `lld.instructions.md` if needed |
| `flang/` | ❌ | Add `flang.instructions.md` if needed |
