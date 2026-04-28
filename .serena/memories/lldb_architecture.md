# LLDB Debugger — Architecture & Development Notes

## Overview
LLDB is LLVM's debugger, designed as a library (`liblldb`) with multiple frontends.
It supports C, C++, ObjC, Swift, Python scripting, and more.

## LLDB Naming Conventions (DIFFERENT from LLVM!)
| Item             | Convention     | Example |
|-----------------|----------------|---------|
| Variables        | `snake_case`   | `num_frames`, `is_valid` |
| Functions/Methods | `UpperCamelCase` | `GetProcess()`, `Launch()` |
| Static vars      | `s_` prefix    | `s_instance` |
| Global vars      | `g_` prefix    | `g_debugger_list` |
| Member vars      | `m_` prefix    | `m_process_sp`, `m_target` |

## API Layers
1. **SB API** (`lldb/include/lldb/API/`, `lldb/source/API/`) — Stable public C++ API
   - Classes: `SBDebugger`, `SBTarget`, `SBProcess`, `SBThread`, `SBFrame`, `SBValue`
   - This is what IDE plugins and Python scripts use
2. **Internal API** (`lldb/include/lldb/`) — Unstable internal API
   - `Debugger`, `Target`, `Process`, `Thread`, `StackFrame`

## Key Source Directories
| Directory         | Contents |
|------------------|----------|
| `source/Core/`   | Debugger, Module, Address, Section, DataExtractor |
| `source/Target/` | Target, Process, Thread, StackFrame, RegisterContext |
| `source/Plugins/`| Plugin implementations (dynamic loading) |
| `source/Expression/` | Expression evaluation (Clang integration) |
| `source/Interpreter/` | Command interpreter, CommandObject |
| `source/Commands/` | Individual LLDB commands |
| `source/Symbol/`  | Symbol tables, DWARF parsing, SymbolFile |
| `source/Breakpoint/` | Breakpoint, WatchPoint management |

## Plugin System
LLDB uses a plugin architecture for extensibility:
- `Process` plugins: debug native, remote, core files
- `SymbolFile` plugins: DWARF, PDB, Breakpad
- `Language` plugins: C++, ObjC, Swift
- `Disassembler` plugins: LLVM MC, CapStone
- `ABI` plugins: platform-specific calling conventions

## Testing
```bash
ninja -C build check-lldb          # Run all LLDB tests
llvm-lit -v lldb/test/             # All tests via lit
llvm-lit -v lldb/test/API/         # Python API tests
llvm-lit -v lldb/test/Shell/       # Shell/FileCheck tests
```

LLDB Python API tests require a working `lldb` binary and Python 3.8+.

## Smart Pointers Usage
LLDB uses shared pointers extensively:
- `lldb::ProcessSP` = `std::shared_ptr<Process>` — for long-lived shared ownership
- `lldb::ThreadWP` = `std::weak_ptr<Thread>` — for back-references
- `lldb::TargetSP`, `lldb::ModuleSP`, `lldb::BreakpointSP`, etc.

## Expression Evaluation
LLDB embeds Clang to evaluate expressions at runtime:
- Entry point: `source/Expression/UserExpression.cpp`
- Uses JIT compilation via ORC JIT
- Supports full C++ expressions including method calls

## Key Headers
```cpp
#include "lldb/API/SBDebugger.h"     // Public API entry point
#include "lldb/Core/Debugger.h"      // Internal debugger
#include "lldb/Target/Process.h"     // Process management
#include "lldb/Target/Target.h"      // Debug target
#include "lldb/Symbol/SymbolContext.h" // Symbol info
```

## Code Review Focus for LLDB
- C++17 only, no vendor extensions
- Use standard library or LLVM ADT, not custom data structures
- Each file needs LLVM file header comment
- Header guards required
- Public methods need Doxygen (`///`) comments
- Prefer early exits (avoid else after return)
- Range-based for loops preferred
- Use `llvm::raw_ostream` not `std::cout`/`<iostream>`
