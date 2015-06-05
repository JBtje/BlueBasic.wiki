## Syntax

`SERIAL <baud rate>,<parity>,<bits>,<stop bits>,<flow control> [ONREAD GOSUB <line no>] [ONWRITE GOSUB <line no>`

`READ #SERIAL, <variable> [, ...]`

`WRITE #SERIAL, <variable>|<number> [, ...]`

`<variable> = LEN(SERIAL READ|WRITE)`

`CLOSE SERIAL`

## Description
...

## Example
```
9 // "9600 baud, no parity, 8 bits, 1 stop bit, hardware handshaking"  
10 SERIAL 9600,N,8,1,H ONREAD GOSUB 100  
```