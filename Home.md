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

## Register pattern
Description of the initial state, of a gate position or of control node location is defined via the same pattern.
One indicates the number of registers to consider, the register name and an integer, which is converted in a bit array:<br>
`[n-regs] [name-reg-1] [int-1] [name-reg-2] [int-2]`...

If one needs only one register, one can omit the number of registers:<br>
`[name-reg] [int]`

For example, if one has declared two registers `v` and `s` with 3 and 4 qubits correspondingly, then the following pattern<br>
`2 v 2 s 10`<br>
means that one considers the bit array `|010>` in the register `v`, and the bit array `|1010>` in the register `s`.

One can also have a negative integer. If the register `s` has 4 qubits, then `s -1` means `(2^4 - 1)` that corresponds to the bit-array `|1111>`.
Correspondingly, `s -2` means `(2^4 - 2)`, which is `|1110>`.

## Section CONSTANTS
One can use predefined constants throughout the input file.
These constants are specified in the section `CONSTANTS`:

>EXAMPLE:       <br>
`CONSTANTS`     <br>
`nv 4`          <br>
`par 1.2`       <br>
`END_CONSTANTS` <br>

Here, one defines two constants: `nv = 4` and `par = 1.2`.
Later, in the text of the input file, one should use the angle brackets e.g. `<nv>` to address the constant `nv`.
One can use constants to indicate e.g. a parameter of a rotation gate or a number of qubits in a register.
**However, one cannot use a constant to specify the number of registers in the register pattern.**


## Section CIRCUITS_DECLARATION
This section indicates circuit names and circuit registers:<br>
`[circuit_name_1] [n-registers] [reg-1] [n-qubits-in-reg-1] [flag-ancilla] [reg-2] [n-qubits-in-reg-2] [flag-ancilla]` ...<br>
`[circuit_name_2] [n-registers] [reg-1] [n-qubits-in-reg-1] [flag-ancilla] [reg-2] [n-qubits-in-reg-2] [flag-ancilla]` ...<br>
...

`[flag-ancilla]`: if **true**, then the corresponding register is considered as an ancilla register (necessary for the Quantum Signal Processing framework).
The input file must have only a single section `CIRCUITS_DECLARATION`.

>EXAMPLE:<br>
`CIRCUITS_DECLARATION` <br>
`OF v 3 0`    &nbsp; &nbsp; &nbsp;**//-> circuit OF has 1 register with the name v and 3 qubits.**<br>
`OH s 4 0`    &nbsp; &nbsp; &nbsp;**//-> circuit OH has 1 register with the name s and 4 qubits.**<br>
`U 2 v 2 1 s 4 0` &nbsp; &nbsp; &nbsp;**//-> circuit U has 2 registers: v (ancilla register) with 2 qubits and s with 4 qubits.**<br>
`END_CIRCUITS_DECLARATION`<br>

## Section INPUT_STATES
Indicate a circuit to compute (since several circuits can be defined) and its initial states.
If several initial states are indicated, the `oracletool` will calculate output states for each of these input states. 
The input file must have only a single section `INPUT_STATES`.
Taking into account the previously declared circuit `U`, one can consider the following example:

>EXAMPLE:<br>
`INPUT_STATES`<br>
`U`  &nbsp; &nbsp; &nbsp;**//-> the circuit `U` is to be analysed.**<br>
`STATE 2 v 1 s 7`  &nbsp; &nbsp; &nbsp;**//-> Set the register `v` to `|01>`, and `s` to `|0111>`.**<br>
`STATE s 14`  &nbsp; &nbsp; &nbsp;**//-> Set the register `s` to `|1110>`.**<br>
`STATE 0`  &nbsp; &nbsp; &nbsp;**//-> Zero state: set `v` to `|00>`, and `s` to `|0000>`.**<br>
`END_INPUT_STATES` <br>

Here, one has three initial states. The `oracletool` will calculate output states from `U` for each of these initial states.

The oracle can also read the initial state from the .init_state file if the keyword `INIT_FILE` is written:

>EXAMPLE:<br>
`INPUT_STATES`<br>
`INIT_FILE`   <br>
`END_INPUT_STATES` <br>


## Section CIRCUIT_STRUCTURE
Indicate the structure of a particular circuit.
The circuit must have been declared in the `CIRCUITS_DECLARATION` section.
One must have only a single section `CIRCUIT_STRUCTURE` for each declared circuit.
The general structure of the section is the following:

>`[circuit_name]`<br>
`gate [gate_name] [regp for t-qubits] [pars] control [regp for c-qubits] ocontrol [regp for 0-c-qubits] end_gate`<br>
`circuit [subcircuit-name] [subcircuit-position] [flag_output] end_circuit`

Here, `[regp for t-qubits]` is the register pattern (mentioned above) for target qubits of the gate with the name `[gate_name]`.
`[pars]` are parameters of the gate (such as the rotation angle) if necessary. 
The gate can have control and/or 0-control nodes, these nodes are also indicated via the register pattern.

> EXAMPLE:                             <br>
`CIRCUIT_STRUCTURE OF`               <br>
`gate X v 1 end_gate` **// Pauli `X` gate at the first (least-significant) qubit of the register `v`.**<br>
`gate Rz v 4 0.2 control v 1 end_gate` **// `Rz(0.2)` gate at the THIRD qubit of the register `v` controlled by the first qubit of the same register.**<br>
`END_CIRCUIT_STRUCTURE`                <br>

> EXAMPLE:                               <br>
`CIRCUIT_STRUCTURE OH` <br>
`gate H s 3      end_gate`**// Two Hadamard gates at the first and second qubits of the register `s`.**<br>
`gate Ry s 1 2.4 ocontrol s 10 end_gate`**// `Ry(2.4)` at `s[0]` takes action only if `s[1] = 0` and `s[3] = 0`.**<br>
`END_CIRCUIT_STRUCTURE`                  <br>

A circuit can be described via its subcircuits, where the position of a subcircuit `[subcircuit-name]` is indicated via `[subcircuit-position]`. If `[subcircuit-position]` is `-1`, then the subcircuit qubits are connected to qubits of the circuit `[circuit_name]` in an ascending order starting from the low-priority qubits.
Otherwise, `[subcircuit-position]` is the register pattern within the circuit `[circuit_name]`.
`[subcircuit-position]` indicates bit-array(s) within one or several registers of the circuit `[circuit_name]`, and the subcircuit qubits are connected to the non-zero qubits within these bit-arrays.

By default, the `oracletool` show output states after each subcircuit. To avoid this output, set `[flag_output]` to `0`. The `[flag_output]` can be omitted (in this case, `[flag_output] = 1`).

> EXAMPLE:                               <br>
`CIRCUITS_DECLARATION` <br>
`OF v 3 0`   <br>
`OH s 4 0`   <br>
`U 2 v 2 1 s 4 0` <br>
`END_CIRCUITS_DECLARATION`<br>
`\\----------------------------------`<br>
`CIRCUIT_STRUCTURE U`                    <br>
`circuit OF -1          0 end_circuit`   <br>
`circuit OH 2 s 9 v 3     end_circuit`   <br>
`END_CIRCUIT_STRUCTURE`                  <br>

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

Note that, in `circuit OH 2 s 9 v 3 end_circuit`, the registers are indicated starting from the low priority register (compare with the declaration section).

If one wants to create a complex conjugated gate or subcircuit, one should use `igate` and `icircuit`:<br>
`igate    ... end_gate`    <br>
`icircuit ... end_circuit` <br>


## Condition nodes
A standard way to specify condition nodes of a gate or of a subcircuit is to use the keywords `control` and `ocontrol`.
The first one indicates the conditioning on a qubit `= 1`, while the latter is the conditioning on a qubit `= 0`. 

> EXAMPLE:  <br>
`gate X  v 2     control 2 v 1 s 2                           end_gate` <br>
`gate Z  v 2     control v 1       ocontrol s 3              end_gate` <br>
`gate Rz v 2 0.4 control v 1       ocontrol s 3 ocontrol s 4 end_gate` <br>
`gate H  v 3     control s 3                                 end_gate` <br>

In the above example, the gate `X` inverts the qubit `v[1]` if `v[0] = 1` and `s[1] = 1`.
The gate `Z` acts on the qubit `v[1]` if `v[0] = 1` and `s[0] = s[1] = 0`.
The gate `Rz(0.4)` acts on `v[1]` if `v[0] = 1`, `s[0,1]=0`, `s[2]=0`.
Finally, according to the example above, one has one Hadamard gate on `v[0]` and one on `v[1]`, and each of these Hadamard gates is controlled by **both** `s[0]=1` and `s[1]=1`.

For standard single-target gates such as `X`, `H` or `Ry` (but not `swap`, `adder1` or `condR`), one can indicate iterative control nodes by using keywords `control_it` and `ocontrol_it`.

> EXAMPLE:  <br>
`gate X  v 3  control_it s 3 end_gate` <br>
`gate H  v 3  control_it s 3 ocontrol s 12 end_gate` <br>

In the example above, one has one `X` gate on `v[0]` and one `X` gate on `v[1]`. 
The first `X` gate is controlled by `s[0]=1`, while the second `X` gate is controlled by `s[1]=1`.
One also has two Hadamard gates: one on `v[0]` and one on `v[1]`.
`H(v[0])` is controlled by both `s[0]=1` and `s[2]=0`, while `H(v[1])` is controlled by both `s[1]=1` and `s[3]=0`.



## Conditional Rotation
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

## Gates
### Adder by one
Add one to an integer written in the current qubit state:<br>
`gate adder1 [target_qubits] [control] end_gate`<br>
where `[target_qubits]` is a set of qubits which common state will be increased by one after the action of the gate: e.g. `|0101>` becomes `|0110>`.
`[target_qubits]` are expressed as the register pattern.

### Subtractor by one
The same as the adder, but it decreases by one an integer written in the quantum state:<br>
`gate subtractor1 [target_qubits] [control] end_gate`

### Adder
`gate adder [target_qubits_v1] [target_qubits_v2] [target_qubits_c] [control] end_gate` <br>
Add the variable `v1` encoded within the register `target_qubits_v1` to the variable `v2` (which is encoded in `target_qubits_v2`).
The sum `v1 + v2` is written to the qubits `[target_qubits_c[0], target_qubits_v2[:]]`, where the qubit `target_qubits_c[0]` stores the most significant bit of the sum.<br>
The three target registers must be of the same size.<br>
The register `target_qubits_c` must be initialized in the zero state. 
The qubits of the register store the carry bits during the addition.
The qubits `target_qubits_c[1:]` are returned in the zero state.

### Swap
Swap (exchange) states between two sets of qubits:<br>
`gate swap [qubit_set_1] [qubit_set_2] [control] end_gate`

### Rc gate
`Rc(az, ay) = Ry(ay).Rz(az)` can be used to encode a complex value `cos(ay/2)*exp(-i*az/2)`.

`gate Rc [target_qubits] [az] [ay] [control] end_gate`

### Quantum Fourier Transform

`gate Fourier [target_qubits] [control] end_gate`

Here, `[target_qubits]` are the qubits where the QFT circuit will be placed.

### Phase Estimation

`gate PE [target_qubits_of_A] [circuit_name_of_A] [circuit_name_of_INIT] [target_qubits_of_y] [control]`

The Phase Estimation (PE) operator calculates an eigenphase of an operator `A` and writes this phase down to the set of qubits `reg-y` in a form of an integer `y`. 
The eigenstate corresponding to the eigenphase of interest is prepared by the operator `INIT`.
Then, the eigenphase can be calculated as 

`eigenphase = 2*pi*y/2^ny,`

where `ny` is the number of qubits in the set `reg-y`.

`[target_qubits_of_A]` are the target qubits (written in the form of the register pattern), where the operator `A` seats.

`[circuit_name_of_A]` is the name of the circuit that describes the action of the operator `A`.

`[circuit_name_of_INIT]` is the name of the circuit that describes the action of the operator `INIT`.

`[target_qubits_of_y]` are the qubits, where the integer `y` is written to (set of qubits `reg-y`).

The circuits `[circuit_name_of_A]` and `[circuit_name_of_INIT]` must be declared in the same `.oracle` file, and their structure must be described BEFORE the creation of the phase estimation gate.

Make sure that the number of qubits in `[target_qubits_of_A]` corresponds to the number of qubits in `[circuit_name_of_A]` (as well as in `[circuit_name_of_INIT]`).



