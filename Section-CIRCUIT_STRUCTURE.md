Indicate the structure of a particular circuit.
The circuit must have been declared in the `CIRCUITS_DECLARATION` section.
One must have only a single section `CIRCUIT_STRUCTURE` for each declared circuit.
The general structure of the section is the following:

>`[circuit_name]`<br>
`gate [gate_name] [regp for t-qubits] [pars] control [regp for c-qubits] ocontrol [regp for 0-c-qubits] end_gate`<br>
`circuit [subcircuit-name] [subcircuit-position] [flag_output] end_circuit`

Here, `[regp for t-qubits]` is the [register pattern](https://github.com/ivanNovikau/QSVT_framework/wiki/Register-pattern) for target qubits of the gate with the name `[gate_name]`.
`[pars]` are parameters of the gate (such as the rotation angle) if necessary. 
The gate can have control and/or 0-control nodes, these nodes are also indicated via the register pattern.

```
CIRCUIT_STRUCTURE OF              
   gate X v 1                  end_gate   // Pauli X gate at the 1-st (least-significant) qubit of the register v (i.e. at v[0]).
   gate Rz v 4 0.2 control v 1 end_gate   // Rz(0.2) gate at v[2] controlled by v[0].
END_CIRCUIT_STRUCTURE
```

```
CIRCUIT_STRUCTURE OH
   gate H  s 3                   end_gate   // One Hadamard gate at s[0] and one Hadamard gate at s[1].
   gate Ry s 1 2.4 ocontrol s 10 end_gate   // Ry(2.4) at s[0] takes action only if s[1] = 0 and s[3] = 0.
END_CIRCUIT_STRUCTURE
```

Circuit can be described via its subcircuits, where the position of a subcircuit `[subcircuit-name]` is indicated via `[subcircuit-position]`. If `[subcircuit-position]` is `-1`, then the subcircuit qubits are connected to qubits of the circuit `[circuit_name]` in an ascending order starting from the low-priority qubits.
Otherwise, `[subcircuit-position]` is the register pattern within the circuit `[circuit_name]`.
`[subcircuit-position]` indicates bit-array(s) within one or several registers of the circuit `[circuit_name]`, and the subcircuit qubits are connected to the non-zero qubits within these bit-arrays.

By default, the `oracletool` show output states after each subcircuit. To avoid this output, set `[flag_output]` to `0`. The `[flag_output]` can be omitted (in this case, `[flag_output] = 1`).

```
CIRCUITS_DECLARATION
   OF v 3 0
   OH s 4 0
   U 2 v 2 1 s 4 0
END_CIRCUITS_DECLARATION

CIRCUIT_STRUCTURE U
   circuit OF -1          0 end_circuit
   circuit OH 2 s 9 v 3     end_circuit
END_CIRCUIT_STRUCTURE
```

In the example above, 
`circuit OF -1 0 end_circuit` means that the qubits `v[0,1,2]` of the subcircuit `OF` are connected to the qubits `s[0,1,2]` of the circuit `U`.
Moreover, `[flag_output] = 0`.

`circuit OH 2 s 9 v 3 end_circuit`<br>
Here, `2 s 9 v 3` describes the bit-array `|1001>` in the register `s` of the circuit `U` and the bit-array `|11>` in the register `v` of the circuit `U`. 
These bit-arrays are converted into the array `[ v[1], v[0], s[3], s[0] ]`, which means that the qubits `s[0,1]` of the subcircuit `OH` are connected to the qubits `s[0,3]` of the circuit `U`, and `OH: s[2,3]` are connected to `U: v[0,1]`.

`OH: s[0] -> U: s[0]`<br>
`OH: s[1] -> U: s[3]`<br>
`OH: s[2] -> U: v[0]`<br>
`OH: s[3] -> U: v[1]`

Note that, in `circuit OH 2 s 9 v 3 end_circuit`, the registers are indicated starting from the low priority register, compare with the [declaration section](https://github.com/ivanNovikau/QSVT_framework/wiki/Section-CIRCUITS_DECLARATION).

If one wants to create a complex conjugated gate or subcircuit, one should use `igate` and `icircuit`:<br>
`igate    ... end_gate`    <br>
`icircuit ... end_circuit` <br>