# Full Adder in Verilog

## Description
This project implements a 1-bit Full Adder using Verilog HDL.

### Inputs
- A
- B
- Cin (Carry In)

### Outputs
- Sum
- Cout (Carry Out)

## Logic Equations
Sum  = A ^ B ^ Cin
Cout = (A & B) | (B & Cin) | (A & Cin)

## Files
- full_adder.v      : Full Adder design
- full_adder_tb.v   : Testbench

## Truth Table

| A | B | Cin | Sum | Cout |
|---|---|-----|-----|------|
|0|0|0|0|0|
|0|0|1|1|0|
|0|1|0|1|0|
|0|1|1|0|1|
|1|0|0|1|0|
|1|0|1|0|1|
|1|1|0|0|1|
|1|1|1|1|1|