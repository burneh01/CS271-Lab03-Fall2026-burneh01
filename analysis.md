# Lab 03: The Pipeline Detective

**Student name:** YOUR NAME HERE

## Instructions

1. Run `make sim` from the repository root.
2. Open the generated `dump.vcd` in Surfer.
3. Use Writeback and Execute signals to investigate the five mystery instructions.
4. Record what you observed. Explain any interpretation with evidence from the waveform.

## Clue collection

Use `WB_write_en` to locate each meaningful register write. At each event, record the cycle, destination register, and value. Register addresses may appear in hexadecimal or decimal. For example, `0xa` is register `X10`.

| Instruction # | Cycle reaching WB | Destination register (`WB_rd_addr`) | Value written (`WB_ex_out`) |
|---------------|------------------:|-------------------------------------|----------------------------:|
| 1             | 5                 | X9                                  | 7                           |
| 2             | 9                 | X10                                 | 12                          |
| 3             | 13                | X11                                 | 19                          |
| 4             | 17                | X12                                 | 15                          |
| 5             | 21                | X13                                 | 15                          |

If a value does not match your expectations, record what appeared and check the signal format, scope, and cursor position before changing your answer.

## Datapath deduction

### Instruction 3

Inspect the Execute-stage activity for Instruction 3 and compare it with the corresponding Writeback result.

**What values entered the ALU? Identify the signals you used.**
> Answer: The values are 7 (from EX_exec_n at Cycle 11) and 12 (from EX_exec_m).

**What operation best explains those inputs and the result? Show the calculation or logical relationship.**
> Answer: ADD (7 + 12 = 19)

### Instruction 4

**What Execute-stage evidence supports your interpretation of Instruction 4?**
> Answer: The values at Cycle 15 of EX_exec_n and EX_exec_m are 19 and 4, with the alu_out being 15, the same value that is written for Instruction 4. It is likely then subtraction (19 - 4 = 15).

### Instruction 5

**What Execute-stage evidence supports your interpretation of Instruction 5?**
> Answer: When viewing the values at Cycle 19 of EX_exec_n and EX_exec_m and the alu_out as binary, it can be seen that the inputs are 1111 and 0111, and the result is 1111. It is likely then a bitwise or (1111 | 0111 = 1111).

## Reading the waveform yourself

These questions require you to inspect your own waveform.

**1. What cycle does Instruction 1 reach Writeback? What cycle does Instruction 2 reach Writeback?**

> Instruction 1: 5

> Instruction 2: 9

**2. How many cycles apart are consecutive Writeback events? What in the program accounts for that spacing?**

> Answer: Consecutive Writeback events are 4 cycles apart because there are 3 NOP cycles in between, which can be seen when WB_write_en is X31.

## Reconstructed instruction sequence

Write your best-supported assembly interpretation. Include the destination register and the source register or immediate for each instruction.

```assembly
// 1. MOVZ X9, #7
// 2. MOVZ X10, #12
// 3. ADD X11, X9, X10
// 4. SUB X12, X11, #4
// 5. ORR X13, X12, X9
```

## Evidence and confidence

Which signals gave you the strongest evidence? Where are you least certain, and what additional signal or observation would help you decide?

> Answer: The EX_exec_m/n always gave the strongest evidence. I wasn't so sure about Instructions 1 and 2, and it would've been helpful to see more register values as well as some ID evidence.
