# LLVM Project — MLIR & Clang Quick Reference

## MLIR (Multi-Level IR)

### Purpose
MLIR is a reusable compiler infrastructure for defining and transforming IRs at multiple levels of abstraction.

### Key Concepts
- **Dialect** — a namespace grouping related ops, types, attributes (e.g., `arith`, `func`, `linalg`, `tensor`, `scf`, `memref`)
- **Op** — an operation (like LLVM IR instruction, but user-extensible via dialects)
- **Type** — extensible type system (builtin + per-dialect)
- **Attribute** — compile-time constant (like metadata)
- **Region/Block/Value** — like LLVM IR but nested (regions inside ops)
- **Pattern Rewriting** — `RewritePattern` / `ConversionPattern` for transformations
- **Dialect Conversion** — framework for lowering one dialect to another

### Key Directories
```
mlir/include/mlir/IR/           # Core MLIRContext, Op, Dialect, Value
mlir/include/mlir/Dialect/      # Built-in dialects (arith, func, linalg...)
mlir/include/mlir/Transforms/   # Core transforms
mlir/include/mlir/Conversion/   # Dialect conversion passes
mlir/lib/IR/
mlir/lib/Dialect/
mlir/tools/mlir-opt/            # Primary test/optimization tool
```

### Testing MLIR
```bash
ninja -C build check-mlir
build/bin/mlir-opt -passes="my-pass" input.mlir
llvm-lit -v mlir/test/
```

### TableGen in MLIR (ODS - Operation Definition Spec)
MLIR uses TableGen ODS to define ops:
```tablegen
def MyOp : Op<"my_dialect.my_op", [Pure]> {
  let arguments = (ins AnyInteger:$input);
  let results = (outs AnyInteger:$output);
}
```

---

## Clang Frontend

### Frontend Compilation Pipeline
```
Source (.c/.cpp)
  ↓ Lexer (Lex/)
Tokens
  ↓ Preprocessor (Lex/)
Preprocessed tokens
  ↓ Parser (Parse/)
AST (Abstract Syntax Tree)
  ↓ Sema (Sema/)
Checked/Annotated AST
  ↓ CodeGen (CodeGen/)
LLVM IR (Module)
  ↓ (LLVM passes)
  ↓ (LLVM backend)
Object file
```

### Key AST Node Types
- `Decl` — declarations (FunctionDecl, VarDecl, RecordDecl, TypedefDecl...)
- `Stmt` — statements (CompoundStmt, IfStmt, ForStmt, ReturnStmt...)
- `Expr` — expressions inheriting from Stmt (CallExpr, BinaryOperator, DeclRefExpr...)
- `Type` — types (BuiltinType, PointerType, FunctionProtoType, RecordType...)

### Clang Diagnostics
```cpp
// Reporting a diagnostic:
Diag(Loc, diag::err_something) << Arg1 << Arg2;
```
Diagnostics defined in `clang/include/clang/Basic/Diagnostic*.td`

### Clang Tool Development (libTooling)
```cpp
#include "clang/Tooling/CommonOptionsParser.h"
#include "clang/Frontend/FrontendActions.h"
// Use RecursiveASTVisitor or ASTConsumer
```

### Clang-Tidy Checks
Location: `clang-tools-extra/clang-tidy/<category>/`
- Inherit from `ClangTidyCheck`
- Register in `<Category>TidyModule.cpp`

### Key Clang Tools
| Tool          | Purpose |
|--------------|---------|
| `clang`       | C/C++ compiler |
| `clang-format`| Code formatter |
| `clang-tidy`  | Linter/static analyzer |
| `clangd`      | Language server (LSP) |
| `clang-query` | AST query tool |
| `clang-check` | Syntax checker |

### Testing Clang
```bash
ninja -C build check-clang
llvm-lit -v clang/test/
# For clangd:
ninja -C build check-clangd
```

---

## LLD Linker

### Supported Formats
- ELF (Linux/FreeBSD) — `lld/ELF/`
- COFF (Windows) — `lld/COFF/`
- MachO (macOS) — `lld/MachO/`
- MinGW — `lld/MinGW/`
- WebAssembly — `lld/wasm/`

### Running LLD
```bash
ld.lld --help             # ELF linker
lld-link --help           # COFF linker
ld64.lld --help           # MachO linker
```

### Testing LLD
```bash
ninja -C build check-lld
llvm-lit -v lld/test/ELF/
```
