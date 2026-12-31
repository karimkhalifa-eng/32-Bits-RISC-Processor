# 32-Bit Pipelined RISC Processor Design and Verification

A 32-bit, five-stage pipelined RISC processor written in SystemVerilog and verified with self-checking testbenches in QuestaSim.

**Authors:** Mahmoud Ahmed Hamdy (24P0351), Karim Tarek Fawzi (2400600)
**Supervised by:** Dr. Ahmed Saeed, Eng. Nancy Elewa

## Overview

The design started as a single-cycle processor and was then split into five stages, so that several instructions can be in progress at once:

```
IF  ->  ID  ->  EX  ->  MEM  ->  WB
```

### Features

- Five-stage pipeline: Fetch, Decode, Execute, Memory, Write-Back
- Data forwarding from EX/MEM and MEM/WB to the ALU inputs
- One-cycle stall on load-use hazards
- Pipeline flush on taken branches and jumps
- Custom `lwinc` instruction, supported by a second register-file write port
- Valid bits that stop bubbles from writing to memory or registers

## Instruction Set

| Instruction | Type | Opcode | Funct | Operation |
|-------------|------|--------|-------|-----------|
| `add`   | R | `0x00` | `0x20` | `R[rd] = R[rs] + R[rt]` |
| `sub`   | R | `0x00` | `0x22` | `R[rd] = R[rs] - R[rt]` |
| `and`   | R | `0x00` | `0x24` | `R[rd] = R[rs] & R[rt]` |
| `or`    | R | `0x00` | `0x25` | `R[rd] = R[rs] \| R[rt]` |
| `slt`   | R | `0x00` | `0x2A` | `R[rd] = (R[rs] < R[rt])` (signed) |
| `jr`    | R | `0x00` | `0x08` | `PC = R[rs]` |
| `addi`  | I | `0x08` | - | `R[rt] = R[rs] + SignExt(imm)` |
| `andi`  | I | `0x0C` | - | `R[rt] = R[rs] & ZeroExt(imm)` |
| `lw`    | I | `0x23` | - | `R[rt] = Mem[R[rs] + SignExt(imm)]` |
| `sw`    | I | `0x2B` | - | `Mem[R[rs] + SignExt(imm)] = R[rt]` |
| `beq`   | I | `0x04` | - | Branch if `R[rs] == R[rt]` |
| `blez`  | I | `0x06` | - | Branch if `R[rs] <= 0` |
| `lwinc` | I | `0x30` | - | `R[rt] = Mem[R[rs] + SignExt(imm)]`, `R[rs] = R[rs] + 4` |
| `j`     | J | `0x02` | - | Jump to target |
| `jal`   | J | `0x03` | - | `R[31] = PC + 4`, jump to target |

Unsupported opcodes and functs act as a NOP. If `lwinc` uses the same non-zero register for `rs` and `rt`, the incremented address overwrites the loaded value.

## Modules

| Module | Description |
|--------|-------------|
| `top_module` | Connects all blocks; handles branch/jump redirection, stall logic and the WB-to-ID bypass |
| `pc` | Program counter with an enable input for stalls |
| `inst_mem` | Instruction memory, 64 words, loaded from `instruction.mem` |
| `control_unit` | Decodes `opcode` and `funct` into control signals |
| `register_file` | 32 registers (`$0` is always zero), 2 read ports, 2 write ports |
| `alu` | `add`, `sub`, `and`, `or`, `slt`, plus a zero flag |
| `data_mem` | Data memory, 32 words (byte addresses 0 to 127) |
| `if_id_reg` | IF/ID pipeline register |
| `id_ex` | ID/EX pipeline register |
| `ex_mem_reg` | EX/MEM pipeline register |
| `mem_wb_reg` | MEM/WB pipeline register |
| `forwarding_unit` | Selects forwarded values for the ALU inputs |

## Hazard Handling

| Hazard | Solution |
|--------|----------|
| Data dependency | Forward from EX/MEM (priority 1) or MEM/WB (priority 2) |
| Load-use | Freeze PC and IF/ID for one cycle and insert a bubble into ID/EX |
| Taken branch or jump (resolved in EX) | Flush IF/ID and ID/EX |
| Write and read of a register in the same cycle | WB-to-ID bypass |

## Top-Level Interface

| Port | Direction | Width | Description |
|------|-----------|-------|-------------|
| `clk` | input | 1 | Clock |
| `reset` | input | 1 | Asynchronous reset, active low |
| `debug_pc` | output | 32 | Current PC |
| `debug_instruction` | output | 32 | Instruction at the current PC |
| `debug_alu_result` | output | 32 | ALU result in the EX stage |

## Running the Simulation

1. Put your program in `instruction.mem`, as one 32-bit hexadecimal word per line (up to 64 words). Place it in the simulator's working directory.
2. In the QuestaSim console, from the folder containing the source files:

```tcl
vlib work
vlog -sv *.sv
vsim -voptargs=+acc work.<testbench_name>
add wave -r /*
run -all
```

Replace `<testbench_name>` with the testbench you want to run.
