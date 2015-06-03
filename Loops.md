## Syntax

`FOR <variable> = <value> TO <value> [STEP <value>]`

`NEXT <variable>`

## Description
This code is rather self explaining. A (variable)[Variables] will contain the value noted prior to the TO statement, up to the value after the TO statement. It is possible to set a step size using STEP. If you want a loop with descending values, a "STEP -1" must be provided.

## Example
```
01 // Untested code
10 FOR A = 1 TO 10
20 PRINT A
30 NEXT A
40 FOR A = 10 TO 1 STEP -1
50 PRINT A
60 NEXT A
100 END
```
The above example should output the numbers 1 to 10 and 10 to 1.