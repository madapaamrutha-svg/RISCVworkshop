# RISC-V Application Binary Interface (ABI) Lab: C to Assembly and Execution on a PicoRV32 CPU

This repository records a practical lab on the RISC-V Application Binary Interface (ABI). A C program calls a function that is written in RISC-V assembly. The program is built with the RISC-V GNU toolchain, run on the Spike simulator, examined with objdump, and finally executed on a PicoRV32 (RV32I) CPU that is simulated in Verilog using Icarus Verilog.

---

## Table of Contents

1. [Objective](#1-objective)
2. [Tools and Environment](#2-tools-and-environment)
3. [Theory: What is an ABI?](#3-theory-what-is-an-abi)
4. [RISC-V Registers and ABI Names](#4-risc-v-registers-and-abi-names)
5. [Instruction Formats](#5-instruction-formats)
6. [Lab 1: Rewrite a C Function in Assembly](#6-lab-1-rewrite-a-c-function-in-assembly)
7. [Lab 2: Compile and Run with Spike](#7-lab-2-compile-and-run-with-spike)
8. [Lab 3: Disassemble with objdump](#8-lab-3-disassemble-with-objdump)
9. [Lab 4: Run the C Program on a RISC-V CPU (PicoRV32)](#9-lab-4-run-the-c-program-on-a-risc-v-cpu-picorv32)
10. [Results](#10-results)
11. [Troubleshooting](#11-troubleshooting)
12. [Repository Structure](#12-repository-structure)
13. [Conclusion](#13-conclusion)
14. [References](#14-references)

---

## 1. Objective

- Understand what role the Application Binary Interface (ABI) plays between software and hardware.
- Learn the RISC-V register file (x0–x31) and the ABI names given to it (a0–a7, t0–t6, s0–s11, and so on).
- Write a RISC-V assembly function and call it from a C program.
- Build, run and check the program on Spike, the ISA simulator.
- Create a firmware hex file and run it on a PicoRV32 core with a Verilog testbench.

---

## 2. Tools and Environment

| Tool | Purpose |
|---|---|
| Ubuntu (VirtualBox VM) | Working environment |
| riscv64-unknown-elf-gcc | Builds C and assembly code for RISC-V |
| riscv64-unknown-elf-objdump | Disassembles the generated object file |
| spike + pk | RISC-V ISA simulator and proxy kernel |
| iverilog / vvp | Compiles and simulates the Verilog design |
| PicoRV32 (picorv32.v) | Compact RV32I CPU core in Verilog |
| vim / Leafpad | Text editors |

The lab files come from this clone:

```
git clone https://github.com/kunalg123/riscv_workshop_collaterals.git
cd riscv_workshop_collaterals/labs
ls -ltr
```

![Contents of the labs directory (ls -ltr)](images/01_labs_directory_listing.png)

---

## 3. Theory: What is an ABI?

The ABI is the contract between a program and the hardware/OS underneath it. It specifies:

- how a function gets its arguments and gives back its return value,
- which registers survive a function call (caller-saved versus callee-saved),
- the stack layout and calling convention,
- the way system calls are made.

A user only sees how the interface looks and behaves. The high-performance or low-power tricks inside the hardware stay hidden.

![ABI definition slide, part 1](images/02_abi_definition_a.png)

![ABI definition slide, part 2](images/03_abi_definition_b.png)

### Software-to-hardware layers

Application program → Standard libraries → Operating system (system calls) → ISA (RISC-V, ARM, x86) → Hardware (RTL).

![Software to hardware layers](images/04_software_to_hardware_layers.png)

---

## 4. RISC-V Registers and ABI Names

RISC-V has 32 registers, x0 to x31. Register width (XLEN) is 32 bits on RV32 and 64 bits on RV64. Five bits are enough to name a register, since 2^5 = 32.

| Register | ABI Name | Usage | Saver |
|---|---|---|---|
| x0 | zero | Hard-wired zero | - |
| x1 | ra | Return address | Caller |
| x2 | sp | Stack pointer | Callee |
| x3 | gp | Global pointer | - |
| x4 | tp | Thread pointer | - |
| x5–x7 | t0–t2 | Temporaries | Caller |
| x8 | s0/fp | Saved register / frame pointer | Callee |
| x9 | s1 | Saved register | Callee |
| x10–x11 | a0–a1 | Function arguments / return values | Caller |
| x12–x17 | a2–a7 | Function arguments | Caller |
| x18–x27 | s2–s11 | Saved registers | Callee |
| x28–x31 | t3–t6 | Temporaries | Caller |

![Register ABI names slide, part 1](images/05_register_abi_names_a.png)

![Register ABI names slide, part 2](images/06_register_abi_names_b.png)

---

## 5. Instruction Formats

The example used in the lab (a 64-bit encoding walk-through):

```
ld   x8, 16(x23)   # load doubleword: x8 = Mem[x23 + 16]
add  x8, x24, x8   # x8 = x24 + x8
sd   x8, 8(x23)    # store doubleword: Mem[x23 + 8] = x8
```

- **I-type (ld):** imm[11:0] | rs1 | funct3 | rd | opcode
- **R-type (add):** funct7 | rs2 | rs1 | funct3 | rd | opcode
- **S-type (sd):** imm[11:5] | rs2 | rs1 | funct3 | imm[4:0] | opcode

![Instruction format slide 1](images/07_instruction_formats_a.png)

![Instruction format slide 2](images/08_instruction_formats_b.png)

![Instruction format slide 3](images/09_instruction_formats_c.png)

![Instruction format slide 4](images/10_instruction_formats_d.png)

![Instruction format slide 5](images/11_instruction_formats_e.png)

---

## 6. Lab 1: Rewrite a C Function in Assembly

**Goal:** `main()` in C hands two arguments to an assembly routine through `a0` and `a1`. The routine is free to use registers `a0`–`a7` and sends its answer back in `a0`.

![Lab 1 goal slide](images/12_lab1_goal.png)

### 6.1 C program: `1to9_custom.c`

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

![1to9_custom.c in the editor](images/13_c_program_a.png)

![1to9_custom.c source](images/14_c_program_b.png)

### 6.2 Assembly program: `load.s`

```
.section .text
.global load
.type load, @function

load:
    add  a4, a0, zero   # Initialize sum register a4 with 0x0
    add  a2, a0, a1     # Store count of 10 in register a2 (a1 holds 0xa from main)
    add  a3, a0, zero   # Initialize intermediate sum register a3 with 0
loop:
    add  a4, a3, a4     # Incremental addition
    addi a3, a3, 1      # Increment intermediate register by 1
    blt  a3, a2, loop   # If a3 < a2, branch to label named <loop>
    add  a0, a4, zero   # Store final result in a0 so main can read it
    ret
```

![load.s in the editor](images/15_assembly_program_a.png)

![load.s source](images/16_assembly_program_b.png)

### 6.3 Algorithm (flowchart)

1. Start (a0 = 0, a1 = 10)
2. Set a4 to zero
3. Set a3 to zero
4. Put the count 10 into a2
5. Loop body: a4 = a3 + a4, then a3 = a3 + 1
6. Check a3 < a2. If true, go round the loop again; if false, move on.
7. a0 = a4 + zero (the return value), then End.

![Algorithm flowchart](images/17_algorithm_flowchart.png)

---

## 7. Lab 2: Compile and Run with Spike

Build the C file and the assembly file together:

```
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o 1to9_custom.o 1to9_custom.c load.s
```

Run it on Spike using the proxy kernel:

```
spike pk 1to9_custom.o
```

Expected output:

```
bbl loader
Sum of number from 1 to 9 is 45
```

![Spike output: sum 1 to 9 is 45](images/18_spike_output.png)

---

## 8. Lab 3: Disassemble with objdump

```
riscv64-unknown-elf-objdump -d 1to9_custom.o | less
```

The listing shows the machine code of `main`, `register_fini`, `_start` and the custom `load` routine, along with the instructions generated by the compiler (`addi`, `li`, `sd`, `jal`, `ld`, `ret` and others).

---

## 9. Lab 4: Run the C Program on a RISC-V CPU (PicoRV32)

**Idea:** build a RISC-V based CPU in Verilog. Its memory stores the firmware in hex format (the compiled C program), and the output prints "Sum of numbers from 1 to n is ___".

### 9.1 Files in the labs directory

`picorv32.v`, `testbench.v`, `rv32im.sh`, `start.S`, `riscv.ld`, `syscalls.c`, `load.S`, `hex8tohex32.py`, `1to9_custom.c`

### 9.2 PicoRV32 core

PicoRV32 is a compact RISC-V (RV32) CPU core written in Verilog by Clifford Wolf.

![PicoRV32 core source](images/19_picorv32_core.png)

### 9.3 Testbench

The testbench creates the clock and reset, instantiates `picorv32`, and fills the memory with the firmware through `$readmemh`:

```verilog
reg [31:0] memory [0:MEM_SIZE/4-1];
initial $readmemh("firmware32.hex", memory);
```

![Testbench, part 1](images/20_testbench_a.png)

![Testbench, part 2](images/21_testbench_b.png)

![Testbench, part 3](images/22_testbench_c.png)

### 9.4 Build and run

Give the script execute permission and run it. It compiles the C and assembly files for RV32I, links them with `start.S` and `riscv.ld`, builds the ELF, converts it to hex, and simulates with Icarus Verilog:

```
chmod 777 rv32im.sh
./rv32im.sh
```

Main commands inside `rv32im.sh`:

```
riscv64-unknown-elf-gcc -c -mabi=ilp32 -march=rv32im -o 1to9_custom.o 1to9_custom.c
riscv64-unknown-elf-gcc -c -mabi=ilp32 -march=rv32im -o load.o load.S
riscv64-unknown-elf-gcc -mabi=ilp32 -march=rv32im -Wl,--gc-sections -o firmware.elf load.o 1to9_custom.o syscalls.o -T riscv.ld -lstdc++
riscv64-unknown-elf-objcopy -O verilog firmware.elf firmware.tmp
python3 hex8tohex32.py firmware.hex > firmware32.hex
iverilog -o testbench.vvp testbench.v picorv32.v
vvp -N testbench.vvp
```

![Running rv32im.sh, part 1](images/23_run_script_a.png)

![Running rv32im.sh, part 2](images/24_run_script_b.png)

### 9.5 Firmware hex file

![Firmware hex file, part 1](images/25_firmware_hex_a.png)

![Firmware hex file, part 2](images/26_firmware_hex_b.png)

---

## 10. Results

| Test | Output |
|---|---|
| Spike (RV64) | Sum of number from 1 to 9 is 45 |
| PicoRV32 (count = 2) | Sum of number from 1 to 2 is 3 |
| PicoRV32 (count = 3) | Sum of number from 1 to 3 is 6 |
| PicoRV32 (count = 9) | Sum of number from 1 to 9 is 45 |

The simulation finishes with a TRAP, which is how the PicoRV32 testbench normally ends.

![Simulation results on PicoRV32](images/27_picorv32_results.png)

---

## 11. Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| `1to9_custom: No such file or directory` | Wrong output file name | Use `-o 1to9_custom.o` |
| `Error: illegal operands "add a4,a0,zero//Initialize..."` | A long comment wrapped onto the next line in `load.s` | Keep every comment on a single line, or use `#` comments |
| `Warning: end of file not at end of a line; newline inserted` | `load.s` has no newline at the end | Run `echo >> load.s` |
| Wrong sum printed | Changed `count` but did not pass `count + 1` as the loop limit | Pass `count + 1` to `load()` |

![Troubleshooting example](images/28_troubleshooting.png)

---

## 12. Repository Structure

```
.
├── README.md
├── images/                 # 01_... to 28_... screenshots
├── labs/
│   ├── 1to9_custom.c
│   ├── load.s
│   ├── testbench.v
│   ├── picorv32.v
│   ├── rv32im.sh
│   ├── start.S
│   ├── riscv.ld
│   ├── syscalls.c
│   └── hex8tohex32.py
└── docs/
```

---

## 13. Conclusion

This lab walks through the whole path from a C program to running on a RISC-V CPU:

- Learned how the ABI sets out registers, the calling convention and the line between hardware and software.
- Wrote an assembly function that works with the ABI registers `a0`–`a7`.
- Checked the program on Spike.
- Looked at the generated machine code with objdump.
- Turned the program into a hex file and ran it on PicoRV32 using a Verilog testbench.

---

## 14. References

- RISC-V Instruction Set Manual: https://riscv.org/technical/specifications/
- RISC-V ABI Specification: https://github.com/riscv-non-isa/riscv-elf-psabi-doc
- PicoRV32: https://github.com/YosysHQ/picorv32
- Workshop collaterals: https://github.com/kunalg123/riscv_workshop_collaterals
- Spike simulator: https://github.com/riscv-software-src/riscv-isa-sim

---

## Author

**Madapa Amrutha**
B.Tech ECE, Anurag University
