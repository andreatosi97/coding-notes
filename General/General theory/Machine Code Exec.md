#theory #prog-lang
## FDE
Computer can exec program in machine code by **FDE** cycle:
1. **FETCH**: takes instruction in memory at [[address]] pointed by the [[program counter]] (PC or instruction pointer) → saves it in the [[instruction register]] (IR or current IR) → increases PC by nr bytes occupied by a single instruction.
2. **DECODE**: analyses IR content to understand the encoded instruction to exec → activates ==registers for I/O== & correspondent circuit of [[arithmetic logic unit]] (ALU) or of [[control unit]] (CU).
3. **EXECUTE**: the decoded info is passed as seq of control signals to functional units to perform actions needed.

> **Rmk**:
 - Arithmetical & logical operations have max 2 arguments. We've ≠ operations for integers & reals.
 - Operations are on ==registers ⇒ need load from addresses/store to addresses==.

## Flowchart
An abstract repr of a set of instructions in machine code.

  **EX:**
![[Pasted image 20261103212457.png|676]]

> **Rmk**: We can name code snippet to use them as instruction in flowcharts.
> ![[Pasted image 20261103212543.png|652]]