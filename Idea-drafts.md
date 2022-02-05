# New instructions to extend Ebe's editing power

Currently (Ebe 0.2.4) would benefit from matching based on value. Currently matching (if) based on type can be done using `Pass TYPE Expression`.

Some possible approaches might be:

## Making expression match on value

```
Pass Words
    Pass "Hello" Expression
        RETURN DEL
    Pass "World" Expression
        MOVE $, "42"
        RETURN
    Pass Expression
        RETURN
    LOOP
```

Such code is equivalent to:

```
if $ == "Hello":
   del $
else if $ == "World":
   $ = "42"
else:
   continue
```

## IF instruction

Biggest problem with IF is how to make else if work in pipeline mode that Ebel uses, above case would require new keyword for if to move the index and IF to be a control instruction. Another problem is how to do expression style instructions.

```
Pass Words
    IF EQ, "Hello", DEL
    ELIF EQ, "World", (MOVE $, "42")
    ELSE NOP
```

## Comparison

The if statement approach makes the Ebel syntax way more complex unlike Pass approach, which reuses what already exists.

IF approach:  
`+` Instruction and can be in any PASS  
`+` Probably more easy to read for people  
`-` Complex syntax, harder parsing   
`-` Problems on how to solve multiple expression instructions  

PASS approach:  
`+` Known syntax  
`+` Easy to implement  
`-` To be as powerful as IF is, it requires to allow all subpasses  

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