One can use predefined constants throughout the input file.
These constants are specified in the section `CONSTANTS`:

```
CONSTANTS     
   nv 4          
   par 1.2       
END_CONSTANTS 
```

Here, one defines two constants: `nv = 4` and `par = 1.2`.
Later, in the text of the input file, one should use the angle brackets e.g. `<nv>` to address the constant `nv`.
One can use constants to indicate e.g. a parameter of a rotation gate or a number of qubits in a register.
**However, one cannot use a constant to specify the number of registers in the register pattern.**