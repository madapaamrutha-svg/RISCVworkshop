<div align="center">

# RISC-V Workshop

**Architecture, ABI, Instruction Set Simulation and Verification: VSD Workshop**

![ISA](https://img.shields.io/badge/ISA-RISC--V-283272)
![Toolchain](https://img.shields.io/badge/Toolchain-RISC--V%20GCC-A42E2B)
![Simulator](https://img.shields.io/badge/Simulator-Spike-2E7D32)
![Platform](https://img.shields.io/badge/Platform-Ubuntu-E95420)

</div>

## Overview

This repository documents the path of a C program on the RISC-V architecture: compilation to assembly and machine code, simulation on Spike, and execution on a PicoRV32 CPU core. The work is organised by day, with a detailed README in each folder.

## Table of Contents

- [Workshop Modules](#workshop-modules)
- [Tools and Technologies](#tools-and-technologies)
- [Getting Started](#getting-started)
- [Repository Structure](#repository-structure)
- [Author](#author)

## Workshop Modules

| Day | Module | Key topics | Documentation |
|:---:|---|---|---|
| 1 | Introduction to RISC-V | RISC-V ISA, C to machine code flow, RISC-V GCC toolchain, Spike simulation | [View Day 1](./Day_1_Introduction_to_RISC-V) |
| 2 | ABI and Assembly Programming | Register naming, calling conventions, calling assembly from C | [View Day 2](./Day_2) |

## Tools and Technologies

| Tool | Purpose |
|---|---|
| RISC-V GNU Toolchain (`riscv64-unknown-elf-gcc`) | Cross-compilation and disassembly |
| Spike | RISC-V ISA simulation |
| GCC | Native compilation |
| Ubuntu / Linux terminal | Development environment |
| Git and GitHub | Version control and hosting |

## Getting Started

1. Clone this repository.
2. Open the folder for the module you want.
3. Follow the commands in that folder's README.

## Repository Structure

```text
risc-v-workshop/
├── Day_1_Introduction_to_RISC-V/
│   └── README.md
├── Day_2/
│   └── README.md
└── README.md
```

## Author

**Madhulika Bathini**<br>
B.Tech ECE, Anurag University, Hyderabad

GitHub: [madhulikabathini](https://github.com/madhulikabathini)
