## Syntax

`DELAY <time in ms>`

## Description
The `DELAY` command allows you to pause the script for x miliseconds.

## Example
```
NEW
10 A = 1
30 PRINT A
20 DELAY 1000
30 PRINT A+1
LIST
```
Returns:
```
1
...waiting 1 second
2
```