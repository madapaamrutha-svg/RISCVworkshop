# Exploring RISC-V: From C Code to Instruction Execution

## Aim

To study the RISC-V instruction set architecture (ISA) and follow a C program through compilation, disassembly and simulation on Spike.

**Tools used:** Ubuntu virtual machine, `gcc`, `riscv64-unknown-elf-gcc`, `riscv64-unknown-elf-objdump`, Spike with the proxy kernel (`pk`).

## Contents

- [Part A: The Big Picture](#part-a-the-big-picture)
- [Part B: Instruction Sets](#part-b-instruction-sets)
- [Part C: Registers, ABI and Stack](#part-c-registers-abi-and-stack)
- [Part D: Number Representation](#part-d-number-representation)
- [Part E: Hands-on Lab](#part-e-hands-on-lab)
- [What I Learned](#what-i-learned)

---

## Part A: The Big Picture

### A.1 What is RISC-V?

RISC-V is an open standard ISA built on Reduced Instruction Set Computer (RISC) principles. The ISA is the contract between software and hardware: it lists the instructions a processor must understand.

- Open, free to use and extensible
- Small base instruction set with optional extensions
- Defined for 32, 64 and 128-bit widths
- Used in everything from embedded controllers to larger processors

The architecture is separate from its implementation. For example, PicoRV32 is a RISC-V CPU core written in Verilog RTL, which can be taken to a physical chip layout using the qflow flow.

<img width="1917" height="1078" alt="Screenshot 2026-12-12 122725" src="https://github.com/user-attachments/assets/ee855d04-8b5e-46ec-b18a-672868272c87?raw=true" />

### A.2 From application to hardware

| Layer | Job |
|---|---|
| Application software | The program the user runs, such as a stopwatch app |
| System software | The operating system handles I/O, memory and low-level services |
| Compiler | Turns C code into assembly instructions |
| Assembler | Turns assembly into binary machine code |
| Hardware | Executes the machine code |

<img width="1882" height="1051" alt="Screenshot 2026-12-12 123039" src="https://github.com/user-attachments/assets/360942cf-0326-4daf-b17e-4f085077f190?raw=true" />

A line such as `add x6, x10, x6` becomes a bit pattern that the RTL hardware decodes. The RTL is synthesized into a netlist and then laid out physically.

<img width="1907" height="1075" alt="Screenshot 2026-12-12 123246" src="https://github.com/user-attachments/assets/20429b34-5856-422c-b95b-569429b57cef?raw=true" />

### A.3 Toolchain

```
C source → Compiler → Assembly → Assembler → Object code → Linker → Executable → Spike
```

The RISC-V toolchain provides the GCC cross-compiler, assembler, linker and object file utilities. Spike simulates the processor, so programs can be tested without real hardware.

---

## Part B: Instruction Sets

| Group | Purpose |
|---|---|
| RV64I | Base 64-bit integer instructions |
| RV64M | Multiplication and division |
| RV64F / RV64D | Single and double precision floating point |
| Pseudo instructions | Readable shortcuts handled by the assembler |

<img width="1705" height="1078" alt="Screenshot 2026-12-12 130045" src="https://github.com/user-attachments/assets/f7b4c4e0-2213-4efb-af2d-1852ce2b43f2?raw=true" />

### B.1 RV64I: base integer instructions

RV64I covers addition and subtraction, logic, shifts, loads and stores, and branches and jumps. It has 32 integer registers (`x0` to `x31`), each 64 bits wide, and `x0` always reads as zero.

The `objdump` output below shows instructions such as `lui`, `addi`, `sd`, `ld`, `auipc`, `jalr` and `ret`.

<img width="1845" height="1061" alt="Screenshot 2026-12-12 125830" src="https://github.com/user-attachments/assets/95fe9fba-ac76-4ddf-a9f0-769240fb3492?raw=true" />

<img width="1388" height="737" alt="Screenshot 2026-12-12 130140" src="https://github.com/user-attachments/assets/d331adc6-e131-4c6f-a434-8b7af788c280?raw=true" />

### B.2 RV64M: multiply and divide

| Instruction | Operation |
|---|---|
| `mul` | Lower 64 bits of the product |
| `mulh` / `mulhu` / `mulhsu` | Upper 64 bits (signed / unsigned / signed × unsigned) |
| `div` / `divu` | Signed / unsigned division |
| `rem` / `remu` | Signed / unsigned remainder |
| `mulw`, `divw`, `divuw`, `remw`, `remuw` | 32-bit word versions |

`mulw` and `divw` appear when C code multiplies and divides `int` values.

<img width="1795" height="1071" alt="Screenshot 2026-12-12 130334" src="https://github.com/user-attachments/assets/074eff3f-176c-4eb7-a78b-cff858fe9c66?raw=true" />

### B.3 Pseudo instructions

| Written as | Actually executed as |
|---|---|
| `li a0, 10` | `addi a0, x0, 10` |
| `mv a0, s0` | `addi a0, s0, 0` |
| `ret` | `jalr x0, 0(ra)` |
| `nop` | `addi x0, x0, 0` |

---

## Part C: Registers, ABI and Stack

### C.1 Application Binary Interface

The ABI is the set of rules that lets compiled code work together: register usage, argument passing, return values and stack handling.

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

The option `-mabi=lp64` selects 64-bit `long` and pointer types.

### C.2 Stack pointer

The stack holds temporary data while functions run, and `sp` (`x2`) points to its top.

- `addi sp, sp, -32` creates a stack frame
- `sd ra, 24(sp)` saves the return address
- `ld ra, 24(sp)` restores it
- `addi sp, sp, 32` frees the frame

<img width="1795" height="1071" alt="Screenshot 2026-12-12 130334" src="https://github.com/user-attachments/assets/a23b1b35-0084-45c6-b325-791662b4b254?raw=true" />

In Spike debug mode (`spike -d`), register values such as `sp` can be checked one instruction at a time.

<img width="1333" height="811" alt="Screenshot 2026-12-13 154406" src="https://github.com/user-attachments/assets/32ef5906-34f8-4998-8399-ddaaaead4223?raw=true" />

---

## Part D: Number Representation

### D.1 Bits and data sizes

Computers store everything in binary (0 and 1).

<img width="1270" height="701" alt="Screenshot 2026-12-13 230107" src="https://github.com/user-attachments/assets/0b65ec42-12ef-4253-b07c-d67264ac861f?raw=true" />

| Size | Bits |
|---|---|
| Byte | 8 |
| Halfword | 16 |
| Word | 32 |
| Doubleword | 64 |

<img width="1283" height="671" alt="Screenshot 2026-12-13 230208" src="https://github.com/user-attachments/assets/b2b2b5e2-4878-4666-9bf6-c0000f5b1af2?raw=true" />

An n-bit value has 2ⁿ possible patterns, so 64 bits give 2⁶⁴.

<img width="1397" height="716" alt="Screenshot 2026-12-13 230320" src="https://github.com/user-attachments/assets/3c25deb9-93e0-4cb7-9a92-2bb60c78e9e7?raw=true" />

<img width="1307" height="631" alt="Screenshot 2026-12-13 230334" src="https://github.com/user-attachments/assets/58b0b562-55a1-4f8e-9a51-d0357ae83900?raw=true" />

### D.2 Unsigned numbers

Unsigned numbers hold only zero and positive values. For 64 bits the range is `0` to `2⁶⁴ − 1` (18,446,744,073,709,551,615).

<img width="1317" height="727" alt="Screenshot 2026-12-13 230429" src="https://github.com/user-attachments/assets/ad140c96-acc6-4eaa-8992-5e1601cc521f?raw=true" />

<img width="1270" height="420" alt="Screenshot 2026-12-13 230443" src="https://github.com/user-attachments/assets/5433749d-24c4-4ade-9410-88df414b6267?raw=true" />

### D.3 Signed numbers (two's complement)

To negate a number, invert all its bits and add 1. The most significant bit (MSB) has a negative weight:

```
value = (b63 × −2^63) + (b62 × 2^62) + ... + (b1 × 2^1) + (b0 × 2^0)
```

An MSB of `0` means the number is zero or positive, and `1` means negative. For example, −2 is `111...1110`.

![Two's complement weights for -2](images/17_twos_complement_weights.png?raw=true)

**Largest:** `0111...1111` = 9,223,372,036,854,775,807 (2⁶³ − 1)

<img width="1323" height="688" alt="Screenshot 2026-12-13 230407" src="https://github.com/user-attachments/assets/f7ec3ffb-02b7-4a84-ac19-e503344a8bfd?raw=true" />

**Smallest:** `1000...0000` = −9,223,372,036,854,775,808 (−2⁶³)

<img width="1317" height="727" alt="Screenshot 2026-12-13 230429" src="https://github.com/user-attachments/assets/b56f4d3e-f151-421d-9381-547f9e2e520a?raw=true" />

**Range summary for a doubleword:**

<img width="1270" height="420" alt="Screenshot 2026-12-13 230443" src="https://github.com/user-attachments/assets/4d93d602-9277-44c5-a7e7-2fa22bf07b17?raw=true" />

---

## Part E: Hands-on Lab

### E.1 Sum of numbers from 1 to 100

**Step 1: Write `sumton.c`.**

<img width="1915" height="1065" alt="Screenshot 2026-12-12 223414" src="https://github.com/user-attachments/assets/7ea159e9-8412-4484-9da3-ce24c3bd9616?raw=true" />

<img width="1917" height="1038" alt="Screenshot 2026-12-12 223143" src="https://github.com/user-attachments/assets/70d8b22a-1faa-4df8-8539-127bde3bafc7?raw=true" />

**Step 2: Compile and run natively.** The result is 5050.

```bash
gcc sumton.c
./a.out
```

<img width="1917" height="1078" alt="Screenshot 2026-12-12 223436" src="https://github.com/user-attachments/assets/65ee38de-565e-4f4f-b75c-da9b8ffefe8f?raw=true" />

**Step 3: Cross-compile for RISC-V.**

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o sumton.o sumton.c
```

A mistyped option gives an *unrecognized command line option* error. `-march=rv64` alone is rejected because the ISA string needs a base such as `i`, `e` or `g`.

<img width="1917" height="1021" alt="Screenshot 2026-12-13 150244" src="https://github.com/user-attachments/assets/8e54f360-1838-4ada-82da-75c3075693bf?raw=true" />

**Step 4: Simulate on Spike.**

```bash
spike pk sumton.o
```

The output is `sum of numbers from 1 to 100 is 5050`, which matches the native run.

<img width="1376" height="832" alt="Screenshot 2026-12-13 153431" src="https://github.com/user-attachments/assets/b0933bef-fcfd-49c4-99d8-75f4ae284eaa?raw=true" />

<img width="1376" height="832" alt="Screenshot 2026-12-13 153431" src="https://github.com/user-attachments/assets/d252e862-e83f-49f3-aa64-06f82114015a?raw=true" />

<img width="1916" height="1012" alt="Screenshot 2026-12-13 150456" src="https://github.com/user-attachments/assets/f0fc5b25-c78b-493e-9d51-50036ac5e4dc?raw=true" />

<img width="1917" height="1021" alt="Screenshot 2026-12-13 151054" src="https://github.com/user-attachments/assets/41c46164-3154-4d9a-b1d9-c75a98f9afbd?raw=true" />

**Step 5: Disassemble and debug.**

```bash
riscv64-unknown-elf-objdump -d sumton.o
spike -d pk sumton.o
```

<img width="1333" height="811" alt="Screenshot 2026-12-13 154406" src="https://github.com/user-attachments/assets/bed245f8-d5c4-44b1-9433-9ee90a4cce4f?raw=true" />

<img width="1301" height="828" alt="Screenshot 2026-12-13 154209" src="https://github.com/user-attachments/assets/868b6b6b-53a0-4518-abe9-e5494edc2870?raw=true" />

### E.2 Highest and lowest representable numbers

**Unsigned maximum.** The program evaluates `(unsigned long long int)(pow(2,64) - 1)` and prints 18446744073709551615.

<img width="1367" height="860" alt="Screenshot 2026-12-13 190044" src="https://github.com/user-attachments/assets/1c7186da-4de3-4a8e-9d50-b8bdd21dd4d1?raw=true" />

Smaller exponents give smaller limits (2¹⁰ − 1 = 1023). Using a signed type can print a negative value such as −1024.

<img width="1351" height="812" alt="Screenshot 2026-12-13 185307" src="https://github.com/user-attachments/assets/0c33d8b8-74b6-4b21-9170-1886b2ea71a2?raw=true" />

**Signed maximum and minimum.** This program prints the limits of `long long int`.

<img width="1367" height="860" alt="Screenshot 2026-12-13 190044" src="https://github.com/user-attachments/assets/af3f3554-e4a7-4e29-a843-4cc4abefa66e?raw=true" />

<img width="1322" height="812" alt="Screenshot 2026-12-13 190059" src="https://github.com/user-attachments/assets/12045f6b-5f84-4ff5-84e7-6606ebffeb5b?raw=true" />

---

## What I Learned

- How a C program travels from source code to execution on a RISC-V processor
- The role of RV64I, RV64M and pseudo instructions
- How the ABI and stack pointer organise function calls
- How unsigned and two's complement numbers are represented, verified with 64-bit limit programs
- How to compile, disassemble, simulate and debug using the RISC-V toolchain and Spike
