This section indicates circuit names and circuit registers:<br>
`[circuit_name_1] [n-registers] [reg-1] [n-qubits-in-reg-1] [flag-ancilla] [reg-2] [n-qubits-in-reg-2] [flag-ancilla]` ...<br>
`[circuit_name_2] [n-registers] [reg-1] [n-qubits-in-reg-1] [flag-ancilla] [reg-2] [n-qubits-in-reg-2] [flag-ancilla]` ...<br>
...

`[flag-ancilla]`: if **true**, then the corresponding register is considered as an ancilla register (necessary for the Quantum Signal Processing framework).
The input file must have only a single section `CIRCUITS_DECLARATION`.

```
CIRCUITS_DECLARATION 
   OF v 3 0         // circuit OF has 1 register with the name v and 3 qubits.
   OH s 4 0         // circuit OH has 1 register with the name s and 4 qubits.
   U 2 v 2 1 s 4 0  // circuit U has 2 registers: v (ancilla register) with 2 qubits and s with 4 qubits.
END_CIRCUITS_DECLARATION
```