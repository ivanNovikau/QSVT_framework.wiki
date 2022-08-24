Condition nodes
A standard way to specify condition nodes of a gate or of a subcircuit is to use the keywords `control` and `ocontrol`.
The first one indicates the conditioning on a qubit `= 1`, while the latter is the conditioning on a qubit `= 0`. 

```
gate X  v 2     control 2 v 1 s 2                           end_gate
gate Z  v 2     control v 1       ocontrol s 3              end_gate
gate Rz v 2 0.4 control v 1       ocontrol s 3 ocontrol s 4 end_gate
gate H  v 3     control s 3                                 end_gate
```

In the above example:
- the gate `X` inverts the qubit `v[1]` if `v[0] = 1` and `s[1] = 1`.
- the gate `Z` acts on the qubit `v[1]` if `v[0] = 1` and `s[0] = s[1] = 0`.
- the gate `Rz(0.4)` acts on `v[1]` if `v[0] = 1`, `s[0,1]=0`, `s[2]=0`.
- one Hadamard gate on `v[0]` and one on `v[1]`, and each of these Hadamard gates is controlled by **both** `s[0]=1` and `s[1]=1`.

For standard single-target gates such as `X`, `H` or `Ry` (but not `swap`, `adder1` or `condR`), one can indicate iterative control nodes by using keywords `control_it` and `ocontrol_it`.

```
gate X  v 3  control_it s 3               end_gate
gate H  v 3  control_it s 3 ocontrol s 12 end_gate
```

In the example above:
- one has one `X` gate on `v[0]` and one `X` gate on `v[1]`; 
  - the first `X` gate is controlled by `s[0]=1`;
  - the second `X` gate is controlled by `s[1]=1`;
- two Hadamard gates: one on `v[0]` and one on `v[1]`:
  - `H(v[0])` is controlled by `s[0]=1` and `s[2]=0`, `s[3]=0`;
  - `H(v[1])` is controlled by `s[1]=1` and `s[2]=0`, `s[3]=0`.