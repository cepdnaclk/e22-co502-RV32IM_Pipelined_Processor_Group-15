# RV32IM Pipelined Processor

A 32-bit RISC-V processor written in Verilog, implementing the RV32I base integer instruction set and the M extension (multiply and divide) on a five-stage pipeline, with instruction and data caches.

CO5020 Advanced Computer Architecture, Group 15, Department of Computer Engineering, University of Peradeniya.

> **Status:** planning. No processor code has been written yet. Progress is tracked in the checklists below.

This page is a summary. See the [full implementation plan](docs/implementation_plan.md) for instruction lists, control signals, hazard conditions and test details. The [step-by-step guide](docs/step_by_step_guide.md) explains how to carry out each step.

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
| IF | Fetch the instruction through the instruction cache and update the PC |
| ID | Decode, read registers, generate the immediate |
| EX | ALU, multiply/divide, resolve branches and jumps |
| MEM | Read or write memory through the data cache |
| WB | Write the result to the register file |

Main design decisions:

- **Branches and jumps** are resolved in EX, so a taken branch or jump flushes two instructions.
- **Multiply and divide** use a single-cycle behavioural unit in EX, with a stall signal reserved for a multi-cycle version.
- **Caches** connect to the CPU through a standard interface with `icache_stall` and `dcache_stall`. Their internal organisation is decided in Part 3.

## Tools

- **Verilog**, simulated with Icarus Verilog (`iverilog` and `vvp`)
- **GTKWave** for viewing waveforms
- **Python 3** for the assembler and the regression test runner

## Schedule

| Week | Dates (approx.) | Focus |
|---|---|---|
| 1 | Dec 28 – Jan 3 | Step 0 and Part 1: setup and planning |
| 2 | Jan 4 – Jan 10 | Part 2: ALU, multiply/divide, register file, control unit |
| 3 | Jan 11 – Jan 17 | Rest of Part 2; Part 3 caches and assembler |
| 4 | Jan 18 – Jan 24 | Part 3: integrated CPU running `NOP`-padded programs |
| 5 | Jan 25 – Jan 31 | Part 4: hazard handling |
| 6 | Feb 1 – Feb 7 | Part 4: stress tests and documentation |

The mid-semester exam falls in week 6 (Feb 1 – Feb 5).

## Progress

### Step 0: Setup

- [ ] All members can run a simulation in Icarus Verilog and view it in GTKWave
- [ ] Create the directory structure
- [ ] Complete the project page and supervisor details

### Part 1: Planning

- [x] Instruction set specification ([`docs/isa_spec.md`](docs/isa_spec.md))
- [ ] Pipeline and datapath diagram
- [ ] Control and status signal table
- [ ] Verification and test plan

### Part 2: Hardware units

Each unit is built together with its testbench.

- [ ] ALU
- [ ] Multiply/divide unit, including division by zero and signed overflow
- [ ] Register file
- [ ] Control unit
- [ ] Immediate generator
- [ ] Branch unit
- [ ] Pipeline registers with stall and flush inputs

### Part 3: Integration

- [ ] Instruction cache, data cache and main memory, with timing assumptions documented
- [ ] RV32IM assembler in Python, with unit tests
- [ ] Pipelined CPU (`src/cpu_top.v`) without hazard handling
- [ ] `NOP`-padded test programs give correct results

### Part 4: Hazard handling and documentation

- [ ] Forwarding from EX/MEM and MEM/WB to EX
- [ ] Load-use stall
- [ ] Flush on taken branches and jumps
- [ ] Pipeline stalls on cache misses
- [ ] Test programs without `NOP`s match the reference results
- [ ] Final documentation, test results and instructions to reproduce every simulation

## Planned repository structure

```text
src/         Verilog modules
tb/          Unit and full-CPU testbenches
assembler/   Python RV32IM assembler and its tests
programs/    Assembly test programs and generated machine code
docs/        Implementation plan, project page and diagrams
```

Only `docs/` exists so far.

## Workflow

- Work on a branch and merge into `main` through a reviewed pull request.
- Keep `main` working at all times.
- Tick off a task here in the pull request that completes it.
