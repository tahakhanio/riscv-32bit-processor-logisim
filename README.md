# 32-Bit RISC-V (RV32I) Processor in Logisim

A modular 32-bit RISC-V Integer (`RV32I`) processor built in **Logisim-evolution**. Each core component is designed and verified as a standalone subcircuit for clean integration into the full single-cycle CPU datapath.

## Project Progress

| Component | File | Status | Description |
| :--- | :--- | :--- | :--- |
| **32-Bit ALU** | `RV32I_ALU.circ` | Completed | Supports 10 RV32I operations (`ADD`, `SUB`, `AND`, `OR`, `XOR`, `SLL`, `SRL`, `SRA`, `SLT`, `SLTU`) with a 4-bit control signal and a `Zero` flag. |
| **Register File** | `RV32I_RegisterFile.circ` | Completed | 32 × 32-bit registers with `x0` hardwired to `0`, dual read ports (`rs1`/`RD1`, `rs2`/`RD2`), single write port (`rd`/`WD`/`WE`), and shared `CLK`/`RST`. |
| **Program Counter (PC)** | `RV32I_PC.circ` | Planned | 32-bit PC register with `+4` adder and branch/jump target selection. |
| **Instruction Memory** | `RV32I_IMEM.circ` | Planned | ROM-based instruction memory for storing RV32I machine code. |
| **Control Unit** | `RV32I_Control.circ` | Planned | Main decoder and ALU control signal generator. |
| **Top-Level CPU** | `RV32I_CPU.circ` | Planned | Full datapath integrating all subcircuits under a single master clock. |

## How to Use in Logisim-evolution

1. Clone or download this repository:
   ```bash
   git clone [https://github.com/tahakhanio/riscv-32bit-processor-logisim.git](https://github.com/tahakhanio/riscv-32bit-processor-logisim.git)