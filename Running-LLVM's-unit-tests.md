The unit tests of our project are located in the following folders:

- For `CodeGen` (i.e., turning LLVM IR into MIR): https://github.com/llvm-pic/llvm-pic/tree/develop/llvm/test/CodeGen/PICMid
- For `MC` (i.e., turning GAS-formatted assembly into machine code): https://github.com/llvm-pic/llvm-pic/tree/develop/llvm/test/MC/PICMid
- For `LLD` (i.e., combining LLVM-PIC object files into a single executable): https://github.com/llvm-pic/llvm-pic/tree/develop/lld/test/ELF
  - Our PICMid tests are stored alongside tests from other architectures.
  - Our tests are prefixed with `picmid-`, e.g., 
    - https://github.com/llvm-pic/llvm-pic/blob/develop/lld/test/ELF/picmid-basic-mir.s
    - https://github.com/llvm-pic/llvm-pic/blob/develop/lld/test/ELF/picmid-pcabs11.s
    - https://github.com/llvm-pic/llvm-pic/blob/develop/lld/test/ELF/picmid-pic16f883-blinky.s
    - (https://github.com/llvm-pic/llvm-pic/blob/intgr-tst/clang/Driver/picmid-empty-void-main.c)

After building LLVM as specified in [Contributing](https://github.com/llvm-pic/llvm-pic/wiki/Contributing) (make sure `"-DLLVM_INCLUDE_TESTS=ON"`), you can run these tests using the following CMake targets:

- For `CodeGen`: `check-llvm-codegen-picmid`
- For `MC`: `check-llvm-mc-picmid`
- For `LLD`: `check-lld-elf`
- For `Clang Driver`: `check-clang-driver`

You can also run individual tests with the `llvm-lit`script which is build with llvm like so:
```sh
llvm/build/bin/llvm-lit clang/test/Driver/picmid-empty-void-main.c
```

See [this CLI CMake guide](https://cliutils.gitlab.io/modern-cmake/chapters/intro/running.html) or this [this VS Code CMake guide](https://github.com/microsoft/vscode-cmake-tools/blob/main/docs/build.md#build-a-single-target) for more information on CMake usage.