# RISC-V Architecture and Instruction Set Simulation

## Overview

This is my first day of hands-on learning in the RISC-V workshop. I studied how the RISC-V instruction set architecture (ISA) is organised, what a compiler does, and how a program travels from software down to hardware.

The goal was to see how a C program becomes RISC-V assembly, how a RISC-V processor runs those instructions, and how the Spike simulator lets us check that a program behaves correctly.

Along the way I covered the RV64I base integer instructions, the RV64M multiply/divide extension, pseudo instructions, number representation, memory allocation, the stack pointer and the Application Binary Interface (ABI).

---

## Table of Contents

1. [Introduction to RISC-V Architecture](#1-introduction-to-risc-v-architecture)
2. [Software and Hardware Execution Flow](#2-software-and-hardware-execution-flow)
3. [RISC-V Compiler and Toolchain](#3-risc-v-compiler-and-toolchain)
4. [Understanding RISC-V Instruction Sets](#4-understanding-risc-v-instruction-sets)
5. [RV64I Base Integer Instructions](#5-rv64i-base-integer-instructions)
6. [RV64M Multiplication Extension](#6-rv64m-multiplication-extension)
7. [Pseudo Instructions](#7-pseudo-instructions)
8. [Integer Representation and Number Systems](#8-integer-representation-and-number-systems)
9. [Signed and Unsigned Numbers](#9-signed-and-unsigned-numbers)
10. [Memory Allocation and Stack Pointer](#10-memory-allocation-and-stack-pointer)
11. [Application Binary Interface (ABI)](#11-application-binary-interface-abi)
12. [Compiling and Simulating Programs](#12-compiling-and-simulating-programs)
13. [Lab: Highest and Lowest Representable Numbers](#13-lab-highest-and-lowest-representable-numbers)
14. [Results](#14-results)
15. [Summary](#15-summary)

---

## 1. Introduction to RISC-V Architecture

RISC-V is an open ISA built on Reduced Instruction Set Computer (RISC) ideas. The ISA is the list of instructions a processor is able to understand and carry out.

Main characteristics:

- Open and freely extensible
- Small, clean and modular instruction format
- Available in 32, 64 and 128-bit widths
- A compact base set that can be grown with optional extensions
- Used in embedded devices, processors and custom hardware projects

### RISC-V Architecture and Implementation

The ISA only describes *what* instructions exist. A separate hardware design actually executes them. The session separated three layers:

- **Architecture**: the RISC-V ISA itself
- **Implementation**: for example the PicoRV32 CPU core, written in Verilog RTL
- **Physical design / layout**: the chip layout produced by the qflow flow

![ISA, RTL implementation and layout overview](images/01_architecture_and_implementation.png)

---

## 2. Software and Hardware Execution Flow

An application reaches the hardware through a chain of steps:

1. The program is written in C.
2. The compiler turns the C code into assembly.
3. The assembler turns the assembly into binary machine code.
4. The processor fetches and executes that machine code.
5. The hardware carries out the requested operations.

### Key Components

- **Application software**: user programs, such as a stopwatch app.
- **System software**: the operating system (Windows, Linux, macOS) that deals with input/output, hands out memory and does low-level system work.
- **Compiler**: translates high-level code into assembly.
- **Assembler**: translates assembly into machine code.
- **Hardware**: runs the machine instructions.

![Application to hardware layers](images/02_software_to_hardware_layers.png)

An assembler line such as `add x6, x10, x6` ends up as a binary pattern. RTL hardware understands that pattern, synthesis converts the RTL into a netlist, and the netlist is finally turned into a physical chip layout.

![Assembly to binary to RTL to layout](images/03_assembly_to_layout_flow.png)

---

## 3. RISC-V Compiler and Toolchain

A toolchain is the set of programs that together convert source code into instructions a machine can run.

The RISC-V toolchain contains:

- GCC compiler (`riscv64-unknown-elf-gcc`)
- Assembler
- Linker
- Object file tools (`riscv64-unknown-elf-objdump`)
- Spike simulator, used together with the proxy kernel `pk`

### Compilation Flow

```
C Program → Compiler → Assembly Code → Machine Code → Simulation
```

During the session I compiled C programs using this toolchain and looked at the generated assembly and the program output (screenshots are in Section 12).

---

## 4. Understanding RISC-V Instruction Sets

RISC-V has one base instruction set plus optional extensions.

| Instruction Set | Description |
|---|---|
| RV64I | Base 64-bit integer instructions |
| RV64M | Integer multiply and divide extension |
| Pseudo Instructions | Easier-to-read assembler shortcuts |
| Floating-Point (F/D) | Single and double precision floating-point operations |

![Instruction set overview](images/04_instruction_sets_overview.png)

---

## 5. RV64I Base Integer Instructions

RV64I is the base integer instruction set for 64-bit RISC-V cores. It provides:

- Integer add and subtract
- Logical operations
- Shifts
- Loads and stores
- Branches and jumps

### Integer Registers

RV64I has 32 general-purpose integer registers, `x0` to `x31`, each 64 bits wide. Register `x0` is permanently tied to zero.

The disassembly below was produced with `riscv64-unknown-elf-objdump -d` and shows common RV64I instructions such as `lui`, `addi`, `sd`, `ld`, `auipc`, `jalr` and `ret`.

![Disassembly showing RV64I instructions](images/05_rv64i_disassembly.png)

![RV64I instruction formats](images/06_rv64i_instruction_formats.png)

---

## 6. RV64M Multiplication Extension

RV64M is an optional extension that adds multiply and divide instructions on top of the base integer set.

| Instruction | Description |
|---|---|
| MUL | Multiply, keeps the lower 64 bits |
| MULH | Signed multiply, keeps the upper half |
| MULHU | Unsigned multiply, keeps the upper half |
| MULHSU | Signed by unsigned multiply, keeps the upper half |
| DIV / DIVU | Signed / unsigned divide |
| REM / REMU | Signed / unsigned remainder |
| MULW, DIVW, DIVUW, REMW, REMUW | 32-bit (word) versions working on the low 32 bits |

In the compiled program shown below, `mulw` and `divw` appear because the C code multiplies and divides `int` values.

![RV64M instructions in compiled code](images/07_rv64m_instructions.png)

---

## 7. Pseudo Instructions

Pseudo instructions are shorthand forms offered by the assembler. They make assembly easier to read and are replaced by real RISC-V instructions during assembly.

| Pseudo Instruction | Expands To |
|---|---|
| `li a0, 10` | `addi a0, x0, 10` |
| `mv a0, s0` | `addi a0, s0, 0` |
| `ret` | `jalr x0, 0(ra)` |
| `nop` | `addi x0, x0, 0` |

`mv`, `li` and `ret` can be spotted in the disassembly screenshots in Sections 5 and 12.

---

## 8. Integer Representation and Number Systems

People think in decimal, but computers work only with binary (0 and 1).

![Decimal and binary representation](images/08_decimal_binary.png)

### Data Sizes

- 8 bits = 1 byte
- 2 bytes = 1 halfword (16 bits)
- 4 bytes = 1 word (32 bits)
- 8 bytes = 1 doubleword (64 bits)

![Data size units](images/09_data_sizes.png)

### Number of Patterns

With n bits you can form 2ⁿ different patterns: 2 bits give 4, 3 bits give 8, 4 bits give 16, and 64 bits give 2⁶⁴.

![Bit patterns for small widths](images/10_bit_patterns_a.png)

![Bit patterns continued](images/11_bit_patterns_b.png)

### 64-bit Representation

For unsigned integers the range is 0 to 2⁶⁴ − 1, which is 18,446,744,073,709,551,615.

![Unsigned 64-bit range](images/12_unsigned_64bit_a.png)

![Unsigned 64-bit highest value](images/13_unsigned_64bit_b.png)

For signed integers stored in two's complement, the range is −2⁶³ to 2⁶³ − 1.

---

## 9. Signed and Unsigned Numbers

**Unsigned numbers**

- Hold only zero and positive values.
- Every bit adds to the magnitude.

**Signed numbers**

- Hold both positive and negative values.
- RISC-V stores them in two's complement.
- If the most significant bit (MSB) is 0 the value is positive; if it is 1 the value is negative.

### Two's Complement

To get the negative of a number:

1. Flip every bit.
2. Add 1.

The MSB has a negative weight, so a 64-bit value works out as:

```
(b63 × −2^63) + (b62 × 2^62) + ... + (b1 × 2^1) + (b0 × 2^0)
```

For instance, −2 is all ones except for the last bit (…1110).

![Two's complement weights for -2](images/17_twos_complement_weights.png)

**Largest signed value:** `0111…1111` = 9,223,372,036,854,775,807 (2⁶³ − 1)

![Largest signed value](images/14_signed_max.png)

**Smallest signed value:** `1000…0000` = −9,223,372,036,854,775,808 (−2⁶³)

![Smallest signed value](images/15_signed_min.png)

Range summary for one RISC-V doubleword:

![Range summary for a doubleword](images/16_range_summary.png)

---

## 10. Memory Allocation and Stack Pointer

Memory allocation means setting aside memory for a program's data and for its execution. The stack is the memory area that holds temporary data while functions run.

### Stack Pointer

The stack pointer lives in register `sp` (`x2`). It is used to:

- Handle function calls
- Hold local variables
- Save and restore registers (for example `sd ra, 24(sp)` and `ld ra, 24(sp)`)
- Create and release stack frames (`addi sp, sp, -32` ... `addi sp, sp, 32`)

The slide below points out the stack-pointer instructions in the assembly:

![Stack pointer operations in assembly](images/18_stack_pointer_operations.png)

Running `spike -d` (debug mode) lets you step through instructions and read register values such as `sp`:

![Spike debug mode showing sp](images/19_spike_debug_sp.png)

---

## 11. Application Binary Interface (ABI)

The ABI sets the rules that software pieces and the processor follow when working together. It defines:

- How registers are used
- Function calling conventions
- How arguments are passed
- How return values are handed back
- How the stack is managed

### Register ABI Names

| Register | ABI Name | Role |
|---|---|---|
| x0 | zero | Always zero |
| x1 | ra | Return address |
| x2 | sp | Stack pointer |
| x3 | gp | Global pointer |
| x4 | tp | Thread pointer |
| x5–x7, x28–x31 | t0–t6 | Temporary registers |
| x8, x9, x18–x27 | s0–s11 | Saved registers |
| x10–x17 | a0–a7 | Function arguments / return values |

At compile time the ABI is chosen with `-mabi=lp64` (64-bit `long` and pointers) along with `-march=rv64i`.

---

## 12. Compiling and Simulating Programs

The practical part used the RISC-V GCC toolchain and the Spike simulator inside an Ubuntu virtual machine.

### Step 1: Write a C Program

I wrote a small C program, `sumton.c`, that adds the numbers from 1 to 100, using a text editor.

![sumton.c source code](images/20_sumton_source_a.png)

![sumton.c in the editor](images/21_sumton_source_b.png)

### Step 2: Compile and Run Natively

First I compiled it with the normal `gcc` and ran `./a.out`. The result was 5050.

```
gcc sumton.c
./a.out
```

![Native gcc compile and run output](images/22_native_gcc_output.png)

### Step 3: Compile with the RISC-V Toolchain

```
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o sumton.o sumton.c
```

A wrong flag value gives an "unrecognized command line option" error, and `-march=rv64` by itself is rejected because the ISA string has to start with e, i or g.

![RISC-V gcc compile and flag errors](images/23_riscv_gcc_compile.png)

### Step 4: Run on Spike

```
spike pk sumton.o
```

The Spike installation with the proxy kernel (`pk`) is shown below, followed by the output "sum of numbers from 1 to 100 is 5050".

![Spike and pk installation](images/24_spike_pk_install_a.png)

![Spike and pk installation continued](images/25_spike_pk_install_b.png)

![Running sumton.o on Spike](images/26_spike_run_a.png)

![Spike output 5050](images/27_spike_run_b.png)

### Step 5: Examine the Assembly

```
riscv64-unknown-elf-objdump -d sumton.o
```

The disassembly is the one discussed in Section 5.

![objdump disassembly of sumton.o](images/28_objdump_sumton_a.png)

![objdump disassembly continued](images/29_objdump_sumton_b.png)

---

## 13. Lab: Highest and Lowest Representable Numbers

To confirm the number ranges, I compiled and ran short C programs on Spike.

### Unsigned Highest Value

The program evaluates `(unsigned long long int)(pow(2,64) - 1)` and prints it.

![Unsigned highest value program](images/30_unsigned_max_program.png)

When run, it prints the largest unsigned value, 18446744073709551615. Lowering the exponent gives smaller results (for example 1023 for 2¹⁰ − 1), and switching to a signed type prints a negative number such as −1024.

![Unsigned highest value output](images/31_unsigned_max_output.png)

### Signed Highest and Lowest Values

This program prints the biggest and smallest `long long int` values.

![Signed highest and lowest program](images/32_signed_limits_program.png)

![Signed highest and lowest output](images/33_signed_limits_output.png)

---

## 14. Results

- Understood the basics of RISC-V architecture.
- Saw how software relates to hardware.
- Learned what the RISC-V compiler toolchain contains.
- Studied the RV64I base integer instructions.
- Explored the RV64M multiply/divide extension.
- Understood pseudo instructions.
- Studied signed and unsigned integer representation.
- Understood binary numbers and two's complement.
- Learned about memory allocation and stack pointer operations.
- Explored the Application Binary Interface (ABI).
- Compiled C programs with the RISC-V toolchain.
- Looked at assembly output and machine instructions.
- Ran and debugged programs with the Spike simulator.
- Checked the highest and lowest 64-bit values by running code.

---

## 15. Summary

Day 1 gave me practical experience with RISC-V architecture and with how software turns into hardware execution. I now understand how a high-level program is converted into RISC-V instructions and how the processor runs them.

I also worked through instruction set extensions, binary number representation, memory handling and simulation with Spike. Overall, it deepened my understanding of computer architecture and RISC-V instruction sets.
