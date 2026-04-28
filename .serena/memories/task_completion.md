# LLVM Project — Task Completion Checklist

When completing any coding task in this repository, ensure the following:

## Before Submitting

### 1. Formatting
```bash
# Format C++ changes
git clang-format HEAD~1
# or directly:
clang-format -i <file>

# Format Python changes
black lldb/  # or specific path
```

### 2. Testing
```bash
# Run relevant regression tests via lit
ninja -C build check-llvm       # For llvm/ changes
ninja -C build check-clang      # For clang/ changes  
ninja -C build check-lldb       # For lldb/ changes
ninja -C build check-lld        # For lld/ changes
ninja -C build check-mlir       # For mlir/ changes
ninja -C build check-all        # Run everything (slow)

# For targeted test runs:
llvm-lit -v llvm/test/path/to/test.ll
llvm-lit -v llvm/test/path/to/directory/
```

### 3. Unittests
```bash
ninja -C build llvm-unit-tests  # or specific unittest target
cd build && ctest -R "TestSuiteName" -j8
```

### 4. Update Test CHECK Lines (if IR output changed)
```bash
# Auto-regenerate FileCheck lines:
python3 llvm/utils/update_test_checks.py llvm/test/path/to/test.ll
python3 llvm/utils/update_llc_test_checks.py llvm/test/path/to/test.ll
python3 llvm/utils/update_cc_test_checks.py clang/test/path/to/test.cpp
python3 llvm/utils/update_mir_test_checks.py llvm/test/path/to/test.mir
```

### 5. Code Quality Checklist
- [ ] No new warnings added (`-Wall -Werror` is typical)
- [ ] No RTTI (`dynamic_cast`, `typeid`) — use `isa<>`, `cast<>`, `dyn_cast<>`
- [ ] No exceptions — use `llvm::Expected<T>` / `llvm::Error`
- [ ] No `#include <iostream>` — use `llvm::errs()` or `llvm::outs()`
- [ ] `assert` added for invariants; `llvm_unreachable()` for dead code
- [ ] New public APIs have `///` Doxygen comments
- [ ] Header files have header guards
- [ ] Includes are in correct order and minimal
- [ ] No circular library dependencies introduced
- [ ] Library layering respected (Support < ADT < IR < Analysis < ...)
- [ ] Style matches surrounding code (Golden Rule)
- [ ] LLDB changes use LLDB naming conventions (snake_case vars, m_ prefix)

### 6. New Test Required
- Every bug fix should have a regression test in the corresponding `test/` directory
- Use FileCheck for output verification
- Prefer `.ll` tests for optimizer passes, `.s` or `.mir` for codegen

### 7. Documentation
- If adding a new pass, flag, or significant feature: update or add `.rst` doc
- If changing command-line interface: update `CommandGuide/` if applicable

## Submission
- Patches submitted via GitHub Pull Request to `llvm/llvm-project`
- Pre-merge CI runs tests automatically
- Code review required by maintainers (see `Maintainers.md` in each subproject)
- Use `[COMPONENT]` prefix in PR title (e.g., `[llvm][IR]`, `[clang][Sema]`, `[lldb]`)
