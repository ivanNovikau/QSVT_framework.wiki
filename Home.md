# Oracletool
The `oracletool` constructs a quantum circuit from a `.oracle` file.

## Input file 
The input file, `[oracle name].oracle`, is a plain text file. 
Comments are indicated by the `//` symbol. 
It is assumed that a qubit with `id=0` is the least significant one. 
The least significant qubit is placed at the bottom of the quantum circuit, and it is the rightmost qubit in the state vector.

A quantum circuit can have several registers.
The first added register is the most significant, it is placed at the top of the circuit.
The sum of the sizes of all registers defines the total number of qubits in the circuit
(a register size is the number of qubits in it).
