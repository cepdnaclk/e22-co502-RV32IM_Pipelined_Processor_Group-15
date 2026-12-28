# RV32IM 32-Bit Pipelined Processor — Step-by-Step Implementation Plan

> [!NOTE]
> **Repository, Course Plan & Context Summary**
> - **Repository:** `e22-co502-RV32IM_Pipelined_Processor_Group-15` (target ISA: **RV32IM** — 32-bit RISC-V Base Integer + Multiply/Divide extension).
> - **Current Repo State:** Template files only ([README.md](file:///c:/My%20Files/Academics/5th%20Semester%20-%20Dec%202026/CO5020%20-%20Advanced%20Computer%20Architecture/e22-co502-RV32IM_Pipelined_Processor_Group-15/README.md), [docs/README.md](file:///c:/My%20Files/Academics/5th%20Semester%20-%20Dec%202026/CO5020%20-%20Advanced%20Computer%20Architecture/e22-co502-RV32IM_Pipelined_Processor_Group-15/docs/README.md), [docs/_config.yml](file:///c:/My%20Files/Academics/5th%20Semester%20-%20Dec%202026/CO5020%20-%20Advanced%20Computer%20Architecture/e22-co502-RV32IM_Pipelined_Processor_Group-15/docs/_config.yml), [docs/data/index.json](file:///c:/My%20Files/Academics/5th%20Semester - Dec 2026/CO5020 - Advanced Computer Architecture/e22-co502-RV32IM_Pipelined_Processor_Group-15/docs/data/index.json), and [conversation_transcript.txt](file:///c:/My%20Files/Academics/5th%20Semester%20-%20Dec%202026/CO5020%20-%20Advanced%20Computer%20Architecture/e22-co502-RV32IM_Pipelined_Processor_Group-15/conversation_transcript.txt)). No RTL, assembler, or testbenches exist yet.
> - **Confirmed Course Tooling & References (from parent folder):**
>   - **HDL & Simulator:** **Verilog** with **Icarus Verilog (`iverilog` + `vvp`)** and **GTKWave** (per [CO5020 Plan 2026.pdf](file:///c:/My%20Files/Academics/5th%20Semester%20-%20Dec%202026/CO5020%20-%20Advanced%20Computer%20Architecture/CO5020%20Plan%202026.pdf) and `Practicals/Verilog References/`).
>   - **ISA & Architecture References:** [lecture04_RISCV_ISA.pdf](file:///c:/My%20Files/Academics/5th%20Semester%20-%20Dec%202026/CO5020%20-%20Advanced%20Computer%20Architecture/Practicals/lecture04_RISCV_ISA.pdf), [RISC-V ISA Manual.pdf](file:///c:/My%20Files/Academics/5th%20Semester%20-%20Dec%202026/CO5020%20-%20Advanced%20Computer%20Architecture/Practicals/RISC-V%20ISA%20Manual.pdf), and [Computer Organization and Design RISC-V edition.pdf](file:///c:/My%20Files/Academics/5th%20Semester%20-%20Dec%202026/CO5020%20-%20Advanced%20Computer%20Architecture/Computer%20Organization%20and%20Design%20RISC-V%20edition.pdf).
>   - **Course Schedule Alignment:** Weeks 4–5 (Dec 28 – Jan 08) cover Parts 1–3; Weeks 6–7 (Jan 11 – Jan 29, with Jan 13 PH) cover Part 4 (Hazard Handling: Forwarding & Software techniques); Week 8 (Feb 01 – Feb 05) is Mid-Semester Exam. Phase 2 (Weeks 9–14, Feb 08 – Mar 19) extends the RISC-V CPU with advanced features & EDA analysis.
> - **Locked-In Architecture Defaults:**
>   - **Branch Resolution:** `EX` stage (simpler forwarding; 2-cycle flush on taken branch/jump in Part 4).
>   - **RV32M (`MUL`/`DIV`):** Single-cycle behavioral unit in `EX` (with a `mul_div_stall` hook stubbed to `0` if extended later).
>   - **Cache Boundary:** Standard CPU–cache interface (`icache_stall`, `dcache_stall`, byte/halfword/word size & sign control); internal cache organization deferred to Part 3.
> - **Team (3 members, from `docs/data/index.json`):** `E/22/052` (K. H. D. M. Bimsara), `E/22/353` (G. K. G. Sandeepa), `E/22/419` (R. G. S. T. Weerasekara).

---

## Step 0: Repository & Tooling Setup (Days 1–2)

1. **Standardize on Verilog + Icarus Verilog (`iverilog`) + GTKWave**
   - Review `Practicals/Verilog References/Blocking vs Non-blocking.pdf`, `Icarus Verilog.pdf`, and `Icarus Verilog and GTKWave.pdf` so the whole team follows consistent sequential (`<=`) vs. combinational (`=`) coding rules.
   - Use **Python 3** for the assembler and automated regression test runner.
   - Verify all 3 team members can compile and run a trivial `hello_tb.v` simulation with `iverilog`/`vvp` and view `.vcd` waveforms in GTKWave.

2. **Establish the Directory Structure**
   Create clean folders in the repo root:
   - `src/` — synthesizable/simulatable RTL modules (`alu.v`, `regfile.v`, `control.v`, `imm_gen.v`, `mul_div.v`, `icache.v`, `dcache.v`, `cpu_top.v`, etc.)
   - `tb/` — unit testbenches and full-CPU integration testbenches
   - `assembler/` — Python RV32IM assembler + unit tests
   - `programs/` — `.s` assembly test programs and generated `.hex`/`.mem` machine code
   - `docs/` — update the existing Jekyll project page ([docs/README.md](file:///c:/My%20Files/Academics/5th%20Semester%20-%20Dec%202026/CO5020%20-%20Advanced%20Computer%20Architecture/e22-co502-RV32IM_Pipelined_Processor_Group-15/docs/README.md), [docs/_config.yml](file:///c:/My%20Files/Academics/5th%20Semester%20-%20Dec%202026/CO5020%20-%20Advanced%20Computer%20Architecture/e22-co502-RV32IM_Pipelined_Processor_Group-15/docs/_config.yml), [docs/data/index.json](file:///c:/My%20Files/Academics/5th%20Semester%20-%20Dec%202026/CO5020%20-%20Advanced%20Computer%20Architecture/e22-co502-RV32IM_Pipelined_Processor_Group-15/docs/data/index.json)) and add architecture diagrams under `docs/images/`.

3. **Update Repo Metadata**
   - Replace the template text in [README.md](file:///c:/My%20Files/Academics/5th%20Semester%20-%20Dec%202026/CO5020%20-%20Advanced%20Computer%20Architecture/e22-co502-RV32IM_Pipelined_Processor_Group-15/README.md) with the RV32IM project overview, build/run commands, and directory guide.
   - Update `repository-name` and `title` in [docs/README.md](file:///c:/My%20Files/Academics/5th%20Semester%20-%20Dec%202026/CO5020%20-%20Advanced%20Computer%20Architecture/e22-co502-RV32IM_Pipelined_Processor_Group-15/docs/README.md), and fill in real supervisor names in [docs/data/index.json](file:///c:/My%20Files/Academics/5th%20Semester%20-%20Dec%202026/CO5020%20-%20Advanced%20Computer%20Architecture/e22-co502-RV32IM_Pipelined_Processor_Group-15/docs/data/index.json).

---

## Part 1: Planning (Week 1)

### Activity 1 — ISA, Instruction Formats & Opcodes (RV32IM)
1. **Define the Exact Instruction Subset**
   Document every supported instruction in a specification table (`docs/isa_spec.md`):
   - **R-type (`opcode = 0110011`):**
     - RV32I: `ADD`, `SUB`, `SLL`, `SLT`, `SLTU`, `XOR`, `SRL`, `SRA`, `OR`, `AND`
     - RV32M (`funct7 = 0000001`): `MUL`, `MULH`, `MULHSU`, `MULHU`, `DIV`, `DIVU`, `REM`, `REMU`
   - **I-type:**
     - ALU immediates (`0010011`): `ADDI`, `SLTI`, `SLTIU`, `XORI`, `ORI`, `ANDI`, `SLLI`, `SRLI`, `SRAI`
     - Loads (`0000011`): `LB`, `LH`, `LW`, `LBU`, `LHU`
     - Jump register (`1100111`): `JALR`
   - **S-type (`0100011`):** `SB`, `SH`, `SW`
   - **B-type (`1100011`):** `BEQ`, `BNE`, `BLT`, `BGE`, `BLTU`, `BGEU`
   - **U-type:** `LUI` (`0110111`), `AUIPC` (`0010111`)
   - **J-type (`1101111`):** `JAL`
   - **NOP:** `ADDI x0, x0, 0` (`0x00000013`)
2. **Record Bit-Level Encoding**
   - Specify exact bit fields (`[31:25]`, `[24:20]`, `[19:15]`, `[14:12]`, `[11:7]`, `[6:0]`) for R, I, S, B, U, and J formats, including immediate sign-extension rules.

### Activity 2 — Pipeline Diagram, Datapath, Hardware Units & Signals
1. **Design the 5-Stage Pipeline**
   `IF` (Instruction Fetch) → `ID` (Instruction Decode / RegRead) → `EX` (Execute / ALU / MulDiv / Branch) → `MEM` (Data Memory / Cache) → `WB` (Write Back).
2. **Draw the Full Pipeline Diagram**
   - Include all 4 pipeline registers (`IF/ID`, `ID/EX`, `EX/MEM`, `MEM/WB`) and save the diagram in `docs/images/pipeline_datapath.png` (or `.svg`).
3. **List All Hardware Units**
   - `PC` + `PC+4` adder, Instruction Memory / I-Cache
   - `RegFile` (32 × 32-bit, `x0` hardwired to `0`, 2 async/sync read ports, 1 sync write port — write on negedge or forwarding in regfile so WB→ID works cleanly)
   - `ImmGen` (R/I/S/B/U/J immediate extraction + sign extension)
   - `ControlUnit` (Main Decoder + ALU Decoder)
   - `ALU` + `MulDivUnit` (RV32M) + `BranchUnit`
   - Data Memory / D-Cache (with byte/halfword/word masking & sign/zero extension)
   - Writeback Mux (`ALU/MulDiv`, `MemData`, `PC+4`)
4. **Define Every Control & Status Signal**
   Create a signal table: `RegWrite`, `MemRead`, `MemWrite`, `MemSize[1:0]`, `MemUnsigned`, `ALUSrcA[1:0]`, `ALUSrcB[1:0]`, `ALUOp[3:0]`, `MulDivOp[2:0]`, `IsMulDiv`, `Branch`, `Jump`, `ResultSrc[1:0]`, `Zero`/`BranchTaken`.

### Activity 3 — Verification & Test Plan
1. **Unit Test List**
   - ALU: all 10 RV32I ops, overflow/zero/negative edge cases (`0x7FFFFFFF`, `0x80000000`, `0`).
   - MulDiv: signed/unsigned multiply (`MUL`, `MULH*`), divide-by-zero (`DIV`/`REM` per RISC-V spec), `INT_MIN / -1` overflow case.
   - Register File: `x0` immutability, simultaneous read/write behavior, all 31 writable registers.
   - ImmGen: positive/negative immediates for I, S, B, U, J formats.
   - Control Unit: every opcode + `funct3` + `funct7` combination, illegal/NOP behavior.
   - Caches: hit, miss, dirty eviction (if write-back), byte/halfword/word alignment.
2. **Integration & Hazard Test List**
   - NOP-padded arithmetic/memory/branch programs (Part 3).
   - RAW data hazards (EX→EX, MEM→EX, load-use stall), control hazards (taken/not-taken branches, `JAL`, `JALR`), structural/multi-cycle `MulDiv` stalls (Part 4).

---

## Part 2: Hardware Units (Weeks 2–3)

Split modules across the 3 team members and build with unit testbenches from day one:

1. **Integer ALU (`src/alu.v` + `tb/alu_tb.v`)**
   - Implement `ADD`, `SUB`, `SLL`, `SLT`, `SLTU`, `XOR`, `SRL`, `SRA`, `OR`, `AND` plus `PASS_B` (for `LUI`).
   - Output 32-bit `result` and comparison flags (`zero`, `lt_signed`, `lt_unsigned`).
2. **RV32M Multiply/Divide Unit (`src/mul_div.v` + `tb/mul_div_tb.v`)**
   - Implement `MUL`, `MULH`, `MULHSU`, `MULHU`, `DIV`, `DIVU`, `REM`, `REMU`.
   - Decide single-cycle behavioral (simpler for Part 2/3) vs. multi-cycle iterative with `busy`/`stall` handshake (more realistic; document your choice).
   - Enforce RISC-V edge cases: `div by 0 -> -1` (`0xFFFFFFFF` for `DIV`/`DIVU`), `rem by 0 -> dividend`, `-2^31 / -1 -> -2^31` with `rem = 0`.
3. **Register File (`src/regfile.v` + `tb/regfile_tb.v`)**
   - 32 × 32-bit array; `x0` always reads `0` and ignores writes.
   - Support write-first/negedge-write or explicit WB→ID bypass so an instruction in ID reads the value written in WB on the same cycle.
4. **Control Unit (`src/control.v` + `tb/control_tb.v`)**
   - Decode `opcode`, `funct3`, `funct7[5]`, `funct7[0]` into all EX, MEM, WB control signals.
5. **Remaining Datapath Elements**
   - `src/imm_gen.v` + `tb/imm_gen_tb.v`
   - `src/branch_unit.v` (evaluates `BEQ`, `BNE`, `BLT`, `BGE`, `BLTU`, `BGEU`)
   - `src/pipeline_regs.v` (`IF_ID`, `ID_EX`, `EX_MEM`, `MEM_WB` with `en` stall and `clr` flush inputs)

---

## Part 3: Integration — NOP-Scheduled Baseline (Week 4)

1. **Build Instruction & Data Memory + Caches (`src/icache.v`, `src/dcache.v`, `src/main_mem.v`)**
   - Implement a direct-mapped (or 2-way set-associative) I-Cache and D-Cache backed by main memory.
   - Support byte-enable / sub-word load-store (`LB/LH/LW/LBU/LHU`, `SB/SH/SW`).
   - Expose `icache_stall` and `dcache_stall` signals so the pipeline freezes cleanly on cache misses.
   - Assign explicit, realistic simulation timing delays (e.g., `#1` combinational, cache hit = 1 cycle, main memory miss penalty = 10 cycles) and **record all timing assumptions in `docs/`**.
2. **Build the RV32IM Assembler (`assembler/asm.py`)**
   - Support two-pass assembly: Pass 1 collects labels and PC addresses; Pass 2 encodes all RV32IM instructions + pseudo-instructions (`NOP`, `LI`, `MV`, `J`, `RET`) into 32-bit hex/binary `.mem` files loadable via `$readmemh`.
   - Write unit tests comparing `asm.py` output against known RISC-V encodings.
3. **Wire the Pipelined Processor (`src/cpu_top.v`)**
   - Connect `IF`, `ID`, `EX`, `MEM`, `WB` stages through the pipeline registers and caches.
   - Do **not** enable forwarding/hazard hardware yet (or keep it disabled via a parameter/define) so you verify the base pipeline first.
4. **Write & Run NOP-Padded Test Programs (`programs/`)**
   - `01_alu_basic.s` — R-type and I-type ops separated by 3 `NOP`s.
   - `02_mul_div.s` — RV32M instructions + edge cases.
   - `03_mem_load_store.s` — `SW`/`LW`, `SH`/`LH`/`LHU`, `SB`/`LB`/`LBU`.
   - `04_branch_jump.s` — `BEQ`/`BNE`/`BLT`/`JAL`/`JALR` with `NOP`s in delay/hazard slots.
   - `05_fibonacci_nop.s` or `05_array_sum_nop.s` — end-to-end program checking final register/memory state.

---

## Part 4: Hazard Handling & Final Documentation (Weeks 5–6)

1. **Implement Data Forwarding Unit (`src/forwarding_unit.v`)**
   - **EX/MEM → EX** forwarding (`ForwardA = 2'b10`, `ForwardB = 2'b10`) when `EX_MEM.RegWrite && EX_MEM.rd != 0 && EX_MEM.rd == ID_EX.rs1/rs2`.
   - **MEM/WB → EX** forwarding (`ForwardA = 2'b01`, `ForwardB = 2'b01`) when `MEM_WB.RegWrite && MEM_WB.rd != 0 && MEM_WB.rd == ID_EX.rs1/rs2` (prioritize EX/MEM over MEM/WB).
2. **Implement Hazard Detection & Stall/Flush Unit (`src/hazard_unit.v`)**
   - **Load-Use Hazard:** If `ID_EX.MemRead && (ID_EX.rd != 0) && (ID_EX.rd == IF_ID.rs1 || ID_EX.rd == IF_ID.rs2)`, stall `PC` and `IF/ID` for 1 cycle and insert a bubble (`0` control signals) into `ID/EX`.
   - **Control Hazard:** Resolve branches/jumps in `EX` (or `ID` with extra forwarding). On taken branch / `JAL` / `JALR`, flush `IF/ID` and `ID/EX` (if resolved in `EX`) and redirect `PC` to target address.
   - **Cache / Multi-Cycle `MulDiv` Stall:** Freeze `PC` and affected pipeline registers while `icache_stall`, `dcache_stall`, or `mul_div_busy` is asserted.
3. **Run Hazard-Heavy & Benchmark Test Suites (No NOPs)**
   - Back-to-back RAW dependency chains (`ADD` → `ADD` → `SUB`).
   - Load-use followed immediately by dependent ALU ops and branches.
   - Loops with branches, `JAL`/`JALR` function calls, and cache miss stress tests.
   - Verify register file and data memory dumps against a golden reference (e.g., expected values computed in Python or RARS/Spike).
4. **Complete Phase-1 Documentation (`docs/`)**
   - Document ISA table & opcodes, pipeline diagram, control signal table, cache parameters & simulation delays, assembler usage, hazard-handling design decisions, and test results/waveforms.
   - Publish/verify the Jekyll site in `docs/` and ensure [README.md](file:///c:/My%20Files/Academics/5th%20Semester%20-%20Dec%202026/CO5020%20-%20Advanced%20Computer%20Architecture/e22-co502-RV32IM_Pipelined_Processor_Group-15/README.md) has clear instructions to reproduce every simulation.

---

## Suggested 6-Week Schedule (Dec 28 – Feb First Week)

| Week | Dates (Approx.) | Focus | Deliverable |
| :--- | :--- | :--- | :--- |
| **Week 1** | Dec 28 – Jan 3 | Step 0 + Part 1 | Repo setup, `docs/isa_spec.md`, pipeline diagram, signal table, test plan |
| **Week 2** | Jan 4 – Jan 10 | Part 2 (Core) | `alu.v`, `mul_div.v`, `regfile.v`, `control.v` + passing unit testbenches |
| **Week 3** | Jan 11 – Jan 17 | Part 2 (Rest) + Part 3 (Mem/Asm) | `imm_gen.v`, `pipeline_regs.v`, I/D caches, Python `asm.py` |
| **Week 4** | Jan 18 – Jan 24 | Part 3 (Integration) | `cpu_top.v` running NOP-padded programs with caches & documented delays |
| **Week 5** | Jan 25 – Jan 31 | Part 4 (Hazards) | Forwarding unit, load-use stall, branch flush, non-NOP test suite passing |
| **Week 6** | Feb 1 – Feb 7 | Part 4 (Polish & Docs) | Edge-case stress tests, waveforms/screenshots, final `docs/` & `README.md` |
