# LLVM IR & Pass Infrastructure — Deep Knowledge

## LLVM IR Core Hierarchy
```
Module
  └── Function (+ attributes, calling conv)
        └── BasicBlock (= sequence of Instructions)
              └── Instruction (= Value with type, opcode, operands)
```
All of these inherit from `Value`. The def-use chain is tracked via `Use` objects.

## Key IR Value Types
| Class             | Description |
|-------------------|-------------|
| `Instruction`     | An operation in a BasicBlock |
| `Argument`        | Function parameter |
| `Constant`        | Compile-time constant (ConstantInt, ConstantFP, ConstantExpr...) |
| `GlobalVariable`  | Module-level global |
| `GlobalAlias`     | Alias to another global |
| `Function`        | First-class value (can be passed around) |
| `BasicBlock`      | Block of sequential instructions (terminates with a `TerminatorInst`) |

## LLVM Type System (Static, no RTTI needed)
- `IntegerType` (i1, i8, i32, i64, ...)
- `FloatType`, `DoubleType`, `FP128Type`
- `PointerType` (opaque by default in modern LLVM)
- `ArrayType`, `StructType`, `VectorType`
- `FunctionType`
- `VoidType`

## Querying/Manipulating IR
```cpp
// Type checks (no dynamic_cast!)
if (auto *AI = dyn_cast<AllocaInst>(I)) { ... }
if (isa<ReturnInst>(I)) { ... }

// Iterating
for (BasicBlock &BB : F)
  for (Instruction &I : BB)
    process(I);

// Use-def chain
for (Use &U : I.uses())
  User *User = U.getUser();

// Replace all uses
I.replaceAllUsesWith(NewVal);
```

## Pass Infrastructure (New Pass Manager)
Files: `llvm/include/llvm/Passes/`, `llvm/lib/Passes/`

```cpp
// Function pass
struct MyPass : PassInfoMixin<MyPass> {
  PreservedAnalyses run(Function &F, FunctionAnalysisManager &AM);
};

// Module pass
struct MyModulePass : PassInfoMixin<MyModulePass> {
  PreservedAnalyses run(Module &M, ModuleAnalysisManager &AM);
};

// Register in PassRegistry.def or PassBuilder
```

Pass pipeline run via `opt` tool:
```bash
opt -passes="my-pass,instcombine,gvn" input.ll -o output.ll -S
```

## Key Analysis Passes
| Analysis                | How to Access |
|-------------------------|---------------|
| `DominatorTree`         | `AM.getResult<DominatorTreeAnalysis>(F)` |
| `LoopInfo`              | `AM.getResult<LoopAnalysis>(F)` |
| `ScalarEvolution`       | `AM.getResult<ScalarEvolutionAnalysis>(F)` |
| `AliasAnalysis`         | `AM.getResult<AAManager>(F)` |
| `PostDominatorTree`     | `AM.getResult<PostDominatorTreeAnalysis>(F)` |
| `TargetLibraryInfo`     | `AM.getResult<TargetLibraryAnalysis>(F)` |

## Key Optimization Passes
| Pass                    | What it does |
|-------------------------|--------------|
| `instcombine`           | Instruction combining / simplification |
| `gvn`                   | Global Value Numbering |
| `licm`                  | Loop Invariant Code Motion |
| `loop-unroll`           | Loop unrolling |
| `slp-vectorizer`        | SLP (superword-level parallelism) vectorizer |
| `loop-vectorize`        | Loop vectorizer |
| `inline`                | Function inliner |
| `mem2reg`               | Promote allocas to SSA registers (creates phi nodes) |
| `simplifycfg`           | CFG simplification |
| `dce`                   | Dead code elimination |
| `sroa`                  | Scalar Replacement of Aggregates |

## SelectionDAG (Backend Code Generation)
```
LLVM IR
  ↓ (Instruction Selection)
SelectionDAG (DAGToDAG)
  ↓ (Scheduling)
MachineInstr (MI) / MachineBasicBlock
  ↓ (Register Allocation)
Post-RA code
  ↓ (Emit)
MCInst → Assembly / Object file
```

## GlobalISel (New Code Generation)
Alternative to SelectionDAG using Generic MachineIR (`G_*` opcodes).
- More modular, testable pipeline
- Files: `llvm/lib/CodeGen/GlobalISel/`

## LLVM Intrinsics
Intrinsics are special functions starting with `llvm.`:
- `llvm.memcpy`, `llvm.memmove`, `llvm.memset`
- `llvm.dbg.declare`, `llvm.dbg.value` (debug info)
- `llvm.lifetime.start/end` (stack lifetime markers)
- Target-specific: `llvm.x86.*`, `llvm.aarch64.*`

Defined in `llvm/include/llvm/IR/Intrinsics*.td`

## Debug Info (DWARF)
- Represented as metadata attached to instructions
- `DICompileUnit`, `DISubprogram`, `DILocation`
- `!dbg` metadata on instructions for source location
- Key invariant: profile data and debug info must remain valid after control flow changes (see llvm.instructions.md)
