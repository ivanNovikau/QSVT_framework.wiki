The pattern indicates the number of registers to consider, the register name and an integer, which is converted into a bitstring:
```
[n-regs] [name-reg-1] [int-1] [name-reg-2] [int-2]...
```
The registers and qubits within them are automatically sorted from less to more significant.

If one needs only one register, one can omit the number of registers:
```
[name-reg] [int]
```
For instance, assume that out circuit has two registers, `v` and `s`, with 3 and 4 qubits, correspondingly.
Then, the following pattern
```
2 v 4 s 10
```
means that one considers the bitstring `|100>` in the register `v`, and the bit array `|1010>` in the register `s`.

One can also have a negative integer. If the register `s` has 4 qubits, then `s -1` means `(2^4 - 1)` that corresponds to the bitstring `|1111>`.
Correspondingly, `s -2` means `(2^4 - 2)`, which is `|1110>`.