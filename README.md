Assembly to Hexadecimal Converter

Author: Ramtin Soleymani

Overview: A custom Python-scripted assembler that converts an assembly program into hexadecimal machine code making it suitible for CPU’s instruction memory.

ISA (v1):

LOAD, STORE, ADD, ADDI, SUB, AND, BEQ, JMP, MOV

8 general-purpose registers (R0-R7)

32-bit registers and instructions

Reads assembly code from a .asm file (asm_instr.asm).

Checks if instructions lines exceed 2kb instruction memory.

Splits the assmbly key words and numbers into a 2d array (removing '#', ',', ';', '[]').

If Key words match CPU's ISA, Register Length convert into string binary.

Garantees values do not exceed 32 bit unsigned, instruction memory does not exceed current number of instruction lines, and data memory does not exceed 4kb.

adds all the string values of the binary, converts into hex, and stores them in a .hex file (hex_instr.hex).
