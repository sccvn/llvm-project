# LLVM Project Overview

## Purpose
The **LLVM Project** is a collection of modular and reusable compiler and toolchain technologies. It is a large-scale open-source project hosted at https://github.com/llvm/llvm-project.

**Current version: LLVM 23.0.0git** (as of April 2026).

## Core Components / Subprojects
| Directory        | Description |
|-----------------|-------------|
| `llvm/`         | Core LLVM libraries: IR, passes, backends, optimizers, assembler, disassembler |
| `clang/`        | C/C++/ObjC/ObjC++ frontend compiler |
| `clang-tools-extra/` | Extra Clang tools: clang-tidy, clangd, clang-format, etc. |
| `lldb/`         | LLVM debugger (GDB/LLDB replacement) |
| `lld/`          | LLVM linker (ELF, COFF, MachO, MinGW) |
| `mlir/`         | Multi-Level Intermediate Representation framework |
| `flang/`        | Fortran frontend |
| `libc/`         | LLVM C standard library |
| `libcxx/`       | libc++ — LLVM's C++ standard library |
| `libcxxabi/`    | libc++abi — C++ ABI support library |
| `libunwind/`    | LLVM libunwind — unwinder |
| `compiler-rt/`  | Compiler runtime: sanitizers (ASan, UBSan, TSan), builtins, profiling |
| `bolt/`         | Post-link binary optimizer |
| `polly/`        | Polyhedral optimizer for LLVM |
| `offload/`      | GPU offloading (OpenMP, CUDA, HIP) |
| `openmp/`       | OpenMP runtime |
| `cross-project-tests/` | Debuginfo and cross-project integration tests |

## Tech Stack
- **Primary language:** C++17
- **Build system:** CMake + Ninja (recommended) or Unix Makefiles
- **Testing:** `lit` (LLVM Integrated Tester) + `FileCheck`, plus GoogleTest-based unittests
- **Formatting:** `clang-format` (LLVM style), `black` for Python
- **Static analysis:** `clang-tidy`
- **Python version:** 3.8+ (LLDB scripts need 3.8 minimum)
- **Documentation:** Sphinx (RST) for LLVM docs, Doxygen for API docs

## Key External Links
- LLVM Docs: https://llvm.org/docs/
- Coding Standards: https://llvm.org/docs/CodingStandards.html
- Developer Policy: https://llvm.org/docs/DeveloperPolicy.html
- Contributing: https://llvm.org/docs/Contributing.html
- Discourse forums: https://discourse.llvm.org/
- Discord: https://discord.gg/xS7Z362
