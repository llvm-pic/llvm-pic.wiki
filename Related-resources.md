Useful resources for implementing an PIC LLVM Backend

## LLVM Guides

- [Getting started with LLVM](https://llvm.org/docs/GettingStarted.html)
- [Overview on creating an LLVM backend](https://llvm.org/docs/WritingAnLLVMBackend.html)
- [Step-by-step guide on how to create an LLVM backend](http://jonathan2251.github.io/lbd/)
- [Implementing an LLVM backend with GlobalISel](https://llvm.org/docs/GlobalISel/index.html)
- [In-depth guide to backend development](https://eli.thegreenplace.net/2012/11/24/life-of-an-instruction-in-llvm/)

## LLVM Talks

- [2018 LLVM Developers’ Meeting: A. Bradbury “LLVM backend development by example (RISC-V)”](https://www.youtube.com/watch?v=AFaIP-dF-RA)
- [2017 LLVM Developers’ Meeting: J. Bogner & A. Nandakumar & D. Sanders “Tutorial: GlobalISel ”](https://www.youtube.com/watch?v=Zh4R40ZyJ2k)
  - ~~[BPF, a reference GlobalISel implementation](https://github.com/llvm-pic/llvm-pic/tree/develop/llvm/lib/Target/BPF)~~
    - They did not actually merge their code upstream 💀
## LLVM MOS

- [LLVM MOS Landing Page](https://llvm-mos.org/wiki/Welcome)
- [LLVM MOS Pitch (YouTube)](https://youtu.be/2lW3WHPtmKo?si=lBVQi9jZSjJMZx9C)

## Previous LLVM Backend Implementation for Microchip PIC MCUs
- [Discourse thread to new backend](https://discourse.llvm.org/t/pic-micropchip-backend/36854)

## PIC

- [PICList routines](http://www.piclist.com/techref/microchip/routines.htm)
- [PIC16F883 Datasheet](https://ww1.microchip.com/downloads/aemDocuments/documents/OTH/ProductDocuments/DataSheets/40001291H.pdf)
- [PIC16F883 Memory Programming Specification](https://ww1.microchip.com/downloads/en/DeviceDoc/41287D.pdf)
- [PIC instruction listings](https://en.wikipedia.org/wiki/PIC_instruction_listings)
- [MPLAB® Integrated Programming Environment (IPE)](https://www.microchip.com/en-us/tools-resources/production/mplab-integrated-programming-environment) for programming a PIC with a given Intel HEX file
- [MPASM Reference](https://ww1.microchip.com/downloads/en/DeviceDoc/33014L.pdf)

## PIC File Format
- [Microchip's INHX8M file format](https://www.lucidtechnologies.info/inhx8m.htm)
- [Executable and Linkable Format](http://stffrdhrn.github.io/hardware/embedded/openrisc/2019/11/29/relocs.html)
- [MPLAB Disassembly](https://forum.microchip.com/s/topic/a5C3l000000MazrEAC/t372275)

## Misc
- [GAS Assembly Example](https://cs.lmu.edu/~ray/notes/gasexamples/)
- [Linker Script Example](https://users.informatik.haw-hamburg.de/~krabat/FH-Labor/gnupro/5_GNUPro_Utilities/c_Using_LD/ldLinker_scripts.html)
- [GNU PIC Simulator](https://sourceforge.net/p/gpsim/code/HEAD/tree/trunk/)