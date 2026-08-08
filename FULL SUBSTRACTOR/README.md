Full Subtractor using Verilog
 Description

A Full Subtractor is a combinational logic circuit that performs the subtraction of two binary bits along with a borrow input from the previous stage.

It has three inputs and two outputs.

Inputs
A – Minuend
B – Subtrahend
Bin – Borrow input
Outputs
Difference – Difference output
Borrow – Borrow output
 Logic Equations
Difference = A XOR B XOR Bin

Borrow = A'B + A'Bin + BBin

 Truth Table
A	B	Bin	Difference	Borrow
0	0	0	0	0
0	0	1	1	1
0	1	0	1	1
0	1	1	0	1
1	0	0	1	0
1	0	1	0	0
1	1	0	0	0
1	1	1	1	1

 


