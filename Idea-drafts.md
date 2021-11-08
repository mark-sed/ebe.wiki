# User defined or GP detected expressions

## User defined expressions

User might define an expression, so that the engine does not have to try to find it, as well, as in cases, where this expression might be ambiguous.

Example of input file `pay-czk.csv`:
```
Marek, 42000
Tomas, 52000
```

Example outout file `pay-usd.csv` (has to compile with some `-expr` option):
```
Marek, {! $ / 22 - 1 !}
Tomas, {! $ / 22 - 1 !}
```

Generated ebel:
```
PASS words
  NOP
  NOP
  NOP
  # There could possibly be some conversion instruction (to int)
  PASS NUMBER expression  # Number implicitly specifies that the word should be parsed as a whole number
    IDIV $1, $, 22
    SUB $, $1, 1
    RETURN NOP  # After transforming NOP is done on this expression's result
  # Here continues previous words pass
```

- ? - How to handle when PASS type does not match? Maybe ignore it and look after it for one that has matching type?

- ? - Perhaps implicit conversion to that type could be done. NUMBER -> FLOAT, NUMBER -> TEXT, FLOAT -> TEXT, FLOAT -> NUMBER.

- ? - If coversions are allowed, how to handle multiple patterns (NUMBER and under it FLOAT)?

- ! - The GP has to be able to work with this, ebel is not for users to write but for compiler to do it. But probably compiler could do multiple patterns if it finds them or if the user in example uses different expression for different type - then the question is how to handle which one to prioritize (possibly the one that was first).

- ! - Ignoring not matchinh types seems to go the most with Ebe's idealogy of always generating an output when compiling and interpreting compiled code (not user written).