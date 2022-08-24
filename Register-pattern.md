Description of the initial state, of a gate position or of control node location is defined via the same pattern.
One indicates the number of registers to consider, the register name and an integer, which is converted in a bit array:<br>
`[n-regs] [name-reg-1] [int-1] [name-reg-2] [int-2]`...

If one needs only one register, one can omit the number of registers:<br>
`[name-reg] [int]`

For example, if one has declared two registers `v` and `s` with 3 and 4 qubits correspondingly, then the following pattern<br>
`2 v 2 s 10`<br>
means that one considers the bit array `|010>` in the register `v`, and the bit array `|1010>` in the register `s`.

One can also have a negative integer. If the register `s` has 4 qubits, then `s -1` means `(2^4 - 1)` that corresponds to the bit-array `|1111>`.
Correspondingly, `s -2` means `(2^4 - 2)`, which is `|1110>`.