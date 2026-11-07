#theory #prog-lang

Ultimately computer can exec only machine code ([[low lvl p.l.]] & architecture dep.) ⇒ to not implement same program more times, [[high lvl p.l.]] then translate.

## Translation

  1. **Interpreter**:
    - slower
    - need translator to exec
    - source code & translator ⇒ exec on every computer
  2. **Compiler**:
    - faster
    - not need translator to exec → we've `.exe`, but must be recompiled at every change
    - code must be compiled for ≠ architecture

## Compiling (for C)

1. **Editor**:
   → **source code** `file_name.c`
2. **Pre-processor**: (`#` instruction are for pre-processor) removes comments, expands macros, includes file contents copying it, conditional compilation.
   → **extended source code** `file_name.i`
3. **Compiler**: translates instructions in low-lvl, checks syntax & usage/construction giving error & warning.
   → **assembly code** `file_name.asm`
4. **Assembler**: converts existing code in machine code and leaves some function calls not resolved.
   → **relocatable object code** `file_name.o`
5. **Linker**: a program is usually composed by more files & already written functs ⇒ to not duplicate, we link obj codes: file calling `funct_name` & file def it (both compiled) → gen exec.
   → **executable code** `file_name.exe`