# LLVM Coding Standards & Conventions

## Language & Standards
- **C++17** is the standard for all LLVM code (no C++20+ unless explicitly noted per subproject)
- No RTTI (`dynamic_cast`, `typeid`) — use LLVM's own RTTI via `isa<>`, `cast<>`, `dyn_cast<>`
- No exceptions — use `llvm::Expected<T>` or `llvm::Error` for error handling
- No `static constructors` (global constructors/destructors)
- No `inline` keyword when defining a function inside a class definition
- No `using namespace std;` in headers
- No `#include <iostream>` — use `llvm::raw_ostream` instead
- Prefer C++-style casts (`static_cast`, `reinterpret_cast`) over C-style casts
- Use `assert` liberally; use `llvm_unreachable("message")` for unreachable states
- No default labels in fully covered `switch` over `enum`

## Naming Conventions (LLVM Core)
- **Types/Classes:** `UpperCamelCase` (e.g., `BasicBlock`, `IRBuilder`)
- **Functions/Methods:** `lowerCamelCase` (e.g., `getNextNode()`, `hasName()`)
- **Variables:** `lowerCamelCase` (e.g., `numBlocks`)
- **Constants/Enumerators:** `UpperCamelCase` (e.g., `OpCode::Add`)
- **Private member variables:** no prefix in LLVM (differs from LLDB)
- **Namespaces:** `llvm::`, `clang::`, `lld::`, etc.

## Naming Conventions (LLDB — Different from LLVM!)
- **Variables:** `snake_case`
- **Functions/Methods:** `UpperCamelCase`
- **Static vars:** `s_` prefix
- **Global vars:** `g_` prefix
- **Member vars:** `m_` prefix

## Code Style
- Use early exits / guard clauses; avoid deep nesting
- No `else` after `return`, `break`, `continue`, or `goto`
- Prefer range-based for loops
- Use `class` only for classes with private members; `struct` only for all-public data
- Header guards are required in all header files
- **Golden Rule:** Match the style of surrounding code when extending/modifying

## Comments & Documentation
- Standard LLVM file header comment in every source file
- Non-trivial classes and public methods: **Doxygen** (`///`) comments
- Prefer `//` or `///` over block comments (`/* */`)
- Comment the "what" and "why", NOT the "how" at micro level

## Include / Header Organization
Include order (separated by blank lines):
1. Module/component header (corresponding `.h` for `.cpp`)
2. Local/private headers
3. LLVM project headers (e.g., `llvm/IR/Function.h`)
4. System headers (`<vector>`, `<string>`)

Rules:
- Include only what you need; use forward declarations where possible
- Headers must compile standalone (include all their own dependencies)
- No circular dependencies between libraries
- Maintain library layering (Support < ADT < IR < Analysis < CodeGen < ...)

## Control Flow Best Practices
```cpp
// GOOD — early exit
if (!isValid())
  return nullptr;
doWork();

// BAD — unnecessary nesting
if (isValid()) {
  doWork();
}
```

## Formatting
- `clang-format` with LLVM style handles all mechanical formatting
- Run `git clang-format HEAD~1` before submitting to check formatting
- TableGen (`.td`) files: **formatting disabled** (do not clang-format)
- Python: **PEP 8** + `black` formatter

## Error Handling
```cpp
// Use llvm::Expected<T> for fallible operations
Expected<int> result = parseNumber(str);
if (!result)
  return result.takeError();

// Use llvm::Error for void returns
Error err = doSomething();
if (err)
  return err;
```

## LLVM-Specific Patterns
- `isa<T>(V)` — type check (replaces `dynamic_cast`)
- `cast<T>(V)` — checked downcast
- `dyn_cast<T>(V)` — nullable checked downcast
- `StringRef` — non-owning string view (prefer over `std::string&`)
- `ArrayRef<T>` — non-owning array view
- `SmallVector<T,N>` — vector with small buffer optimization
- `DenseMap<K,V>`, `SmallDenseMap<K,V>` — fast hash map
- `raw_ostream` — output streams (not std::cout)

## Testing Conventions
- Regression tests use `lit` + `FileCheck` in `.ll`, `.mir`, `.s`, `.c`, `.cpp` files
- Unit tests use **GoogleTest** in `unittests/` directories
- Test files include `RUN:` lines for lit, `CHECK:` lines for FileCheck
- Use `update_test_checks.py` to auto-generate CHECK lines

## LLVM IR Concepts (Core Vocabulary)
- **Module** → compilation unit; contains Functions, GlobalVariables
- **Function** → contains BasicBlocks
- **BasicBlock** → list of Instructions, ends with Terminator
- **Value** → base class for everything (Instruction, Argument, Constant, GlobalValue...)
- **Use/User** → def-use chain tracking
- **Pass** → analysis or transformation on IR (new PassManager: `FunctionPass`, `ModulePass`, etc.)
