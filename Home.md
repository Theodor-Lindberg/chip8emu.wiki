## Table of contents
1. [About](#1-About)
2. [Memory mapping](#2-Memory-mapping)
3. [Registers](#3-Registers)
4. [Timers](#4-Timers)
5. [Keyboard input](#5-Keyboard-input)
6. [Instruction set](#6-Instruction-set)

## 1 About
Although similar projects are very often referred to as emulators they (and including this one) are technically intepreters or virtual machines since CHIP-8 was never a real system.

## 2 Memory mapping
The CHIP-8 has 4096 bytes of memory, where 0x000-0x1FF which is usually reserved for the interpreter is used for the font set and the data/program space is stored in 0x200-0xFFF.

## 3 Registers

## 4 Timers

## 5 Keyboard input

## 6 Instruction set
The following is a reference table containing all implemented CHIP-8 instructions. NNN refers to a hexadecimal memory address, NN refers to a hexadecimal byte, N refers to a hexadecimal nibble, and X and Y refer to registers.