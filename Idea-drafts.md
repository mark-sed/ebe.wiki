# User defined or GP detected expressions

## User defined expressions

Example of input file `pay-czk.csv`:
```
Marek, 42000
Tomas, 52000
```

Example outout file `pay-usd.csv` (has to compile with some `-expr` option):
```
Marek, $x // 22 - 1$
Tomas, $x // 22 - 1$
```

Option 1 of ebel generated:
```
PASS words
  NOP
  NOP
  NOP
  # There could possibly be some conversion instruction (to int)
  x IDIV 22 SUB 1  
```

Option 2 of ebel generated:
```
PASS words
  NOP
  NOP
  NOP
  # There could possibly be some conversion instruction (to int)
  x // 22 - 1  
```

Option 3 of ebel generated:
```
PASS words
  NOP
  NOP
  NOP
  # There could possibly be some conversion instruction (to int)
  EXPRESSION
    IDIV $, 22
    SUB $, 1
  END
```

Option 4 of ebel generated:
```
PASS words
  NOP
  NOP
  NOP
  # There could possibly be some conversion instruction (to int)
  PASS expression
    IDIV $, 22
    SUB $, 1
    RETURN
  # Here continues previous words pass
```
