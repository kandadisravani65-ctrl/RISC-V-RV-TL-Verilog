# RV Day 4 – Basic RISC-V CPU Micro-Architecture

## Introduction

RV Day 4 focuses on understanding and implementing the basic micro-architecture of a RISC-V CPU using TL-Verilog and the Makerchip platform.

The main objective is to understand how a processor fetches instructions, decodes them, performs operations and controls the flow of data through different hardware components.

The day covers single-cycle RISC-V CPU architecture, instruction fetch and decode, register file operations, ALU operations and branch instruction implementation.

---

## 1. RV-D4SK1 – Introduction to Simple RISC-V Micro-Architecture

### L1 – Micro-Architecture of Single-Cycle RISC-V CPU

A single-cycle RISC-V CPU is a processor design in which each instruction completes its execution within one clock cycle.

The micro-architecture describes the internal organization and operation of different hardware components required to execute instructions.

The major components include:
- Program Counter (PC)
- Instruction Memory
- Instruction Decoder
- Register File
- Arithmetic Logic Unit (ALU)
- Control Logic
- Data Memory
- Multiplexers

**Key Learning Points:**
- Understanding RISC-V processor architecture.
- Introduction to single-cycle CPU design.
- Understanding the role of the Program Counter.
- Learning how instructions are fetched and decoded.
- Understanding the function of the register file.
- Learning the role of the ALU.
- Understanding the data flow between processor components.

### L2 – Starting Point Code for RISC-V Labs Part 1

This lesson introduces the initial code structure used for implementing the RISC-V processor through practical laboratory exercises.

The starting-point code provides the basic framework required to develop and extend the processor design.

**Key Learning Points:**
- Understanding the initial RISC-V lab code.
- Learning the structure of TL-Verilog programs.
- Understanding predefined signals and variables.
- Identifying the different sections of processor implementation.
- Preparing the design environment for further development.

### L3 – Starting Point Code for RISC-V Labs Part 2

This lesson continues the introduction to the starting-point code and prepares the design for implementing additional processor functionalities.

It helps in understanding how the existing code can be extended to develop different parts of the RISC-V CPU.

**Key Learning Points:**
- Understanding the continuation of the starting-point code.
- Identifying processor-related signals.
- Understanding the organization of hardware logic.
- Learning how different components are connected.
- Preparing the code for instruction fetch and decode implementation.

**Conclusion:** This section introduces the basic architecture of a single-cycle RISC-V processor and establishes the code framework required for further implementation.

---

## 2. RV-D4SK2 – Fetch and Decode

### L1 – Implementation Plan and Lab for PC

The Program Counter (PC) is an important component of a processor that stores the address of the current instruction.

It determines which instruction should be fetched from instruction memory.

In a basic sequential execution flow, the PC is generally updated to point to the next instruction. Branch and jump instructions can change the normal sequence.

**Key Learning Points:**
- Understanding the function of the Program Counter.
- Learning how instruction addresses are maintained.
- Understanding PC update operations.
- Learning sequential instruction execution.
- Implementing PC logic using TL-Verilog.
- Understanding the relationship between PC and instruction memory.

### L2 – Lab for Instruction Fetch Logic

Instruction fetching is the process of retrieving an instruction from instruction memory using the address provided by the Program Counter.

The fetched instruction is then passed to the decoding stage for further processing.

**Key Learning Points:**
- Understanding instruction fetching.
- Learning the relationship between PC and instruction memory.
- Retrieving instructions using memory addresses.
- Understanding instruction data flow.
- Implementing instruction fetch logic.
- Observing instruction fetching through simulation.

### L3 – Lab for RV Instruction Types: R, I, S, B, J and U Decode Logic

RISC-V instructions are classified into different formats based on their operation and the arrangement of instruction fields.

The main instruction formats are R-type, I-type, S-type, B-type, U-type and J-type.

**Instruction Types:**

- R-Type: Used for register-to-register arithmetic and logical operations.
- I-Type: Used for immediate arithmetic operations and certain load instructions.
- S-Type: Used for store instructions.
- B-Type: Used for conditional branch instructions.
- U-Type: Used for instructions containing upper immediate values.
- J-Type: Used for jump instructions.

**Key Learning Points:**
- Understanding different RISC-V instruction formats.
- Learning the structure of instruction fields.
- Understanding opcode and register fields.
- Identifying immediate fields.
- Understanding the purpose of each instruction type.
- Implementing instruction-type decoding logic.

### L4 – Lab for Instruction Immediate Decode Logic for RV-ISBUJ

Immediate values are constant values encoded directly within an instruction.

Different RISC-V instruction formats arrange immediate fields differently. Therefore, the immediate value must be extracted and reconstructed according to the instruction format.

**Key Learning Points:**
- Understanding immediate values.
- Learning immediate field extraction.
- Understanding immediate decoding for I-type instructions.
- Understanding immediate decoding for S-type instructions.
- Understanding immediate decoding for B-type instructions.
- Understanding immediate decoding for U-type instructions.
- Understanding immediate decoding for J-type instructions.
- Learning sign extension and immediate reconstruction.

### L5 – Lab to Decode Other Fields of Instructions for RV-ISBUJ

RISC-V instructions contain several fields that identify the operation, source registers, destination registers and other control information.

This lesson focuses on extracting the remaining instruction fields required for processor operation.

**Key Learning Points:**
- Understanding instruction field organization.
- Extracting opcode information.
- Decoding destination register fields.
- Decoding source register fields.
- Understanding function fields such as funct3 and funct7.
- Identifying the information required for instruction execution.

### L6 – Lab to Decode Instruction Field Based on Instruction Type RV-ISBUJ

Different RISC-V instruction formats use their fields for different purposes.

This lesson focuses on decoding instruction fields based on the identified instruction type.

The decoder interprets the instruction format and extracts the relevant information required for further processing.

**Key Learning Points:**
- Understanding instruction-dependent field decoding.
- Identifying instruction formats.
- Extracting relevant fields based on instruction type.
- Understanding the relationship between opcode and instruction format.
- Organizing decoded information.
- Preparing instruction information for execution.

### L7 – Lab to Decode Individual Instruction

After understanding instruction formats and their fields, individual RISC-V instructions can be decoded to identify their specific operations.

The decoder determines what operation the processor needs to perform and identifies the required operands and control information.

**Key Learning Points:**
- Understanding individual instruction decoding.
- Identifying the operation represented by an instruction.
- Extracting source and destination register information.
- Understanding instruction-specific immediate values.
- Generating decoded information for execution.
- Verifying instruction decoding through simulation.

**Conclusion:** This section explains how the processor maintains instruction addresses, fetches instructions and decodes different RISC-V instruction formats into meaningful control and data information.

---

## 3. RV-D4SK3 – RISC-V Control Logic

### L1 – Lab for Register File Read Part 1 (Use Updated Shell Code)

A register file is a collection of registers inside a processor used to store operands and intermediate results.

Register file read operations allow the processor to obtain the values stored in the source registers specified by an instruction.

This lesson introduces the first part of register file read implementation using the updated shell code.

**Key Learning Points:**
- Understanding the register file.
- Learning the purpose of source registers.
- Understanding register addressing.
- Reading register values.
- Understanding the relationship between instruction decoding and register file access.
- Implementing the first part of register file read logic.

### L2 – Lab for Register File Read Part 2

This lesson continues the implementation of register file read operations.

The processor needs to obtain the appropriate operand values from the register file before performing arithmetic, logical or other operations.

**Key Learning Points:**
- Understanding register file read operations.
- Reading values from source registers.
- Understanding multiple register read operations.
- Connecting decoded register addresses to register file outputs.
- Completing register file read implementation.
- Verifying register read functionality through simulation.

### L3 – Lab for ALU Operations for ADD/ADDI

The Arithmetic Logic Unit (ALU) performs arithmetic and logical operations required by the processor.

ADD performs addition using two register operands, whereas ADDI performs addition using a register operand and an immediate value.

**Key Learning Points:**
- Understanding the function of the ALU.
- Learning register-based addition.
- Understanding immediate-based addition.
- Differentiating ADD and ADDI instructions.
- Selecting appropriate ALU operands.
- Implementing arithmetic operations.
- Verifying ALU results through simulation.

**ADD Operation:**

`rd = rs1 + rs2`

**ADDI Operation:**

`rd = rs1 + imm`

Where:
- rd = Destination register.
- rs1 = First source register.
- rs2 = Second source register.
- imm = Immediate value.

### L4 – Lab for Register File Writes

Register file write operations are used to store the results of processor computations into the destination register.

After an instruction is executed, the result may be written back into the register file for use by subsequent instructions.

**Key Learning Points:**
- Understanding register write operations.
- Learning destination register selection.
- Understanding write data.
- Learning write-enable control.
- Understanding the relationship between ALU results and register file updates.
- Implementing register file write logic.

### L5 – Concept of Array and Register File Details

An array is a collection of elements stored and accessed using an index.

In processor design, arrays can be used to represent a register file containing multiple registers.

This lesson introduces array concepts and explains their application in register file implementation.

**Key Learning Points:**
- Understanding arrays in hardware design.
- Learning indexed data access.
- Understanding register file organization.
- Learning how registers are represented using arrays.
- Understanding register read and write operations.
- Understanding storage organization in processor architecture.

### L6 – Lab for Implementing Branch Instructions

Branch instructions are used to change the normal sequential flow of program execution based on specific conditions.

A branch instruction compares operands and determines whether the processor should continue with the next instruction or jump to a different instruction address.

**Key Learning Points:**
- Understanding conditional branch instructions.
- Learning branch decision logic.
- Understanding operand comparison.
- Understanding branch conditions.
- Learning how branch decisions affect the Program Counter.
- Implementing branch instruction logic.

### L7 – Lab for Completing Branch Instruction Implementation

This lesson continues the branch instruction implementation and focuses on completing the required branch-related processor logic.

The processor must correctly evaluate the branch condition and determine the appropriate next instruction address.

**Key Learning Points:**
- Completing branch instruction logic.
- Understanding branch condition evaluation.
- Connecting comparison results to control logic.
- Understanding branch target address selection.
- Updating the Program Counter based on branch decisions.
- Verifying branch instruction functionality through simulation.

### L8 – Lab to Create Simple Testbench

A testbench is a verification environment used to test a hardware design by providing input signals and checking the resulting outputs.

It helps verify whether the implemented processor components behave as expected.

**Key Learning Points:**
- Understanding the purpose of a testbench.
- Learning how to provide test inputs.
- Understanding expected and actual outputs.
- Verifying processor operations.
- Identifying implementation errors.
- Observing simulation results.
- Testing the functionality of the implemented RISC-V processor.

**Conclusion:** This section focuses on implementing processor control operations, including register file access, ALU operations, register writes and branch instructions. It also introduces testbench-based verification.

---

## Overall Learning Outcomes

After completing RV Day 4, the following concepts and practical skills are covered:

1. Understanding the micro-architecture of a single-cycle RISC-V CPU.
2. Learning the function of major processor components.
3. Understanding the role of the Program Counter.
4. Implementing instruction fetch logic.
5. Understanding RISC-V instruction formats.
6. Decoding instruction fields and immediate values.
7. Understanding individual instruction decoding.
8. Implementing register file read operations.
9. Understanding ALU operations for ADD and ADDI.
10. Implementing register file write operations.
11. Understanding arrays and register file organization.
12. Implementing conditional branch instructions.
13. Understanding branch decisions and PC updates.
14. Creating a simple testbench for hardware verification.

## Tools and Technologies Used

- TL-Verilog
- Makerchip IDE
- SystemVerilog
- RISC-V Instruction Set Architecture
- Digital Logic Design
- Git and GitHub

## Final Conclusion

RV Day 4 provides practical knowledge of basic RISC-V CPU micro-architecture. It explains how a processor fetches and decodes instructions, accesses registers, performs ALU operations and controls program execution using branch instructions.

Through the practical laboratory exercises, the concepts of processor architecture and hardware implementation become easier to understand.

The lessons also introduce hardware verification through a simple testbench, helping to check the correctness of the implemented processor design.
