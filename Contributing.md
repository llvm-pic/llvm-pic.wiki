# Build

## Prerequisites

- A C/C++ Compiler
- CMake
- Ninja

## Build with CMake (refer to [LLVM's guide](https://llvm.org/docs/GettingStarted.html#getting-the-source-code-and-building-llvm) for more information)

```bash
# Clone the LLVM PIC repository
git clone https://github.com/llvm-pic/llvm-pic.git

# where we want to place object files/executables
mkdir -p llvm-pic/llvm/build && cd llvm-pic/llvm/build

# Run CMake to generate makefiles
cmake .. -DLLVM_EXPERIMENTAL_TARGETS_TO_BUILD=PICMid -DLLVM_TARGETS_TO_BUILD= -DLLVM_DEFAULT_TARGET_TRIPLE=picmid -DLLVM_ENABLE_ASSERTIONS=ON -DLLVM_ENABLE_PROJECTS=clang;lld -DCMAKE_BUILD_TYPE=Debug

# Compile everything. May take up to an hour
cmake --build .

# List installed triples. `picmid` should be the only available triple as shown in the following example output:
#  LLVM version 17.0.5
#  DEBUG build with assertions.
#  Default target: picmid
#  Host CPU: apple-m1
#
#  Registered Targets:
#    picmid - PIC Mid-range core devices
./bin/llc --version
```

# Anatomy

[The `llvm` folder](https://github.com/llvm-pic/llvm-pic/tree/develop/llvm) contains the LLVM core, i.e., the common LLVM IR optimizer and multiple backends for targeting certain architectures, e.g., x86_64, AArch64, etc.
Our PICMid implementation is located inside [this `llvm/lib/Target/PICMid` folder](https://github.com/llvm-pic/llvm-pic/tree/develop/llvm).

# VS Code Config

As long as VS Code is installed alongside the C/C++ Extension Pack, the following block may be put inside a [VS Code workspace settings.json file](https://code.visualstudio.com/docs/editor/workspaces#_singlefolder-workspace-settings), i.e., `llvm/.vscode/settings.json`.

```json
{
  "files.associations": {
    "*.def": "cpp",
    "*.inc": "cpp"
  },
  "C_Cpp.errorSquiggles": "enabled",
  // Enforce LLVM's coding guidelines
  "C_Cpp.codeAnalysis.clangTidy.checks.enabled": [
    "llvm-*",
    "modernize-*",
    "cppcoreguidelines-*"
  ],
  "C_Cpp.clang_format_fallbackStyle": "LLVM",
  // CMake config
  "cmake.debugConfig": {
    // Command Line Arguments passed to the currently selected CMake debug target, e.g., llvm-mc
    "args": [
      "-filetype=obj",
      "${workspaceFolder}/test/MC/PICMid/jumpWithLabelRelocation.s"
    ]
  },
  "cmake.configureArgs": [
    "-DLLVM_EXPERIMENTAL_TARGETS_TO_BUILD=PICMid",
    "-DLLVM_TARGETS_TO_BUILD=",
    "-DLLVM_DEFAULT_TARGET_TRIPLE=picmid",
    "-DLLVM_ENABLE_ASSERTIONS=On",
    "-DLLVM_ENABLE_PROJECTS=clang"
  ],
}

```

More Optimal Build Setup:
```
-DCMAKE_BUILD_TYPE=Debug
-DLLVM_EXPERIMENTAL_TARGETS_TO_BUILD=PICMid
-DLLVM_DEFAULT_TARGET_TRIPLE=picmid-DLLVM_ENABLE_ASSERTIONS=OFF
-DLLVM_CCACHE_BUILD=ON Install ccache and increase cache size. This increases build speed when changing branches.
-DLLVM_OPTIMIZED_TABLEGEN=ON
-DBUILD_SHARED_LIBS=ON Significant improves performance.
-DLLVM_BUILD_TESTS=OFF Can be turned on for tests.
-DLLVM_TARGETS_TO_BUILD="clang" Clang can be removed when target registration is fully working.
-DLLVM_PARALLEL_LINK_JOBS=4 Increase depending on your hardware.
```

Having copy-and-pasted above config, proceed with opening the [`llvm` folder](https://github.com/llvm-pic/llvm-pic/tree/develop/llvm) using VS Code. To debug and / or launch a CMake target, refer to [this guide](https://github.com/microsoft/vscode-cmake-tools/blob/main/docs/debug-launch.md). You may specify command line arguments in the VS Code settings, e.g., `.vscode/settings.json`.

# Pull Requests

- This repo's default branch `develop` is branch protected by default meaning that pushing to it requires [a pull request](https://github.com/llvm-pic/llvm-pic/pulls).
- To merge a PR, it needs to be approved by at least 2 reviewers. And no, you can't approve your own PR.
- Please consider the following tips. If you fail to do so, your PR may be rejected.
  - When filing a Pull Request or PR, please remember to [link an issue to it](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue). 
  - Make sure, LLVM compiles without errors.
  - Ideally, follow [LLVM's coding guidelines](https://llvm.org/docs/CodingStandards.html).
