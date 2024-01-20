
- Explain which optimisations benefit from more registers
- Elaborate on call tree ( Approach!!! )
- How to deal with recursion ( we can't have recursion??? )
- Concepts of GlobaISel ( lowering vs legalizing, libcalls vs self implementation, what instructions to support) 
- ~~Where do these [pass initialization functions](https://github.com/llvm-mos/llvm-mos/blob/2550bb77040d02108079482019d833802e76bab4/llvm/lib/Target/MOS/MOSTargetMachine.cpp#L62-L73) come from?~~
  - They are defined using the macro [`INITIALIZE_PASS`](https://github.com/llvm-mos/llvm-mos/blob/2550bb77040d02108079482019d833802e76bab4/llvm/include/llvm/PassSupport.h#L38-L50)
- LLVM Coding Standards
  - Are there guidelines for the general folder structures?
  - Any undocumented conventions we should be aware of?
- Are all passes defined in `MOSPassConfig`?

- Tips and Tricks