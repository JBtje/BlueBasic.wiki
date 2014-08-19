```
10 REM "Read the device ID"
20 DIM D(5)
30 D(0) = 0X9F
40 REM "Setup the SPI port"
50 PINMODE P0(4) OUTPUT
60 P0(4) = 1
70 SPI MASTER 0 0 MSB 1
80 REM "Send the command and read back the ID"
90 SPI TRANSFER P0(4) D
100 PRINT D(0), " ", D(1), " ", D(2), " ", D(3), " ", D(4)
```