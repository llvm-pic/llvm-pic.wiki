As of 2024-03-14, the following instructions have been implemented. They can be found in [PICMidInstrLogical.td](https://github.com/llvm-pic/llvm-pic/blob/develop/llvm/lib/Target/PICMid/PICMidInstrLogical.td).

PICMid instruction | Implemented | Control Flow
------------------ | ----------- | ------------
ADDWF   | 🤝
ANDWF   | 🤝
CLRF    |
CLRW    |
COMF    | 🤝
DECF    | 🤝
DECFSZ  |    | ✅
INCF    | 🤝
INCFSZ  |    | ✅
IORWF   | 🤝
MOVF    |
MOVWF   |
NOP     |
RLF     | 🤝
RRF     | 🤝
SUBWF   | 🤝
SWAPF   | 🤝
XORWF   | 🤝
BCF     |
BSF     |
BTFSC   |    | ✅
BTFSS   |    | ✅
ADDLW   | 🤝
ANDLW   | 🤝
CALL    |
CLRWDT  |
GOTO    |
IORLW   | 🤝
MOVLW   | 🤝
RETFIE  |
RETLW   | 🤝
RETURN  | 🤝
SLEEP   |
SUBLW   | 🤝
XORLW   | 🤝