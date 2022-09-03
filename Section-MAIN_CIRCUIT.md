Indicate the circuit to compute (since several circuits can be defined) and its initial states.
If several initial states are indicated, then the `oracletool` will calculate output states for each of these input states. 
The input file must have only a single section `MAIN_CIRCUIT`.
Taking into account the [previously declared circuit](https://github.com/ivanNovikau/QSVT_framework/wiki/Section-CIRCUITS_DECLARATION) `U`, one can consider the following example:

```
MAIN_CIRCUIT
   U                      // the circuit `U` is to be analysed.
   INPUT_STATE 2 v 1 s 7  // Set the register `v` to `|01>`, and `s` to `|0111>`.
   INPUT_STATE s 14       // Set the register `s` to `|1110>`.
   INPUT_STATE 0          // Zero state: set `v` to `|00>`, and `s` to `|0000>`.

   compute_prob 1   [focus_qubits]
END_MAIN_CIRCUIT
```

Here, one has three initial states. The `oracletool` will calculate output states from `U` for each of these initial states.

If the keyword `compute_prob` is present and is followed by `1`, then the [outcome probabilities](https://quest-kit.github.io/QuEST/group__calc.html#gad0cc08d52cad5062553d6f78126780cc) of all possible states on the qubits `[focus_qubits]` are computed.
The description of the qubits in `[focus_qubits]` follows the [register pattern](https://github.com/ivanNovikau/QSVT_framework/wiki/Register-pattern). 
Within a register, the qubits are automatically ordered starting from the least significant one.
If the `[focus_qubits]` includes several registers, then it is assumed that the leftmost register (firstly described) is the least significant one.

The oracle can also read the initial state from the `[oracle-name]_INIT_STATE.hdf5` file if the keyword `INIT_FILE` is written:

```
MAIN_CIRCUIT
   INIT_FILE   
END_MAIN_CIRCUIT
```