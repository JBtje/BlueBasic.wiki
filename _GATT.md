## Syntax

`GATT SERVICE "<uuid>"`

`GATT CHARACTERISTIC "<uuid>" "<description>"`

`GATT [READ|WRITE|WRITENORSP|NOTIFY|INDICATE] <variable> [ONREAD GOSUB <linenum>][ONWRITE GOSUB <linenum>]`

`GATT END`
  

## Description
...

## Example
```
GATT SERVICE "<uuid>" ONCONNECT GOSUB <linenr>
...
GATT CLOSE
```