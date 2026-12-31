# Assignment 2: Student-ID-Based Pipelined Arithmetic Using TL-Verilog

## 1. Project Overview

This project implements a personalized pipelined arithmetic circuit using **TL-Verilog in Makerchip**.

The arithmetic operation, pipeline depth and valid-control condition are determined using the Student ID, as specified in Assignment 2.

The design demonstrates:
- Arithmetic computation using TL-Verilog.
- Two-stage pipelining.
- Valid signal propagation.
- Clock-cycle-based data processing.
- Simulation and waveform verification.

## 2. Student ID Details

**Student ID:** `24eg104e18`

**Five-digit sequence used:** `10418`

The last five numeric digits are used as the five-digit sequence for this implementation.

| Digit | Value |
|---|---:|
| d1 | 1 |
| d2 | 0 |
| d3 | 4 |
| d4 | 1 |
| d5 | 8 |

## 3. Operand Calculation

According to the assignment instructions:

- A = First two digits
- B = Middle digit
- C = Last two digits
- D = Sum of all five digits

Calculations:

```text
A = 10 × 1 + 0 = 10

B = 4

C = 10 × 1 + 8 = 18

D = 1 + 0 + 4 + 1 + 8 = 14
```

### Final Operand Values

| Operand | Value |
|---|---:|
| A | 10 |
| B | 4 |
| C | 18 |
| D | 14 |

## 4. Assigned Arithmetic Operation

The last digit is 8.

According to the assignment table, digits 8 and 9 are assigned the operation:

Y=(A+B+C)\ D

Substituting the calculated values:
Y=(10+4+18)\14

Y=32\14

Y=448

**Expected Arithmetic Result: 448**

## 5. Pipeline Depth

The second-last digit of the selected five-digit sequence is 1.

According to the assignment:

| Second-last digit | Pipeline depth |
|---|---|
| 0, 1, 2 | 2 stages |

Therefore, the design uses a **two-stage pipeline**.

### Pipeline Architecture

**Stage 1 – Input Operand Assignment**

The input operands are assigned:

```text
A = 10
B = 4
C = 18
D = 14
```

**Stage 2 – Arithmetic Computation**

First, calculate the sum:

Z=A+B+C

Z=10+4+18=32

Then calculate the final output:

Y=Z\D

Y=32\14 = 448

### Pipeline Flow

```text
       Input Operands
     A=10, B=4, C=18, D=14
              |
              v
    +----------------------+
    | Pipeline Stage 1     |
    | Input Assignment     |
    +----------------------+
              |
              v
    +----------------------+
    | Pipeline Stage 2     |
    | Z = A + B + C        |
    | Y = Z × D            |
    +----------------------+
              |
              v
       Final Output
          Y = 448
```

## 6. Valid-Control Condition

The first digit of the selected five-digit sequence is 1.

According to the assignment, digits 0, 1 and 2 require accepting input data every clock cycle.

Therefore:

```text
valid_in = 1
```

The valid signal is propagated through the pipeline stages to indicate when the output is meaningful.

The output must be considered valid only when:

```text
valid_out = 1
```
<img width="1600" height="797" alt="image" src="https://github.com/user-attachments/assets/d4fdf62f-efe8-49e4-a297-a2b3c2104802" />

## 7. TL-Verilog Source Code

The following code implements the two-stage pipelined arithmetic circuit in Makerchip.

```verilog
//use(m5-1.0)   /// uncomment to use M5 macro library.
\SV

// Macro providing required top-level module definition, random
// stimulus support, and Verilator config.
m5_makerchip_module  // (Expanded in Nav-TLV view.)

\TLV

// Connect SV inputs to TLV pipesignals.
$reset = *reset;

// ROLLNO : 24EG104E18

|calc
    @0
        $A[7:0] = 10 * 1 + 0;
        $B[7:0] = 4;
        $C[7:0] = 10 * 1 + 8;
        $D[7:0] = 1 + 0 + 4 + 1 + 8;
        $valid_in = 1'b1;

    @1
        $Z[7:0] = $A + $B + $C;
        $Y[15:0] = $Z * $D;
        $valid_out = $valid_in;

    //...

// Assert these to end simulation (before the cycle limit).
*passed = *cyc_cnt > 40;
*failed = 1'b0;
\SV
endmodule
```

## 8. Simulation Results

The TL-Verilog design was implemented and simulated using Makerchip.
<img width="1402" height="861" alt="image" src="https://github.com/user-attachments/assets/371fae8b-821f-4ce2-8c0d-343e0b6b8bed" />

The simulation is expected to produce the following values:

| Signal | Expected Value |
|---|---:|
| A | 10 |
| B | 4 |
| C | 18 |
| D | 14 |
| Z | 32 |
| Y | 448 |
| valid_in | 1 |
| valid_out | 1 |

The arithmetic output is 448, and the output is meaningful when `valid_out` is high.

## 9. Waveform Explanation

The Makerchip waveform is used to observe the behaviour of the pipeline signals.
<img width="1398" height="626" alt="image" src="https://github.com/user-attachments/assets/81e74db8-d953-435b-8377-0e90f92c2525" />

The important signals to observe are:

1. Clock and reset signals.
2. Input operands A, B, C and D.
3. Intermediate sum Z.
4. Final output Y.
5. Input valid signal.
6. Output valid signal.

### Theoretical Waveform Behaviour

- Input operands are assigned in the first pipeline stage.
- The operands are available for arithmetic computation in the second stage.
- The intermediate sum is 32.
- The multiplication produces the result 448.
- The valid signal propagates along with the corresponding data.
- The output is meaningful when `valid_out = 1`.

### Actual Simulation Waveform

Insert your Makerchip waveform screenshot here.

`![Makerchip Simulation Waveform](images/assignment2_waveform.png)`

## 10. Justification of Pipeline Partitioning

The arithmetic operation consists of addition followed by multiplication.

Y=(A+B+C)\D

The calculation is divided into two pipeline stages:

- Stage 1 handles input operand assignment.
- Stage 2 performs the arithmetic computation.

This provides a simple two-stage pipelined implementation according to the pipeline depth assigned by the Student ID.

The pipeline structure also allows the design to accept new input data every clock cycle while maintaining valid-signal alignment.

## 11. Conclusion

The student-ID-based pipelined arithmetic circuit was implemented using TL-Verilog in Makerchip.

The assigned operation was:

Y=(A+B+C)\D

The calculated operands were A = 10, B = 4, C = 18 and D = 14.

The design uses a two-stage pipeline and accepts input data every clock cycle.

The expected arithmetic output is:

Y = 448

The project demonstrates arithmetic operations, pipeline implementation and valid-control signal propagation using TL-Verilog.
