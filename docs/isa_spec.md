# RV32IM Instruction Set Specification

Every instruction our processor supports: 37 from RV32I and 8 from the M extension, 45 in total. Use it to build the control unit, immediate generator and assembler, and to test them.

It covers Activity 1 of the [implementation plan](implementation_plan.md). The reference is the official RISC-V ISA manual.

## Conventions

- There are 32 registers, `x0` to `x31`, each 32 bits wide. `x0` always reads 0 and ignores writes.
- Every instruction is 32 bits. The PC normally increases by 4.
- Memory is byte-addressed and little-endian: the lowest address holds the least significant byte.
- In the operation columns, `rs1` and `rs2` mean the register values, and `imm` means the sign-extended immediate.
- A half is 16 bits and a word is 32 bits.
- Machine code is in hexadecimal. In branch and `jal` examples, the number is the offset in bytes from that instruction.

## Instruction formats

| Format | 31:25 | 24:20 | 19:15 | 14:12 | 11:7 | 6:0 |
|---|---|---|---|---|---|---|
| R | funct7 | rs2 | rs1 | funct3 | rd | opcode |
| I | imm[11:5] | imm[4:0] | rs1 | funct3 | rd | opcode |
| S | imm[11:5] | rs2 | rs1 | funct3 | imm[4:0] | opcode |
| B | imm[12\|10:5] | rs2 | rs1 | funct3 | imm[4:1\|11] | opcode |
| U | imm[31:25] | imm[24:20] | imm[19:15] | imm[14:12] | rd | opcode |
| J | imm[20\|10:5] | imm[4:1\|11] | imm[19:15] | imm[14:12] | rd | opcode |

`rs1`, `rs2`, `rd` and `funct3` are always in the same place when a format has them, so ID can read the registers before it knows the instruction type.

### Immediates

| Format | 32-bit immediate, in Verilog | Range |
|---|---|---|
| I | `{{20{inst[31]}}, inst[31:20]}` | -2048 to 2047 |
| S | `{{20{inst[31]}}, inst[31:25], inst[11:7]}` | -2048 to 2047 |
| B | `{{19{inst[31]}}, inst[31], inst[7], inst[30:25], inst[11:8], 1'b0}` | -4096 to 4094, even |
| U | `{inst[31:12], 12'b0}` | Upper 20 bits; low 12 bits are 0 |
| J | `{{11{inst[31]}}, inst[31], inst[19:12], inst[20], inst[30:21], 1'b0}` | -1048576 to 1048574, even |

The sign bit is always `inst[31]`.

## Opcodes

| Opcode | Format | Instructions |
|---|---|---|
| `0110011` | R | Register arithmetic, multiply and divide |
| `0010011` | I | Immediate arithmetic and shifts |
| `0000011` | I | Loads |
| `0100011` | S | Stores |
| `1100011` | B | Branches |
| `1101111` | J | `jal` |
| `1100111` | I | `jalr` |
| `0110111` | U | `lui` |
| `0010111` | U | `auipc` |

## RV32I instructions

### Register arithmetic

R-type, opcode `0110011`.

| Instruction | funct7 | funct3 | Operation | Example | Machine code |
|---|---|---|---|---|---|
| `add` | `0000000` | `000` | rd = rs1 + rs2 | `add x3, x1, x2` | `002081B3` |
| `sub` | `0100000` | `000` | rd = rs1 - rs2 | `sub x3, x1, x2` | `402081B3` |
| `sll` | `0000000` | `001` | rd = rs1 << rs2[4:0] | `sll x3, x1, x2` | `002091B3` |
| `slt` | `0000000` | `010` | rd = 1 if rs1 < rs2 (signed), else 0 | `slt x3, x1, x2` | `0020A1B3` |
| `sltu` | `0000000` | `011` | rd = 1 if rs1 < rs2 (unsigned), else 0 | `sltu x3, x1, x2` | `0020B1B3` |
| `xor` | `0000000` | `100` | rd = rs1 ^ rs2 | `xor x3, x1, x2` | `0020C1B3` |
| `srl` | `0000000` | `101` | rd = rs1 >> rs2[4:0], filling with 0 | `srl x3, x1, x2` | `0020D1B3` |
| `sra` | `0100000` | `101` | rd = rs1 >> rs2[4:0], filling with the sign bit | `sra x3, x1, x2` | `4020D1B3` |
| `or` | `0000000` | `110` | rd = rs1 \| rs2 | `or x3, x1, x2` | `0020E1B3` |
| `and` | `0000000` | `111` | rd = rs1 & rs2 | `and x3, x1, x2` | `0020F1B3` |

Overflow is ignored: `add` and `sub` keep the low 32 bits.

### Immediate arithmetic

I-type, opcode `0010011`.

| Instruction | funct3 | Operation | Example | Machine code |
|---|---|---|---|---|
| `addi` | `000` | rd = rs1 + imm | `addi x3, x1, -5` | `FFB08193` |
| `slti` | `010` | rd = 1 if rs1 < imm (signed), else 0 | `slti x3, x1, -5` | `FFB0A193` |
| `sltiu` | `011` | rd = 1 if rs1 < imm (unsigned), else 0 | `sltiu x3, x1, 5` | `0050B193` |
| `xori` | `100` | rd = rs1 ^ imm | `xori x3, x1, -1` | `FFF0C193` |
| `ori` | `110` | rd = rs1 \| imm | `ori x3, x1, 15` | `00F0E193` |
| `andi` | `111` | rd = rs1 & imm | `andi x3, x1, 255` | `0FF0F193` |

- There is no `subi`. Use `addi` with a negative immediate.
- `sltiu` still sign-extends its immediate, then compares both values as unsigned.
- These instructions have no `funct7`. Bits 31:25 are part of the immediate and must not affect decoding.

### Immediate shifts

I-type, opcode `0010011`. The shift amount `shamt` (0 to 31) is in bits 24:20, and bits 31:25 act as `funct7`.

| Instruction | funct7 | funct3 | Operation | Example | Machine code |
|---|---|---|---|---|---|
| `slli` | `0000000` | `001` | rd = rs1 << shamt | `slli x3, x1, 4` | `00409193` |
| `srli` | `0000000` | `101` | rd = rs1 >> shamt, filling with 0 | `srli x3, x1, 4` | `0040D193` |
| `srai` | `0100000` | `101` | rd = rs1 >> shamt, filling with the sign bit | `srai x3, x1, 4` | `4040D193` |

### Loads

I-type, opcode `0000011`. Address = rs1 + imm, and the result goes to rd.

| Instruction | funct3 | Operation | Example | Machine code |
|---|---|---|---|---|
| `lb` | `000` | Load byte, sign-extended | `lb x3, 8(x1)` | `00808183` |
| `lh` | `001` | Load half, sign-extended | `lh x3, 8(x1)` | `00809183` |
| `lw` | `010` | Load word | `lw x3, 8(x1)` | `0080A183` |
| `lbu` | `100` | Load byte, zero-extended | `lbu x3, 8(x1)` | `0080C183` |
| `lhu` | `101` | Load half, zero-extended | `lhu x3, 8(x1)` | `0080D183` |

### Stores

S-type, opcode `0100011`. Address = rs1 + imm. Stores do not write a register.

| Instruction | funct3 | Operation | Example | Machine code |
|---|---|---|---|---|
| `sb` | `000` | Store rs2[7:0] | `sb x2, 8(x1)` | `00208423` |
| `sh` | `001` | Store rs2[15:0] | `sh x2, 8(x1)` | `00209423` |
| `sw` | `010` | Store rs2[31:0] | `sw x2, 8(x1)` | `0020A423` |

`sb` and `sh` must leave the other bytes of the word unchanged.

**Alignment:** `lh`, `lhu` and `sh` need an even address, and `lw` and `sw` need a multiple of 4. **Proposal:** misaligned accesses are not supported, and test programs must avoid them.

### Branches

B-type, opcode `1100011`. If the condition is true, PC = PC + imm. Otherwise, PC = PC + 4. Branches do not write a register.

| Instruction | funct3 | Condition | Example | Machine code |
|---|---|---|---|---|
| `beq` | `000` | rs1 = rs2 | `beq x1, x2, +16` | `00208863` |
| `bne` | `001` | rs1 ≠ rs2 | `bne x1, x2, -16` | `FE2098E3` |
| `blt` | `100` | rs1 < rs2, signed | `blt x1, x2, +16` | `0020C863` |
| `bge` | `101` | rs1 ≥ rs2, signed | `bge x1, x2, -16` | `FE20D8E3` |
| `bltu` | `110` | rs1 < rs2, unsigned | `bltu x1, x2, +16` | `0020E863` |
| `bgeu` | `111` | rs1 ≥ rs2, unsigned | `bgeu x1, x2, -16` | `FE20F8E3` |

The offset is relative to the branch's own address, not to PC + 4.

### Jumps

| Instruction | Format | Opcode | funct3 | Operation | Example | Machine code |
|---|---|---|---|---|---|---|
| `jal` | J | `1101111` | – | rd = PC + 4; PC = PC + imm | `jal x1, +2048` | `001000EF` |
| `jalr` | I | `1100111` | `000` | rd = PC + 4; PC = (rs1 + imm) with bit 0 cleared | `jalr x1, 4(x5)` | `004280E7` |

If `jalr` uses the same register for rs1 and rd, the target uses the old value of that register.

### Upper immediates

U-type.

| Instruction | Opcode | Operation | Example | Machine code |
|---|---|---|---|---|
| `lui` | `0110111` | rd = imm20 << 12 | `lui x3, 0x12345` | `123451B7` |
| `auipc` | `0010111` | rd = PC + (imm20 << 12) | `auipc x3, 0x12345` | `12345197` |

## M extension instructions

R-type, opcode `0110011`, funct7 `0000001`. Only `funct7` separates these from register arithmetic.

| Instruction | funct7 | funct3 | Operation | Example | Machine code |
|---|---|---|---|---|---|
| `mul` | `0000001` | `000` | Low 32 bits of rs1 × rs2 | `mul x3, x1, x2` | `022081B3` |
| `mulh` | `0000001` | `001` | High 32 bits, signed × signed | `mulh x3, x1, x2` | `022091B3` |
| `mulhsu` | `0000001` | `010` | High 32 bits, signed rs1 × unsigned rs2 | `mulhsu x3, x1, x2` | `0220A1B3` |
| `mulhu` | `0000001` | `011` | High 32 bits, unsigned × unsigned | `mulhu x3, x1, x2` | `0220B1B3` |
| `div` | `0000001` | `100` | rs1 ÷ rs2, signed, rounded towards zero | `div x3, x1, x2` | `0220C1B3` |
| `divu` | `0000001` | `101` | rs1 ÷ rs2, unsigned | `divu x3, x1, x2` | `0220D1B3` |
| `rem` | `0000001` | `110` | Remainder, signed; takes the sign of rs1 | `rem x3, x1, x2` | `0220E1B3` |
| `remu` | `0000001` | `111` | Remainder, unsigned | `remu x3, x1, x2` | `0220F1B3` |

### Division special cases

RISC-V division never causes an exception. These results are required:

| Case | `div` | `rem` | `divu` | `remu` |
|---|---|---|---|---|
| Divide by 0 | `FFFFFFFF` (-1) | rs1 | `FFFFFFFF` | rs1 |
| `80000000` ÷ `FFFFFFFF` | `80000000` | `00000000` | `00000000` (normal) | `80000000` (normal) |

The second row is signed overflow (-2^31 ÷ -1), so it is only special for `div` and `rem`.

## Pseudo-instructions

The hardware does not know about these. The assembler replaces them with real instructions.

| Pseudo-instruction | Becomes |
|---|---|
| `nop` | `addi x0, x0, 0` (`00000013`) |
| `mv rd, rs` | `addi rd, rs, 0` |
| `j label` | `jal x0, label` |
| `ret` | `jalr x0, 0(x1)` (`00008067`) |
| `li rd, value` (-2048 to 2047) | `addi rd, x0, value` |
| `li rd, value` (larger) | `lui rd, upper`, then `addi rd, rd, lower` |

For a large `li`, `upper = ((value + 0x800) >> 12) & 0xFFFFF`, and `lower` is the low 12 bits of `value`, treated as signed. The `0x800` corrects for `addi` sign-extending `lower`.

## Not supported

- **`fence`, `ecall` and `ebreak`:** part of the full RV32I set, but not in our implementation plan.
- **CSR instructions**, exceptions and interrupts.

**Proposal:** treat any unknown instruction as a `nop`, writing neither registers nor memory. The official `riscv-tests` use some of these instructions, so running them would need extra support or a modified test environment.
