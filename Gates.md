## Adder by one
Add one to an integer written in the current qubit state:<br>
`gate adder1 [target_qubits] [control] end_gate`<br>
where `[target_qubits]` is a set of qubits which common state will be increased by one after the action of the gate: e.g. `|0101>` becomes `|0110>`.
`[target_qubits]` are expressed as the register pattern.

### Subtractor by one
The same as the adder, but it decreases by one an integer written in the quantum state:<br>
`gate subtractor1 [target_qubits] [control] end_gate`

## Adder
`gate adder [target_qubits_v1] [target_qubits_v2] [target_qubits_c] [control] end_gate` <br>
Add the variable `v1` encoded within the register `target_qubits_v1` to the variable `v2` (which is encoded in `target_qubits_v2`).
The sum `v1 + v2` is written to the qubits `[target_qubits_c[0], target_qubits_v2[:]]`, where the qubit `target_qubits_c[0]` stores the most significant bit of the sum.<br>
The three target registers must be of the same size.<br>
The register `target_qubits_c` must be initialized in the zero state. 
The qubits of the register store the carry bits during the addition.
The qubits `target_qubits_c[1:]` are returned in the zero state.

## Swap
Swap (exchange) states between two sets of qubits:<br>
`gate swap [qubit_set_1] [qubit_set_2] [control] end_gate`

## Rc gate
`Rc(az, ay) = Ry(ay).Rz(az)` can be used to encode a complex value `cos(ay/2)*exp(-i*az/2)`.

`gate Rc [target_qubits] [az] [ay] [control] end_gate`

## Quantum Fourier Transform

`gate Fourier [target_qubits] [control] end_gate`

Here, `[target_qubits]` are the qubits where the QFT circuit will be placed.

## Phase Estimation

`gate PE [target_qubits_of_A] [circuit_name_of_A] [circuit_name_of_INIT] [reg-y] [control]`

The Phase Estimation (PE) operator calculates an eigenphase of the operator `A` and writes this phase down to the set of qubits `reg-y`.
Each bitstring in `reg-y` encodes an integer `y`. The bitstring with the highest amplitude encodes `y` related to the eigenphase of interest.
 
The eigenstate corresponding to the eigenphase of interest is prepared by the operator `INIT`.
The eigenphase can be calculated as 

`eigenphase = 2*pi*y/2^ny,`

where `ny` is the number of qubits in `reg-y`.

`[target_qubits_of_A]` are the target qubits (written as the [register pattern](https://github.com/ivanNovikau/QSVT_framework/wiki/Register-pattern)), where the operator `A` seats.

`[circuit_name_of_A]` is the name of the circuit that describes the action of the operator `A`.

`[circuit_name_of_INIT]` is the name of the circuit that describes the action of the operator `INIT`.

`[reg-y]` are the qubits, where the integer `y` is encoded.

The circuits `[circuit_name_of_A]` and `[circuit_name_of_INIT]` must be described in the same `.oracle` file, and their structure must be described BEFORE the creation of the phase estimation gate.

Make sure that the number of qubits in `[target_qubits_of_A]` corresponds to the number of qubits defined for the circuit `[circuit_name_of_A]` and `[circuit_name_of_INIT]` in the [declaration section](https://github.com/ivanNovikau/QSVT_framework/wiki/Section-CIRCUITS_DECLARATION).