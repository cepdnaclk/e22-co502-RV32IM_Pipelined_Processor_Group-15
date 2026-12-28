# RV32IM Pipelined Processor

A 32-bit RISC-V processor written in Verilog, implementing the RV32I base integer instruction set and the M extension (multiply and divide) on a five-stage pipeline.

CO502 Advanced Computer Architecture, Group 15, Department of Computer Engineering, University of Peradeniya.

> **Status:** planning. No processor code has been written yet. Progress is tracked in the checklists below.

## Team

| E-Number | Name | Email |
|---|---|---|
| E/22/052 | K. H. D. M. Bimsara | [e22052@eng.pdn.ac.lk](mailto:e22052@eng.pdn.ac.lk) |
| E/22/353 | G. K. G. Sandeepa | [e22353@eng.pdn.ac.lk](mailto:e22353@eng.pdn.ac.lk) |
| E/22/419 | R. G. S. T. Weerasekara | [e22419@eng.pdn.ac.lk](mailto:e22419@eng.pdn.ac.lk) |

## Planned design

```text
IF  ->  ID  ->  EX  ->  MEM  ->  WB
```

| Stage | Work done |
|---|---|
| IF | Fetch the instruction and update the PC |
| ID | Decode, read registers, generate the immediate |
| EX | ALU, multiply/divide, resolve branches and jumps |
| MEM | Read or write data memory |
| WB | Write the result to the register file |

The plan assumes simulation only, with no caches or FPGA target. Update it if the lab requirements differ.

## Project plan

Each phase must work before the next one starts.

### Phase 0: Setup

- [ ] Confirm required features and deadlines from the lab sheet
- [ ] Install Icarus Verilog, GTKWave and a RISC-V assembler or simulator (RARS or Venus)
- [ ] Simulate a small adder and view its waveform

**Done when:** every member can simulate a module and trace `add`, `lw` and `beq` through the five stages.

### Phase 1: Design on paper

- [ ] Instruction table: format, opcode, `funct3`, `funct7`
- [ ] Control signal table
- [ ] Datapath diagram, including the pipeline registers
- [ ] Module interfaces: port names and widths

**Done when:** the team has agreed on all four.

### Phase 2: Individual modules

Each module needs a self-checking testbench and a review by another member.

- [ ] ALU
- [ ] Branch comparator
- [ ] Register file (`x0` always reads 0)
- [ ] Immediate generator
- [ ] Control unit
- [ ] Program counter
- [ ] Instruction memory
- [ ] Data memory (byte, half and word access)

**Done when:** every testbench passes.

### Phase 3: Single-cycle CPU

- [ ] Arithmetic and logic instructions
- [ ] Loads and stores
- [ ] Branches
- [ ] `jal`, `jalr`, `lui`, `auipc`

**Done when:** small test programs give correct results. This version is the reference for checking the pipeline.

### Phase 4: Basic pipeline

- [ ] Add the IF/ID, ID/EX, EX/MEM and MEM/WB registers
- [ ] Carry control signals through the pipeline
- [ ] Run the Phase 3 programs with `nop`s inserted around hazards

**Done when:** results match the single-cycle CPU.

### Phase 5: Hazard handling

- [ ] Forward from EX/MEM and MEM/WB to EX
- [ ] Handle reading and writing a register in the same cycle
- [ ] Stall for one cycle on load-use hazards
- [ ] Flush wrongly fetched instructions on taken branches and jumps

**Done when:** all programs run correctly without added `nop`s.

### Phase 6: M extension

- [ ] `mul`, `mulh`, `mulhsu`, `mulhu`
- [ ] `div`, `divu`, `rem`, `remu`, using a multi-cycle divider that stalls the pipeline
- [ ] Division by zero and signed overflow (`-2^31 / -1`)

**Done when:** all eight instructions pass, including the special cases and hazards with neighbouring instructions.

### Phase 7: Final testing and documentation

- [ ] Run the official `riscv-tests` for RV32I and RV32M
- [ ] Run larger programs: Fibonacci, sorting, matrix multiplication
- [ ] Measure CPI and explain the stalls and flushes
- [ ] Complete the documentation and [project page](docs/README.md)

**Done when:** all tests pass and the results are documented.

## Planned repository structure

```text
rtl/        Verilog source
tb/         Testbenches
programs/   Assembly test programs
docs/       Project page, diagrams and results
```

Only `docs/` exists so far.

## Workflow

- Work on a branch and merge into `main` through a reviewed pull request.
- Keep `main` working at all times.
- Tick off a task here in the pull request that completes it.
