Section where the user indicates necessary output files, output data and what to print on the screen.
MUST BE after the [section CIRCUITS_DECLARATION](https://github.com/ivanNovikau/QSVT_framework/wiki/Section-CIRCUITS_DECLARATION) if circuit-specific options are defined (such as `compute_prob`).

```
OPTIONS              
   sel_compute_output all 
   sel_print_output  all  
   flag_circuit 1         
   flag_tex     1         
   tex_CL  10             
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




