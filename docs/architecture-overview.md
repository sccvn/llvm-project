# LLVM Project — Architecture Overview

> **Role**: Senior Solution Architect — Phase 1 Architecture Output  
> **Scope**: Entire LLVM mono-repo (`llvm-project`)  
> **Audience**: New engineers, senior developers, architects  
> **Date**: 2026-04-28

---

## Table of Contents

1. [Repository Structure](#1-repository-structure)
2. [Component Relationships](#2-component-relationships)
3. [LLVM Core IR & Pass Pipeline](#3-llvm-core-ir--pass-pipeline)
4. [Clang Frontend](#4-clang-frontend)
5. [LLDB Debugger](#5-lldb-debugger)
6. [MLIR](#6-mlir)
7. [LLD Linker](#7-lld-linker)
8. [Code Generation Pipeline](#8-code-generation-pipeline)
9. [Cross-Cutting Concerns](#9-cross-cutting-concerns)
10. [Build System](#10-build-system)
11. [Diagram Index](#11-diagram-index)

---

## 1. Repository Structure

The LLVM project is a **mono-repo** hosting 15+ sub-projects, each a self-contained library
or tool that builds on LLVM's shared infrastructure.

```
llvm-project/
├── llvm/          LLVM core: IR, passes, analysis, codegen, MC layer
├── clang/         C/C++/ObjC/CUDA frontend; libclang; libTooling
├── clang-tools-extra/ clang-tidy, clangd, clang-format, include-cleaner
├── lldb/          Debugger; SB API; expression evaluator (uses Clang)
├── lld/           Multi-target linker (ELF, COFF, MachO, Wasm)
├── mlir/          Multi-level IR framework; dialect ecosystem
├── flang/         Fortran frontend (MLIR-based FIR → LLVM IR)
├── flang-rt/      Fortran runtime library
├── compiler-rt/   Compiler runtime: asan, ubsan, tsan, profile, builtins
├── libcxx/        libc++ — LLVM's C++ standard library
├── libcxxabi/     libc++abi — C++ ABI support
├── libunwind/     LLVM unwind library
├── openmp/        OpenMP runtime
├── polly/         Polyhedral loop optimizer (uses LLVM Passes)
├── bolt/          Post-link binary optimizer (uses LLVM MC)
├── offload/       GPU offloading runtime (OpenMP/HIP target offload)
└── third-party/   Vendored: googletest, benchmark, pexpect, etc.
```

### Dependency Hierarchy

```
          ┌──────────────────────────────────────────────┐
          │                Applications                   │
          │  clang  lldb  lld  flang  mlir-opt  bolt      │
          └────────────────────┬─────────────────────────┘
                               │
          ┌────────────────────▼─────────────────────────┐
          │              LLVM Core Libraries               │
          │  IR  Analysis  Transforms  CodeGen  MC  LTO   │
          └────────────────────┬─────────────────────────┘
                               │
          ┌────────────────────▼─────────────────────────┐
          │           Support & ADT (no IR deps)          │
          │  StringRef  SmallVector  DenseMap  Error  FS  │
          └──────────────────────────────────────────────┘
```

---

## 2. Component Relationships

```
  Source Code (C/C++/Fortran/etc.)
         │
         ▼
  ┌─────────────┐    ┌──────────────┐
  │   Clang /   │    │    Flang /   │
  │   Frontend  │    │    MLIR FE   │
  └──────┬──────┘    └──────┬───────┘
         │                  │ (lowers via MLIR)
         ▼                  ▼
  ┌──────────────────────────────┐
  │         LLVM IR (SSA)        │
  │  Module → Function → BB →   │
  │         Instruction          │
  └──────────────┬───────────────┘
                 │
         ┌───────▼────────┐
         │  Opt Pipeline  │  (PassManager: inliner, GVN,
         │  (llvm/lib/    │   vectorise, InstCombine …)
         │  Transforms/)  │
         └───────┬────────┘
                 │
         ┌───────▼────────┐
         │   CodeGen      │  SelectionDAG / GlobalISel
         │ (MachineInstr) │  RegAlloc → PrologEpilog
         └───────┬────────┘
                 │
         ┌───────▼────────┐
         │   MC Layer     │  MCInst → MCStreamer
         │  (llvm/MC/)    │  → ELF/COFF/MachO object
         └───────┬────────┘
                 │
         ┌───────▼────────┐
         │    LLD         │  Links objects → executable
         └───────┬────────┘
                 │
         ┌───────▼────────┐
         │   Executable   │  Debugged by LLDB
         └────────────────┘
```

---

## 3. LLVM Core IR & Pass Pipeline

### IR Object Model

LLVM IR is a typed, SSA (Static Single Assignment) intermediate representation.
The object model hierarchy is:

```
LLVMContext           — owns type/metadata uniquing tables
  └── Module          — compilation unit: globals + functions + metadata
        └── Function  — CFG of BasicBlocks + argument list
              └── BasicBlock     — linear sequence ending with terminator
                    └── Instruction  — single operation (add/load/call/br…)
```

Every `Instruction` is also a `Value` (its result), and carries a `Use` list tracking
all places it is used (the "def-use chain"). `replaceAllUsesWith()` traverses this list
in O(n) to rewrite all uses.

**SSA Properties**:
- Every value is defined exactly once.
- `PHINode` merges values from different predecessor blocks at control-flow join points.
- `mem2reg` promotion converts `alloca`/`load`/`store` patterns to SSA `PHINode`s.

### New Pass Manager (NPM)

The NPM introduced in LLVM 14+ separates concerns:

| Concept | Type | Role |
|---|---|---|
| **Pass** | `ModulePass`, `FunctionPass`, `LoopPass`, `CGSCCPass` | Transforms IR |
| **Analysis** | `AnalysisInfoMixin<T>` | Computes & caches facts about IR |
| **PassManager** | `ModulePassManager` etc. | Orders passes, calls `run()` |
| **AnalysisManager** | `AnalysisManager<IRUnit>` | Lazy computation + caching |
| **PreservedAnalyses** | Bitmask | Communicates which caches remain valid |

**Default O2 pipeline** (abbreviated):
```
AlwaysInliner → IPSCCPPass → GlobalDCEPass
→ [per-SCC: Inliner → InstCombine → GVN → LICM]
→ SLPVectorizer → LoopVectorize
→ AggressiveDCE → LoopUnroll → CFGSimplification
```

### Key Analysis Passes

| Analysis | Purpose |
|---|---|
| `DominatorTree` | O(n·α) Lengauer-Tarjan; required by most transforms |
| `LoopInfo` | Discovers natural loops using backedge detection |
| `ScalarEvolution` | Symbolic closed-form for loop induction variables |
| `MemorySSA` | SSA form over memory: tracks memory defs/uses/phis |
| `AliasAnalysis` | Pointer alias queries (BasicAA, TBAA, ScopedNoAlias) |
| `CallGraph` | Inter-procedural call relationships |
| `LazyCallGraph` | Lazy, SCC-aware call graph for the NPM CGSCC pipeline |

---

## 4. Clang Frontend

### Pipeline Stages

```
Source Text
  → [Lexer/Preprocessor]  → Token stream
  → [Parser]              → AST (via Sema callbacks)
  → [Sema]                → Typed, resolved AST
  → [CodeGen]             → LLVM IR Module
```

### AST Node Taxonomy

| Category | Key Classes |
|---|---|
| Declarations | `TranslationUnitDecl`, `FunctionDecl`, `CXXRecordDecl`, `VarDecl` |
| Statements | `CompoundStmt`, `IfStmt`, `ForStmt`, `ReturnStmt` |
| Expressions | `CallExpr`, `BinaryOperator`, `DeclRefExpr`, `CastExpr` |
| Types | `BuiltinType`, `PointerType`, `RecordType`, `FunctionProtoType` |

`QualType` wraps `Type*` with a 3-bit qualifier mask (const/volatile/restrict) in the
low bits of the pointer — enabling cheap qualifier comparison.

### Sema Highlights

- **Name lookup**: follows C++ scope rules; handles using-declarations and ADL.
- **Overload resolution**: weighted candidate set with implicit conversions.
- **Template instantiation**: lazy on first use; full specialisation vs. partial.
- **Deferred diagnostics**: some errors are suppressed in template contexts and
  re-emitted at instantiation time.

### Static Analyzer (CSA)

The Clang Static Analyzer performs **symbolic execution** over the clang CFG:
- `ExprEngine` steps through AST nodes, maintaining a `ProgramState` (symbolic store + constraints).
- Checkers register for AST/statement/pre-post call events.
- Bug reports are path-sensitive: the full execution trace is reported.

---

## 5. LLDB Debugger

### Architecture Pillars

| Layer | Purpose |
|---|---|
| **SB API** (Scripting Bridge) | Stable C++ / Python / Lua public API |
| **CommandInterpreter** | Parses user commands, dispatches to `CommandObject` handlers |
| **Target / Process / Thread / Frame** | Logical model of the debuggee |
| **Plugins** | Process backends (gdb-remote, elf-core), ObjectFile parsers, SymbolFile readers |
| **Expression Evaluator** | JIT-compiles C++ via embedded Clang + LLVM ORC |

### Plugin Architecture

LLDB uses a **plugin registry** (`PluginManager`) where each plugin type registers
a `Create()` factory.  At runtime, LLDB iterates available plugins and picks the first
that claims the target (`MagicNumber`, `ObjectFileType`, etc.).

Plugin types:
- `ProcessPlugin` — controls inferior process (ptrace, gdb-remote, mach-o task port)
- `ObjectFilePlugin` — parses binary formats (ELF, MachO, COFF, XCOFF)
- `SymbolFilePlugin` — reads debug info (DWARF, PDB, NativePDB, Breakpad)
- `LanguagePlugin` — language-specific demangle, formatters, type systems
- `PlatformPlugin` — host/remote platform capabilities

### DWARF Symbol Resolution

```
Module load
  → SymbolFile::CreateInstance() picks DWARF plugin
  → DWARFDebugInfo indexes .debug_info compile units
  → SymbolFileDWARF::FindFunctions() searches .debug_pubnames / DWARF5 index
  → DIE walker resolves DW_TAG_subprogram → lldb::Function
  → LineTable entries map PC ranges → source file:line
```

---

## 6. MLIR

### Core Concepts

| Concept | Description |
|---|---|
| `Operation` | Universal IR node; holds regions, blocks, values, attributes, types |
| `Region` | List of `Block`s attached to an `Operation`; models control flow or bodies |
| `Block` | List of `Operation`s; has `BlockArgument`s analogous to LLVM `PHINode`s |
| `Value` | SSA result of an `Operation` or a `BlockArgument` |
| `Dialect` | Namespace grouping related ops, types, attrs (e.g. `arith`, `linalg`, `llvm`) |
| `Interface` | Cross-dialect contracts (e.g. `CallOpInterface`, `InferTypeOpInterface`) |

### Dialect Lowering Pipeline

MLIR progressively lowers high-level dialects to LLVM dialect then to LLVM IR:

```
linalg.matmul          (high-level, abstract)
  ↓ LinalgToLoops
scf.for / linalg.yield (loop abstraction)
  ↓ SCFToControlFlow
cf.br / cf.cond_br     (CFG-level)
  ↓ ArithToLLVM + ConvertMemRefToLLVM
llvm.add, llvm.getelementptr  (LLVM dialect)
  ↓ mlir-translate --mlir-to-llvmir
llvm::Module (native LLVM IR)
```

### ODS (Op Definition Spec)

Operations are declared in TableGen `.td` files using ODS:
```tablegen
def Arith_AddFOp : Arith_Op<"addf", [SameOperandsAndResultType]> {
  let summary = "floating-point addition";
  let arguments = (ins AnyFloat:$lhs, AnyFloat:$rhs);
  let results = (outs AnyFloat:$result);
  let hasFolder = 1;
}
```
`mlir-tblgen` generates `ArithOps.h.inc` and `ArithOps.cpp.inc` with C++ op classes,
verifiers, folders, and `build()` methods.

---

## 7. LLD Linker

### Design Principles

LLD's design prioritises **speed** through:
1. **Parallel symbol resolution** — concurrent I/O + parsing of input objects.
2. **In-memory section merging** — avoid temp files; all sections stay in RAM.
3. **Minimal passes** — single pass over symbols, one pass over relocations.

### ELF Linker Flow

```
Parse inputs (parallel)
  → Build symbol table (global + local)
  → Process LTO modules (ThinLTO: parallel codegen)
  → Assign output sections (linker script or default layout)
  → Compute sizes & addresses (virtual address layout)
  → Apply relocations
  → Write output file (parallel section writes)
```

### Format Support Matrix

| Format | Sub-project | Key Features |
|---|---|---|
| ELF | `lld/ELF` | Most targets; ICF; GC sections; partitioning |
| COFF/PE | `lld/COFF` | Windows; PDB gen; import libs; SEH |
| Mach-O | `lld/MachO` | macOS/iOS; dylib; code signing; fat binaries |
| Wasm | `lld/wasm` | WebAssembly module format; bulk-memory |

---

## 8. Code Generation Pipeline

LLVM's CodeGen translates LLVM IR (infinite virtual regs, SSA) to machine code
(finite physical regs, non-SSA) through a multi-stage pipeline:

### Stage Overview

| Stage | Input | Output | Key Class |
|---|---|---|---|
| IR Lowering | `llvm::Function` | `SelectionDAG` | `SelectionDAGBuilder` |
| Type Legalisation | SelectionDAG | Legal-type DAG | `SelectionDAGLegalize` |
| Op Legalisation | Legal-type DAG | Target-legal DAG | `LegalizeDAG` |
| Instruction Selection | SelectionDAG | `MachineInstr` (vregs) | `SelectionDAGISel` / `GlobalISel` |
| SSA Machine Passes | MachineFunction (SSA) | Optimised MachineFunction | `MachineLICM`, `MachineCSE` |
| Register Allocation | vregs | physical regs | `RAGreedy` / `RAFast` |
| Prologue/Epilogue | MachineFunction | Stack frame inserted | `PrologEpilogInserter` |
| MC Emission | MachineInstr | MCInst → object | `AsmPrinter` → `MCStreamer` |

### GlobalISel (New Instruction Selection)

`GlobalISel` (`llvm/lib/CodeGen/GlobalISel/`) provides an alternative to SelectionDAG
operating on a `MachineFunction` directly in SSA form via generic opcodes (`G_ADD`, `G_LOAD`):

```
IRTranslator  →  Legalizer  →  RegBankSelect  →  InstructionSelect
```
Benefits: better debug info, incremental lowering, easier testing.

---

## 9. Cross-Cutting Concerns

### Error Handling

LLVM uses `llvm::Expected<T>` / `llvm::Error` everywhere — see [patterns-llvm.md](patterns-llvm.md)
section 10.  Exceptions are disabled project-wide (`-fno-exceptions`).

### Thread Safety

- `LLVMContext` is **not** thread-safe — one context per thread.
- `ThreadSafeModule` (ORC JIT) wraps a Module with a mutex for concurrent JIT.
- `AnalysisManager` caches are guarded by `llvm::sys::SmartRWMutex` in parallel builds.

### Memory Ownership

| Mechanism | Use Case |
|---|---|
| `std::unique_ptr<T>` | Single-owner heap objects (Module, MemoryBuffer) |
| `BumpPtrAllocator` | Short-lived, bulk-allocated objects (AST nodes, MCInst) |
| `ilist` intrusive node | Instructions, BasicBlocks, Functions in IR lists |
| Raw pointer (non-owning) | Operand references, analysis results, parent back-pointers |
| `ArrayRef<T>` | Non-owning view over contiguous data |

### Debug Information

LLVM embeds DWARF metadata in IR as `DINode` metadata nodes on instructions and functions.
The `CGDebugInfo` class in `clang/lib/CodeGen/` populates these during IR emission.
`DWARFContext` in `llvm/lib/DebugInfo/DWARF/` reads them back for tooling/debuggers.

---

## 10. Build System

LLVM uses **CMake** exclusively.  Key conventions:

```cmake
# Declaring a library
add_llvm_component_library(LLVMAnalysis
  AliasAnalysis.cpp
  ...
  LINK_COMPONENTS Core Support)

# Declaring a tool
add_llvm_tool(opt opt.cpp)
target_link_libraries(opt PRIVATE LLVMPasses LLVMIRReader)

# TableGen
tablegen(LLVM X86GenInstrInfo.inc -gen-instr-info)
add_public_tablegen_target(X86CommonTableGen)
```

**Important CMake variables**:

| Variable | Effect |
|---|---|
| `LLVM_TARGETS_TO_BUILD` | Comma-list of ISA backends (X86;AArch64;RISCV…) |
| `LLVM_ENABLE_PROJECTS` | Which sub-projects to build (clang;lldb;lld…) |
| `LLVM_ENABLE_ASSERTIONS` | Enables `assert()` and `llvm_unreachable()` checks |
| `LLVM_USE_SANITIZER` | Address / UB / Thread sanitizer |
| `LLVM_BUILD_TESTS` | Build gtest unit tests |
| `CMAKE_BUILD_TYPE` | Debug / Release / RelWithDebInfo |

**Recommended build**:
```bash
cmake -S llvm -B build -G Ninja \
  -DLLVM_ENABLE_PROJECTS="clang;lld;lldb" \
  -DLLVM_TARGETS_TO_BUILD="X86;AArch64;RISCV" \
  -DCMAKE_BUILD_TYPE=RelWithDebInfo \
  -DLLVM_ENABLE_ASSERTIONS=ON
ninja -C build check-llvm check-clang
```

---

## 11. Diagram Index

All PlantUML diagrams live under `docs/architecture/` and can be rendered with any
PlantUML-compatible tool (VS Code PlantUML extension, plantuml.com, IntelliJ).

### LLVM Core IR (`docs/architecture/llvm-ir/`)

| File | Type | Description |
|---|---|---|
| [c4-context.puml](architecture/llvm-ir/c4-context.puml) | C4 Context | LLVM Core in system context |
| [c4-container.puml](architecture/llvm-ir/c4-container.puml) | C4 Container | Library-level breakdown |
| [c4-component.puml](architecture/llvm-ir/c4-component.puml) | C4 Component | IR library internals |
| [class-value-hierarchy.puml](architecture/llvm-ir/class-value-hierarchy.puml) | Class | `Value` → `Instruction` hierarchy |
| [sequence-pass-pipeline.puml](architecture/llvm-ir/sequence-pass-pipeline.puml) | Sequence | NPM pass execution flow |
| [erd-debug-info.puml](architecture/llvm-ir/erd-debug-info.puml) | ERD | DWARF metadata entity model |

### Clang Frontend (`docs/architecture/clang/`)

| File | Type | Description |
|---|---|---|
| [c4-context.puml](architecture/clang/c4-context.puml) | C4 Context | Clang in system context |
| [c4-container.puml](architecture/clang/c4-container.puml) | C4 Container | Clang library breakdown |
| [class-ast-hierarchy.puml](architecture/clang/class-ast-hierarchy.puml) | Class | Decl/Stmt/Expr/Type hierarchy |
| [sequence-compilation.puml](architecture/clang/sequence-compilation.puml) | Sequence | Full source → object file flow |

### LLDB (`docs/architecture/lldb/`)

| File | Type | Description |
|---|---|---|
| [c4-container.puml](architecture/lldb/c4-container.puml) | C4 Container | LLDB subsystem breakdown |
| [sequence-debug-session.puml](architecture/lldb/sequence-debug-session.puml) | Sequence | Breakpoint set & variable inspection |

### MLIR (`docs/architecture/mlir/`)

| File | Type | Description |
|---|---|---|
| [c4-container.puml](architecture/mlir/c4-container.puml) | C4 Container | MLIR library breakdown |
| [sequence-lowering.puml](architecture/mlir/sequence-lowering.puml) | Sequence | Linalg → LLVM IR lowering |

### LLD (`docs/architecture/lld/`)

| File | Type | Description |
|---|---|---|
| [c4-container.puml](architecture/lld/c4-container.puml) | C4 Container | LLD format-specific linkers |

### CodeGen (`docs/architecture/codegen/`)

| File | Type | Description |
|---|---|---|
| [state-codegen-pipeline.puml](architecture/codegen/state-codegen-pipeline.puml) | State | MachineFunction lifecycle |

### Design Patterns

| File | Description |
|---|---|
| [patterns-llvm.md](../patterns-llvm.md) | 10 key design patterns with examples and pitfalls |
