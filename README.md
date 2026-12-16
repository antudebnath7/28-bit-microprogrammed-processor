28-bit Microprogrammed Processor designed and implemented using Logisim 2.7.1 | KUET CSE | Computer Architecture (CSE 2114).



# 28-Bit Microprogrammed Processor

A 28-bit accumulator-oriented microprogrammed processor designed and implemented using Logisim 2.7.1.

This project was developed as part of the Computer Architecture course (CSE 2114) at Khulna University of Engineering & Technology (KUET), Department of Computer Science & Engineering.

## Project Overview

The project demonstrates the design and implementation of a stored-program CPU with a 28-bit instruction/data architecture, 24-bit memory addressing, a ROM-based microprogrammed Control Unit, a reusable 28-bit ALU, and an iterative Booth multiplier.

The processor uses explicit register-transfer operations and a micro-sequenced control path to perform instruction fetching, decoding, execution, and result write-back.

## Key Specifications

| Component | Specification |
|---|---|
| Instruction/Data Width | 28 bits |
| Opcode Width | 4 bits |
| Address Width | 24 bits |
| Program Counter (PC) | 24 bits |
| Memory Address Register (MAR) | 24 bits |
| Memory Buffer Register (MBR) | 28 bits |
| Instruction Register (IR) | 4 bits |
| Accumulator (AC) | 28 bits |
| ALU | 28 bits |
| Control ROM | 64 × 7 |
| Micro-sequence Counter | 6 bits |
| Booth Multiplier | 28 × 28 |
| Multiplication Result | 56 bits |

## Main Features

- 28-bit stored-program processor.
- Microprogrammed Control Unit.
- Common instruction fetch and opcode dispatch.
- 28-bit Arithmetic Logic Unit.
- AND, ADD, OR and SUB operations.
- INC and DEC using the shared ADD/SUB datapath.
- Memory read and write operations.
- Unconditional branching and halt.
- Iterative Booth multiplication.
- CPU and Booth multiplier start/done handshake.
- Multi-cycle multiplication wait state.
- Logisim-based simulation and verification.

## Instruction Set Architecture

Each instruction contains a 4-bit opcode and a 24-bit address or operand field.

| Opcode | Instruction | Operation |
|---|---|---|
| 0x0 | AND | AC ← AC AND M[address] |
| 0x1 | ADD | AC ← AC + M[address] |
| 0x2 | STO | M[address] ← AC |
| 0x3 | OR | AC ← AC OR M[address] |
| 0x4 | SUB | AC ← AC - M[address] |
| 0x5 | BUN | PC ← address |
| 0x6 | LDA | AC ← M[address] |
| 0x7 | HLT | Halt execution |
| 0x8 | INC | AC ← AC + 1 |
| 0x9 | DEC | AC ← AC - 1 |
| 0xA | MUL | Multiply AC by M[address] |

## Project Architecture

The processor consists of three major circuit modules.

### 1. Main CPU

The main CPU contains:
- Program Counter (PC)
- Memory Address Register (MAR)
- Memory Buffer Register (MBR)
- Instruction Register (IR)
- Accumulator (AC)
- Memory interface
- Control Unit
- ALU
- Booth multiplier

### 2. Arithmetic Logic Unit

The reusable 28-bit ALU supports:

- Bitwise AND
- Addition
- Bitwise OR
- Subtraction

It also provides carry, overflow, negative and zero outputs.

### 3. Booth Multiplier

The multiplier implements iterative 28 × 28 Booth multiplication.

It produces a 56-bit result divided into:
- product_high (28 bits)
- product_low (28 bits)

The CPU writes product_low into the accumulator after the multiplier signals completion.

## Repository Structure

```text
28-bit-microprogrammed-processor/
│
├── README.md
├── circuits/
│   ├── 28bit_cpu.circ
│   ├── 28bit_alu.circ
│   └── Booths_multiplication28bit.circ
│
├── documentation/
│   └── FINAL_CA_REPORT.docx
│
├── presentation/
│   └── COMPLETE_PRESENTATION_CA.pptx
│
└── screenshots/
```

## Software Requirements

- Logisim 2.7.1
- Windows, Linux or macOS compatible environment for running Logisim

## How to Run

1. Clone or download this repository.
2. Open the main CPU circuit file in Logisim 2.7.1.
3. Load the demonstration machine-code program into RAM.
4. Reset the processor.
5. Run the clock manually or using simulation ticks.
6. Observe the registers, memory interface, micro-sequence counter and control signals.

## Demonstration Program

The project report includes a multiplication demonstration that calculates 3 × 4.

| Address | Machine Code | Instruction |
|---|---|---|
| 0x000000 | 6000004 | LDA 0x000004 |
| 0x000001 | A000005 | MUL 0x000005 |
| 0x000002 | 2000006 | STO 0x000006 |
| 0x000003 | 7000000 | HLT |
| 0x000004 | 0000003 | Data: 3 |
| 0x000005 | 0000004 | Data: 4 |
| 0x000006 | 0000000 | Result location |

Expected result:

- AC = 000000C
- M[000006] = 000000C
- Decimal result = 12

## Current Limitations

- No dedicated architectural HI register for product_high.
- ALU status outputs are not stored in a persistent flag register.
- No conditional branch instructions.
- No stack pointer or call/return instructions.
- No interrupt mechanism or dedicated I/O instruction set.
- Designed for educational simulation in Logisim rather than silicon-level optimization.

## Future Improvements

- Add an architectural HI register.
- Add a persistent status/flag register.
- Implement conditional branching.
- Add stack and subroutine support.
- Implement interrupt handling.
- Develop a small assembler for machine-code generation.

## Project Team

Khulna University of Engineering & Technology  
Department of Computer Science & Engineering

| Member | Name | Roll |
|---|---|---|
| 1 | Debanjan Archi | 2407116 |
| 2 | Antu Debnath | 2407117 |
| 3 | Md Shamiul Basher Siam | 2407118 |
| 4 | Md Abu Bakor Siddik Talha | 2407119 |
| 5 | Avishek Datta | 2407120 |

## Course Information

- Course: Computer Architecture
- Course Code: CSE 2114
- Software: Logisim 2.7.1
- University: Khulna University of Engineering & Technology

---

**Academic Project | KUET CSE**
