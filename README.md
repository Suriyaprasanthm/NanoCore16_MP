# NanoCore16 — 16-Bit Instruction / 8-Bit Data Microprocessor & Assembler

![HDL](https://img.shields.io/badge/HDL-Verilog-1E40AF?style=flat-square)
![Simulator](https://img.shields.io/badge/Simulation-Icarus%20Verilog%20%7C%20Synopsys%20VCS-0F766E?style=flat-square)
![Toolchain](https://img.shields.io/badge/Assembler-Python%203-3776AB?style=flat-square)
![CI](https://img.shields.io/github/actions/workflow/status/Suriyaprasanthm/NanoCore16_MP/sim.yml?label=RTL%20Sim&style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

**NanoCore16** is a custom 16-bit fixed-width instruction, 8-bit datapath microprocessor designed in modular **Verilog HDL** along with a dedicated 2-pass **Python assembler toolchain** (`nanocore16_toolchain`) supporting labels, signed/hex immediates, and `$readmemh` memory image generation.

---

## Architecture Overview

```text
                branch_en / branch_target
            ┌───────────────────────────────┐
            ▼                               │
  +-------------------+    addr    +--------------------+    instr[15:0]
  | Program Counter   | ---------> | Instruction Memory | ----------------+
  |   (16-bit PC)     |            |  (256 × 16-bit)    |                 |
  +-------------------+            +--------------------+                 ▼
                                                           +-------------------------+
  +-------------------+   operand_a                        |  Instruction Decoder    |
  |  Register File    | ----------------+                  | Opcode / Rd / RS1 / RS2 |
  |   16 × 8-bit      |                 |                  +-------------------------+
  | (R0 hardwired 0)  |    rs2_data     ▼    operand_sel                  |
  +-------------------+ ------> [ MUX (imm_sel) ] --------+               | imm[7:0],
           ▲                            ▲                 |               | alu_op,
           │            imm[7:0] ───────┘                 ▼               | wr_en,
           │                                     +-----------------+      | branch_en
           └─────────── alu_result[7:0] ──────── |   8-Bit ALU     | <----+
                                                 |  Zero & Carry   |
                                                 +-----------------+
```

### RTL Modules (`src/`)
| Module | File | Function |
| :--- | :--- | :--- |
| `nanocore16` | [`src/nanocore16.v`](src/nanocore16.v) | Top-level processor datapath integration |
| `program_counter` | [`src/program_counter.v`](src/program_counter.v) | 16-bit PC with synchronous increment, stall (`pc_en`), and branch jump |
| `instruction_memory` | [`src/instruction_memory.v`](src/instruction_memory.v) | `256 × 16-bit` ROM initialized via `program.hex` (`$readmemh`) |
| `instruction_decoder` | [`src/instruction_decoder.v`](src/instruction_decoder.v) | Decodes 4-bit opcode, `Rd/RS1/RS2`, sign-extended 4-bit immediate, and control signals |
| `register_file` | [`src/register_file.v`](src/register_file.v) | `16 × 8-bit` general-purpose register bank (`R0` hardwired to `8'h00`) |
| `alu` | [`src/alu.v`](src/alu.v) | 8-bit combinational ALU computing `alu_result`, `zero_flag`, and `carry_flag` |

---

## Instruction Set Architecture (16-Bit Encoding)

Every instruction is encoded in 16 bits: `[15:12] OPCODE | [11:8] Rd | [7:4] RS1 | [3:0] RS2 / IMM4`.

| Opcode | Mnemonic | Format | Operation |
| :---: | :--- | :--- | :--- |
| `0x0` | `ADD` | `ADD Rd, RS1, RS2` | `Rd ← RS1 + RS2` (updates Zero & Carry) |
| `0x1` | `SUB` | `SUB Rd, RS1, RS2` | `Rd ← RS1 - RS2` (updates Zero & Carry) |
| `0x2` | `ADDI` | `ADDI Rd, RS1, IMM` | `Rd ← RS1 + sext(IMM4)` |
| `0x3` | `AND` | `AND Rd, RS1, RS2` | `Rd ← RS1 & RS2` |
| `0x4` | `OR` | `OR Rd, RS1, RS2` | `Rd ← RS1 | RS2` |
| `0x5` | `XOR` | `XOR Rd, RS1, RS2` | `Rd ← RS1 ^ RS2` |
| `0x6` | `INV` | `INV Rd, RS1` | `Rd ← ~RS1` |
| `0x7` | `SHL` | `SHL Rd, RS1, IMM` | `Rd ← RS1 << IMM[2:0]` |
| `0x8` | `SHR` | `SHR Rd, RS1, IMM` | `Rd ← RS1 >> IMM[2:0]` |
| `0x9` | `LDI` | `LDI Rd, IMM` | `Rd ← sext(IMM4)` |
| `0xA` | `MOV` | `MOV Rd, RS1` | `Rd ← RS1` |
| `0xB` | `CMP` | `CMP RS1, RS2` | Evaluates `RS1 - RS2` to update flags (`wr_en = 0`) |
| `0xC` | `JMP` | `JMP RS1, IMM` | Unconditional branch (`branch_en = 1`) |
| `0xD` | `BEQ` | `BEQ label` | Conditional branch when `zero_flag == 1` |
| `0xE` | `BNE` | `BNE label` | Conditional branch when `zero_flag == 0` |
| `0xF` | `NOP` | `NOP` | No operation |

---

## Repository Structure

```text
NanoCore16_MP/
├── src/            # Synthesizable Verilog RTL modules & top-level CPU
├── sim/            # Self-contained top-level and module testbenches
├── asm/            # Sample NanoCore16 assembly programs (add, arith_logic_test, test)
├── toolchain/      # 2-pass Python assembler & CLI wrapper (nanocore16_toolchain)
├── filelist/       # File lists for VCS & Icarus Verilog compilation
├── Makefile        # Targets for assembling hex, VCS, and open-source simulation
└── program.hex     # Default assembled program loaded by instruction_memory
```

---

## Quick Start (Assemble & Simulate)

### 1. Assemble an Assembly Program
```bash
python3 toolchain/assembler.py asm/arith_logic_test.asm program.hex
# Or using the Make target:
make gen_hex
```

### 2. Simulate with Open-Source Tools (Icarus Verilog + GTKWave)
```bash
make com && make sim
# Optional: view waveforms
gtkwave tb_nanocore16.vcd
```

### 3. Simulate Individual Unit Testbenches
```bash
iverilog -o alu_sim.vvp src/alu.v sim/alu_tb.v && vvp alu_sim.vvp
iverilog -o pc_sim.vvp src/program_counter.v sim/tb_program_counter.v && vvp pc_sim.vvp
```

---

## License

Released under the [MIT License](LICENSE).
