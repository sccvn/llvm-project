# LLVM Project — Testing Infrastructure

## Testing Tools
1. **`lit` (LLVM Integrated Tester)** — the primary test runner
   - Discovers tests by looking for `RUN:` lines in files
   - Binary: `build/bin/llvm-lit`
   - Config: `lit.cfg.py` in each test directory
   
2. **`FileCheck`** — pattern matcher for test output
   - Used inside test files via `CHECK:`, `CHECK-NEXT:`, `CHECK-NOT:`, `CHECK-SAME:`, `CHECK-DAG:`
   - Binary: `build/bin/FileCheck`

3. **GoogleTest** — for unit tests in `unittests/` directories

## Test File Anatomy
```llvm
; RUN: opt -passes=instcombine %s -S | FileCheck %s
; RUN: opt -passes=instcombine %s -S | FileCheck %s --check-prefix=CHECK2

define i32 @test(i32 %x) {
; CHECK-LABEL: @test(
; CHECK-NEXT:    ret i32 %x
  %add = add i32 %x, 0
  ret i32 %add
}
```

## Running Tests
```bash
# All tests for a component
ninja -C build check-llvm
ninja -C build check-clang
ninja -C build check-lldb
ninja -C build check-all

# Specific test file
build/bin/llvm-lit -v llvm/test/Transforms/InstCombine/add.ll

# Specific directory
build/bin/llvm-lit -v llvm/test/Transforms/InstCombine/

# With filter
build/bin/llvm-lit -v llvm/test/ --filter "instcombine"

# With verbose output
build/bin/llvm-lit -v -a llvm/test/path/to/test.ll
```

## Updating Test CHECK Lines
When changing a pass that modifies output, auto-regenerate CHECK lines:
```bash
# For general IR tests
python3 llvm/utils/update_test_checks.py \
  --llvm-bin-dir build/bin \
  llvm/test/Transforms/MyPass/test.ll

# For llc (code generation) tests
python3 llvm/utils/update_llc_test_checks.py \
  --llc-binary build/bin/llc \
  llvm/test/CodeGen/X86/test.ll

# For clang tests
python3 llvm/utils/update_cc_test_checks.py \
  --clang build/bin/clang \
  clang/test/CodeGen/test.c

# For MIR tests
python3 llvm/utils/update_mir_test_checks.py \
  --llc-binary build/bin/llc \
  llvm/test/CodeGen/X86/test.mir
```

## FileCheck Directives
| Directive         | Meaning |
|------------------|---------|
| `CHECK:`         | Pattern must appear in order |
| `CHECK-NEXT:`    | Pattern must appear on immediately next line |
| `CHECK-SAME:`    | Pattern must appear on same line as previous check |
| `CHECK-NOT:`     | Pattern must NOT appear between current and next CHECK |
| `CHECK-DAG:`     | Pattern must appear, but order doesn't matter |
| `CHECK-EMPTY:`   | Next line must be empty |
| `CHECK-LABEL:`   | Used to anchor section; resets CHECK-NOT search |
| `CHECK-COUNT-N:` | Pattern must appear exactly N times |

## lit Substitutions in RUN Lines
| Substitution      | Expands to |
|------------------|------------|
| `%s`             | Current test file |
| `%t`             | Temp file |
| `%T`             | Temp directory |
| `%p`             | Directory of test file |
| `%S`             | Source directory |
| `%{pathsep}`     | OS path separator |
| `%clang`         | Path to clang binary |
| `%llc`           | Path to llc binary |
| `%opt`           | Path to opt binary |

## Test Locations
| Component   | Test dir |
|------------|----------|
| LLVM       | `llvm/test/` |
| Clang      | `clang/test/` |
| LLDB       | `lldb/test/` |
| LLD        | `lld/test/` |
| MLIR       | `mlir/test/` |
| Flang      | `flang/test/` |
| compiler-rt| `compiler-rt/test/` |
| Cross-project| `cross-project-tests/` |

## Writing a New Regression Test
1. Create a `.ll` (or `.c`, `.cpp`, `.s`) file in the appropriate `test/` subdirectory
2. Add a `; RUN:` line using the appropriate tool (e.g., `opt`, `llc`, `clang`)
3. Pipe through `FileCheck %s`
4. Add `; CHECK:` directives for expected output
5. Run with `llvm-lit -v <test-file>`
6. Use `update_test_checks.py` to auto-generate CHECK lines if needed
