# BOOLEAN_FUNCTION_MINIMIZATION

**AIM:**

To implement the given logic function verify its operation in Quartus using Verilog programming.

F1= A’B’C’D’+AC’D’+B’CD’+A’BCD+BC’D 

F2=xy’z+x’y’z+w’xy+wx’y+wxy

**Equipment Required:**

Hardware – PCs, Cyclone II , USB flasher

**Software – Quartus prime**

**Theory**

**Logic Diagram**

**Procedure**

1.	Type the program in Quartus software.

2.	Compile and run the program.

3.	Generate the RTL schematic and save the logic diagram.

4.	Create nodes for inputs and outputs to generate the timing diagram.

5.	For different input combinations generate the timing diagram.


**Program:**

Program to implement the given logic function and to verify its operations in quartus using Verilog programming. 
```
Developed by: NAVASRI.B
RegisterNumber:25006773
```
```
module boolean_function(
   input wire a,
	input wire b,
	input wire c,
	input wire d,
	input wire w,
	input wire x,
	input wire y,
	input wire z,
	output wire f1,
	output wire f2 
);

assign f1=(~a & ~b & ~c & ~d) | ( a & ~c & ~d) | ( ~b & c & ~d ) | (~a & b & c & d ) | (b & ~c & d );
assign f2=(x & ~y & z) | ( ~x & ~y & z) | (~w & x & y ) | (w & ~x & y ) | ( w & x & y );

endmodule 
```
**RTL realization**

<img width="592" height="898" alt="Screenshot 2025-11-22 123604" src="https://github.com/user-attachments/assets/b5e924c9-7bb7-4c0f-b793-0e708cf22260" />

**Timing Diagram**

<img width="1920" height="1140" alt="Screenshot 2025-11-22 132956" src="https://github.com/user-attachments/assets/559e4f39-cb86-4f1c-9403-485f6294a000" />

**Result:**

Thus the given logic functions are implemented using and their operations are verified using Verilog programming.

