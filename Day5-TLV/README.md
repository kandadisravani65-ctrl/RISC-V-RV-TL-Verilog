# RV Day 5 – Complete Pipelined RISC-V CPU Micro-Architecture

## Introduction

RV Day 5 focuses on implementing a complete pipelined RISC-V CPU using TL-Verilog and the Makerchip platform.

The main objective is to understand how pipelining improves processor performance and how different pipeline hazards can be identified and resolved.

The course covers control flow hazards, read-after-write hazards, pipeline validity, register bypassing, instruction decoding, ALU implementation, load and store operations, data memory integration and jump instructions.

---

## 1. RV-D5SK1 – Pipelining the CPU

### L1 – Introduction to Control Flow Hazard and Read After Write Hazards

Pipeline hazards are situations that prevent the next instruction from executing correctly or efficiently in a pipelined processor.

Two important types of hazards are control flow hazards and read-after-write hazards.

**Control Flow Hazard:**

A control flow hazard occurs when the processor encounters a branch or jump instruction that changes the normal sequence of instruction execution.

The processor may fetch instructions from the wrong address before the branch decision is available.

**Read After Write (RAW) Hazard:**

A RAW hazard occurs when an instruction needs to read a register value that has not yet been written by an earlier instruction.

**Key Learning Points:**
- Understanding pipeline hazards.
- Learning control flow hazards.
- Understanding read-after-write hazards.
- Identifying dependencies between instructions.
- Understanding how hazards affect pipeline execution.
- Learning the importance of hazard handling.

### L2 – Lab to Create 3-Cycle Valid Signals

Pipeline validity signals indicate whether the information present in a pipeline stage represents a valid instruction.

In a three-cycle pipeline, validity information is maintained across the different stages to identify valid instructions as they move through the processor.

**Key Learning Points:**
- Understanding pipeline validity.
- Learning three-cycle pipeline organization.
- Creating validity signals.
- Tracking valid instructions across pipeline stages.
- Understanding valid and invalid pipeline cycles.
- Implementing validity logic using TL-Verilog.

### L3 – Lab to Code 3-Cycle RISC-V to Take Care of Invalid Cycles

This lesson focuses on implementing a three-cycle RISC-V processor while handling invalid pipeline cycles.

Not every pipeline stage contains a valid instruction during every clock cycle. Therefore, the processor must distinguish between valid and invalid instructions to avoid incorrect operations.

**Key Learning Points:**
- Understanding three-cycle RISC-V architecture.
- Handling invalid pipeline cycles.
- Tracking instruction validity.
- Preventing invalid instructions from affecting processor state.
- Understanding pipeline stage behavior.
- Implementing validity-based processor logic.

### L4 – Lab to Modify 3-Cycle RISC-V to Distribute Logic

This lesson focuses on modifying the three-cycle RISC-V processor by distributing logic across different pipeline stages.

Dividing processor operations into multiple stages helps organize the computation and balance the work performed during each cycle.

**Key Learning Points:**
- Understanding logic distribution.
- Organizing processor operations across pipeline stages.
- Understanding stage-based computation.
- Learning how pipeline stages communicate.
- Managing intermediate data.
- Improving the organization of the processor design.

**Conclusion:** This section introduces pipelined CPU design and explains how validity signals and pipeline organization help manage instructions across multiple clock cycles.

---

## 2. RV-D5SK2 – Solutions to Pipeline Hazards

### L1 – Lab for Register File Bypass to Address Rd-After-Wr Hazards

Register file bypassing is a technique used to resolve data dependencies between instructions in a pipeline.

When an instruction requires a register value that is being updated by an earlier instruction, bypassing allows the required result to be forwarded directly from an appropriate pipeline stage instead of waiting for the register file write operation.

This technique helps address read-after-write hazards.

**Key Learning Points:**
- Understanding data dependencies.
- Learning read-after-write hazards.
- Understanding register file bypassing.
- Learning result forwarding.
- Understanding source and destination register comparisons.
- Implementing bypass logic.
- Reducing unnecessary pipeline stalls.

### L2 – Lab for Branches to Correct the Branch Target Path

Branch instructions change the normal flow of instruction execution by selecting a different instruction address based on a condition.

In a pipelined processor, branch decisions must be handled carefully to ensure that the correct instruction path is followed.

This lesson focuses on correcting the branch target path.

**Key Learning Points:**
- Understanding branch instructions.
- Learning branch target address calculation.
- Understanding control flow hazards.
- Selecting the correct next instruction address.
- Managing incorrect instruction paths.
- Implementing branch target correction logic.

### L3 – Lab to Complete Instruction Decode Except Fence, Ecall, Ebreak

Instruction decoding identifies the operation represented by an instruction and extracts the information required for execution.

This lesson focuses on completing instruction decoding for the supported RISC-V instructions, excluding FENCE, ECALL and EBREAK.

**Key Learning Points:**
- Understanding RISC-V instruction decoding.
- Identifying instruction types.
- Decoding opcode and function fields.
- Extracting source and destination register information.
- Understanding immediate values.
- Generating appropriate control information.
- Completing instruction decode logic for the supported instructions.

### L4 – Lab to Code Complete ALU

The Arithmetic Logic Unit (ALU) performs the arithmetic and logical operations required by the processor.

A complete ALU must support the operations needed by the implemented RISC-V instruction set.

These operations include arithmetic, logical operations, comparisons and shift operations, depending on the supported instruction set.

**Key Learning Points:**
- Understanding ALU architecture.
- Implementing arithmetic operations.
- Implementing logical operations.
- Understanding comparison operations.
- Learning shift operations.
- Selecting ALU operations based on decoded instructions.
- Verifying ALU functionality.

**Conclusion:** This section focuses on resolving pipeline hazards using register bypassing and branch correction while completing instruction decoding and ALU functionality.

---

## 3. RV-D5SK3 – Load/Store Instructions and Completing RISC-V CPU

### L1 – Introduction to Load Store Instructions and Lab to Redirect Loads

Load and store instructions are used to transfer data between the processor's registers and memory.

Load instructions retrieve data from memory and transfer it into a destination register.

Store instructions transfer data from a register into memory.

This lesson introduces load and store operations and focuses on redirecting load-related data through the processor pipeline.

**Key Learning Points:**
- Understanding load instructions.
- Understanding store instructions.
- Learning memory access operations.
- Understanding load data flow.
- Learning how load operations interact with pipeline stages.
- Implementing load redirection logic.

### L2 – Lab to Load Data from Memory to Register File

This lesson focuses on transferring data from memory into the processor's register file using load instructions.

The processor calculates the memory address, retrieves the required data and writes the loaded value into the destination register.

**Key Learning Points:**
- Understanding memory read operations.
- Calculating memory addresses.
- Retrieving data from memory.
- Understanding destination register selection.
- Writing loaded data into the register file.
- Implementing load data transfer logic.
- Verifying load instruction functionality.

### L3 – Lab to Instantiate Data Memory to the CPU

Data memory is an important component of a processor used to store and retrieve program data.

This lesson focuses on integrating or instantiating data memory within the RISC-V CPU design.

The processor uses data memory to support load and store instructions.

**Key Learning Points:**
- Understanding data memory.
- Learning memory organization.
- Understanding memory read and write operations.
- Instantiating data memory in the CPU.
- Connecting processor signals to memory.
- Understanding the interaction between CPU and data memory.

### L4 – Lab to Add Stores and Loads to the Test Program

This lesson focuses on adding load and store instructions to the processor's test program.

The test program helps verify whether the processor can correctly transfer data between memory and registers.

**Key Learning Points:**
- Understanding load and store instruction testing.
- Adding memory access instructions to a test program.
- Verifying memory read operations.
- Verifying memory write operations.
- Checking register and memory values.
- Observing processor behavior through simulation.

### L5 – Lab to Add Control Logic for Jump Instructions

Jump instructions are used to change the normal sequence of program execution by transferring control to another instruction address.

This lesson focuses on implementing the control logic required to support jump instructions in the RISC-V processor.

**Key Learning Points:**
- Understanding jump instructions.
- Learning jump target address calculation.
- Understanding program flow changes.
- Updating the Program Counter.
- Understanding jump-related control signals.
- Integrating jump logic into the processor.
- Verifying jump instruction functionality.

**Key Learning Points:**
- Reviewing pipelined CPU architecture.
- Understanding control flow hazards.
- Revising register file bypassing.
- Reviewing instruction decoding and ALU operations.
- Understanding load and store instructions.
- Understanding data memory integration.
- Reviewing jump instruction implementation.
- Understanding the complete processor design.

**Conclusion:** This section completes the major components of the pipelined RISC-V CPU and demonstrates how different processor functionalities work together.

---

## Overall Learning Outcomes

After completing RV Day 5, the following concepts and practical skills are covered:

1. Understanding pipelined RISC-V CPU architecture.
2. Identifying control flow hazards.
3. Understanding read-after-write hazards.
4. Implementing pipeline validity signals.
5. Handling invalid pipeline cycles.
6. Distributing processor logic across pipeline stages.
7. Understanding register file bypassing.
8. Resolving data dependencies.
9. Correcting branch target paths.
10. Completing RISC-V instruction decoding.
11. Implementing ALU operations.
12. Understanding load and store instructions.
13. Loading data from memory into the register file.
14. Integrating data memory into the CPU.
15. Testing load and store operations.
16. Implementing jump instruction control logic.
17. Understanding the complete pipelined RISC-V processor.

## Tools and Technologies Used

- TL-Verilog
- Makerchip IDE
- SystemVerilog
- RISC-V Instruction Set Architecture
- Digital Logic Design
- Pipelined CPU Architecture
- Git and GitHub

## Final Conclusion

RV Day 5 provides practical knowledge of implementing a complete pipelined RISC-V CPU. It covers pipeline hazards, validity signals, register file bypassing, instruction decoding, ALU operations, memory access and jump instructions.

Through these practical laboratory exercises, the understanding of processor architecture and pipelined hardware implementation is developed.

The concepts learned throughout the RISC-V chip design program provide a foundation for understanding processor design and hardware implementation.
