Section where the user indicates necessary output files, output data and what to print on the screen.

>EXAMPLE:       <br>
`sel_compute_output all`     <br>
`sel_print_output  all`          <br>
`flag_circuit 1` 
`flag_tex     1`      <br>
`tex_CL  10`
`END_OPTIONS` <be>

Selectors `sel_compute_output` and `sel_print_output` can be `none`, `all` or `zero-ancillae`:<br>
`none` print (on the screen)/compute nothing; <br>
`zero-ancillae` print/compute only the states where the ancilla qubits are in the zero state;<br>
`sel_compute_output = all`  compute all output states (and separately, the states where the ancilla qubits are in the zero state); <br>
`sel_print_output = all`  print all output states (do NOT print separately the states where the ancilla qubits are in the zero state).




