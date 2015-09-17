## Syntax

`END`

## Description
The `END` command is used after many commands, to show that the script has to stop running (or should return).

## Example
```
NEW
10 A = 2
20 PRINT A
30 END
35 // Note that the PRINT A line below is not reached.
36 // The script is terminated due to END.
40 PRINT A
```
Returns:
```
2
```