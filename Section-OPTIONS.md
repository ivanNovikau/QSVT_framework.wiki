Section where the user indicates necessary output files, output data and what to print on the screen.
MUST BE after the [section INPUT_STATES](https://github.com/ivanNovikau/QSVT_framework/wiki/Section-INPUT_STATES) if circuit-specific options are defined (such as `compute_prob`).

```
OPTIONS              
   sel_compute_output all 
   sel_print_output  all  
   flag_circuit 1         
   flag_tex     1         
   tex_CL  10      

   compute_prob 1   [focus_qubits]    
END_OPTIONS            
```

Selectors `sel_compute_output` and `sel_print_output` can be `none`, `all` or `zero-ancillae`:<br>
- `none` print (on the screen)/compute nothing; 
- `zero-ancillae` print/compute only the states where the ancilla qubits are in the zero states;
- `sel_compute_output   all`  compute all output states (and separately, the states where the ancilla qubits are in the zero states); 
- `sel_print_output   all`  print all output states (do NOT print separately the states where the ancilla qubits are in the zero states).

Be default,     `sel_compute_output_  zero-ancillae`, `sel_print_output_   none`.

Flag `flag_circuit`: if `1`, creates `.circuit` files. By default, `0`.

Flag `flag_tex`: if `1`, creates `.tex` files. By default, `0`.

Integer `tex-CL`: length of each row in the `.tex` file. By default, `10`.

If the keyword `compute_prob` is followed by `1`, then the [outcome probabilities](https://quest-kit.github.io/QuEST/group__calc.html#gad0cc08d52cad5062553d6f78126780cc) of all possible states on the qubits `[focus_qubits]` are computed.
The description of the qubits in `[focus_qubits]` follows the [register pattern](https://github.com/ivanNovikau/QSVT_framework/wiki/Register-pattern). Within a register, the qubits are automatically ordered starting from the least significant one.
If `[focus_qubits]` includes several registers, then it is assumed that the leftmost register (firstly described) is the least significant one.





