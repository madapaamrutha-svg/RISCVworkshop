<div align="center">

# RISC-V ISA and Instruction Set Simulation

**Compiling, disassembling and simulating C programs on the RV64 architecture**

![ISA](https://img.shields.io/badge/ISA-RV64I%20%7C%20RV64M-283272)
![Toolchain](https://img.shields.io/badge/Toolchain-RISC--V%20GCC-A42E2B)
![Simulator](https://img.shields.io/badge/Simulator-Spike-2E7D32)
![Platform](https://img.shields.io/badge/Platform-Ubuntu-E95420)

</div>

## Overview

This repository documents the path from C source code to instruction execution on a RISC-V processor. It covers the instruction set, the register and calling conventions, integer representation, and program verification using the Spike simulator.

**Highlights**

- Cross-compilation of C programs with `riscv64-unknown-elf-gcc`
- Disassembly analysis with `objdump`
- Instruction-level debugging with Spike
- Verification of 64-bit signed and unsigned limits

## Table of Contents

- [Getting Started](#getting-started)
- [Architecture](#architecture)
- [Instruction Set](#instruction-set)
- [Registers and ABI](#registers-and-abi)
- [Integer Representation](#integer-representation)
- [Verification and Results](#verification-and-results)

## Getting Started

### Prerequisites

| Tool | Purpose |
|---|---|
| Ubuntu (native or virtual machine) | Development environment |
| `gcc` | Native compilation for reference output |
| `riscv64-unknown-elf-gcc` | RISC-V cross-compilation |
| `riscv64-unknown-elf-objdump` | Disassembly |
| Spike and proxy kernel (`pk`) | RISC-V simulation |

### Build and Run

```bash
# Native reference run
gcc sumton.c && ./a.out

# Cross-compile for RISC-V
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o sumton.o sumton.c

# Simulate
spike pk sumton.o

# Disassemble
riscv64-unknown-elf-objdump -d sumton.o

# Debug instruction by instruction
spike -d pk sumton.o
```

Expected output: `sum of numbers from 1 to 100 is 5050`

> **Note:** `-march=rv64` alone is rejected. The ISA string must include a base such as `i`, `e` or `g`.

## Architecture

RISC-V is an open standard Instruction Set Architecture (ISA) based on RISC principles. It is modular, extensible and defined for 32, 64 and 128-bit widths. The ISA is independent of its implementation: PicoRV32, for example, is a RISC-V core written in Verilog RTL that can be taken to layout with the qflow flow.

<img width="1917" height="1078" alt="Screenshot 2026-12-12 122725" src="https://github.com/user-attachments/assets/ee855d04-8b5e-46ec-b18a-672868272c87?raw=true" />

### Software to Hardware Flow

```
Application → Compiler → Assembly → Assembler → Machine Code → Hardware
```

| Layer | Responsibility |
|---|---|
| Application software | User-facing programs |
| System software | I/O, memory allocation and low-level services |
| Compiler | Translates C into assembly |
| Assembler | Translates assembly into machine code |
| Hardware | Executes the instructions |

<img width="1882" height="1051" alt="Screenshot 2026-12-12 123039" src="https://github.com/user-attachments/assets/360942cf-0326-4daf-b17e-4f085077f190?raw=true" />

<img width="1907" height="1075" alt="Screenshot 2026-12-12 123246" src="https://github.com/user-attachments/assets/20429b34-5856-422c-b95b-569429b57cef?raw=true" />

## Instruction Set

| Group | Purpose |
|---|---|
| RV64I | Base 64-bit integer instructions |
| RV64M | Multiplication and division |
| RV64F / RV64D | Single and double precision floating point |
| Pseudo instructions | Readable assembler shortcuts |

<img width="1705" height="1078" alt="Screenshot 2026-12-12 130045" src="https://github.com/user-attachments/assets/f7b4c4e0-2213-4efb-af2d-1852ce2b43f2?raw=true" />

### RV64I Base Integer

Covers arithmetic, logic, shifts, loads, stores, branches and jumps, using 32 registers of 64 bits each. Register `x0` always reads as zero.

<img width="1845" height="1061" alt="Screenshot 2026-12-12 125830" src="https://github.com/user-attachments/assets/95fe9fba-ac76-4ddf-a9f0-769240fb3492?raw=true" />

<img width="1388" height="737" alt="Screenshot 2026-12-12 130140" src="https://github.com/user-attachments/assets/d331adc6-e131-4c6f-a434-8b7af788c280?raw=true" />

### RV64M Extension

| Instruction | Operation |
|---|---|
| `mul` | Lower 64 bits of the product |
| `mulh` / `mulhu` / `mulhsu` | Upper 64 bits of the product |
| `div` / `divu` | Signed / unsigned division |
| `rem` / `remu` | Signed / unsigned remainder |
| `mulw`, `divw`, `divuw`, `remw`, `remuw` | 32-bit word operations |

<img width="1795" height="1071" alt="Screenshot 2026-12-12 130334" src="https://github.com/user-attachments/assets/074eff3f-176c-4eb7-a78b-cff858fe9c66?raw=true" />

### Pseudo Instructions

| Pseudo | Base instruction |
|---|---|
| `li a0, 10` | `addi a0, x0, 10` |
| `mv a0, s0` | `addi a0, s0, 0` |
| `ret` | `jalr x0, 0(ra)` |
| `nop` | `addi x0, x0, 0` |

## Registers and ABI

The Application Binary Interface defines register usage, argument passing, return values and stack management. `-mabi=lp64` selects 64-bit `long` and pointers.

| Register | ABI name | Role |
|---|---|---|
| x0 | zero | Constant zero |
| x1 | ra | Return address |
| x2 | sp | Stack pointer |
| x3 | gp | Global pointer |
| x4 | tp | Thread pointer |
| x5–x7, x28–x31 | t0–t6 | Temporaries |
| x8, x9, x18–x27 | s0–s11 | Saved registers |
| x10–x17 | a0–a7 | Arguments (a0, a1 also return values) |

### Stack Management

```asm
addi sp, sp, -32   # allocate stack frame
sd   ra, 24(sp)    # save return address
ld   ra, 24(sp)    # restore return address
addi sp, sp, 32    # release stack frame
```

<img width="1795" height="1071" alt="Screenshot 2026-12-12 130334" src="https://github.com/user-attachments/assets/a23b1b35-0084-45c6-b325-791662b4b254?raw=true" />

<img width="1333" height="811" alt="Screenshot 2026-12-13 154406" src="https://github.com/user-attachments/assets/32ef5906-34f8-4998-8399-ddaaaead4223?raw=true" />

## Integer Representation

| Size | Bits |
|---|---|
| Byte | 8 |
| Halfword | 16 |
| Word | 32 |
| Doubleword | 64 |

An n-bit value has 2ⁿ patterns.

| Type (64-bit) | Minimum | Maximum |
|---|---|---|
| Unsigned | 0 | 18,446,744,073,709,551,615 (2⁶⁴ − 1) |
| Signed | −9,223,372,036,854,775,808 (−2⁶³) | 9,223,372,036,854,775,807 (2⁶³ − 1) |

Signed values use two's complement: invert all bits and add 1 to negate. The most significant bit carries a negative weight.

```
value = (b63 × −2^63) + (b62 × 2^62) + ... + (b1 × 2^1) + (b0 × 2^0)
```

<details>
<summary><b>View illustrations</b></summary>

<img width="1270" height="701" alt="Screenshot 2026-12-13 230107" src="https://github.com/user-attachments/assets/0b65ec42-12ef-4253-b07c-d67264ac861f?raw=true" />
<img width="1283" height="671" alt="Screenshot 2026-12-13 230208" src="https://github.com/user-attachments/assets/b2b2b5e2-4878-4666-9bf6-c0000f5b1af2?raw=true" />
<img width="1397" height="716" alt="Screenshot 2026-12-13 230320" src="https://github.com/user-attachments/assets/3c25deb9-93e0-4cb7-9a92-2bb60c78e9e7?raw=true" />
<img width="1307" height="631" alt="Screenshot 2026-12-13 230334" src="https://github.com/user-attachments/assets/58b0b562-55a1-4f8e-9a51-d0357ae83900?raw=true" />
<img width="1317" height="727" alt="Screenshot 2026-12-13 230429" src="https://github.com/user-attachments/assets/ad140c96-acc6-4eaa-8992-5e1601cc521f?raw=true" />
<img width="1270" height="420" alt="Screenshot 2026-12-13 230443" src="https://github.com/user-attachments/assets/5433749d-24c4-4ade-9410-88df414b6267?raw=true" />
![Two's complement weights for -2](images/17_twos_complement_weights.png?raw=true)
<img width="1323" height="688" alt="Screenshot 2026-12-13 230407" src="https://github.com/user-attachments/assets/f7ec3ffb-02b7-4a84-ac19-e503344a8bfd?raw=true" />
<img width="1317" height="727" alt="Screenshot 2026-12-13 230429" src="https://github.com/user-attachments/assets/b56f4d3e-f151-421d-9381-547f9e2e520a?raw=true" />
<img width="1270" height="420" alt="Screenshot 2026-12-13 230443" src="https://github.com/user-attachments/assets/4d93d602-9277-44c5-a7e7-2fa22bf07b17?raw=true" />

</details>

## Verification and Results

### Sum of 1 to 100

The RISC-V simulation output matches the native run: **5050**.

<details>
<summary><b>View source, build and simulation screenshots</b></summary>

<img width="1915" height="1065" alt="Screenshot 2026-12-12 223414" src="https://github.com/user-attachments/assets/7ea159e9-8412-4484-9da3-ce24c3bd9616?raw=true" />
<img width="1917" height="1038" alt="Screenshot 2026-12-12 223143" src="https://github.com/user-attachments/assets/70d8b22a-1faa-4df8-8539-127bde3bafc7?raw=true" />
<img width="1917" height="1078" alt="Screenshot 2026-12-12 223436" src="https://github.com/user-attachments/assets/65ee38de-565e-4f4f-b75c-da9b8ffefe8f?raw=true" />
<img width="1917" height="1021" alt="Screenshot 2026-12-13 150244" src="https://github.com/user-attachments/assets/8e54f360-1838-4ada-82da-75c3075693bf?raw=true" />
<img width="1376" height="832" alt="Screenshot 2026-12-13 153431" src="https://github.com/user-attachments/assets/b0933bef-fcfd-49c4-99d8-75f4ae284eaa?raw=true" />
<img width="1376" height="832" alt="Screenshot 2026-12-13 153431" src="https://github.com/user-attachments/assets/d252e862-e83f-49f3-aa64-06f82114015a?raw=true" />
<img width="1916" height="1012" alt="Screenshot 2026-12-13 150456" src="https://github.com/user-attachments/assets/f0fc5b25-c78b-493e-9d51-50036ac5e4dc?raw=true" />
<img width="1917" height="1021" alt="Screenshot 2026-12-13 151054" src="https://github.com/user-attachments/assets/41c46164-3154-4d9a-b1d9-c75a98f9afbd?raw=true" />
<img width="1333" height="811" alt="Screenshot 2026-12-13 154406" src="https://github.com/user-attachments/assets/bed245f8-d5c4-44b1-9433-9ee90a4cce4f?raw=true" />
<img width="1301" height="828" alt="Screenshot 2026-12-13 154209" src="https://github.com/user-attachments/assets/868b6b6b-53a0-4518-abe9-e5494edc2870?raw=true" />

</details>

### 64-bit Integer Limits

Test programs print the largest and smallest values of the 64-bit integer types, and show how results change with the exponent and signedness.

<details>
<summary><b>View limit test screenshots</b></summary>

<img width="1367" height="860" alt="Screenshot 2026-12-13 190044" src="https://github.com/user-attachments/assets/1c7186da-4de3-4a8e-9d50-b8bdd21dd4d1?raw=true" />
<img width="1351" height="812" alt="Screenshot 2026-12-13 185307" src="https://github.com/user-attachments/assets/0c33d8b8-74b6-4b21-9170-1886b2ea71a2?raw=true" />
<img width="1367" height="860" alt="Screenshot 2026-12-13 190044" src="https://github.com/user-attachments/assets/af3f3554-e4a7-4e29-a843-4cc4abefa66e?raw=true" />
<img width="1322" height="812" alt="Screenshot 2026-12-13 190059" src="https://github.com/user-attachments/assets/12045f6b-5f84-4ff5-84e7-6606ebffeb5b?raw=true" />

</details>
