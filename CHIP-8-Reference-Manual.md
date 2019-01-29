This is my implementation that I came up with after analyzing many different sources scattered across the internet but it's mainly based on [this collected work][cowgod].

## Table of contents
1. [Memory mapping](#1-Memory-mapping)  
    1.1 [Font set](#1.1-Font-set)
2. [Registers](#2-Registers)
3. [Timers](#3-Timers)
4. [Keyboard input](#4-Keyboard-input)
5. [Instruction set](#5-Instruction-set)

## 1 Memory mapping
The CHIP-8 has 4096 bytes of memory, where 0x000-0x1FF which is usually reserved for the interpreter is used for the font set and the data/program is stored in 0x200-0xFFF.

### 1.1 Font set
The CHIP-8 comes with a default font set representing the hexadecimal digits 0 - F:
```cpp
0xF0, 0x90, 0x90, 0x90, 0xF0,	// 0
0x20, 0x60, 0x20, 0x20, 0x70,	// 1
0xF0, 0x10, 0xF0, 0x80, 0xF0,	// 2
0xF0, 0x10, 0xF0, 0x10, 0xF0,	// 3
0x90, 0x90, 0xF0, 0x10, 0x10,	// 4
0xF0, 0x80, 0xF0, 0x10, 0xF0,	// 5
0xF0, 0x80, 0xF0, 0x90, 0xF0,	// 6
0xF0, 0x10, 0x20, 0x40, 0x40,	// 7
0xF0, 0x90, 0xF0, 0x90, 0xF0,	// 8
0xF0, 0x90, 0xF0, 0x10, 0xF0,	// 9
0xF0, 0x90, 0xF0, 0x90, 0x90,	// A
0xE0, 0x90, 0xE0, 0x90, 0xE0,	// B
0xF0, 0x80, 0x80, 0x80, 0xF0,	// C
0xE0, 0x90, 0x90, 0x90, 0xE0,	// D
0xF0, 0x80, 0xF0, 0x80, 0xF0,	// E
0xF0, 0x80, 0xF0, 0x80, 0x80	// F
```

For example:  
The character 'E' is stored in memory as ```0xF0, 0x80, 0xF0, 0x80, 0xF0```, the bits can then can be rendered as such:

```cpp
Hex  | Binary    | Pixels
0xF0 | 1111 0000 | ****  
‭0x80 | 1000 0000 | *  ‬
0xF0 | 1111 0000 | ****  
‭0x80 | 1000 0000‬ | *
0xF0 | 1111 0000 | ****
```
## 2 Registers

## 3 Timers

## 4 Keyboard input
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

## 5 Instruction set
The following is a reference table containing all implemented CHIP-8 instructions. NNN refers to a hexadecimal memory address, NN refers to a hexadecimal byte, N refers to a hexadecimal nibble, and X and Y refer to registers.

[cowgod]:http://devernay.free.fr/hacks/chip8/C8TECH10.HTM#keyboard