<div align="center">

# RISC-V ABI: C to Assembly on PicoRV32

**Calling RISC-V assembly from C, verified on Spike and a Verilog CPU core**

![ISA](https://img.shields.io/badge/ISA-RISC--V-283272)
![Core](https://img.shields.io/badge/Core-PicoRV32-6A1B9A)
![Simulators](https://img.shields.io/badge/Simulators-Spike%20%7C%20Icarus%20Verilog-2E7D32)
![Platform](https://img.shields.io/badge/Platform-Ubuntu-E95420)

</div>

## Overview

This project demonstrates the RISC-V **Application Binary Interface (ABI)** through a C program that calls a hand-written assembly routine to compute the sum of numbers from 1 to n. The same logic is verified on the Spike ISA simulator and on the PicoRV32 CPU core.

**Highlights**

- C and assembly interoperation using ABI registers
- Simulation on Spike and disassembly with `objdump`
- Firmware generation and execution on PicoRV32 using Icarus Verilog

## Table of Contents

- [Getting Started](#getting-started)
- [ABI and Registers](#abi-and-registers)
- [Instruction Formats](#instruction-formats)
- [Implementation](#implementation)
- [Simulation on Spike](#simulation-on-spike)
- [Execution on PicoRV32](#execution-on-picorv32)
- [Results](#results)
- [Troubleshooting](#troubleshooting)
- [Repository Structure](#repository-structure)
- [References](#references)

## Getting Started

### Prerequisites

| Tool | Purpose |
|---|---|
| Ubuntu (VirtualBox VM) | Development environment |
| `riscv64-unknown-elf-gcc` | Cross-compilation |
| `riscv64-unknown-elf-objdump` | Disassembly |
| Spike and `pk` | ISA simulation |
| `iverilog` / `vvp` | Verilog simulation |

### Setup

The lab files are based on the RISC-V workshop collaterals:

```bash
git clone https://github.com/kunalg123/riscv_workshop_collaterals.git
cd riscv_workshop_collaterals/labs
```

<img width="1390" height="852" alt="Screenshot 2026-12-13 191317" src="https://github.com/user-attachments/assets/2120fae1-b060-443d-8c06-2881838ab3b2?raw=true" />

## ABI and Registers

The ABI is the contract between a program and the underlying system. It defines argument passing, return values, register preservation, stack layout and system calls.

```
Application → Libraries → Operating System → ISA → Hardware (RTL)
```

RISC-V provides 32 registers (`x0` to `x31`), each XLEN bits wide (32 for RV32, 64 for RV64). A register number is encoded in 5 bits.

| Register | ABI name | Usage | Saver |
|---|---|---|---|
| x0 | zero | Hard-wired zero | – |
| x1 | ra | Return address | Caller |
| x2 | sp | Stack pointer | Callee |
| x3 | gp | Global pointer | – |
| x4 | tp | Thread pointer | – |
| x5–x7 | t0–t2 | Temporaries | Caller |
| x8 | s0/fp | Saved register / frame pointer | Callee |
| x9 | s1 | Saved register | Callee |
| x10–x11 | a0–a1 | Arguments / return values | Caller |
| x12–x17 | a2–a7 | Arguments | Caller |
| x18–x27 | s2–s11 | Saved registers | Callee |
| x28–x31 | t3–t6 | Temporaries | Caller |

<details>
<summary><b>View ABI and register illustrations</b></summary>

<img width="1825" height="1065" alt="Screenshot 2026-12-13 230547" src="https://github.com/user-attachments/assets/20f4649d-6101-473c-acdc-06dafd4447fc?raw=true" />
<img width="1011" height="660" alt="Screenshot 2026-12-13 230606" src="https://github.com/user-attachments/assets/2918576e-f780-4f03-9b99-25054134d6ac?raw=true" />
<img width="1247" height="692" alt="Screenshot 2026-12-13 230647" src="https://github.com/user-attachments/assets/e0231a1d-5811-4d71-978b-b8e289c21aad?raw=true" />
<img width="1860" height="1078" alt="Screenshot 2026-12-13 231116" src="https://github.com/user-attachments/assets/9f5d5048-8c4f-4de7-9f32-bf2f823b97d7?raw=true" />
<img width="1102" height="721" alt="Screenshot 2026-12-13 230730" src="https://github.com/user-attachments/assets/f5603e08-77ee-45f7-b2e8-68a54b5fc647?raw=true" />

</details>

## Instruction Formats

```asm
ld   x8, 16(x23)   # x8 = Mem[x23 + 16]
add  x8, x24, x8   # x8 = x24 + x8
sd   x8, 8(x23)    # Mem[x23 + 8] = x8
```

| Type | Example | Fields |
|---|---|---|
| I | `ld` | `imm[11:0]`, `rs1`, `funct3`, `rd`, `opcode` |
| R | `add` | `funct7`, `rs2`, `rs1`, `funct3`, `rd`, `opcode` |
| S | `sd` | `imm[11:5]`, `rs2`, `rs1`, `funct3`, `imm[4:0]`, `opcode` |

<details>
<summary><b>View encoding illustrations</b></summary>

<img width="1813" height="1076" alt="Screenshot 2026-12-13 230923" src="https://github.com/user-attachments/assets/80f23984-44fa-4f14-8a8d-5cd938c84720?raw=true" />
<img width="1610" height="912" alt="Screenshot 2026-12-13 230906" src="https://github.com/user-attachments/assets/5b19c5f0-a980-4a09-a6d1-8644a597870f?raw=true" />
<img width="1677" height="1073" alt="Screenshot 2026-12-13 231018" src="https://github.com/user-attachments/assets/a0ecd67c-327a-4552-a993-7f40f6763fb7?raw=true" />
<img width="1805" height="1077" alt="Screenshot 2026-12-13 231055" src="https://github.com/user-attachments/assets/1a6a383c-fe11-44be-8de9-db83c97062b9?raw=true" />
<img width="1731" height="1071" alt="Screenshot 2026-12-13 230812" src="https://github.com/user-attachments/assets/9d2e6ccb-6c42-4a35-b45b-efc83e0f631b?raw=true" />

</details>

## Implementation

`main()` passes arguments in `a0` and `a1` to the `load` routine, which returns the sum in `a0`.

<img width="992" height="597" alt="Screenshot 2026-12-13 231219" src="https://github.com/user-attachments/assets/65c4cc1e-a86a-4596-81fe-554a2ed4e2a4?raw=true" />

### C program: `1to9_custom.c`

```c
#include <stdio.h>

extern int load(int x, int y);

int main() {
    int result = 0;
    int count = 9;
    result = load(0x0, count + 1);
    printf("Sum of number from 1 to %d is %d\n", count, result);
}
```

### Assembly routine: `load.S`

```asm
.section .text
.global load
.type load, @function

load:
    add  a4, a0, zero   # a4 = running sum, starts at 0
    add  a2, a0, a1     # a2 = loop limit (10)
    add  a3, a0, zero   # a3 = counter, starts at 0
loop:
    add  a4, a3, a4     # sum += counter
    addi a3, a3, 1      # counter++
    blt  a3, a2, loop   # repeat while counter < limit
    add  a0, a4, zero   # return value
    ret
```

### Algorithm

1. Initialize the sum and counter to zero, and set the limit to `count + 1`.
2. Add the counter to the sum, then increment the counter.
3. Repeat while the counter is less than the limit.
4. Return the sum in `a0`.

<details>
<summary><b>View source and flowchart screenshots</b></summary>

<img width="1406" height="860" alt="Screenshot 2026-12-13 190811" src="https://github.com/user-attachments/assets/8f5d17a3-9911-4e54-a06a-c353ec842a26?raw=true" />
<img width="1338" height="840" alt="Screenshot 2026-12-13 193321" src="https://github.com/user-attachments/assets/71cb03b3-889d-46fd-8e1d-63c04db7e0ec?raw=true" />
<img width="1365" height="855" alt="Screenshot 2026-12-13 191114" src="https://github.com/user-attachments/assets/23f412cc-2f37-415a-ad5d-6df918db61a0?raw=true" />
<img width="1387" height="897" alt="Screenshot 2026-12-13 192751" src="https://github.com/user-attachments/assets/632ba444-9016-4156-bed0-9cc004d203c8?raw=true" />
<img width="1636" height="1073" alt="Screenshot 2026-12-13 231235" src="https://github.com/user-attachments/assets/cd223ded-0b8e-47d1-9886-2ac41e12a025?raw=true" />

</details>

## Simulation on Spike

```bash
# Compile
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o 1to9_custom.o 1to9_custom.c load.S

# Simulate
spike pk 1to9_custom.o

# Disassemble
riscv64-unknown-elf-objdump -d 1to9_custom.o | less
```

Expected output:

```
bbl loader
Sum of number from 1 to 9 is 45
```

The disassembly shows `main`, `_start`, `register_fini` and the custom `load` routine.

<img width="1361" height="787" alt="Screenshot 2026-12-13 192013" src="https://github.com/user-attachments/assets/ff4185a4-5082-47c4-9d5c-41934ce51cc5?raw=true" />

## Execution on PicoRV32

[PicoRV32](https://github.com/YosysHQ/picorv32) is a compact RISC-V CPU core written in Verilog by Claire (formerly Clifford) Wolf. The compiled program is converted to a hex file, loaded into the testbench memory and executed by the core.

```
C + Assembly → ELF → Hex firmware → Testbench memory → PicoRV32
```

### Testbench

The testbench generates clock and reset, instantiates `picorv32` and loads the firmware:

```verilog
reg [31:0] memory [0:MEM_SIZE/4-1];
initial $readmemh("firmware32.hex", memory);
```

### Build and Run

```bash
chmod +x rv32im.sh
./rv32im.sh
```

The script performs these steps:

```bash
riscv64-unknown-elf-gcc -c -mabi=ilp32 -march=rv32im -o 1to9_custom.o 1to9_custom.c
riscv64-unknown-elf-gcc -c -mabi=ilp32 -march=rv32im -o load.o load.S
riscv64-unknown-elf-gcc -mabi=ilp32 -march=rv32im -Wl,--gc-sections -o firmware.elf load.o 1to9_custom.o syscalls.o -T riscv.ld -lstdc++
riscv64-unknown-elf-objcopy -O verilog firmware.elf firmware.hex
python3 hex8tohex32.py firmware.hex > firmware32.hex
iverilog -o testbench.vvp testbench.v picorv32.v
vvp -N testbench.vvp
```

<details>
<summary><b>View core, testbench, build and firmware screenshots</b></summary>

<img width="1417" height="887" alt="Screenshot 2026-12-13 193857" src="https://github.com/user-attachments/assets/afea375f-2cae-49de-a7b9-42ab2b37a241?raw=true" />
<img width="1402" height="863" alt="Screenshot 2026-12-13 192736" src="https://github.com/user-attachments/assets/36ee5300-7622-4473-87c0-cf23642c308a?raw=true" />
<img width="1391" height="851" alt="Screenshot 2026-12-13 193832" src="https://github.com/user-attachments/assets/db6ac2dd-bdd4-4c84-9353-40e595e00b09?raw=true" />
<img width="1417" height="887" alt="Screenshot 2026-12-13 193857" src="https://github.com/user-attachments/assets/8660c42e-f3e7-47ce-831f-8c98e6643b68?raw=true" />
<img width="1347" height="832" alt="Screenshot 2026-12-13 192858" src="https://github.com/user-attachments/assets/2934eb85-65c2-4243-b8fb-38c0d0f81d2e?raw=true" />
<img width="1358" height="842" alt="Screenshot 2026-12-13 193950" src="https://github.com/user-attachments/assets/e5b39819-423f-4e2d-8964-c3615f172909?raw=true" />
<img width="1346" height="846" alt="Screenshot 2026-12-13 193732" src="https://github.com/user-attachments/assets/ec156119-37c2-40d6-98a8-101a73b3d88c?raw=true" />
<img width="1366" height="841" alt="Screenshot 2026-12-13 193755" src="https://github.com/user-attachments/assets/9cfae85b-feca-4ac1-bc6b-6484ee7d0e2c?raw=true" />

</details>

## Results

| Platform | Count | Output |
|---|---|---|
| Spike (RV64) | 9 | `Sum of number from 1 to 9 is 45` |
| PicoRV32 | 2 | `Sum of number from 1 to 2 is 3` |
| PicoRV32 | 3 | `Sum of number from 1 to 3 is 6` |
| PicoRV32 | 9 | `Sum of number from 1 to 9 is 45` |

The PicoRV32 simulation ends with a `TRAP`, which is the expected termination of the testbench.

<img width="1917" height="1016" alt="Screenshot 2026-12-15 200420" src="https://github.com/user-attachments/assets/edd01bd8-6f64-43f3-bd6d-201d6ebabd80?raw=true" />

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| `1to9_custom: No such file or directory` | Wrong output file name | Use `-o 1to9_custom.o` |
| `illegal operands` error in the assembly file | A long `//` comment wrapped to a new line | Keep comments on one line using `#` |
| `end of file not at end of a line` warning | Missing final newline | `echo >> load.S` |
| Wrong sum printed | Loop limit not updated with `count` | Pass `count + 1` to `load()` |

<img width="1361" height="787" alt="Screenshot 2026-12-13 192013" src="https://github.com/user-attachments/assets/5330da47-9ae5-47f4-ad5a-67f255e251a5?raw=true" />

## Repository Structure

```
.
├── README.md
└── labs/
    ├── 1to9_custom.c
    ├── load.S
    ├── testbench.v
    ├── picorv32.v
    ├── rv32im.sh
    ├── start.S
    ├── riscv.ld
    ├── syscalls.c
    └── hex8tohex32.py
```

## References

- [RISC-V specifications](https://riscv.org/technical/specifications/)
- [RISC-V ELF psABI](https://github.com/riscv-non-isa/riscv-elf-psabi-doc)
- [PicoRV32](https://github.com/YosysHQ/picorv32)
- [Workshop collaterals](https://github.com/kunalg123/riscv_workshop_collaterals)
- [Spike simulator](https://github.com/riscv-software-src/riscv-isa-sim)

## Author

**B. Madhulika**, B.Tech ECE
