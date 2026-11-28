
# Build & Installation

MiniEngine is built with C++17, SDL2 and CMake. The documented environment is Windows with MSYS2 UCRT64 / MinGW-w64.

## Requirements

- A C++17-compatible MinGW-w64 compiler
- CMake
- SDL2 development libraries

## Build

```bash
cmake -S . -B build -G "MinGW Makefiles"
cmake --build build
```

Run from Windows PowerShell:

```powershell
.\build\MiniEngine.exe
```

Run these commands from the repository root. If configuration fails, check that the active terminal uses the intended compiler and that CMake can find SDL2.

If the executable cannot start, verify that the required SDL2 runtime is accessible.

The commands above are documented in the project README; exact deployment arrangements may vary.

---

[← Wiki Home](Home) · [Source repository](https://github.com/pedicore/MiniEngine)
