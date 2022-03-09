# QPlasma Wiki: oracletool
The `oracletool` allows to describe a circuit in a text file.
It can draw the circuit (using the qiskit toolkit), calculate output states (using the QuEST c++ library) at different points of a circuit and for several input states.
To launch the oracletool:<br>
`python3 [path_to_oracletool.py]/oracletool.py [project_name] [path_to_c_exe]/oracletool  
        [working_directory_where_an_input_file_is] [n_mpi_processors]`<br>
Here, the project name defines the name of an input file.<br>
For example, you can do it from the QPlasma folder as: <br>
`python3 ./pylib/oracletool.py [project_name] ./oracletool/buildcpu/oracletool  
        [working_directory_where_an_input_file_is] [n_mpi_processors]`

If you create a local python environment in the folder `QPlasma` and install all necessary python modules, where you need at least `qiskit` and `matplotlib` modules:<br>
`virtualenv [qplasma-env]` <br>
`source [qplasma-env]/bin/activate` <br>
`pip install --upgrade pip` <br>
`pip install numpy matplotlib scipy qiskit`

In this case, before launching the `oracletool`, you have to activate the local environment:
`source [qplasma-env]/bin/activate`

REMARK: the code was tested only on Ubuntu 18.04.

## Input file 
An input file (its name has to be `[project_name].oracle`) for the `oracletool` is a plain text file. 
Comments are indicated via the `//` symbol. 
Text in an input file is case insensitive. <br>
It is assumed that a qubit with `id=0` is the least significant one. The least significant qubit is placed at the bottom of a quantum circuit, and it is the most right qubit in a quantum state.

A quantum circuit can have several registers.
The first added register is the most significant, it is put at the top of a circuit.
The sum of the sizes of all registers defines the total number of qubits in the circuit
(a register size is a number of qubits in it).

If one wants to comment on a whole section, one can just comment on its head.

## Register pattern
Description of an initial state, of a gate position or of control node location, they are all defined via the same pattern.
One indicates a number of registers to consider and then indicates a name of a register and an integer that will be converted in a bit array:<br>
`[n-regs] [name-reg-1] [int-1] [name-reg-2] [int-2]`...

If one needs only one register, one can omit the number of registers:<br>
`[name-reg] [int]`

For example, if one has declared two registers `v` and `s` with 3 and 4 qubits correspondingly, then the following pattern<br>
`2 v 2 s 10`<br>
means that one can consider a bit array `|010>` in the register `v`, and a bit array `|1010>` in the register `s`.

One can also have a negative integer. If a register `s` has 4 qubits, then `s -1` means `2^4 - 1` that is `|1111>`.
Correspondingly, `s -2` means `2^4 - 2` (`|1110>`) etc.

## Section CONSTANTS
One can use predefined constants throughout an input file.
These constants are specified in a section `CONSTANTS`:

>EXAMPLE:       <br>
`CONSTANTS`     <br>
`nv 4`          <br>
`par 1.2`       <br>
`END_CONSTANTS` <br>

Here, one defines two constants: `nv = 4` and `par = 1.2`.
Later, in the text of an input file, one should use the angle brackets e.g. `<nv>` to address a constant.
One can use constants to indicate e.g. a parameter of a rotation gate or a number of qubits in a register.
**However, one cannot use a constant to specify a number of registers in a register pattern.**


## Section CIRCUITS_DECLARATION
This section indicates circuit names and circuit registers:<br>
`[circuit_name_1] [n-registers] [reg-1] [n-qubits-in-reg-1] [flag-ancilla] [reg-2] [n-qubits-in-reg-2] [flag-ancilla]` ...<br>
`[circuit_name_2] [n-registers] [reg-1] [n-qubits-in-reg-1] [flag-ancilla] [reg-2] [n-qubits-in-reg-2] [flag-ancilla]` ...<br>
...

`[flag-ancilla]` if **true**, then the corresponding register is considered as an ancilla register (necessary for the Quantum Signal Processing framework).
An input file must have only one section `CIRCUITS_DECLARATION`.

>EXAMPLE:<br>
`CIRCUITS_DECLARATION` <br>
`OF v 3 0`    &nbsp; &nbsp; &nbsp;**//-> circuit OF has 1 register with a name v and 3 qubits.**<br>
`OH s 4 0`    &nbsp; &nbsp; &nbsp;**//-> circuit OH has 1 register with a name s and 4 qubits.**<br>
`U 2 v 2 1 s 4 0` &nbsp; &nbsp; &nbsp;**//-> circuit U has 2 registers: v with 2 qubits and s with 4 qubits.**<br>
`END_CIRCUITS_DECLARATION`<br>

## Section INPUT_STATES
Indicate a circuit to compute (since several circuits can be defined) and its initial states.
If several initial states are indicated, the `oracletool` will calculate output states for each of these input states. 
An input file must have only one section `INPUT_STATES`.
Taking into account the previously declared circuit `U`, one can consider the following example:

>EXAMPLE:<br>
`INPUT_STATES`<br>
`U`  &nbsp; &nbsp; &nbsp;**//-> a circuit `U` is to be computed.**<br>
`STATE 2 v 1 s 7`  &nbsp; &nbsp; &nbsp;**//-> Set register `v` to `|01>`, and `s` to `|0111>`.**<br>
`STATE s 14`  &nbsp; &nbsp; &nbsp;**//-> Set register `s` to `|1110>`.**<br>
`STATE 0`  &nbsp; &nbsp; &nbsp;**//-> Zero state: set `v` to `|00>`, and `s` to `|0000>`.**<br>
`END_INPUT_STATES` <br>

Here, one has three initial states. The `oracletool` will calculate output states from `U` for every one of these initial states.

## Section LAUNCH_SECTION
Indicates parameters and flags how to compute and draw declared circuits.
An input file can have only one `LAUNCH_SECTION`.

Selector `sel_launch` indicates what the `oracletool` must simulate:<br>
`sel_launch [selector]`<br>
Here, the selector can have one of the next values:<br>
`draw` - the `oracletool` will only draw circuits without computing their initial and output states (and only circuits with a flag `flag_draw`);<br>
`init_state` - draw circuits and calculate initial states according to the section `INPUT_STATES`;<br>
`full` - draw circuits, calculate initial and output states.

The flag `flag_draw` indicates a circuit that should be drawn by the `oracletool`:<br>
`flag_draw [circuit_name]`<br>
By default, every circuit has `flag_draw = false`.

The flag `flag_redraw` indicates a circuit that must be redrawn after the analysis in the c++ part of the `oracletool`:<br>
`flag_redraw [circuit_name]`<br>
This flag only works if `sel_launch init_state` or `sel_launch full`.
It makes sense to set this flag for a composite circuit that consists of several subcircuits to see its final structure.
By default, every circuit has `flag_redraw = false`.

> EXAMPLE:<br>
`LAUNCH_SECTION`<br>
`sel_launch  full` <br>
`flag_draw OF`     <br>
`flag_draw OH`     <br>
`flag_draw U`      <br>
`flag_redraw U`    <br>
`END_LAUNCH_SECTION`

In the example above, one has indicated the the `oracletool` has to draw the circuits `OF`, `OH`, `U`, to calculate initial and output states of the circuit `U` (take into account the example from the `INPUT_STATES` shown above), and to redraw `U`.

## Section CIRCUIT_STRUCTURE
Indicates the structure of a considered circuit.
The considered circuit must be declared in the `CIRCUITS_DECLARATION` section.
One must have one `CIRCUIT_STRUCTURE` for every declared circuit.
The general structure of the section is the following:

>`[circuit_name]`<br>
`gate [gate_name] [regp for t-qubits] [pars] control [regp for c-qubits] ocontrol [regp for 0-c-qubits] end_gate`<br>
`circuit [subcircuit-name] [subcircuit-position] [flag_output] end_circuit`

Here, `[regp for t-qubits]` is the register pattern (mentioned above) for target qubits of a gate with the name `[gate_name]`.
`[pars]` are parameters of a gate (such an angle of the rotation) if necessary. A gate can have control and/or 0-control nodes, these nodes are also indicated via the same register pattern.

> EXAMPLE:                             <br>
`CIRCUIT_STRUCTURE OF`               <br>
`gate X v 1      end_gate`             <br>
`gate Rz v 2 0.2 control v 1 end_gate` <br>
`END_CIRCUIT_STRUCTURE`                <br>

> EXAMPLE:                               <br>
`CIRCUIT_STRUCTURE OH`                 <br>
`gate H s 3      end_gate`               <br>
`gate Ry s 1 2.4 ocontrol s 10 end_gate` <br>
`END_CIRCUIT_STRUCTURE`                  <br>

A circuit can be described via its subcircuits, where the position of a subcircuit `[subcircuit-name]` is indicated via `[subcircuit-position]`. If `[subcircuit-position]` is `-1`, then the subcircuit qubits are connected to qubits of the circuit `[circuit_name]` in an ascending order starting from the low-priority qubits.
Otherwise, `[subcircuit-position]` is the register pattern within the circuit `[circuit_name]` that indicates a bit-array within one or several registers, and the subcircuit qubits are connected to the non-zero qubits within these bit-arrays.

By default, the `oracletool` show output states after every subcircuit. To avoid this output, set `[flag_output]` to `0`. The `[flag_output]` can be omitted (means that `[flag_output] 1` for the subcircuit of interest).

> EXAMPLE:                               <br>
`CIRCUIT_STRUCTURE U`                    <br>
`circuit OF -1          0 end_circuit`   <br>
`circuit OH 2 s 9 v 3     end_circuit`   <br>
`END_CIRCUIT_STRUCTURE`                  <br>

In the example above (and taking into account the circuit declaration indicated in one of the previous sections), `circuit OF -1          0 end_circuit` means that `[flag_output] 0` - no output after the subcircuit `OF`.
Moreover, the qubits `v[0,1,2]` of the subcircuit `OF` are connected to the qubits `s[0,1,2]` of the circuit `U`.

`circuit OH 2 s 9 v 3     end_circuit` means that `[flag_output] 1` - the code will show output after the subcircuit `OH`.
Here, `2 s 9 v 3` means a bit-array `|1001>` in the register `s` of the circuit `U` and a bit-array `|11>` in the register `v` of the circuit `U`. That is converted into `s[0,3]v[0,1]` that means that the qubits `s[0,1]` of the subcircuit `OH` are connected to the qubits `s[0,3]` of the circuit `U`, and `OH: s[2,3]` are connected to `U: v[0,1]`.
One should notice that here the registers are indicated starting from the low priority register (compare with the declaration section).

If one wants to create an inversed gate or subcircuit, one should use `igate` and `icircuit`:<br>
`igate    ... end_gate`    <br>
`icircuit ... end_circuit` <br>


## Condition nodes
A standard way to specify condition nodes of a gate or of a subcircuit is to use the keywords `control` and `ocontrol`.
The first one indicates 1-condition node, while the latter is the 0-condition. 

> EXAMPLE:  <br>
`gate X  v 2     control 2 v 1 s 2                           end_gate` <br>
`gate Z  v 2     control v 1       ocontrol s 3              end_gate` <br>
`gate RZ v 2 0.4 control v 1       ocontrol s 3 ocontrol s 4 end_gate` <br>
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
This gate describes the `Ry(a)` gate, where values of the rotation angle `a` depends on a state of conditional qubits.
The general description of this gate is <br>

`gate condR [name] [targ-qs] [cond-qs] (o)control [contr-qs] end_gate`

`[targ-qs]` are the target qubits. The conditional rotation gate acts only on a single target qubit. 
Therefore, if several target qubits are indicated, then several gates will be created.

`[cond-qs]` are the conditional qubits. A number of all possible states of these qubits defines a number of all possible angles for this gate.

Here, `[name]` is the name of a gate. The code will read a profile from a file `[name].condR_profile` to define rotation angles.
More precisely, the file contains `values` normalized to `1`.
A number of the values has to be equal to a number of all possible states of indicated conditional qubits: `N(values) = pow(2, size([cond-qs]))`.
Rotation angles for this gate are calculated as `a = 2*arccos(value)`.
If a target qubit is in a zero state, then one gets an amplitude equal to `value` in front of a zero state on the target qubit after the action of this conditional rotation gate:

`Ry(a)|0> = value |0> - sin(a)|1>`
 
E.g. one has `2` conditional qubits. In this case, the values are organised in the following way:<br>
`value 0 - |00>` <br>
`value 1 - |01>` etc. <br>

## Gates
### Adder of one
Add one to an integer written in a current qubit state:<br>
`gate adder1 [target_qubits] [control] end_gate`<br>
where `[target_qubits]` is a set of qubits which common state to be increased by one: e.g. `|0101>` becomes `|0110>`.
`[target_qubits]` is expressed as the register pattern.

### Subtractor of one
The same as the adder, but it decreases by one an integer written in a quantum state:<br>
`gate subtractor1 [target_qubits] [control] end_gate`

### Swap
Swap (exchange) states between two sets of qubits:<br>
`gate swap [qubit_set_1] [qubit_set_2] end_gate`

### Rc gate
`Rc(angle_z, angle_y) = Ry(angle_y).Rz(angle_z)`

`gate Rc [target_qubits] [angle_z] [angle_y] [control_qubits] end_gate`
