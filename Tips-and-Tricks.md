# LLD

- Temporary build files created for LIT (LLVM Integrated Tester) are stored under `build/tools/lld/test`

# Clang

## Debugging it using VS Code

1. Copy [this settings.json file](https://github.com/llvm-pic/llvm-pic/wiki/Contributing#vs-code-config) into the [`clang/.vscode/`](https://github.com/llvm-pic/llvm-pic/tree/develop/clang) folder. Make sure to install all necessary VS Code configs
2. Open the [`clang` folder](https://github.com/llvm-pic/llvm-pic/tree/develop/clang) inside VS Code
3. Add the following "cmake.debugConfig" option to the settings.json:
```json
  "cmake.debugConfig": {
    // Command Line Arguments passed to the currently selected CMake debug target, e.g., clang
    "args": [
      "-cc1",
      "-triple",
      "picmid",
      "-emit-obj",
      "-mrelax-all",
      "-dumpdir",
      "a-",
      "-disable-free",
      "-clear-ast-before-backend",
      "-main-file-name",
      "main.bc",
      "-mrelocation-model",
      "static",
      "-mframe-pointer=all",
      "-fmath-errno",
      "-ffp-contract=on",
      "-fno-rounding-math",
      "-mconstructor-aliases",
      "-debugger-tuning=gdb",
      "-target-linker-version",
      "1015.7",
      "-v",
      "-fcoverage-compilation-dir=${workspaceFolder}/../llvm/build/bin",
      "-resource-dir",
      "${workspaceFolder}/../llvm/build/lib/clang/17",
      "-fdebug-compilation-dir=${workspaceFolder}/../llvm/build/bin",
      "-ferror-limit",
      "19",
      "-fgnuc-version=4.2.1",
      "-fcolor-diagnostics",
      "-faddrsig",
      "-o",
      "/var/folders/d2/2l1bpj590md3q7p2m8gn7f8c0000gn/T/main-8a67cf.o",
      "-x",
      "ir",
      "${workspaceFolder}/../llvm/lib/Target/PICMid/Examples/main.bc"
    ]
  },
```
4. Configure your CMake project, set `clang` as your CMake debug target (refer to [this guide](https://github.com/microsoft/vscode-cmake-tools/blob/main/docs/debug-launch.md) for more information.
5. [`clang_main` located inside the `clang/tools/driver/driver.cpp` file](https://github.com/llvm-pic/llvm-pic/blob/b841c41bee6cbd6a313568ef8209c6bd47fd8ba0/clang/tools/driver/driver.cpp#L378) serves as clang's entry point. You may set breakpoints inside `clang_main` to step through clang.
6. Debug the clang CMake target.

# Using VSCode Tasks
A better way is to use tasks such as the following, then run these tasks using cmake task runner.
```
   {
      "name": "llc debug",
      "type": "cppdbg",
      "request": "launch",
      "program": "${workspaceFolder}/build/bin/llc",
      "stopAtEntry": true,
      "cwd": "${workspaceFolder}",
      "environment": [],
      "externalConsole": false,
      "args": [
        "-debug",
        "main.ll",
      ],
      "MIMode": "gdb",
      "setupCommands": [
        {
          "description": "Test llc",
          "text": "-enable-pretty-printing",
          "ignoreFailures": true,
        }
      ]
    },
```

# MPLAB IPE
