## Syntax

`FOR <variable> = <from> TO <to> [STEP <step>]`

`NEXT <variable>`

## Description
This code is rather self explaining. A [variable](_DIM) will contain the value <from>, up to <to>. It is possible to set a step size using STEP. If you want a loop with descending values, a negative step value for <step> should be provided e.g. "STEP -1".

## Example
```
01 // Untested code
10 FOR A = 1 TO 10
20 PRINT A
30 NEXT A
40 FOR A = 10 TO 1 STEP -1
50 PRINT A
60 NEXT A
```
The above example should output the numbers 1 to 10 and 10 to 1.