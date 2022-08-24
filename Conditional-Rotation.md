This gate describes the `Ry(a)` gate, where the values of the rotation angle `a` depends on the state of conditional qubits.
The general description of this gate is <br>

`gate condR [name] [targ-qs] [cond-qs] (o)control [regp for (0)-c-qubits] end_gate`

`[targ-qs]` are the target qubits. The conditional rotation gate acts only on a single target qubit. 
Therefore, if several target qubits are indicated, then several gates will be created.

`[cond-qs]` are the conditional qubits. The number of all possible states of these qubits is equal to the number of all possible angles for this gate.

Here, `[name]` is the name of the gate. The code reads a profile from the file `[name].condR_profile` to find out the angle values.
More precisely, the file contains `values` normalized to `1`.
The number of the values has to be equal to the number of all possible states of indicated conditional qubits: `N(values) = pow(2, size([cond-qs]))`.
The rotation angles are calculated as `a = 2*arccos(value)`.
If the target qubit is in the zero state `|0>`, then one gets an amplitude equal to `value` in front of the zero state on the target qubit after the action of this conditional rotation gate:

`Ry(a)|0> = value |0> - sin(a)|1>`
 
E.g. assume that one has `2` conditional qubits. In this case, the values are organised in the following way:<br>
`value 0 - |00>` <br>
`value 1 - |01>` etc. <br>