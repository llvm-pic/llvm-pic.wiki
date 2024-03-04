Microchip offers an integrated development environment for embedded development using PIC MCUs. The latest iteration of it is [MPLAB X](https://www.microchip.com/en-us/tools-resources/develop/mplab-x-ide). It also includes [MPLAB IPE](https://www.microchip.com/content/dam/mchp/documents/DEV/ProductDocuments/UserGuides/IntegratedProgrammingEnvironmentUser%27sGuide50002227E.pdf) which is used to flash PICs. This wiki page deals with using MPLAB X to effectively flash and debug PIC MCUs using LLVM-PIC generated programs.

# Install MPLAB X

Follow [Microchip's guide on installing MPLAB X](https://developerhelp.microchip.com/xwiki/bin/view/software-tools/x/install-guide/). Note that you may need to install additional drivers for using flashing devices such as PICKit 3. Also note that you may alternatively use package managers to install MPLAB X, e.g., Homebrew etc.

# Debug LLVM-PIC generated hex file on target

1. Open MPLAB X
2. Select `File > Import > Hex/ELF... (Prebuilt) File`

![Bildschirmfoto 2024-03-04 um 14 37 29](https://github.com/llvm-pic/llvm-pic/assets/50841263/3be40c04-2115-48c2-b450-60c0a7f46402)

3. Input the filename of your LLVM-PIC prebuilt hex file. Select the target PIC MCU, e.g., PIC16F883 and the flash devices used to program your hex file onto your desired PIC MCU.
   - Ensure to set the project root containing your hex file. By default, it is adjacent to your hex file. This risks overwriting it when rebuilding LLVM-PIC.
   - Hex files generated as part of a LLD test case are stored under `build/tools/lld/test/ELF/Output/${YOUR_TEST_CASE}`

![Bildschirmfoto 2024-03-04 um 14 39 26](https://github.com/llvm-pic/llvm-pic/assets/50841263/5a45ba5d-029e-4fb8-a68c-1bced899f60d)

4. Debug your project containing your hex file. This should program your hex file onto your PIC and start debugging.

![Bildschirmfoto 2024-03-04 um 14 43 52](https://github.com/llvm-pic/llvm-pic/assets/50841263/1a45c9c5-8264-4cb2-8e3f-1575fd0e1dac)

5. View your program memory to see what is executed on your PIC. To open a program memory view, click `Window > Target Memory Views > Program Memory`.

![Bildschirmfoto 2024-03-04 um 14 47 00](https://github.com/llvm-pic/llvm-pic/assets/50841263/0df57ec1-4f79-4644-ad3c-933633c03a2f)

6. Use usual debug techniques to use MPLAB X's debug feature.