# Oracletool
The `oracletool` constructs a quantum circuit from the `.circuit` file.

## Input file 
The input file (its name has to be `[oracle name].oracle`) for the `oracletool` is a plain text file. 
Comments are indicated via the `//` symbol. 
It is assumed that a qubit with `id=0` is the least significant one. 
The least significant qubit is placed at the bottom of the quantum circuit, and it is the most right qubit in the state vector.

A quantum circuit can have several registers.
The first added register is the most significant, it is placed at the top of the circuit.
The sum of the sizes of all registers defines the total number of qubits in the circuit
(a register size is a number of qubits in it).
