# LLVM Project — Codebase Structure Deep Dive

## Repository Root
```
llvm-project/
├── llvm/           # Core LLVM
├── clang/          # C/C++/ObjC frontend
├── clang-tools-extra/  # Clang-based tools (clangd, clang-tidy, etc.)
├── lldb/           # Debugger
├── lld/            # Linker
├── mlir/           # MLIR framework
├── flang/          # Fortran frontend
├── flang-rt/       # Fortran runtime
├── libc/           # C standard library
├── libcxx/         # C++ standard library (libc++)
├── libcxxabi/      # C++ ABI library
├── libunwind/      # Stack unwinder
├── libsycl/        # SYCL support
├── compiler-rt/    # Runtime: sanitizers, builtins, profiling
├── bolt/           # Post-link binary optimizer
├── polly/          # Polyhedral optimizer
├── offload/        # GPU offloading (OpenMP/CUDA/HIP)
├── openmp/         # OpenMP runtime
├── orc-rt/         # ORC JIT runtime
├── cross-project-tests/ # Cross-project and debuginfo tests
├── cmake/          # Shared CMake modules
├── third-party/    # Vendored third-party libs
└── utils/          # Repo-level utilities
```

## LLVM Core (`llvm/`) Structure
```
llvm/
├── include/llvm/        # Public headers
│   ├── ADT/             # Abstract data types (SmallVector, DenseMap, StringRef...)
│   ├── Analysis/        # Analyses (AliasAnalysis, DominatorTree, ScalarEvolution...)
│   ├── IR/              # LLVM IR classes (Module, Function, BasicBlock, Instruction...)
│   ├── CodeGen/         # Machine code generation framework
│   ├── Support/         # Low-level utilities (raw_ostream, Error, FileSystem...)
│   ├── Transforms/      # IR transformation pass headers
│   ├── Target/          # Target backend interfaces
│   ├── DebugInfo/       # DWARF/debug info
│   ├── Bitcode/         # Bitcode reader/writer
│   └── ...
├── lib/                 # Implementations
│   ├── IR/              # IR implementation
│   ├── Analysis/        # Analysis passes
│   ├── Transforms/      # Transformation passes
│   │   ├── Scalar/      # Scalar optimizations (GVN, LICM, InstCombine...)
│   │   ├── IPO/         # Interprocedural optimizations (inlining, LTO...)
│   │   ├── Vectorize/   # Loop/SLP vectorizer
│   │   └── Utils/       # Pass utilities
│   ├── Target/          # Backend targets
│   │   ├── X86/
│   │   ├── AArch64/
│   │   ├── ARM/
│   │   ├── RISCV/
│   │   ├── AMDGPU/
│   │   └── ...
│   ├── CodeGen/         # Target-independent code gen
│   ├── ExecutionEngine/ # JIT/interpreter
│   ├── Support/         # Runtime support utilities
│   └── ...
├── tools/               # Compiled tools
│   ├── llc/             # Static compiler
│   ├── lli/             # IR interpreter/JIT
│   ├── opt/             # Optimizer
│   ├── llvm-as/         # Assembler (text IR → bitcode)
│   ├── llvm-dis/        # Disassembler (bitcode → text IR)
│   ├── llvm-link/       # Linker (bitcode files)
│   ├── llvm-diff/       # IR differ
│   ├── llvm-mca/        # Machine Code Analyzer
│   ├── llvm-cov/        # Coverage tool
│   └── ...
├── test/                # Regression tests (run via lit)
│   ├── Analysis/
│   ├── CodeGen/
│   ├── Transforms/
│   └── ...
├── unittests/           # GoogleTest unit tests
├── utils/               # Dev utilities
│   ├── FileCheck/       # Test verification tool
│   ├── TableGen/        # TableGen tool
│   ├── update_test_checks.py
│   ├── update_llc_test_checks.py
│   └── ...
└── docs/                # RST documentation
```

## Clang (`clang/`) Structure
```
clang/
├── include/clang/
│   ├── AST/             # AST nodes
│   ├── Basic/           # Source locations, diagnostics, targets
│   ├── Lex/             # Lexer and preprocessor
│   ├── Parse/           # Parser
│   ├── Sema/            # Semantic analysis
│   ├── CodeGen/         # Clang→LLVM IR code generation
│   ├── Frontend/        # Frontend driver
│   └── ...
├── lib/
│   ├── AST/
│   ├── Sema/
│   ├── CodeGen/
│   ├── Driver/          # Clang driver (argument parsing, toolchain)
│   ├── Format/          # clang-format
│   └── ...
├── tools/
│   └── clang/           # Main clang/clang++ binary
└── test/
```

## LLDB (`lldb/`) Structure
```
lldb/
├── include/lldb/
│   ├── API/             # Public LLDB API (SBDebugger, SBProcess, etc.)
│   ├── Core/
│   ├── Target/
│   └── ...
├── source/
│   ├── API/             # SB API implementation
│   ├── Core/            # Core LLDB logic
│   ├── Target/          # Process, Thread, StackFrame
│   ├── Plugins/         # Dynamic plugins (SymbolFile, Process, Language...)
│   ├── Expression/      # Expression evaluation (ClangUserExpression)
│   ├── Interpreter/     # Command interpreter
│   ├── Commands/        # LLDB commands
│   └── ...
└── test/
    └── API/             # Python API tests
```

## MLIR (`mlir/`) Structure
```
mlir/
├── include/mlir/
│   ├── IR/              # Core IR (MLIRContext, Op, Dialect, Type, Attribute...)
│   ├── Dialect/         # Built-in dialects (arith, func, linalg, tensor, scf...)
│   ├── Transforms/      # Core transformation passes
│   ├── Conversion/      # Dialect conversion framework
│   └── ...
├── lib/
│   ├── IR/
│   ├── Dialect/
│   ├── Transforms/
│   └── ...
└── tools/
    └── mlir-opt/        # Main MLIR optimizer/tester
```

## Key Library Layering (LLVM Core, low→high)
```
Support (OS abstractions, raw_ostream, Error...)
  ↓
ADT (data structures: SmallVector, DenseMap, StringRef...)
  ↓
IR (Module, Function, BasicBlock, Instruction, Value, Type...)
  ↓
Analysis (AliasAnalysis, DominatorTree, LoopInfo, ScalarEvolution...)
  ↓
Transforms (InstCombine, GVN, LICM, Inliner, Vectorizers...)
  ↓
CodeGen (SelectionDAG/GlobalISel, instruction selection, register alloc...)
  ↓
Target (X86, AArch64, ARM, RISC-V backends...)
```

## TableGen (.td files)
Used to generate C++ code for:
- Instruction definitions (`*InstrInfo.td`)
- Register definitions (`*RegisterInfo.td`)
- Intrinsic definitions (`Intrinsics*.td`)
- Diagnostic messages (`DiagnosticCategories.td`)
- Attribute definitions (`Attr.td`)

TableGen files live alongside the component they define and are **never clang-formatted**.
