Indicate the circuit to compute (since several circuits can be defined) and its initial states.
If several initial states are indicated, then the `oracletool` will calculate output states for each of these input states. 
The input file must have only a single section `MAIN_CIRCUIT`.
Taking into account the [previously declared circuit](https://github.com/ivanNovikau/QSVT_framework/wiki/Section-CIRCUITS_DECLARATION) `U`, one can consider the following example:

```
MAIN_CIRCUIT
   U                // the circuit `U` is to be analysed.
   STATE 2 v 1 s 7  // Set the register `v` to `|01>`, and `s` to `|0111>`.
   STATE s 14       // Set the register `s` to `|1110>`.
   STATE 0          // Zero state: set `v` to `|00>`, and `s` to `|0000>`.
END_MAIN_CIRCUIT
```

Here, one has three initial states. The `oracletool` will calculate output states from `U` for each of these initial states.

The oracle can also read the initial state from the `[oracle-name]_INIT_STATE.hdf5` file if the keyword `INIT_FILE` is written:

```
MAIN_CIRCUIT
   INIT_FILE   
END_MAIN_CIRCUIT
```