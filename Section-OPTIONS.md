Section where the user indicates necessary output files, output data and what to print on the screen.

>EXAMPLE:       <br>
`OPTIONS`                <br>
   `sel_compute_output all` <br>
   `sel_print_output  all`  <br>
   `flag_circuit 1`         <br>
   `flag_tex     1`         <br>
   `tex_CL  10`             <br>
`END_OPTIONS`            <br>

Selectors `sel_compute_output` and `sel_print_output` can be `none`, `all` or `zero-ancillae`:<br>
`none` print (on the screen)/compute nothing; <br>
`zero-ancillae` print/compute only the states where the ancilla qubits are in the zero states;<br>
`sel_compute_output   all`  compute all output states (and separately, the states where the ancilla qubits are in the zero states); <br>
`sel_print_output   all`  print all output states (do NOT print separately the states where the ancilla qubits are in the zero states).
Be default,     `sel_compute_output_  zero-ancillae`, `sel_print_output_   none`.

Flag `flag_circuit`: if `1`, creates `.circuit` files. By default, `0`.

Flag `flag_tex`: if `1`, creates `.tex` files. By default, `0`.

Integer `tex-CL`: length of each row in the `.tex` file. By default, `10`.




