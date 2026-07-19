# RISC-V Processor  

## 1 Overall Goal
Implementation of a processor architecture design based on the RISC-V ISA using Verilog.

## 2 Compile and Run
To compile all sources using iverilog (pipelined/sequential):

```
cd <pipelined/sequential>
iverilog main.v tb.v src/*.v
vvp a.out
```

Visualize the generated dumpfile using gtkwave:

```
gtkwave out.vcd
```

## 3 Specifications  
The required specifications in the processor design are as follows:

- A bare minimum processor architecture must implement a sequential design.
- A pipelined processor architecture implementation with a 5-stage pipeline, which includes support for eliminating pipeline hazards.

### Important points to notice:  
- Both the above implementations must execute the following instructions from RISC-V ISA: `add`, `sub`, `and`, `or`, `ld`, `sd`, and `beq`.

## 4 Design Approach  
The design approach should be modular, i.e., each stage has to be coded as a separate module and tested independently in order to help the integration without too many issues. Prefer structural and synthesizable code.