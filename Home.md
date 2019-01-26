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
The CHIP-8 has 4096 bytes of memory, where 0x000-0x1FF which is usually reserved for the interpreter is used for the font set and the data/program is stored in 0x200-0xFFF.

## 3 Registers

## 4 Timers

## 5 Keyboard input
The CHIP-8 originally had a 16-key hexadecimal keypad with the following layout:

1 &ensp; 2 &ensp; 3 &ensp; C  
4 &ensp; 5 &ensp; 6 &ensp; D  
7 &ensp; 8 &ensp; 9 &ensp; E  
A &ensp; 0 &ensp; B &ensp; F

But since that is very much obselete I've mappped the keys to a modern keyboard with this layout:
  
1 &ensp; 2 &ensp; 3 &ensp; 4  
Q &ensp;W &ensp;E &ensp; R  
A &ensp; S &ensp; D &ensp;F  
Z &ensp; X &ensp; C &ensp;V

## 6 Instruction set
The following is a reference table containing all implemented CHIP-8 instructions. NNN refers to a hexadecimal memory address, NN refers to a hexadecimal byte, N refers to a hexadecimal nibble, and X and Y refer to registers.