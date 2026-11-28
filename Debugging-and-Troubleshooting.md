
# Debugging & Troubleshooting

## CMake Cannot Find the Compiler

Check that the intended MSYS2 UCRT64 / MinGW-w64 environment is active and that the C++ compiler is on `PATH`.

## CMake Cannot Find SDL2

Confirm that SDL2 development libraries are installed for the same toolchain and architecture as the compiler.

Review CMake's configuration output.

## The Application Does Not Start

Check that the executable was built successfully and that SDL2 runtime dependencies can be found.

## Graphics Do Not Appear

Verify that asset files are present and that the application's working directory matches its asset-loading expectations.

The exact expected working directory should be confirmed from source.

## Input Behaves Unexpectedly

Check the documented controls:

- Arrow keys
- Space
- R
- Esc

## Reporting a Bug

Include:

- Operating system
- Compiler version
- CMake version
- Steps to reproduce
- Expected behavior
- Actual behavior
- Relevant error output

[Open an issue](https://github.com/pedicore/MiniEngine/issues)

---

[← Wiki Home](Home) · [Source repository](https://github.com/pedicore/MiniEngine)
