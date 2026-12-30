# RISC-V Processor Design Using TL-Verilog and Makerchip

### Anurag Institute Chip Design Program – RISC-V

## About This Repository

This repository contains my learning journey, practical implementations and lab exercises completed as part of the Anurag Institute Chip Design Program – RISC-V.

The program focuses on understanding digital logic design, processor micro-architecture and pipelined RISC-V CPU implementation using **Transaction-Level Verilog (TL-Verilog)** and the **Makerchip IDE**.

It includes theoretical concepts, hardware design implementations, simulation results and observations from RV Day 3, RV Day 4 and RV Day 5.

## Objectives

- Understand the fundamentals of digital logic design.
- Learn combinational and sequential logic using TL-Verilog.
- Understand pipelining and validity concepts.
- Explore the micro-architecture of a RISC-V processor.
- Implement instruction fetch and decode logic.
- Understand register file operations and ALU functionality.
- Learn pipeline hazard detection and handling.
- Implement load, store and jump instructions.
- Develop a complete pipelined RISC-V CPU.
- Gain practical experience with hardware simulation and verification.

## Technologies and Tools Used

| Technology / Tool | Purpose |
|---|---|
| TL-Verilog | Hardware design and implementation |
| Makerchip IDE | Writing and simulating hardware designs |
| SystemVerilog | Hardware description language |
| RISC-V ISA | Processor instruction architecture |
| Git | Version control |
| GitHub | Source code management and documentation |

---

# Course Progress and Topics Covered

## RV Day 3 – Digital Logic with TL-Verilog and Makerchip

**Focus:** Understanding the fundamentals of digital logic and hardware design.

### RV-D3SK1 – Combinational Logic

- Introduction to TL-Verilog and Makerchip.
- Introduction to Logic Gates.
- Basic Multiplexer Implementation.
- Labs for Combinational Logic.

### RV-D3SK2 – Sequential Logic

- Introduction to Sequential Logic and Counter Lab.
- Sequential Calculator Lab.

### RV-D3SK3 – Pipelined Logic

- Pipelined Logic and Retiming.
- Pipeline Logic Advantages and Demonstration.
- Error Conditions Within Computation Pipelines.
- Two-Cycle Calculator.

### RV-D3SK4 – Validity

- Introduction to Validity and Its Advantages.
- Validity and Valid-When Conditions.
- Computing Total Distances.
- Two-Cycle Calculator with Validity.
- Single-Value Memory Lab.

### RV-D3SK5 – Hierarchy (Bonus)

- Introduction to Hierarchy Concepts.
- Day 3 Wrap-Up.

**Day 3 Learning Outcome:**

Developed an understanding of combinational logic, sequential circuits, pipelining, validity and hierarchical hardware design using TL-Verilog.

---

## RV Day 4 – Basic RISC-V CPU Micro-Architecture

**Focus:** Understanding the architecture and implementation of a basic single-cycle RISC-V processor.

### RV-D4SK1 – Introduction to Simple RISC-V Micro-Architecture

- Micro-Architecture of Single-Cycle RISC-V CPU.
- Starting Point Code for RISC-V Labs – Part 1.
- Starting Point Code for RISC-V Labs – Part 2.

### RV-D4SK2 – Fetch and Decode

- Implementation Plan and Lab for PC.
- Instruction Fetch Logic.
- RISC-V Instruction Types (R, I, S, B, J, U) Decode Logic.
- Instruction Immediate Decode Logic.
- Decoding Other Instruction Fields.
- Instruction Field Decoding Based on Instruction Type.
- Decoding Individual Instructions.

### RV-D4SK3 – RISC-V Control Logic

- Register File Read – Part 1.
- Register File Read – Part 2.
- ALU Operations for ADD and ADDI.
- Register File Write Operations.
- Arrays and Register File Concepts.
- Implementing Branch Instructions.
- Completing Branch Instruction Implementation.
- Creating a Simple Testbench.

**Day 4 Learning Outcome:**

Developed an understanding of single-cycle RISC-V CPU architecture, instruction fetching, instruction decoding, register file operations, ALU operations and branch control logic.

---

## RV Day 5 – Complete Pipelined RISC-V CPU Micro-Architecture

**Focus:** Understanding and implementing a complete pipelined RISC-V processor while addressing pipeline hazards and supporting memory operations.

### RV-D5SK1 – Pipelining the CPU

- Introduction to Control Flow Hazards and Read-After-Write Hazards.
- Creating Three-Cycle Valid Signals.
- Three-Cycle RISC-V Implementation to Handle Invalid Cycles.
- Modifying Three-Cycle RISC-V to Distribute Logic.

### RV-D5SK2 – Solutions to Pipeline Hazards

- Register File Bypass to Address Read-After-Write Hazards.
- Branch Target Path Correction.
- Completing Instruction Decode (Except FENCE, ECALL and EBREAK).
- Complete ALU Implementation.

### RV-D5SK3 – Load/Store Instructions and Completing RISC-V CPU

- Introduction to Load/Store Instructions and Redirecting Loads.
- Loading Data from Memory to Register File.
- Instantiating Data Memory in the CPU.
- Adding Load and Store Instructions to the Test Program.
- Adding Control Logic for Jump Instructions.
- Wrap-Up.

**Day 5 Learning Outcome:**

Developed an understanding of pipelined RISC-V CPU architecture, pipeline hazard handling, register bypassing, instruction execution, memory operations and jump instruction control.

---

# Repository Structure

```text
risc_v_rv_tl_verilog/
│
├── README.md
│
├── RV-D3SK1-Combinational-Logic/
│   ├── L0-Welcome/
│   ├── L1-Introduction-to-Logic-Gates/
│   ├── L2-Basic-MUX-Implementation/
│   └── L3-Combinational-Logic-Labs/
│
├── RV-D3SK2-Sequential-Logic/
│   ├── L1-Counter-Lab/
│   └── L2-Sequential-Calculator/
│
├── RV-D3SK3-Pipelined-Logic/
│   ├── L1-Pipelined-Logic-and-Retiming/
│   ├── L2-Pipeline-Advantages/
│   ├── L3-Pipeline-Error-Conditions/
│   └── L4-Two-Cycle-Calculator/
│
├── RV-D3SK4-Validity/
│   ├── L1-Introduction-to-Validity/
│   ├── L2-Validity-and-Valid-When/
│   ├── L3-Total-Distance/
│   ├── L4-Two-Cycle-Calculator-with-Validity/
│   └── L5-Single-Value-Memory/
│
├── RV-D3SK5-Hierarchy-Bonus/
│   ├── L1-Hierarchy-Concept/
│   └── L2-Day3-Closer/
│
├── RV-D4SK1-Simple-RISC-V-Microarchitecture/
│   ├── L1-Single-Cycle-RISC-V-CPU/
│   ├── L2-Starting-Point-Code-Part-1/
│   └── L3-Starting-Point-Code-Part-2/
│
├── RV-D4SK2-Fetch-and-Decode/
│   ├── L1-PC-Implementation/
│   ├── L2-Instruction-Fetch/
│   ├── L3-Instruction-Types/
│   ├── L4-Immediate-Decode/
│   ├── L5-Other-Instruction-Fields/
│   ├── L6-Instruction-Type-Based-Decode/
│   └── L7-Individual-Instruction-Decode/
│
├── RV-D4SK3-RISC-V-Control-Logic/
│   ├── L1-Register-File-Read-Part-1/
│   ├── L2-Register-File-Read-Part-2/
│   ├── L3-ALU-ADD-ADDI/
│   ├── L4-Register-File-Write/
│   ├── L5-Arrays-and-Register-File/
│   ├── L6-Branch-Instructions/
│   ├── L7-Complete-Branch-Implementation/
│   └── L8-Simple-Testbench/
│
├── RV-D5SK1-Pipelining-the-CPU/
│   ├── L1-Control-Flow-and-RAW-Hazards/
│   ├── L2-Three-Cycle-Valid-Signals/
│   ├── L3-Invalid-Cycle-Handling/
│   └── L4-Distributing-Pipeline-Logic/
│
├── RV-D5SK2-Solutions-to-Pipeline-Hazards/
│   ├── L1-Register-File-Bypass/
│   ├── L2-Branch-Target-Correction/
│   ├── L3-Instruction-Decode/
│   └── L4-Complete-ALU/
│
├── RV-D5SK3-Load-Store-and-Complete-CPU/
│   ├── L1-Load-Store-and-Redirect-Loads/
│   ├── L2-Load-Data-to-Register-File/
│   ├── L3-Data-Memory-Instantiation/
│   ├── L4-Load-Store-Test-Program/
│   ├── L5-Jump-Instruction-Control/
│   └── L6-Wrap-Up/
│
└── screenshots/
```

---

# Learning Outcomes

After completing the course, the major concepts covered include:

1. Digital logic gates and combinational circuits.
2. Multiplexers and conditional logic.
3. Sequential circuits, counters and registers.
4. Pipeline stages and retiming.
5. Validity-based hardware design.
6. Hardware hierarchy and modular design.
7. Single-cycle RISC-V CPU architecture.
8. Instruction fetching and decoding.
9. Register file read and write operations.
10. Arithmetic and logical operations using ALU.
11. Branch and jump instruction implementation.
12. Pipeline hazards and their solutions.
13. Register file bypassing.
14. Load and store memory operations.
15. Pipelined RISC-V CPU implementation.
16. Hardware simulation and testbench verification.

---

# Lab Documentation Format

Each practical lab folder is organized to contain the following files wherever applicable:

```text
Lab-Name/
│
├── README.md
├── design.tlv
├── simulation-output.png
└── observations.md
```

- **README.md:** Lab objective, theory and explanation.
- **design.tlv:** TL-Verilog implementation.
- **simulation-output.png:** Makerchip simulation screenshot.
- **observations.md:** Results, observations and conclusion.

---

# Conclusion

The Anurag Institute Chip Design Program provides practical exposure to digital logic design and RISC-V processor implementation using TL-Verilog and Makerchip.

Through RV Day 3, Day 4 and Day 5, this repository documents the progression from basic digital circuits to the implementation of a pipelined RISC-V CPU.

The practical exercises help develop an understanding of hardware architecture, instruction execution, pipeline operations, hazard handling and memory integration.

This repository serves as a record of the concepts learned and practical implementations completed during the program.

---

**Program:** Anurag Institute Chip Design Program – RISC-V

**Design Language:** TL-Verilog

**Simulation Platform:** Makerchip

**Repository:** risc_v_rv_tl_verilog
