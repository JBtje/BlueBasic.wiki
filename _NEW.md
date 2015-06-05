## Syntax

`NEW`

## Description
The `NEW` command tells the chip to erase any program and data which may already be on the device and prepared it for an entirely new program. As you want the command to be executed directly, there is no need to add a line number.

## Example
```
NEW
10 PRINT "Hello World"
RUN
```