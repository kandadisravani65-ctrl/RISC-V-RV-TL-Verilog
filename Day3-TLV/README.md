# RV Day 3 – Digital Logic with TL-Verilog and Makerchip

## Introduction

RV Day 3 focuses on understanding digital logic design using Transaction-Level Verilog (TL-Verilog) and the Makerchip platform. It covers the fundamentals of combinational logic, sequential logic, pipelining, validity and hardware design hierarchy.

The main objective is to understand how digital circuits operate and how hardware designs can be implemented and simulated using TL-Verilog.

---

## 1. RV-D3SK1 – Combinational Logic in TL-Verilog Using Makerchip

### L0 – Welcome

This lesson introduces the digital logic design course and the Makerchip development environment. It provides an overview of TL-Verilog and explains how the platform is used to write, execute and simulate hardware designs.

**Key Learning Points:**
- Introduction to TL-Verilog.
- Understanding the Makerchip platform.
- Introduction to hardware design and simulation.
- Understanding the basic structure of a TL-Verilog program.

### L1 – Introduction to Logic Gates

Logic gates are the fundamental building blocks of digital electronic circuits. They perform logical operations on binary inputs and produce binary outputs.

**Types of Logic Gates:**
- AND Gate – Produces 1 when all inputs are 1.
  <img width="1600" height="1000" alt="image" src="https://github.com/user-attachments/assets/f9ce2a26-b656-4f2e-b976-a4850b7e9cb7" />

- OR Gate – Produces 1 when at least one input is 1.

  <img width="1600" height="1000" alt="image" src="https://github.com/user-attachments/assets/c87d13fc-df50-4fc2-a79e-984a2202c929" />

- NOT Gate – Produces the complement of the input.

   <img width="951" height="250" alt="not" src="https://github.com/user-attachments/assets/dbf34b26-16c3-4746-89d9-b684ffaea867" />

- NAND Gate – Complement of the AND operation.

  <img width="1600" height="1000" alt="image" src="https://github.com/user-attachments/assets/a2dba295-d6f8-4611-8524-84c7b1c453c2" />

- NOR Gate – Complement of the OR operation.

  <img width="1600" height="1000" alt="image" src="https://github.com/user-attachments/assets/f44905ce-dd7d-4bdb-8f92-611a371a20b7" />

- XOR Gate – Produces 1 when the inputs are different.

  <img width="1600" height="1000" alt="image" src="https://github.com/user-attachments/assets/9d019135-e039-4684-b3c9-8ae0758c5089" />

- XNOR Gate – Produces 1 when the inputs are equal.

  <img width="1600" height="940" alt="image" src="https://github.com/user-attachments/assets/a0751ce4-fe69-410a-bd1b-6abbccc41f61" />


**Key Learning Points:**
- Understanding binary values 0 and 1.
- Learning the operation of different logic gates.
- Understanding truth tables.
- Implementing basic logic operations using TL-Verilog.

### L2 – Basic MUX Implementation and Introduction to Makerchip

A Multiplexer (MUX) is a combinational circuit that selects one input from multiple inputs based on a selection signal.

A 2:1 multiplexer consists of two data inputs, one select input and one output.

**Key Learning Points:**
- Understanding the working principle of a multiplexer.
- Learning how select signals control the output.
- Understanding conditional operators.
- Implementing a basic MUX using TL-Verilog.
- Getting familiar with the Makerchip simulation environment.
  <img width="1600" height="1000" alt="image" src="https://github.com/user-attachments/assets/6142be54-3c2e-4de7-9fb2-3c3878c3745c" />


**2:1 MUX Expression:**

`Y = S ? I1 : I0`

Where:
- Y = Output
- S = Select signal
- I1 = First data input
- I0 = Second data input
  <img width="1600" height="1000" alt="image" src="https://github.com/user-attachments/assets/2cc0d80a-0489-4d9f-9191-a9f74f5924e7" />


### L3 – Labs for Combinational Logic

This lesson focuses on practical implementation of combinational logic circuits using TL-Verilog and Makerchip.

It helps in understanding how mathematical and logical expressions can be converted into hardware operations.

**Key Learning Points:**
- Designing combinational circuits.
- Implementing arithmetic operations.
- Understanding signal assignments.
- Performing simulation and observing outputs.
- Verifying the correctness of combinational logic designs.

**Conclusion:** Combinational logic produces outputs based on the current input values without storing previous input information.

---

## 2. RV-D3SK2 – Sequential Logic

### L1 – Introduction to Sequential Logic and Counter Lab

Sequential logic circuits are digital circuits whose outputs depend on current inputs as well as previously stored information.

Unlike combinational circuits, sequential circuits use memory elements to store data.

A counter is a sequential circuit that changes its stored value according to clock cycles.
<img width="1917" height="322" alt="Fibbonacci" src="https://github.com/user-attachments/assets/f02e7969-a4f0-4231-b628-d2263783d798" />


**Key Learning Points:**
- Introduction to sequential logic.
- Understanding clock signals.
- Learning about registers and flip-flops.
- Understanding memory elements.
- Implementing a counter using TL-Verilog.
- Observing counter operation through simulation.

### L2 – Sequential Calculator Lab

This lesson focuses on implementing a calculator using sequential logic concepts.

Sequential computation allows operations to be performed across different clock cycles while storing intermediate values.

**Key Learning Points:**
- Understanding sequential calculations.
- Storing intermediate results.
- Working with clock-cycle-based operations.
- Understanding state and data storage.
- Implementing and simulating a sequential calculator.

**Conclusion:** Sequential logic uses stored information and clock-controlled operations to perform computations over time.

---
<img width="1917" height="910" alt="Pythagoras_Theorem" src="https://github.com/user-attachments/assets/2982aacf-fd2d-46dd-a664-cf5905b532ab" />


## 3. RV-D3SK3 – Pipelined Logic

### L1 – Pipelined Logic and Retiming

Pipelining is a technique in digital design where a computation is divided into multiple stages. Each stage performs a portion of the overall operation.

Retiming involves moving registers across combinational logic while preserving the required sequential behavior.

**Key Learning Points:**
- Introduction to pipelined logic.
- Understanding pipeline stages.
- Learning the concept of retiming.
- Understanding registers between pipeline stages.
- Understanding how pipelining affects circuit performance.

### L2 – Pipeline Logic Advantages and Demo in Platform

This lesson explains the advantages of pipelining and demonstrates pipeline implementation using the Makerchip platform.

Pipelining allows different operations to be processed simultaneously in different stages, improving the throughput of a design.
<img width="1600" height="1000" alt="image" src="https://github.com/user-attachments/assets/74271399-1e23-4933-ac3e-0df0eae2cb25" />

**Key Learning Points:**
- Understanding pipeline advantages.
- Learning about latency and throughput.
- Understanding parallel processing of pipeline stages.
- Observing pipeline behavior through simulation.
- Comparing pipelined and non-pipelined computation.

### L3 – Lab on Error Conditions Within Computation Pipelines

This lesson focuses on understanding error conditions that can occur during computations in a pipeline.

When data moves through multiple stages, errors and exceptional conditions need to be identified and handled correctly.

**Key Learning Points:**
- Understanding errors in computation pipelines.
- Identifying error conditions.
- Understanding how errors affect pipeline operations.
- Handling errors during multi-stage computation.
- Observing error conditions through simulation.

### L4 – Lab on 2-Cycle Calculator

This lesson focuses on implementing a calculator that performs computations across two clock cycles.

The computation is divided into multiple stages, allowing intermediate results to be stored and used in subsequent stages.

**Key Learning Points:**
- Understanding two-cycle computation.
- Dividing calculations into stages.
- Storing intermediate results.
- Understanding data flow between stages.
- Implementing and simulating a two-cycle calculator.

**Conclusion:** Pipelining divides computations into stages to improve throughput and organize complex hardware operations.
<img width="1600" height="1000" alt="image" src="https://github.com/user-attachments/assets/38c0137c-3d48-4e1f-921b-97c2a93ef9b1" />

---

## 4. RV-D3SK4 – Validity

### L1 – Introduction to Validity and Its Advantages

Validity is an important concept in pipelined hardware design. It indicates whether the data being processed in a pipeline stage is meaningful and should be considered for computation.

Validity information helps distinguish useful data from invalid or unused data.

**Key Learning Points:**
- Introduction to validity.
- Understanding valid and invalid data.
- Learning the importance of validity in pipelines.
- Understanding how validity helps control computation.
- Learning the advantages of validity-based design.

### L2 – Lab on Validity and Valid-When Conditions

This lesson introduces validity conditions and explains how they can be used to control when computations are performed.

Valid-when conditions help determine whether particular data or operations should be considered valid.

**Key Learning Points:**
- Understanding validity conditions.
- Learning valid-when concepts.
- Controlling computations using validity.
- Understanding conditional data processing.
- Implementing validity-based logic using TL-Verilog.

### L3 – Lab to Compute Total Distances

This lesson focuses on calculating total distances using TL-Verilog while applying the concepts of validity.

The lab demonstrates how data can be processed and accumulated while considering whether the incoming values are valid.

**Key Learning Points:**
- Understanding distance calculations.
- Performing arithmetic operations.
- Accumulating values.
- Applying validity conditions.
- Implementing and verifying the total distance calculation.

### L4 – Lab on 2-Cycle Calculator with Validity

This lesson combines two-cycle calculator implementation with validity concepts.

It demonstrates how validity information can be used to identify meaningful data as it moves through different computation stages.

**Key Learning Points:**
- Understanding two-cycle computation.
- Combining pipelining with validity.
- Tracking valid data across stages.
- Controlling calculations using validity conditions.
- Simulating a two-cycle calculator with validity.
<img width="1916" height="756" alt="validity_calc" src="https://github.com/user-attachments/assets/338f9558-dea0-443a-b1aa-81e365b88999" />

### L5 – Calculator Single Value Memory Lab

This lesson introduces the concept of single-value memory in hardware design.

Single-value memory is used to store a value that can be accessed and updated during computation.

**Key Learning Points:**
- Understanding single-value storage.
- Learning how data is stored and retrieved.
- Understanding memory updates.
- Applying storage concepts in calculator designs.
- Implementing and simulating a single-value memory lab.

**Conclusion:** Validity helps ensure that only meaningful data is considered during pipeline computation and processing.

---

## 5. RV-D3SK5 – Hierarchy Concept (Bonus)

### L1 – Introduction to Hierarchy Concept

Hardware hierarchy is a design approach in which a complex digital system is divided into smaller and manageable modules.

Each module performs a specific function, and multiple modules can be connected to build a larger system.

**Key Learning Points:**
- Understanding hardware hierarchy.
- Learning modular design.
- Understanding the organization of hardware components.
- Learning module reusability.
- Understanding how complex designs can be divided into smaller blocks.

### L2 – Day 3 Closer

This lesson concludes the RV Day 3 learning module by bringing together the concepts covered throughout the course.

It provides an opportunity to review the fundamentals of combinational logic, sequential logic, pipelining, validity and hierarchy.

**Key Learning Points:**
- Reviewing combinational logic.
- Revising sequential logic.
- Understanding pipelined computation.
- Revising validity concepts.
- Understanding hardware hierarchy.
- Summarizing the practical learning outcomes of Day 3.

---

## Overall Learning Outcomes

After completing RV Day 3, the following concepts and practical skills are covered:

1. Understanding basic digital logic gates and their operations.
2. Implementing multiplexers and combinational circuits.
3. Understanding sequential logic and counter operations.
4. Designing sequential calculators.
5. Understanding pipelining and retiming.
6. Learning about pipeline latency and throughput.
7. Identifying and handling error conditions in computation pipelines.
8. Implementing two-cycle calculator designs.
9. Understanding validity and valid-when conditions.
10. Applying validity in pipelined computations.
11. Implementing distance calculations and single-value memory.
12. Understanding hierarchical hardware design.

## Tools and Technologies Used

- TL-Verilog
- Makerchip IDE
- SystemVerilog
- Digital Logic Design
- Git and GitHub

## Final Conclusion

RV Day 3 provides a foundation in digital hardware design using TL-Verilog and Makerchip. Through theoretical lessons and practical laboratory exercises, it develops an understanding of combinational logic, sequential logic, pipelining, validity and hardware hierarchy.

These concepts help build the knowledge required for designing and understanding more complex digital hardware systems.
