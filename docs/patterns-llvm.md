# LLVM Project — Design Patterns Reference

## Overview

This document catalogues the recurring design patterns used across the LLVM mono-repo.
Each entry includes the pattern name, where it appears, the C++ idiom used, and notes on pitfalls.

---

## 1. RTTI-Free Polymorphism (`classof` + `isa<>` / `cast<>` / `dyn_cast<>`)

### Pattern
LLVM prohibits C++ RTTI (`dynamic_cast`, `typeid`).  All polymorphic downcasting goes through
the **`llvm::isa<>` family** of templates backed by a `classof(const Base*)` static method
on each leaf type, and a `SubclassID` integer stored in the base.

### Key Files
- `llvm/include/llvm/Support/Casting.h` — `isa<>`, `cast<>`, `dyn_cast<>`, `cast_if_present<>`
- `llvm/include/llvm/IR/Value.h` — `SubclassID` field, `Value::ValueTy` enum
- `llvm/include/llvm/IR/Instruction.h` — `getOpcode()` used as discriminator

### Example
```cpp
if (auto *CI = dyn_cast<CallInst>(I)) {
    Function *F = CI->getCalledFunction();
}
```

### Pitfalls
- **Never** use `static_cast<>` to downcast `Value*` without first checking `isa<>`.
- `cast<>` asserts in debug builds — use `dyn_cast<>` when the cast may fail.
- `classof()` must be consistent: all subclasses must be listed in the range check.

---

## 2. Intrusive Doubly-Linked List (`llvm::ilist` / `iplist`)

### Pattern
LLVM containers (`BasicBlock::InstList`, `Function::BasicBlockList`) use **intrusive lists**
where the list node links are embedded inside the contained object (`ilist_node<T>`).
This avoids heap allocation for list nodes and enables O(1) insertion/removal given an iterator.

### Key Files
- `llvm/include/llvm/ADT/ilist.h`, `ilist_node.h`
- `llvm/include/llvm/IR/SymbolTableListTraits.h` — custom traits for IR lists
- `llvm/include/llvm/IR/BasicBlock.h` — `InstListType`

### Traits
`SymbolTableListTraits<T>` intercepts `addNodeToList` / `removeNodeFromList`
to maintain the `ValueSymbolTable` invariant automatically.

### Pitfalls
- Iterators are **invalidated** when an element is moved to another list.
- `eraseFromParent()` is the safe removal API; raw `erase()` skips traits callbacks.
- Misuse of `splice()` across parent boundaries corrupts parent pointers.

---

## 3. Pass / Analysis Manager (Composable Pipeline Pattern)

### Pattern
The **New Pass Manager (NPM)** separates transformation passes from analysis passes via
`AnalysisManager<IRUnit>`. Passes declare `static AnalysisKey Key` and implement
`run(IRUnit&, AnalysisManager<IRUnit>&) → PreservedAnalyses`.

Caching: `AnalysisManager` caches results keyed by `(AnalysisKey*, IRUnit*)`.
Invalidation: `PreservedAnalyses` bitmask communicates which analyses survive a transform.

### Key Files
- `llvm/include/llvm/IR/PassManager.h`
- `llvm/include/llvm/IR/PassManagerImpl.h`
- `llvm/lib/IR/PassManager.cpp`

### Structure
```
ModulePassManager
 └─ ModuleToPostOrderCGSCCPassAdaptor
     └─ CGSCCToFunctionPassAdaptor
         └─ FunctionToLoopPassAdaptor
             └─ LoopPassManager
```

### Pitfalls
- Analyses are **lazy**: results are computed on first `getResult<>()` call.
- `PA.abandon<X>()` must be called if a pass invalidates analysis X — forgetting
  causes stale cached results and miscompilations.
- Legacy PM (`PassManager.h` in `LegacyPassManagers.h`) still exists for some targets
  — do not mix NPM and legacy PM APIs.

---

## 4. Visitor Pattern (`InstVisitor<>`, `RecursiveASTVisitor<>`)

### Pattern
LLVM uses the **CRTP-based visitor** to dispatch on instruction/node type without
virtual functions.

**LLVM IR**: `llvm::InstVisitor<Derived>` — override `visitCallInst`, `visitBranchInst`, etc.

**Clang AST**: `clang::RecursiveASTVisitor<Derived>` — override `VisitFunctionDecl`,
`VisitCallExpr`, etc.  The base class provides pre/post-order traversal of the entire AST.

### Key Files
- `llvm/include/llvm/IR/InstVisitor.h`
- `clang/include/clang/AST/RecursiveASTVisitor.h`

### Example
```cpp
struct MyVisitor : InstVisitor<MyVisitor> {
    void visitCallInst(CallInst &CI) { /* ... */ }
    void visitReturnInst(ReturnInst &RI) { /* ... */ }
};
MyVisitor V;
V.visit(*F); // visits all instructions in Function F
```

### Pitfalls
- Forgetting to call `Base::VisitXxx()` in Clang RAV suppresses traversal into children.
- `InstVisitor::visit(BasicBlock&)` iterates a **copy** of the instruction list;
  erasing instructions inside the visitor requires care to avoid iterator invalidation.

---

## 5. Builder Pattern (`IRBuilder<>`, `OpBuilder`)

### Pattern
**LLVM IRBuilder** and **MLIR OpBuilder** provide a fluent, stateful API for constructing IR.
The builder holds an insertion point and a `DebugLoc`; every `Create*()` / `create<>()` call
inserts a new instruction/operation at the current point.

### Key Files
- `llvm/include/llvm/IR/IRBuilder.h`
- `mlir/include/mlir/IR/Builders.h`

### LLVM Example
```cpp
IRBuilder<> B(BB);       // insert at end of BB
Value *Sum = B.CreateAdd(A, B_val, "sum");
Value *Cmp = B.CreateICmpSLT(Sum, Zero);
B.CreateCondBr(Cmp, TrueBB, FalseBB);
```

### Template Policy
`IRBuilder<FolderT, InserterT>` — default `ConstantFolder` folds constant operands
at build time.  Use `NoFolder` in tests to suppress folding.

### Pitfalls
- The builder's insertion point is **not** updated automatically when blocks are split.
- `B.SetInsertPoint(I)` inserts *before* `I` — not after.
- Creating a `PHINode` requires all predecessor values to be available; add incoming
  values after creating downstream blocks.

---

## 6. Factory + Uniquing (`LLVMContext` Type Tables, `MDNode::get()`)

### Pattern
Types and metadata nodes are **uniqued** per `LLVMContext` — calling `IntegerType::get(Ctx, 32)`
twice returns the **same pointer**.  This is implemented via hash-consing maps
inside `LLVMContextImpl`.

### Key Files
- `llvm/lib/IR/LLVMContextImpl.h` — `IntegerTypes`, `FunctionTypes`, `MDNodeSet`
- `llvm/lib/IR/Type.cpp`
- `llvm/lib/IR/Metadata.cpp` — `MDNode::uniquify()`

### Pitfalls
- **Never** delete a `Type*` or uniqued `MDNode*` manually — they are owned by the context.
- Comparing types: `TypeA == TypeB` is valid because they are uniqued pointers.
- `DINode` uniquing is gated on `isDistinct()` — distinct nodes bypass the hash table.

---

## 7. Observer / Broadcaster Pattern (LLDB)

### Pattern
LLDB uses an explicit **Broadcaster / Listener** event model instead of virtual callbacks.
`Broadcaster` fires typed `Event` objects; `Listener` polls or waits on a queue.
`Process`, `Target`, `Thread` are all `Broadcaster` subclasses.

### Key Files
- `lldb/include/lldb/Utility/Broadcaster.h`
- `lldb/include/lldb/Utility/Listener.h`
- `lldb/include/lldb/Utility/Event.h`

### Events
| Broadcaster | Key Events |
|---|---|
| `Process` | `eEventIDStateChanged`, `eEventIDSTDOUT` |
| `Target` | `eEventIDBreakpointChanged`, `eEventIDModulesLoaded` |
| `Thread` | `eEventIDStackChanged` |

### Pitfalls
- Listeners must `StartListeningForEvents()` **before** the event fires or they miss it.
- `GetEventTypeNames()` is mandatory for debugging — missing names produce opaque events.
- SB API callbacks run on the listener thread, not the main thread.

---

## 8. Strategy Pattern — `TargetLowering` / `TargetInstrInfo`

### Pattern
CodeGen uses the **Strategy** pattern via pure-virtual `TargetLowering` and `TargetInstrInfo`
interfaces.  Each ISA provides a concrete subclass (`X86TargetLowering`,
`AArch64InstrInfo`), selected at runtime by `TargetMachine::createTargetLowering()`.

### Key Files
- `llvm/include/llvm/CodeGen/TargetLowering.h`
- `llvm/include/llvm/CodeGen/TargetInstrInfo.h`
- `llvm/lib/Target/X86/X86ISelLowering.cpp`
- `llvm/lib/Target/AArch64/AArch64InstrInfo.cpp`

### Pitfalls
- `TargetLowering::getOperationAction(Op, VT)` returns `Legal/Expand/Custom/LibCall`.
  Returning `Custom` without implementing `LowerOperation()` triggers an assertion.
- `Custom` lowering must handle **all** legal value types for the op, not just the expected ones.

---

## 9. TableGen Code Generation (DSL → C++ Tables)

### Pattern
LLVM uses a domain-specific language (**TableGen**, `.td` files) to declaratively specify:
- **Instruction definitions** (`InstrInfo.td`) → `*GenInstrInfo.inc`
- **Register definitions** (`RegisterInfo.td`) → `*GenRegisterInfo.inc`
- **Intrinsics** (`Intrinsics.td`) → `llvm/include/llvm/IR/IntrinsicImpl.inc`
- **MLIR ops** (ODS `.td`) → `*Ops.h.inc`, `*Ops.cpp.inc`

The `llvm-tblgen` / `mlir-tblgen` tools process `.td` files at build time via
CMake `tablegen()` macros.

### Pitfalls
- Changing a `.td` file forces rebuild of all `.inc` consumers — keep `include` sets minimal.
- MLIR ODS: if `hasVerifier = 1`, a `verify()` method **must** be hand-written; omitting it
  silently skips verification.
- Instruction defs must list all operand types in `dag` format exactly matching the
  `SelectionDAG` node shape or `isel` patterns will silently fail to match.

---

## 10. Expected<T> / Error — Monadic Error Propagation

### Pattern
LLVM forbids exceptions.  Instead it uses `llvm::Expected<T>` (success value or `Error`)
and `llvm::Error` (error-only).  Callers **must** check or consume the error; unchecked
`Expected<T>` triggers an assertion on destruction.

### Key Files
- `llvm/include/llvm/Support/Error.h`

### Example
```cpp
llvm::Expected<std::unique_ptr<llvm::Module>> ModOrErr =
    llvm::parseBitcodeFile(MB, Context);
if (!ModOrErr)
    return ModOrErr.takeError();
auto Mod = std::move(*ModOrErr);
```

### Combinators
| Function | Purpose |
|---|---|
| `llvm::handleErrors(E, handlers...)` | Match error types, return unhandled remainder |
| `llvm::cantFail(Expected<T>)` | Assert success; crashes on error (tests/unreachable) |
| `llvm::consumeError(E)` | Silently discard an error (use sparingly) |
| `llvm::createStringError(EC, msg)` | Create a simple string error |

### Pitfalls
- Failing to check `Expected<T>` before moving from it causes an assertion.
- `cantFail()` in production code is a bug magnet — prefer real error handling.
- `Error` is **move-only**: copying triggers an assertion.
