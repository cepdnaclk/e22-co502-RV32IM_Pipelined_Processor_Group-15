# Step-by-Step Guide

How to carry out each part of the [implementation plan](implementation_plan.md): what to do, in what order, and how to know a step is finished. Design decisions follow that plan. Points marked **Proposal** are not in it and need the team's agreement.

**Contents**

- [Step 0: Setup](#step-0-setup)
- [Part 1: Planning](#part-1-planning)
- [Part 2: Hardware units](#part-2-hardware-units)
- [Part 3: Integration](#part-3-integration)
- [Part 4: Hazard handling and documentation](#part-4-hazard-handling-and-documentation)
- [Debugging](#debugging)

**Proposal: who does what**

| Week | Member A | Member B | Member C |
|---|---|---|---|
| 1 | ISA table (1.1) | Pipeline diagram (1.2) | Control table (1.3) and test plan (1.4) |
| 2 | ALU, multiply/divide | Register file, immediate generator | Control unit, branch unit |
| 3 | Assembler | Caches and main memory | Pipeline registers, start `cpu_top.v` |
| 4 | Test programs | Connect the caches | Complete `cpu_top.v` |
| 5 | Forwarding unit | Cache stalls | Load-use stall and flush |
| 6 | Stress tests | Cache tests and results | Documentation |

Review each other's work. Everyone should be able to explain every part.

---

## Step 0: Setup

*Week 1*

### 0.1 Install the tools (everyone)

1. Install Icarus Verilog and GTKWave. On Windows, tick the option to add them to `PATH`.
2. Install Python 3 if needed.
3. Open a new terminal and check that `iverilog -V`, `gtkwave --version` and `python --version` all work.

### 0.2 Run a first simulation (everyone)

Save this as `hello_tb.v`:

```verilog
`timescale 1ns/1ps
module hello_tb;
  reg  [31:0] a, b;
  wire [31:0] sum = a + b;

  initial begin
    $dumpfile("hello.vcd");
    $dumpvars(0, hello_tb);
    a = 2; b = 3; #10;
    if (sum !== 32'd5) $display("FAIL: sum = %0d", sum);
    else               $display("PASS");
    $finish;
  end
endmodule
```

Run it and open the waveform:

```text
iverilog -o hello.vvp hello_tb.v
vvp hello.vvp
gtkwave hello.vcd
```

### 0.3 Agree on coding rules

- Use `<=` in clocked blocks (`always @(posedge clk)`) and `=` in combinational blocks (`always @(*)`).
- In combinational blocks, give every output a default value first. This avoids accidental latches.
- Use the same names everywhere: `clk`, `rst`, and stage prefixes such as `id_rs1` and `ex_alu_result`.
- Keep one module per file, with the file named after the module.

### 0.4 Prepare the repository

1. Create `src/`, `tb/`, `assembler/` and `programs/`. Git ignores empty folders, so add a `.gitkeep` file to each.
2. Add a root `.gitignore` containing `*.vvp` and `*.vcd`.
3. Fill in the title in `docs/README.md` and the supervisors in `docs/data/index.json`.

**Finished when:** all three members have seen `PASS` and opened the waveform on their own computer.

---

## Part 1: Planning

*Week 1*

### 1.1 Instruction table: `docs/isa_spec.md`

1. Learn the six formats:

| Format | 31:25 | 24:20 | 19:15 | 14:12 | 11:7 | 6:0 |
|---|---|---|---|---|---|---|
| R | funct7 | rs2 | rs1 | funct3 | rd | opcode |
| I | imm[11:5] | imm[4:0] | rs1 | funct3 | rd | opcode |
| S | imm[11:5] | rs2 | rs1 | funct3 | imm[4:0] | opcode |
| B | imm[12\|10:5] | rs2 | rs1 | funct3 | imm[4:1\|11] | opcode |
| U | imm[31:25] | imm[24:20] | imm[19:15] | imm[14:12] | rd | opcode |
| J | imm[20\|10:5] | imm[4:1\|11] | imm[19:15] | imm[14:12] | rd | opcode |

2. Start from this table and add what each instruction does. Check every row against the ISA manual.

| Group | Opcode | Instructions (funct3) |
|---|---|---|
| Register arithmetic | `0110011` | `add`/`sub` 000, `sll` 001, `slt` 010, `sltu` 011, `xor` 100, `srl`/`sra` 101, `or` 110, `and` 111 |
| Multiply/divide | `0110011` | `mul` 000, `mulh` 001, `mulhsu` 010, `mulhu` 011, `div` 100, `divu` 101, `rem` 110, `remu` 111 |
| Immediate arithmetic | `0010011` | `addi` 000, `slli` 001, `slti` 010, `sltiu` 011, `xori` 100, `srli`/`srai` 101, `ori` 110, `andi` 111 |
| Loads | `0000011` | `lb` 000, `lh` 001, `lw` 010, `lbu` 100, `lhu` 101 |
| Stores | `0100011` | `sb` 000, `sh` 001, `sw` 010 |
| Branches | `1100011` | `beq` 000, `bne` 001, `blt` 100, `bge` 101, `bltu` 110, `bgeu` 111 |
| Jumps | `1101111`, `1100111` | `jal` (no funct3), `jalr` 000 |
| Upper immediate | `0110111`, `0010111` | `lui`, `auipc` (no funct3) |

`funct7` is `0000000`, except:

- `0100000` for `sub`, `sra` and `srai`
- `0000001` for all multiply/divide instructions

For `addi` and the other non-shift immediates, those bits are part of the immediate, not `funct7`.

3. Encode a few instructions by hand and compare:

| Instruction | Machine code |
|---|---|
| `addi x1, x0, 5` | `00500093` |
| `add x3, x1, x2` | `002081B3` |
| `mul x3, x1, x2` | `022081B3` |
| `lw x5, 8(x2)` | `00812283` |
| `sw x5, 8(x2)` | `00512423` |
| `beq x1, x2, +8` | `00208463` |
| `beq x1, x2, -4` | `FE208EE3` |
| `jal x1, +16` | `010000EF` |
| `lui x5, 0x12345` | `123452B7` |

Keep this table. It also tests the assembler and the immediate generator.

### 1.2 Pipeline diagram: `docs/images/pipeline_datapath.svg`

1. Draw the five stages from left to right, with the four pipeline registers between them.
2. Place the hardware:

| Stage | Hardware |
|---|---|
| IF | PC, PC+4 adder, next-PC mux, instruction cache |
| ID | Register file, immediate generator, control unit |
| EX | Operand muxes, ALU, multiply/divide unit, branch unit |
| MEM | Data cache |
| WB | Write-back mux |

3. Draw the two paths that go backwards: write-back data to the register file, and the branch/jump target to the PC.
4. Trace `add`, `lw`, `sw`, `beq` and `jal` through the drawing by hand. If a value is needed but has no wire, fix the drawing.
5. List what each pipeline register carries:

| Register | Contents |
|---|---|
| IF/ID | PC, PC+4, instruction |
| ID/EX | PC, PC+4, rs1 and rs2 values, immediate, rs1, rs2 and rd numbers, funct3, EX/MEM/WB control signals |
| EX/MEM | PC+4, EX result, rs2 value (store data), rd number, MEM/WB control signals |
| MEM/WB | PC+4, EX result, load data, rd number, WB control signals |

`rd` must travel with its instruction. Taking it straight from ID is a common bug that writes results to the wrong register.

### 1.3 Control signal table

1. Fix the meaning of each multi-bit signal. **Proposal:**

| Signal | Values |
|---|---|
| `ALUSrcA` | `00` rs1, `01` PC |
| `ALUSrcB` | `00` rs2, `01` immediate |
| `ResultSrc` | `00` ALU or multiply/divide, `01` load data, `10` PC+4 |
| `MemSize` | `00` byte, `01` half, `10` word |
| `MulDivOp` | Same as `funct3` |

2. Fill in one row per instruction group. **Proposal:**

| Group | RegWrite | MemRead | MemWrite | ALUSrcA | ALUSrcB | ALUOp | IsMulDiv | Branch | Jump | ResultSrc |
|---|---|---|---|---|---|---|---|---|---|---|
| Register arithmetic | 1 | 0 | 0 | rs1 | rs2 | by funct | 0 | 0 | 0 | ALU |
| Multiply/divide | 1 | 0 | 0 | rs1 | rs2 | – | 1 | 0 | 0 | ALU |
| Immediate arithmetic | 1 | 0 | 0 | rs1 | imm | by funct | 0 | 0 | 0 | ALU |
| Load | 1 | 1 | 0 | rs1 | imm | ADD | 0 | 0 | 0 | Mem |
| Store | 0 | 0 | 1 | rs1 | imm | ADD | 0 | 0 | 0 | – |
| Branch | 0 | 0 | 0 | PC | imm | ADD | 0 | 1 | 0 | – |
| `jal` | 1 | 0 | 0 | PC | imm | ADD | 0 | 0 | 1 | PC+4 |
| `jalr` | 1 | 0 | 0 | rs1 | imm | ADD | 0 | 0 | 1 | PC+4 |
| `lui` | 1 | 0 | 0 | – | imm | PASS_B | 0 | 0 | 0 | ALU |
| `auipc` | 1 | 0 | 0 | PC | imm | ADD | 0 | 0 | 0 | ALU |

Here the ALU calculates every branch and jump target, while the branch unit separately compares rs1 and rs2. `jalr` must clear bit 0 of its target. It is safe to do this for all targets.

3. Agree on the port names and widths of every module, and write them down before anyone starts coding.

### 1.4 Test plan: `docs/test_plan.md`

List the tests for each unit and program, using columns for test name, input, expected result and status. Start from Activity 3 of the implementation plan.

**Finished when:** all four documents are in the repository and each member can trace `lw` and `beq` through the diagram without help.

---

## Part 2: Hardware units

*Weeks 2 and 3*

Follow the same steps for every unit:

1. Write the module with the agreed ports.
2. Write a testbench that compares results automatically and prints `PASS` or `FAIL`. Use `!==` so that unknown (`x`) values count as failures.
3. Test normal values, then edge cases.
4. Open a pull request and have another member review it.

Compile and run a unit like this:

```text
iverilog -Wall -o alu.vvp src/alu.v tb/alu_tb.v
vvp alu.vvp
```

### 2.1 ALU: `src/alu.v`

- **Inputs:** `a[31:0]`, `b[31:0]`, `alu_op[3:0]`
- **Outputs:** `result[31:0]`, `zero`, `lt_signed`, `lt_unsigned`

1. Give each of the 11 operations an `alu_op` code and record the codes in the control table.
2. Write a `case` statement, starting with `ADD` and `SUB`, then add the rest.
3. Shift by `b[4:0]` only.
4. Use `$signed()` for `SLT` and `SRA`. Calculate `SRA` in its own `wire signed` assignment, since mixing it with unsigned values in one expression can turn it into a logical shift.

**Test:** `7FFFFFFF + 1 = 80000000`; `-1 < 1` is true for `SLT` and false for `SLTU`; `80000000` shifted right by 4 is `F8000000` for `SRA` and `08000000` for `SRL`; shifts by 0 and 31.

### 2.2 Multiply/divide: `src/mul_div.v`

- **Inputs:** `a[31:0]`, `b[31:0]`, `op[2:0]`
- **Outputs:** `result[31:0]`, `busy` (always 0 for now)

1. Extend both operands to 64 bits and multiply. Use sign extension for signed operands and zeros for unsigned ones. `mulhsu` treats `a` as signed and `b` as unsigned.
2. `mul` returns the low 32 bits. The `mulh` versions return the high 32 bits.
3. For division, check the special cases first, then use `/` and `%`:

| Case | Quotient | Remainder |
|---|---|---|
| Divide by 0 (signed or unsigned) | `FFFFFFFF` | the dividend |
| Signed `80000000 / FFFFFFFF` | `80000000` | `0` |

**Test:** both special cases; `-7 / 2 = -3` remainder `-1`; and for `FFFFFFFF × FFFFFFFF`, the high half is `0` for `mulh`, `FFFFFFFE` for `mulhu` and `FFFFFFFF` for `mulhsu`.

### 2.3 Register file: `src/regfile.v`

- **Inputs:** `clk`, `rst`, `we`, `rs1[4:0]`, `rs2[4:0]`, `rd[4:0]`, `wd[31:0]`
- **Outputs:** `rd1[31:0]`, `rd2[31:0]`

1. Write on the rising clock edge when `we` is 1 and `rd` is not 0.
2. Read combinationally, returning 0 for `x0`.
3. Add the bypass: if `we` is 1, `rd` is not 0 and `rd` equals the register being read, return `wd`. ID can then use a value that WB is writing in the same cycle.

**Test:** writing to `x0` has no effect; all 31 other registers keep their own value; reading and writing one register in the same cycle returns the new value.

### 2.4 Immediate generator: `src/imm_gen.v`

- **Input:** `inst[31:0]`
- **Output:** `imm[31:0]`

Choose the format from the opcode:

| Format | Immediate |
|---|---|
| I | `{{20{inst[31]}}, inst[31:20]}` |
| S | `{{20{inst[31]}}, inst[31:25], inst[11:7]}` |
| B | `{{19{inst[31]}}, inst[31], inst[7], inst[30:25], inst[11:8], 1'b0}` |
| U | `{inst[31:12], 12'b0}` |
| J | `{{11{inst[31]}}, inst[31], inst[19:12], inst[20], inst[30:21], 1'b0}` |

**Test:** the machine codes from step 1.1, plus a negative immediate for every format except U.

### 2.5 Control unit: `src/control.v`

- **Inputs:** `opcode[6:0]`, `funct3[2:0]`, `funct7[6:0]`
- **Outputs:** every signal in the control table

1. Set all outputs to 0 by default. Unknown instructions then do nothing.
2. Add a `case` on the opcode, one branch per row of the table.
3. Work out `ALUOp` from `funct3` and `funct7`. Only check `funct7` for `sub` on register instructions. Otherwise an `addi` with a negative immediate can become a subtraction.

**Test:** every instruction in the ISA table, plus an unknown opcode, which must not write to registers or memory.

### 2.6 Branch unit: `src/branch_unit.v`

- **Inputs:** `rs1_val[31:0]`, `rs2_val[31:0]`, `funct3[2:0]`, `branch`, `jump`
- **Output:** `taken`

`taken` is 1 for any jump, or for a branch whose condition is true. `blt` and `bge` are signed, while `bltu` and `bgeu` are unsigned.

**Test:** each condition when true and when false, including comparing `FFFFFFFF` with `1`.

### 2.7 Pipeline registers: `src/pipeline_regs.v`

Every register has `clk`, `rst`, `en` and `clr`. On each rising edge:

1. If `rst` is 1, clear everything.
2. Otherwise, if `en` is 0, hold the current values.
3. Otherwise, if `clr` is 1, clear to a `NOP` (all control signals 0).
4. Otherwise, load the new values.

Checking `en` before `clr` matters in Part 4, when a cache stall and a flush can happen together. For IF/ID, a cleared instruction should be `00000013`.

**Test:** load, hold, clear, and hold with `clr` also set.

**Finished when:** every unit testbench prints `PASS`.

---

## Part 3: Integration

*Weeks 3 and 4*

**Proposal:** first run the CPU with simple memories that never stall, then replace them with the caches. If something fails, you then know which one caused it.

### 3.1 Simple memories

1. Write an instruction memory and a data memory with the same CPU-side ports as the caches, and with stall fixed at 0.
2. Load programs using `$readmemh`.
3. Memory is little-endian: the lowest address holds the least significant byte.
4. For `sb` and `sh`, change only the selected bytes. For loads, pick the bytes using `addr[1:0]`, then sign- or zero-extend.

**Test:** store `80FF7F01` as a word. At offset 3, `lb` gives `FFFFFF80` and `lbu` gives `00000080`.

### 3.2 Assembler: `assembler/asm.py`

1. **Clean** each line: remove comments and split it into label, instruction and operands.
2. **Pass 1:** record the address of each label, adding 4 per instruction.
3. **Pass 2:** encode each instruction. Branch and `jal` offsets are the label address minus the address of the current instruction.
4. Write one 8-digit hex word per line.
5. Add pseudo-instructions: `nop`, `mv`, `j`, `ret`, `li`.
6. Print an error with the line number for unknown instructions and out-of-range immediates.

A large `li` becomes `lui` plus `addi`. Because `addi` sign-extends, the upper part must be `(value + 0x800) >> 12`. Decide in pass 1 whether each `li` takes one instruction or two, or later labels will be wrong.

**Test:** the machine codes from step 1.1, plus forward and backward branches. Compare larger programs with the output of RARS.

### 3.3 Pipelined CPU: `src/cpu_top.v`

Build it up in this order, running a program after each step:

1. **IF only:** check that the PC increases by 4 and the right instructions appear.
2. **Add ID:** check register numbers, immediates and control signals.
3. **Add EX, MEM and WB** for `addi` and `add`. Check the final register values.
4. **Add loads and stores.**
5. **Add branches and jumps:** when `taken` is 1, the next PC is the target. Otherwise it is PC+4.
6. **Add multiply/divide**, `lui` and `auipc`.

There is no hazard handling yet, so programs need `NOP`s:

| Situation | Minimum `NOP`s |
|---|---|
| An instruction uses the previous instruction's result | 2 (3 without the register file bypass) |
| After every branch or jump | 2 |

The implementation plan uses 3 `NOP`s between instructions, which is safe in both cases.

### 3.4 CPU testbench: `tb/cpu_tb.v`

1. Generate the clock, and hold reset for a few cycles.
2. Load the program named on the command line, using `$value$plusargs`.
3. Stop when the program stores to an agreed "finished" address. Also stop with `FAIL` after a maximum number of cycles, to catch endless loops.
4. Compare registers with the expected values.
5. Write `programs/run_tests.py` to assemble and run every program and print a summary.

Watch for the final store on the CPU side of the data cache. With a write-back cache, it may not reach main memory before the test ends.

### 3.5 Test programs: `programs/`

Write the five programs in the implementation plan, from `01_alu_basic.s` to `05_fibonacci_nop.s`. Get expected values from RARS or by hand, never from your own CPU.

### 3.6 Caches: `src/icache.v`, `src/dcache.v`, `src/main_mem.v`

1. Choose the size. **Proposal:** direct-mapped, 1 KB, with 16-byte blocks. This gives 64 lines:

| Address bits | Use |
|---|---|
| 31:10 | Tag |
| 9:4 | Index (which line) |
| 3:2 | Word in block |
| 1:0 | Byte in word |

2. Store a valid bit, tag and data block for each line. The data cache also needs a dirty bit if it is write-back.
3. It is a **hit** when the line is valid and the tag matches. Hits must not stall.
4. Write the **instruction cache** first, since it is read-only. On a miss, raise `icache_stall`, fetch the block from memory, update the line, then lower the stall.
5. Write the **data cache** with these states:

| State | Action |
|---|---|
| `IDLE` | Serve hits. On a miss, go to `WRITE_BACK` if the old block is valid and dirty, otherwise to `ALLOCATE` |
| `WRITE_BACK` | Write the old block to memory, then go to `ALLOCATE` |
| `ALLOCATE` | Read the new block, then return to `IDLE`, where the access now hits |

6. Make the main memory take 10 cycles per access. If both caches share it, let one wait while the other is served.
7. Test each cache alone: first access misses; second access to the same block hits; two addresses 1 KB apart replace each other; a replaced dirty block keeps its data.
8. Connect the caches to the CPU. While either stall signal is 1, hold the PC and all four pipeline registers.
9. Record sizes, policies and delays in `docs/cache_design.md`.

**Finished when:** all five `NOP`-padded programs pass, both with simple memories and with caches.

---

## Part 4: Hazard handling and documentation

*Weeks 5 and 6*

Add one feature at a time. For each, write a short program that fails without it, add the hardware, then run every earlier test again.

### 4.1 Forwarding: `src/forwarding_unit.v`

1. Compare `rs1` and `rs2` in ID/EX with `rd` in EX/MEM and MEM/WB, using the conditions in the implementation plan.
2. Add a mux before each EX operand:

| Select | Source |
|---|---|
| `00` | Value from ID/EX |
| `10` | EX/MEM result |
| `01` | Final write-back value |

3. If both match, use EX/MEM, as it is newer.
4. Place these muxes **before** the `ALUSrcA` and `ALUSrcB` muxes. The branch unit and the store data must also use the forwarded values.

**Test without `NOP`s:** dependencies at distances of 1, 2 and 3 instructions; `add x1,x1,x2` three times in a row; a store of a value just calculated; a branch on a value just calculated; an instruction that writes to `x0`, which must not be forwarded.

### 4.2 Load-use stall: `src/hazard_unit.v`

A load's data is not ready in time for the next instruction, so forwarding alone is not enough.

1. Detect a load in EX whose `rd` is used by the instruction in ID.
2. For one cycle, hold the PC and IF/ID, and clear ID/EX.
3. MEM/WB forwarding then supplies the value.

```text
Cycle          1    2    3    4    5    6    7
lw  x1, 0(x2)  IF   ID   EX   MEM  WB
add x3, x1, x4      IF   ID   ID   EX   MEM  WB
```

**Test:** a load followed by an `add`, a store and a branch that use the loaded value. Check in the waveform that each stalls for exactly one cycle.

### 4.3 Flush on taken branches and jumps

When `taken` is 1 in EX, two wrong instructions are already in IF and ID. Load the target into the PC and clear both IF/ID and ID/EX.

**Test:** put instructions that would change a register right after a taken branch, and check that they have no effect. Also test untaken branches, loops, and a function call using `jal` and `ret`.

### 4.4 Combine stalls and flushes

Use this order of priority, highest first:

| Condition | PC | IF/ID | ID/EX | EX/MEM, MEM/WB |
|---|---|---|---|---|
| Cache stall | Hold | Hold | Hold | Hold |
| Branch or jump taken | Load target | Clear | Clear | Continue |
| Load-use | Hold | Hold | Clear | Continue |
| None | PC+4 | Continue | Continue | Continue |

If a multi-cycle divider is added later, treat its `busy` signal like a cache stall. The divider itself must keep running.

**Test:** a cache miss at the same time as a taken branch, and a load that misses, followed by an instruction that uses its value.

### 4.5 Full testing

1. Remove the `NOP`s from the Part 3 programs. The results must not change.
2. Run larger programs: Fibonacci, bubble sort, and matrix multiplication using `mul`.
3. Compare final registers and memory with RARS or Python.
4. Count cycles, completed instructions, stalls, flushes and cache misses. Report CPI (cycles ÷ instructions) for each program and explain it.

### 4.6 Documentation

- [ ] Final pipeline diagram, including forwarding and hazard units
- [ ] ISA table and control signal table that match the code
- [ ] Cache design and timing assumptions
- [ ] Assembler instructions
- [ ] Waveforms of forwarding, a load-use stall, a flush and a cache miss
- [ ] Test results and CPI table
- [ ] README commands that work on a fresh clone
- [ ] Completed project page

**Finished when:** all programs pass without `NOP`s, and a member who did not write the README can reproduce the results by following it.

---

## Debugging

1. Find the **first** wrong register write. Later errors are usually caused by it.
2. Find that instruction in the waveform and follow it one stage at a time.
3. Compare each value with what you expect. The bug is where they first differ.
4. Turn the failing case into a small test program, and keep it.

| Symptom | Likely cause |
|---|---|
| Values are `x` | Missing reset, unconnected port or program not loaded |
| Values are `z` | Unconnected or misspelled wire |
| Result goes to the wrong register | `rd` did not travel through the pipeline |
| Works with `NOP`s, fails without | Forwarding or stall logic |
| Fails only after a branch | Flush or target address |
| Fails only with caches | Pipeline not fully held during a stall |
| Large or negative numbers are wrong | Sign extension or signed comparison |

Add `` `default_nettype none `` at the top of each source file so that misspelled wire names become errors.
