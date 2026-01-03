

This document contains instructions for configuring the build environment for the **infoNES** project on Windows, specifically for use with the Antigravity IDE and VS Code.

## 1. SDK Configuration

### Issue
The default `CMakeLists.txt` often uses a relative path for `PICO_SDK_PATH` (e.g., `../../../pico-sdk`). This breaks when the project is moved or opened on a new machine with a different directory structure.

### Solution
Always set the `PICO_SDK_PATH` to the **absolute path** of the installed Pico SDK in `CMakeLists.txt`.

**Example `CMakeLists.txt`:**
```cmake
if(NOT PICO_SDK_PATH)
    # REPLACE with your actual SDK path
    set(PICO_SDK_PATH "C:/Users/pondahai/.pico-sdk/sdk/2.2.0")
endif()
```

## 2. Resolving "No CMAKE_C_COMPILER could be found"

### Issue
VS Code or CMake cannot find the ARM toolchain (`arm-none-eabi-gcc`), or the `build` directory contains cached paths from a previous machine/configuration.

### Solution Steps
1.  **Delete the `build` directory**:
    The `build` folder caches old paths. If you change computers or SDK paths, you **MUST** delete this folder.
    ```powershell
    Remove-Item -Recurse -Force build
    ```

2.  **Manual Configuration (if VS Code fails)**:
    If VS Code's "Configure" task fails, run the following command in the terminal to force CMake to use the correct compilers.

    **Command (PowerShell/CMD):**
    ```cmd
    set PATH=C:\Users\pondahai\.pico-sdk\toolchain\14_2_Rel1\bin;C:\Users\pondahai\.pico-sdk\cmake\v3.31.5\bin;C:\Users\pondahai\.pico-sdk\ninja\v1.12.1;%PATH%
    
    cmake -G Ninja ^
    -DPICO_BOARD=pico ^
    -DCMAKE_C_COMPILER="C:/Users/pondahai/.pico-sdk/toolchain/14_2_Rel1/bin/arm-none-eabi-gcc.exe" ^
    -DCMAKE_CXX_COMPILER="C:/Users/pondahai/.pico-sdk/toolchain/14_2_Rel1/bin/arm-none-eabi-g++.exe" ^
    -S . -B build
    ```

## 3. Tool Paths (Reference)
These are the standard locations for the tools installed by the VS Code Pico extension on Windows:

| Tool | Typical Path |
|------|--------------|
| **SDK** | `C:\Users\<USER>\.pico-sdk\sdk\2.2.0` |
| **Toolchain** | `C:\Users\<USER>\.pico-sdk\toolchain\14_2_Rel1\bin` |
| **CMake** | `C:\Users\<USER>\.pico-sdk\cmake\v3.31.5\bin` |
| **Ninja** | `C:\Users\<USER>\.pico-sdk\ninja\v1.12.1` |

## 4. Rebuild Script
The project includes a `rebuild.bat` script that handles this automatically for the `build_debug` directory. You can use it as a reference or to build from the command line.
